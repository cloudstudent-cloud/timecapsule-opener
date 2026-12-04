# TimeCapsule Opener

Обработчик `opener.handle` для Python 3.12 открывает капсулы, срок которых наступил, и записывает уведомления в одной транзакции PostgreSQL. Он возвращает идентификаторы открытых капсул. Через назначение успешного выполнения Lambda передаёт результат в SNS.

Функция использует `DATABASE_URL` и подключается к PostgreSQL по TLS. Зависимости перечислены в [requirements.txt](requirements.txt).

[Форматы событий](https://github.com/cloudstudent-cloud/timecapsule/blob/main/docs/events.md) · [Отчёт Moodle](https://github.com/cloudstudent-cloud/timecapsule/blob/main/docs/lab7/README.md)
