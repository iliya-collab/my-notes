# Продвинутые паттерны и отладка

[Сигналы и слоты](README.md)

## Проброс сигналов (Signal Forwarding)

Чтобы не нарушать инкапсуляцию и не давать внешнему коду прямой доступ к внутренним виджетам, сигнал дочернего элемента часто пробрасывают наружу через собственный сигнал родителя:

```cpp
class SearchBar : public QWidget
{
    Q_OBJECT
public:
    explicit SearchBar(QWidget *parent = nullptr) : QWidget(parent) {
        auto *edit = new QLineEdit(this);
        // Соединяем сигнал внутреннего виджета напрямую с сигналом SearchBar
        connect(edit, &QLineEdit::textChanged, this, &SearchBar::queryChanged);
    }

signals:
    void queryChanged(const QString &text);
};
```

## Передача дополнительных данных: лямбды вместо `QSignalMapper` и `sender()`

Частая задача: есть 10 кнопок, и нужно понять, какая именно нажата.

- **Современный способ (лямбда с захватом):**

```cpp
for (int i = 0; i < 10; ++i) {
    QPushButton *btn = new QPushButton(QString::number(i), this);
    connect(btn, &QPushButton::clicked, this, [this, i]() {
        handleButtonClick(i);
    });
}
```

- **Почему стоит избегать `QObject::sender()`:** метод `sender()` внутри слота возвращает указатель на объект, отправивший сигнал. Это **антипаттерн**: он скрывает зависимости, ломается при прямом вызове слота как обычного метода и требует приведения типов (`qobject_cast`).
- **`QSignalMapper`:** устаревший класс из эпохи Qt 4, который решал ту же задачу до появления лямбд в C++11. В новом коде использовать его не нужно.

## Тестирование и отладка сигналов: `QSignalSpy`

В модульных тестах (модуль `QtTest`) для проверки того, был ли испущен сигнал, сколько раз и с какими аргументами, используется класс **`QSignalSpy`**:

```cpp
Counter counter;
QSignalSpy spy(&counter, &Counter::valueChanged);

counter.setValue(42);

QCOMPARE(spy.count(), 1);                 // Сигнал сработал 1 раз
QList<QVariant> args = spy.takeFirst();   // Получаем аргументы первого срабатывания
QCOMPARE(args.at(0).toInt(), 42);         // Проверяем переданное значение
```

### Быстрая отладка в консоли

Если нужно проверить, какие слоты в данный момент подключены к объекту, в Debug-сборке можно вызвать:

```cpp
myObject->dumpObjectInfo(); // Выведет в консоль списки входящих и исходящих соединений
```
