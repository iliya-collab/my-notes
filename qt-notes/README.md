# Qt

[На главную](../README.md)

## Уровни

- 🟢 Junior
- 🟡 Middle

## Содержание

| Тема | Уровень | Что внутри |
|------|---------|------------|
| [Объектная модель](object-model.md) | 🟢 | `QObject`, дерево родитель-потомок, владение, meta-object system, `moc`, `Q_PROPERTY`, `Q_INVOKABLE`, `Q_ENUM` |
| [Сигналы и слоты](signals-slots.md) | 🟢 🟡 | синтаксис, типы соединений, лямбды, `disconnect`, как `moc` реализует сигналы, сигналы между потоками |
| [Контейнеры и строки](containers-strings.md) | 🟢 | `QString`, `QByteArray`, `QVariant`, `QList`, `QMap`, `QHash`, implicit sharing, умные указатели Qt |
| [Event loop и события](event-loop.md) | 🟢 🟡 | `exec()`, события и сигналы, `QTimer`, `postEvent` / `sendEvent`, event filters, вложенные event loop'ы |
| [Многопоточность](threading.md) | 🟡 | `QThread` и `moveToThread`, thread affinity, `QMutex`, `QThreadPool`, `QtConcurrent`, типичные ошибки |
| [Model/View](model-view.md) | 🟡 | `QAbstractItemModel`, `QModelIndex`, роли, прокси-модели, делегаты, ленивая загрузка |
| [QML и C++](qml-cpp.md) | 🟡 | экспозиция типов, биндинги, модели в QML, владение объектами, производительность |
| [Сеть и ввод-вывод](network-io.md) | 🟢 🟡 | `QFile`, `QTextStream`, `QNetworkAccessManager`, сокеты, `QJsonDocument`, `QSettings` |
| [Типичные ловушки](pitfalls.md) | 🟡 | удаление объекта в слоте, неверный поток, висячие указатели, порядок удаления |
