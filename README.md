# 🗄️ DB — потоки, Win32, сеть и базы данных на C#

<div align="center">

![C#](https://img.shields.io/badge/C%23-12%2F.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Threads](https://img.shields.io/badge/threads-Semaphore%20%2B%20Barrier%20%2B%20PLINQ-512BD4?style=flat-square)
![Sockets](https://img.shields.io/badge/network-TCP%20%2B%20UDP%20%2B%20WebSocket-blue?style=flat-square)
![Fly.io](https://img.shields.io/badge/deployed-Fly.io-purple?style=flat-square)

</div>

Большой курс в одном репозитории: путь от `Hello, World!` через **Win32 API и управление процессами** к **многопоточности** (Semaphore, Barrier, PLINQ), **клиент-серверному программированию** на сокетах и **базам данных** (EF Core, Dapper). Финал — WebSocket-чат, задеплоенный на **Fly.io** (`wss://p45.fly.dev/ws`).

## 🖥️ Win32 API и процессы (ConsoleSystem 1–9)

| Проект | Тема | Что несёт |
|---|---|---|
| [ConsoleSystem1](ConsoleSystem1/) | Старт курса | [Program.cs](ConsoleSystem1/Program.cs) — классический `Hello, World!` |
| [ConsoleSystem2](ConsoleSystem2/) | Шаблон | Пустой проект-заготовка |
| [ConsoleSystem3](ConsoleSystem3/) | Первый P/Invoke | [Program.cs](ConsoleSystem3/Program.cs) — смена заголовка окна Блокнота через `FindWindow` / `SetWindowText` из `user32.dll` |
| [ConsoleSystem4](ConsoleSystem4/) | Делегаты + EnumWindows | [Program.cs](ConsoleSystem4/Program.cs) — перечисление всех окон системы через `EnumWindows` с делегатом Callback и `StringBuilder` под Win32-строки |
| [ConsoleSystem6](ConsoleSystem6/) | Таймеры и MoveWindow | [Program.cs](ConsoleSystem6/Program.cs) — 5 «летающих» блокнотов: запуск процессов, `Timer` каждые 15 мс, отскок окон от краёв экрана, kill всех при выходе |
| [ConsoleSystem6dz](ConsoleSystem6dz/) | Консольный диспетчер окон | [Program.cs](ConsoleSystem6dz/Program.cs) — менеджер окон: список видимых окон + команды `move / hide / show / min / max / restore / close / rename` через ShowWindow и PostMessage(WM_CLOSE) |
| [ConsoleSystem7](ConsoleSystem7/) | Класс Process | [Program.cs](ConsoleSystem7/Program.cs) — запуск notepad и **6 способов завершить процесс**: WaitForExit, CloseMainWindow, Kill, taskkill, TerminateProcess (kernel32), ExitProcess — с комментариями про UWP-защиту |
| [ConsoleSystem8dz](ConsoleSystem8dz/) | Менеджер процессов | [Program.cs](ConsoleSystem8dz/Program.cs) — список PID/имя/приоритет всех процессов, команды `k` (завершить), `p` (сменить приоритет Idle→RealTime), `s` (запустить), автообновление каждые 10с |
| [WinFormsSystem9](WinFormsSystem9/) | Графический интерфейс | [Form1.cs](WinFormsSystem9/Form1.cs) — WinForms: кнопка, создающая объект работы с файлами |
| [Win32Notes/](Win32Notes/) | C++ конспект | [CreateProcessA.cpp](Win32Notes/CreateProcessA.cpp) — запуск процесса через Win32 из C++ с разбором всех 10 параметров и кодов ошибок |

## 🧵 Многопоточность (ConsoleSystem 10–16)

| Проект | Тема | Что несёт |
|---|---|---|
| [ConsoleSystem10](ConsoleSystem10/) | Первый Thread | [Program.cs](ConsoleSystem10/Program.cs) — «микита ставит качку в духовку»: фоновый поток готовит утку, главный параллельно делает домашку, тиктоки и гладит кота; `Join` в конце |
| [ConsoleSystem11](ConsoleSystem11/) | Приоритеты и синхронизация | [Program.cs](ConsoleSystem11/Program.cs) — эксперименты: 500 000 потоков, `Join(2000)`, `lock` и критические секции, гонка потоков Highest/Normal/Lowest на консоли через `WriteConsoleOutputCharacter` |
| [ConsoleSystem12](ConsoleSystem12/) | Barrier и ManualResetEvent | [Program.cs](ConsoleSystem12/Program.cs) — поездка на концерт Мадонны через `Barrier` (этапы синхронно), пикник, чай в 17:00 для Короля/Королевы/Дворецкого через `ManualResetEvent`, плюс многопоточный анализ «Кобзаря» (частотность слов, рифмы, палиндромы) |
| [ConsoleSystem13](ConsoleSystem13/) | Parallel.For / ForEach / Invoke | [Program.cs](ConsoleSystem13/Program.cs) — запросы к API на всех ядрах (`MaxDegreeOfParallelism`), запись в файл через `lock`, бенчмарк: факториалы BigInteger последовательно vs параллельно с Stopwatch |
| [ConsoleSystem14](ConsoleSystem14/) | Текст-анализатор в 5 потоков | [Program.cs](ConsoleSystem14/Program.cs) — на каждый ввод текста стартуют 5 потоков: слова, числа, знаки препинания, самое частое слово, средняя длина — запись через lock |
| [ConsoleSystem15](ConsoleSystem15/) | Producer/Consumer | [Program.cs](ConsoleSystem15/Program.cs) — поиск слова по всем `.txt` папки: `ConcurrentQueue` файлов, 2 воркера, пауза/продолжение/стоп клавишами P/R/S, `Interlocked` для счётчиков |
| [ConsoleSystem16](ConsoleSystem16/) | Semaphore + AutoResetEvent + Barrier | [Program.cs](ConsoleSystem16/Program.cs) — симуляция: диспетчер приводит пассажиров, автобус №150 забирает по 20, посадка каждого пассажира через Semaphore, отправка через Barrier |

## ⚡ Task, PLINQ (ConsoleSystem 17–20)

| Проект | Тема | Что несёт |
|---|---|---|
| [ConsoleSystem17](ConsoleSystem17/) | Task.Run | [Program.cs](ConsoleSystem17/Program.cs) — min / max / avg / sum массива в 4 параллельных задачах, `await Task.WhenAll` |
| [ConsoleSystem18](ConsoleSystem18/) | Цепочки async-задач | [Program.cs](ConsoleSystem18/Program.cs) — Distinct → сортировка → BinarySearch слова, каждый шаг в своей `Task.Run` |
| [ConsoleSystem19](ConsoleSystem19/) | PLINQ | [Program.cs](ConsoleSystem19/Program.cs) — `AsParallel()` над числами из файла: сумма, произведение, среднее, max/min, уникальные |
| [ConsoleSystem20](ConsoleSystem20/) | Parallel.For с файлом | [Program.cs](ConsoleSystem20/Program.cs) — таблица умножения генерируется параллельно, запись в файл под `lock` |

## 🌐 Клиент-сервер на сокетах

| Проект | Тема | Что несёт |
|---|---|---|
| [ClientServer](ClientServer/) | Низкоуровневые Socket | [Сервер](ClientServer/Server/Program.cs): `Socket` + `Bind` + `Listen(10)` + `Accept`, подробные комментарии по буферам; [клиент](ClientServer/Client/Program.cs): подключение к `127.0.0.1:27015`, цикл запрос-ответ |
| [ConsoleClient4](ConsoleClient4/) | TCP-чат с рассылкой | [Program.cs](ConsoleClient4/ConsoleClient4/Program.cs) — сервер-ретранслятор: сообщение одного клиента пересылается всем остальным (`ConcurrentDictionary` клиентов, graceful shutdown по `exit` и Ctrl+C) |
| [ConsoleServer5](ConsoleServer5/) | Асинхронный TcpListener | [Program.cs](ConsoleServer5/Program.cs) — очередь сообщений `ConcurrentQueue`, отдельный `ProcessMessages`, ответ-«зеркало» (перевёрнутая строка), защита от дублей процесса |
| [Server7](Server7/) | UDP-чат | [Program.cs](Server7/ConsoleServer7/Program.cs) — чат на `UdpClient` (порт 9000): ники и цвета через формат `nick|color|text`, история сообщений, broadcast всем |
| [ConsoleServer10](ConsoleServer10/) | Пара клиент/сервер | Сервер + [клиент](ConsoleServer10/Client10/Program.cs) на `TcpClient`, старт через класс `ClientNetwork` |
| [ConsoleServer11](ConsoleServer11/) + [Client11](Client11/) | Сетевая игра | Серверная и клиентская части на `ServerNetwork` / `ClientNetwork`: игровая карта и состояние — [GameMap.cs](ConsoleServer11/GameMap.cs) + [GameState.cs](ConsoleServer11/GameState.cs); собираются вместе корневым [ConsoleServer11.slnx](ConsoleServer11.slnx) |
| [ConsoleDataService](ConsoleDataService/) | Сервер с командами | [Program.cs](ConsoleDataService/Program.cs) — клиент отправляет команды `time, date, weather, euro, bitcoin`, сервер через слой `DataService` отвечает |
| [ConsoleClientNetwork](ConsoleClientNetwork/) | ServerNetwork | [Program.cs](ConsoleClientNetwork/Program.cs) — обёртка сервера: `AcceptTcpClientAsync` + клиент в отдельной задаче |
| [ConsoleServerNetwork](ConsoleServerNetwork/) | ClientNetwork | [Program.cs](ConsoleServerNetwork/Program.cs) — парная обёртка клиента с теми же командами |
| ConsoleServer17, ConsoleServer1++/2++ | Итерации сервера | Промежуточные версии сетевого сервера: от шаблона к финальному |

## 🗃️ Базы данных

| Файл / папка | Что несёт |
|---|---|
| [DatabaseFirst/](DatabaseFirst/) | Подход **Database First**: [BookstoreContext.cs](DatabaseFirst/BookstoreContext.cs) — DbContext книжного магазина, сгенерированный из готовой базы |
| [Dapper+/](Dapper%2B/) | Данные для практики Dapper: CSV бизнес-опроса для маппинга SQL → объекты |
| Корневой проект | Мини-проект **«Регистрация и логин»**: [Program.cs](Program.cs) + [AppDbContext.cs](AppDbContext.cs) + [User.cs](User.cs) + [CashPass.cs](CashPass.cs) (SHA256-хеширование, LocalDB) — собирается через [ConsoleApp2.csproj](ConsoleApp2.csproj) / [ConsoleApp2.slnx](ConsoleApp2.slnx) |
| [ЗАПИТИСУБД.txt](ЗАПИТИСУБД.txt) | Конспект SQL-запросов (SELECT, INSERT, UPDATE, JOIN...) |
| `!!!бомба по БД.docx`, `!!!питання і відповіді 2025.docx` | Подготовка к экзамену: главные вопросы + вопросы-ответы курса БД |

## 🚀 WebSocket-чат в продакшене

Финальный проект курса — WebSocket-чат на ASP.NET Core Minimal API, **разложенный по своим местам**:

| Часть | Где | Что несёт |
|---|---|---|
| Сервер | [ServerFly/](ServerFly/) | [Program.cs](ServerFly/Program.cs): подключение `/ws`, история сообщений для новых клиентов, broadcast, команды `off`/`exit`; + [ServerFly.csproj](ServerFly/ServerFly.csproj) и [ServerFly.slnx](ServerFly/ServerFly.slnx) |
| Клиент | [WsChatClient/](WsChatClient/) | [Program.cs](WsChatClient/Program.cs): консольный клиент на `ClientWebSocket` — приём в фоне, отправка из главного потока |
| Деплой | [Dockerfile](Dockerfile) + [fly.toml](fly.toml) | Сборка образа с сервером из папки `ServerFly/` и конфиг Fly.io (app `p45`, порт 8080) |

```bash
dotnet run --project ServerFly   # http://0.0.0.0:8080, клиенты: ws://localhost:8080/ws
dotnet run --project WsChatClient
# прод: wss://p45.fly.dev/ws
```

## 💡 Заметки из практики

- Названия папок иногда не совпадают с содержимым (в `ConsoleDataService` лежит клиент, в `ConsoleClientNetwork` — сервер) — при переносе с одной машины имена перепутались; содержимое важнее имён
- «Защищённые» UWP-приложения (Блокнот, Калькулятор) не убиваются обычным `Kill()` — практика показала, что надёжнее запускать `taskkill /IM ... /F` отдельным процессом
- `lock` нужен не только для файлов: даже курсор консоли — общий ресурс, и без критической секции потоки перехватывают его друг у друга

## 🔗 Связанные проекты

| Репозиторий | Тема |
|---|---|
| [CSharp](https://github.com/ZemNyux/CSharp) | Курс ООП C# — 19 уроков, отсюда всё выросло |
| [SignalRChat](https://github.com/ZemNyux/SignalRChat) | Тот же чат через SignalR |
| [FavoriteFilmsMVC](https://github.com/ZemNyux/FavoriteFilmsMVC) | EF Core + SQL Server: MVC-приложение с миграциями |
| [Store](https://github.com/ZemNyux/Store) | Магазин со слоистой архитектурой |

---

## 🛠️ Аудит целостности — декабрь 2026

Полная проверка: все ~40 папок, корневые файлы, деплой-конфиги. Главная находка — **при загрузке «Add files via upload» (2026-04-07) корневые файлы перепутались содержимым**:

| Файл | Что было внутри | Что сделано |
|---|---|---|
| `Dockerfile` | C#-код WebSocket-клиента | Клиент спасён → [WsChatClient/](WsChatClient/), Dockerfile пересоздан по-настоящему |
| `fly.toml` | XML solution | Solution восстановлен в [ServerFly/ServerFly.slnx](ServerFly/ServerFly.slnx), fly.toml пересоздан |
| `ServerFly.slnx` | XML csproj-файла | Стал настоящим [ServerFly/ServerFly.csproj](ServerFly/ServerFly.csproj) |
| `ServerFly.csproj` | Строка `# ServerFly` | Удалён (корневой дубликат) |
| `LICENSE.txt` | **Настоящий утерянный Dockerfile сервера!** | Найден в истории; LICENSE.txt снова лицензия MIT |
| `Program.cs` и `Client.cs` | Текст MIT-лицензии | Program.cs восстановлен (код логина), Client.cs удалён |
| `Procces.cs` | C++ код (CreateProcessA) | Спаcён → [Win32Notes/CreateProcessA.cpp](Win32Notes/CreateProcessA.cpp) |

**Плюс:** код WebSocket-сервера, который исторически лежал текстом внутри README (и пропал при переработке), **восстановлен из коммита `81aa17d`** в [ServerFly/Program.cs](ServerFly/Program.cs). Итог: корневой проект логина снова собирается, чат-сервер и клиент — отдельные запускаемые проекты, деплой-конфиги рабочие.

---

<div align="center">
<i>IT STEP Academy · София · Backend направление</i>
</div>
