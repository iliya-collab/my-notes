# Свойства и интроспекция

[Объектная модель](README.md)

## Содержание

Помимо обычных полей и методов C++, `QObject` позволяет объявлять **свойства (`Q_PROPERTY`)**, **вызываемые методы (`Q_INVOKABLE`)** и **перечисления (`Q_ENUM`)**. Они регистрируются в `QMetaObject` и становятся доступны во время выполнения — для QML, систем анимаций (`QPropertyAnimation`), сериализации и отладки.

## Система свойств: `Q_PROPERTY`

Свойство объединяет геттер, сеттер и сигнал об изменении в единую мета-сущность. Объявляется макросом `Q_PROPERTY` внутри класса с `Q_OBJECT`:

```cpp
class Player : public QObject
{
    Q_OBJECT
    Q_PROPERTY(int health READ health WRITE setHealth NOTIFY healthChanged)
    Q_PROPERTY(QString name READ name CONSTANT FINAL)

public:
    explicit Player(QObject *parent = nullptr);

    int health() const { return m_health; }
    void setHealth(int value) {
        if (m_health == value) return;
        m_health = value;
        emit healthChanged(m_health);
    }

    QString name() const { return m_name; }

signals:
    void healthChanged(int newHealth);

private:
    int m_health = 100;
    QString m_name = "Hero";
};
```

### Основные атрибуты `Q_PROPERTY`

| Атрибут | Назначение |
| :--- | :--- |
| `READ` | Имя метода-геттера (обязательный атрибут, если не указан `MEMBER`). |
| `WRITE` | Имя метода-сеттера (если не указан — свойство только для чтения). |
| `NOTIFY` | Сигнал, который испускается при изменении значения (необходим для привязок в QML). |
| `RESET` | Имя метода, сбрасывающего свойство в значение по умолчанию. |
| `CONSTANT` | Указывает, что значение не меняется в течение жизни объекта (несовместим с `WRITE` и `NOTIFY`). |
| `MEMBER` | Позволяет привязать свойство напрямую к полю класса без написания геттера и сеттера вручную. |
| `FINAL` | Запрещает переопределение этого свойства в классах-наследниках (оптимизирует доступ из QML). |
| `REQUIRED` | Указывает, что свойство обязано быть задано при создании объекта в QML (иначе возникнет ошибка). |
| `BINDABLE` | Связывает свойство с `QProperty<T>` для автоматических реактивных привязок в C++ и QML (появилось в Qt 6). |

### Динамические свойства

Любому `QObject` можно добавить свойство прямо во время выполнения без объявления через `Q_PROPERTY`:

```cpp
button->setProperty("role", "danger");
QVariant role = button->property("role"); // QVariant("danger")
```

Динамические свойства часто используют в связке с таблицами стилей (QSS), чтобы менять внешний вид виджета без создания нового подкласса: `QPushButton[role="danger"] { background: red; }`.

## Методы для интроспекции: `Q_INVOKABLE`

Обычные методы C++ не попадают в `QMetaObject`. Чтобы сделать метод доступным для вызова из QML или через `QMetaObject::invokeMethod()`, перед его объявлением ставят макрос **`Q_INVOKABLE`** (либо объявляют метод в секции `slots:`):

```cpp
class Calculator : public QObject
{
    Q_OBJECT
public:
    Q_INVOKABLE int add(int a, int b) { return a + b; }
};

// Динамический вызов по строковому имени:
int result = 0;
QMetaObject::invokeMethod(&calc, "add",
                          Q_RETURN_ARG(int, result),
                          Q_ARG(int, 2), Q_ARG(int, 3));
```

## Перечисления: `Q_ENUM`

Макрос **`Q_ENUM`** регистрирует обычный `enum` или `enum class` в метаобъектной системе. Это позволяет автоматически конвертировать значения перечисления в строки (и обратно) для логов, `QVariant` и QML:

```cpp
class NetworkClient : public QObject
{
    Q_OBJECT
public:
    enum class Status {
        Disconnected,
        Connecting,
        Connected
    };
    Q_ENUM(Status)
};

// Удобный вывод в отладку без ручного switch-case:
qDebug() << NetworkClient::Status::Connecting; // Выведет: NetworkClient::Status::Connecting
```

Для перечислений, объявленных вне класса `QObject` (например, в `namespace`), используется пара макросов `Q_NAMESPACE` и `Q_ENUM_NS`.
