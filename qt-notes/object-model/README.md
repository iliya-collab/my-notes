# Объектная модель

[На главную](../README.md)

## Содержание

| Тема | Уровень | Что внутри |
| :--- | :--- | :--- |
| [QObject и дерево родителей](qobject.md) | 🟢 | базовый класс, parent-child, удаление детей, `QObject::deleteLater` |
| [Владение и время жизни](ownership.md) | 🟢 | parent ownership, stack/heap, владение в Qt, `dumpObjectTree` |
| [Meta-object system](meta-object-system.md) | 🟢 | `QMetaObject`, интроспекция, `qobject_cast`, основа сигналов и слотов |
| [moc](moc.md) | 🟢 | генерация meta-object кода, место в сборке, `Q_OBJECT` |
| [Свойства и интроспекция](properties.md) | 🟢 | `Q_PROPERTY`, `Q_INVOKABLE`, `Q_ENUM` |
