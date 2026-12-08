# 🗄️ DB — базы данных и клиент-серверные проекты на C#

<div align="center">

![C#](https://img.shields.io/badge/C%23-12%2F.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Databases](https://img.shields.io/badge/databases-SQL%20%2B%20EF%20Core%20%2B%20Dapper-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Fly.io](https://img.shields.io/badge/deployed-Fly.io-purple?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

Смешанный учебный репозиторий: материалы курса **«Базы данных»** плюс большая коллекция **клиент-серверных консольных проектов на C#** (TCP/сеть, работа с СУБД, EF Core, Dapper). Часть решений публиковалась и на практике — WebSocket-чат-сервер из репозитория задеплоен на **Fly.io** (`wss://p45.fly.dev/ws`, `Dockerfile` + `fly.toml` в корне).

## 📂 Структура

| Папка / файл | Что внутри |
|---|---|
| `ConsoleSystem1` – `ConsoleSystem20` | Прогрессия домашних заданий курса: от первых консольных систем до многопользовательских серверов |
| `ConsoleServer1` – `ConsoleServer17`, `ConsoleServerNetwork` | Серверные части: приём подключений, обработка запросов, рассылка |
| `ConsoleClient4`, `ConsoleClientNetwork`, `Client10`, `Client11` | Клиентские части, подключающиеся к серверам |
| `ClientServer`, `ClientServerDz1` | Объединённые клиент+сервер решения |
| `WinFormsSystem9` | Вариант задания с графическим интерфейсом (WinForms) |
| `Dapper+` | Практика с библиотекой **Dapper** — маппинг SQL-запросов в объекты |
| `DatabaseFirst` | Подход **Database First**: база создана первой, код сгенерирован из неё |
| `!!!бомба по БД.docx` | Подготовка к экзамену — «бомба» с главными вопросами |
| `!!!питання і відповіді 2025.docx` | Вопросы и ответы курса БД (2025) |
| `ЗАПИТИСУБД.txt` | Конспект SQL-запросов (SELECT, INSERT, UPDATE, JOIN...) |
| `AppDbContext.cs`, `Client.cs`, `User.cs`, `CashPass.cs`, `Procces.cs` | Корневые файлы последнего активного решения (DbContext и модели) |
| `Dockerfile`, `fly.toml` | Docker-образ и конфиг Fly.io для WebSocket-чата |

## 🚀 Что показывают проекты

- **Сеть на сокетах**: TCP-сервер/клиент, обработка нескольких подключений
- **Работа с БД из C#**: ADO.NET, EF Core (`AppDbContext`), Dapper
- **Оба подхода**: Code First (кода → база) и Database First (база → код)
- **WebSocket-чат в продакшене**: ASP.NET CoreMinimal API + WebSockets, история сообщений для новых клиентов, broadcast всем, деплой на Fly.io

## 🔧 Запуск WebSocket-чата локально

```bash
dotnet run --project .        # сервер слушает http://0.0.0.0:8080
```

Подключение клиентов: `ws://localhost:8080/ws`. Команды `off` / `exit` отключают клиента.

## 🔗 Связанные проекты

| Репозиторий | Тема |
|---|---|
| [ASP.NET-Core](https://github.com/ZemNyux/ASP.NET-Core) | Полный курс ASP.NET Core с индексом тем |
| [Entity-Framework-Core](https://github.com/ZemNyux/Entity-Framework-Core) | EF Core: CRUD, миграции, связи |
| [Store](https://github.com/ZemNyux/Store) | Магазин с чистой слоистой архитектурой |

---

<div align="center">
<i>IT STEP Academy · София · Backend направление</i>
</div>
