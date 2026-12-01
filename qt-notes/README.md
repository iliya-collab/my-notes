# Qt

[На главную](../README.md)

## Содержание

| Раздел | Ключевые темы | Уровень |
| :--- | :--- | :--- |
| [Объектная модель](object-model/README.md) | `QObject`, дерево родитель-потомок, владение, meta-object system, `moc`, `Q_PROPERTY`, `Q_INVOKABLE`, `Q_ENUM` | 🟢 |
| [Сигналы и слоты](signals-slots/README.md) | синтаксис, типы соединений, лямбды, `disconnect`, реализация сигналов через `moc`, сигналы между потоками | 🟢 🟡 |
| [Контейнеры и строки](containers-strings/README.md) | `QString`, `QByteArray`, `QVariant`, `QList`, `QMap`, `QHash`, implicit sharing, умные указатели Qt | 🟢 |
| [Event loop и события](event-loop/README.md) | `exec()`, события и сигналы, `QTimer`, `postEvent` / `sendEvent`, event filters, вложенные event loop'ы | 🟢 🟡 |
| [Многопоточность](threading/README.md) | `QThread` и `moveToThread`, thread affinity, `QMutex`, `QThreadPool`, `QtConcurrent`, типичные ошибки | 🟡 |
| [Model/View](model-view/README.md) | `QAbstractItemModel`, `QModelIndex`, роли, прокси-модели, делегаты, ленивая загрузка | 🟡 |
| [QML и C++](qml-cpp/README.md) | экспозиция типов, биндинги, модели в QML, владение объектами, производительность | 🟡 |
| [Сеть и ввод-вывод](network-io/README.md) | `QFile`, `QTextStream`, `QNetworkAccessManager`, сокеты, `QJsonDocument`, `QSettings` | 🟢 🟡 |
| [Типичные ловушки](pitfalls/README.md) | удаление объекта в слоте, неверный поток, висячие указатели, порядок удаления | 🟡 |
