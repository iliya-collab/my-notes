# Сигналы и слоты

[На главную](../README.md)

## Содержание

| Тема | Уровень | Что внутри |
| :--- | :--- | :--- |
| [Основы сигналов и слотов](basics.md) | 🟢 | концепция `signals` / `slots`, `emit`, слабая связанность (loose coupling) |
| [Синтаксис `QObject::connect`](connect-syntax.md) | 🟢 | новый синтаксис (указатели на методы), старый (`SIGNAL`/`SLOT`), лямбды и контекст |
| [Перегрузки и приведение типов](overloads.md) | 🟡 | `qOverload`, `QOverload::of`, `static_cast` при наличии перегруженных сигналов и слотов |
| [Управление соединениями](connections.md) | 🟡 | `disconnect`, `QMetaObject::Connection`, `Qt::UniqueConnection`, `Qt::SingleShotConnection`, `QSignalBlocker` |
| [Типы соединений (`ConnectionType`)](connection-types.md) | 🟡 | `AutoConnection`, `DirectConnection`, `QueuedConnection`, `BlockingQueuedConnection`, межпоточность |
| [Продвинутые паттерны и отладка](patterns.md) | 🟡 | проброс сигналов, `QSignalMapper` vs лямбды, `sender()`, `QSignalSpy` для тестов |
