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
| [ConsoleDataService](ConsoleDataService/) | Сервер с командами | [Program.cs](ConsoleDataService/Program.cs) — клиент отправляет команды `time, date, weather, euro, bitcoin`, сервер через слой `DataService` отвечает |
| [ConsoleClientNetwork](ConsoleClientNetwork/) | ServerNetwork | [Program.cs](ConsoleClientNetwork/Program.cs) — обёртка сервера: `AcceptTcpClientAsync` + клиент в отдельной задаче |
| [ConsoleServerNetwork](ConsoleServerNetwork/) | ClientNetwork | [Program.cs](ConsoleServerNetwork/Program.cs) — парная обёртка клиента с теми же командами |
| ConsoleServer11, ConsoleServer17, ConsoleServer1++/2++ | Итерации сервера | Промежуточные версии сетевого сервера: от шаблона к финальному |

## 🗃️ Базы данных

| Файл / папка | Что несёт |
|---|---|
| [DatabaseFirst/](DatabaseFirst/) | Подход **Database First**: [BookstoreContext.cs](DatabaseFirst/BookstoreContext.cs) — DbContext книжного магазина, сгенерированный из готовой базы |
| [Dapper+/](Dapper%2B/) | Данные для практики Dapper: CSV бизнес-опроса для маппинга SQL → объекты |
| `AppDbContext.cs`, `Client.cs`, `User.cs`, `CashPass.cs`, `Procces.cs` | Корневые файлы последнего активного решения: DbContext и модели |
| [ЗАПИТИСУБД.txt](ЗАПИТИСУБД.txt) | Конспект SQL-запросов (SELECT, INSERT, UPDATE, JOIN...) |
| `!!!бомба по БД.docx`, `!!!питання і відповіді 2025.docx` | Подготовка к экзамену: главные вопросы + вопросы-ответы курса БД |

## 🚀 WebSocket-чат в продакшене

Финальный проект курса — WebSocket-чат на ASP.NET Core Minimal API: подключение `/ws`, история сообщений для новых клиентов, broadcast, команды `off`/`exit`. Код в корневом `README.md` (исторически так сложилось 😅), деплой через [Dockerfile](Dockerfile) + [fly.toml](fly.toml):

```bash
dotnet run        # http://0.0.0.0:8080, клиенты: ws://localhost:8080/ws
# прод: wss://p45.fly.dev/ws
```

## 💡 Заметки из практики

- Названия папок иногда не совпадают с содержимым (в `ConsoleDataService` лежит клиент, в `ConsoleClientNetwork` — сервер) — при переносе с одной машины имена перепутались; содержимое важнее имён
- «Защищённые» UWP-приложения (Блокнот, Калькулятор) не убиваются обычным `Kill()` — практика показала, что надёжнее запускать `taskkill /IM ... /F` отдельным процессом
- `lock` нужен не только для файлов: даже курсор консоли — общий ресурс, и без критической секции потоки перехватывают его друг у друга

## 🔗 Связанные проекты

| Репозиторий | Тема |
|---|---|
| [ASP.NET-Core](https://github.com/ZemNyux/ASP.NET-Core) | Полный курс ASP.NET Core с индексом тем |
| [Entity-Framework-Core](https://github.com/ZemNyux/Entity-Framework-Core) | EF Core: CRUD, миграции, связи |
| [SignalRChat2.0](https://github.com/ZemNyux/SignalRChat2.0) | Тот же чат через SignalR |
| [Store](https://github.com/ZemNyux/Store) | Магазин со слоистой архитектурой |

---

<div align="center">
<i>IT STEP Academy · София · Backend направление</i>
</div>
