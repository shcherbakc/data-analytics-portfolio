# Taxi — витрина платежей по способам оплаты

## Задача

Ежедневно собирать сводку по поездкам Яндекс Такси: спрос, средний чек, чаевые и выручка **по каждому `payment_type`**. Результат — таблица для финансовых отчётов и дашбордов, без ручных запусков.

## Что сделано

1. **PySpark-job**: читает Parquet из S3, агрегирует метрики, пишет в ClickHouse по JDBC.
2. **Airflow DAG** (`@daily`): `S3KeySensor` → `DataprocCreatePysparkJobOperator`.
3. Таблица **`taxi_payment_summary`** в ClickHouse как витрина для аналитики.

## Архитектура

```text
S3: project_04/taxi_data.parquet
            │
            ▼
     S3KeySensor (Airflow)
            │
            ▼
     Dataproc PySpark job
            │  groupBy payment_type
            ▼
     ClickHouse: taxi_payment_summary
```

## Логика агрегации

Источник: Parquet с полями поездки (`fare`, `tips`, `trip_total`, `payment_type`, …).

По каждому способу оплаты:

| Метрика | Смысл | Расчёт |
| --- | --- | --- |
| `trip_count` | спрос / загрузка | `count(*)` |
| `avg_fare` | средний чек | `avg(fare)` |
| `avg_tips` | удовлетворённость / мотивация | `avg(tips)` |
| `total_revenue` | выручка | `sum(trip_total)` |

Идея job (фрагмент, не полный скрипт):

```python
df = spark.read.parquet("s3a://…/taxi_data.parquet")

result_df = df.groupBy("payment_type").agg(
    F.count("*").alias("trip_count"),
    F.avg("fare").alias("avg_fare"),
    F.avg("tips").alias("avg_tips"),
    F.sum("trip_total").alias("total_revenue"),
)
# далее JDBC → taxi_payment_summary
```

## DAG (логика)

- Расписание: ежедневно.
- Дату в Spark **не передаём** — источник фиксированный parquet-путь.
- Сначала ждём файл в S3, потом запускаем job.
- Отдельный subclass оператора не нужен.

Цепочка: `wait_for_input >> run_pyspark`.

## Инженерные решения

- JDBC `overwrite` пытался создать MergeTree **без ORDER BY** → падение. Решение: заранее DDL с `ORDER BY payment_type`, запись в режиме **`append`**.
- Перед повторным прогоном витрину очищаем (иначе накопятся копии агрегата).
- В проде: replace partition / атомарный swap таблицы / ReplacingMergeTree.

## Результат прогона

После успешного DAG в витрине появились агрегаты по способам оплаты, в том числе:

- **Cash** — большой объём поездок, почти нулевые чаевые.
- **Credit Card** — выше средний `fare` и заметные чаевые → основной вклад в выручку.
- Меньшие сегменты: Dispute, No Charge, Pcard, Prcard, Unknown, Way2ride.

(Точные цифры зависят от среза данных в источнике; на учебном прогоне витрина собралась и DAG завершился success.)

## Что бы усилил в проде

- Партиционирование источника по дате и инкрементальная загрузка.
- Идемпотентная пересборка витрины внутри DAG (без ручной очистки).
- Data quality checks: null-доли, отрицательные суммы, резкие скачки выручки.
- Дашборд поверх `taxi_payment_summary` (доля выручки / чаевых по payment_type).

## Стек

PySpark · Airflow · Yandex Object Storage (S3) · Yandex Dataproc · ClickHouse
