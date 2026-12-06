# Data Analytics / ML Portfolio

Кейсы по аналитике, ML и data engineering: логика решений, архитектура и метрики — **без полного копирования учебных скриптов**.

- GitHub: [shcherbakc](https://github.com/shcherbakc)
- Telegram: [t.me/shcherbakc](https://t.me/shcherbakc)

---

## Маркетплейсы

Рабочий контур для селлера: вместо ручных выгрузок — расписание, единое хранилище и одна витрина.

| Проект | Что внутри | Ссылка |
|:---|:---|:---|
| [Пайплайн маркетплейса](https://github.com/shcherbakc/marketplace-data-pipeline) | WB / Ozon / Маркет / МойСклад → PostgreSQL → DataLens | [репо](https://github.com/shcherbakc/marketplace-data-pipeline) |

```text
API WB / Ozon / Маркет / МойСклад
            │
            ▼
   Google Apps Script (по расписанию)
            │
            ▼
        PostgreSQL  ──►  DataLens / Google Таблица
            │
            ▼
     маржа · выкуп · ДРР · логистика
```

---

## Яндекс Практикум · диплом / мастерская

| Кейс | Роль | Стек | Результат |
|:---|:---|:---|:---|
| [FinProgress — мониторинг оттока](./finprogress-churn) | ML + витрина + дашборд | Python, Spark, Airflow, ClickHouse, DataLens | Hold-out 2 875 клиентов, 386 в зоне высокого риска |
| [Taxi — витрина платежей](./taxi-payment-mart) | Data engineering | PySpark, Airflow, S3, ClickHouse | Ежедневный DAG: S3 → Spark → `taxi_payment_summary` |

**Дашборд FinProgress:** [открыть в DataLens](https://datalens.yandex/gwm0d4w2rdb2z?_share_link=public)

---

## Яндекс Практикум · учебные проекты

| Проект | Стек | Ссылка |
|:---|:---|:---|
| [TED-конференции](https://github.com/shcherbakc/TED_conferences) | SQL · DataLens | [дашборд](https://datalens.yandex/620d9ckzdnpwq) |
| [Рынок недвижимости СПб и ЛО](https://github.com/shcherbakc/project_real_estate_dashboard) | SQL · DataLens | [дашборд](https://datalens.yandex/b7qf4vbd6f22v) |
| Яндекс Книги · Афиша · онлайн-игра | SQL · Python · A/B | учебные кейсы |

---

## Принцип портфолио

Для заказчика и HR важнее: какая была проблема, какие решения приняты, что получилось на выходе. В папках кейсов — архитектура и метрики, не dump всего кода курса.
