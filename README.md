# Кирилл · Backend-разработчик

Мой основной стек — C#, .NET, gRPC и PostgreSQL. Работал с Astra Linux и Ubuntu, разворачивал сервер, писал Bash-скрипты и собирал образы Docker. Сейчас углубляюсь в системное программирование на Go и C++.

Ищу удалённую работу в команде, которая разрабатывает серверные приложения или инструменты для Linux.

## Избранные проекты

### [DockCheck](https://github.com/LesDol/dockcheck) · Go, C++17, Linux, Docker

Что произойдёт при остановке контейнера, если у сервера открыто TCP-соединение? Для проверки я написал сервис на C++ и утилиту на Go. Сервис обрабатывает сокеты и SIGTERM в одном цикле через `poll` и `signalfd`. Утилита сверяет события приложения, время остановки, код выхода и признак OOM.

В Docker проверил три сценария — штатную остановку, превышение таймаута и отсутствие ответа на PING. В последнем случае тест различает молчащий сервис и отказ подключения.

[Сервис на C++](https://github.com/LesDol/dockcheck/blob/main/service/server.cpp) · [Проверки на Go](https://github.com/LesDol/dockcheck/blob/main/main.go) · [Отчёты](https://github.com/LesDol/dockcheck/tree/main/examples) · [CI](https://github.com/LesDol/dockcheck/actions)

### [Kvitto Payments API](https://github.com/LesDol/Kvitto-payment-API) · Python, FastAPI, SQLAlchemy, SQLite

В платёжном API повторный запрос с тем же ключом идемпотентности возвращает уже созданный платёж. При обработке банковских уведомлений сервис проверяет подпись и отклоняет недопустимые переходы между статусами.

Для локального запуска есть Docker Compose. Миграциями управляет Alembic, а тесты работают с отдельной временной базой.

[Примеры запросов](https://github.com/LesDol/Kvitto-payment-API#readme) · [Тесты](https://github.com/LesDol/Kvitto-payment-API/tree/HEAD/tests) · [CI](https://github.com/LesDol/Kvitto-payment-API/actions)
