# Управление соединениями

[Сигналы и слоты](README.md)

## Содержание

По умолчанию созданные связи живут до тех пор, пока не будет удалён отправитель (`sender`) или получатель (`receiver`). Однако на практике часто требуется разорвать связь раньше, запретить дубликаты или временно заглушить сигналы.

## Разрыв соединения: `disconnect` и `QMetaObject::Connection`

Метод `QObject::connect()` возвращает объект-дескриптор **`QMetaObject::Connection`**. Сохранив его, вы можете разорвать конкретное соединение в любой момент (включая подключения с лямбдами):

```cpp
QMetaObject::Connection conn = connect(button, &QPushButton::clicked, this, [this]() {
    doWork();
});

// Разрыв конкретного соединения:
disconnect(conn);
```

Также доступны другие перегрузки `disconnect()`:

```cpp
disconnect(sender, &Sender::mySignal, receiver, &Receiver::mySlot); // Конкретная пара
disconnect(sender, &Sender::mySignal, nullptr, nullptr);            // Все слоты от этого сигнала
disconnect(sender, nullptr, receiver, nullptr);                     // Все связи между парой объектов
```

## Флаги соединений

Пятым (необязательным) аргументом `connect()` принимает комбинацию флагов `Qt::ConnectionType`:

- **`Qt::UniqueConnection`** — предотвращает повторное создание идентичного соединения. Если связь между этим сигналом и слотом уже есть, `connect()` вернёт пустой `QMetaObject::Connection` и не создаст дубликат (не работает с лямбдами).
- **`Qt::SingleShotConnection`** *(появилось в Qt 6.0)* — одноразовое соединение: слот сработает ровно один раз, после чего связь автоматически разорвётся.

```cpp
// Защита от двойной подписки:
connect(btn, &QPushButton::clicked, this, &MyWidget::save, Qt::UniqueConnection);

// Одноразовый вызов после завершения инициализации:
connect(loader, &Loader::finished, this, &MyWidget::onReady, Qt::SingleShotConnection);
```

## Временная блокировка сигналов: `QSignalBlocker`

При программном обновлении интерфейса (например, заполнении полей формы из базы данных) часто нужно, чтобы виджеты не испускали сигналы `textChanged` или `valueChanged`.

Вместо ручного вызова `blockSignals(true)` и `blockSignals(false)` используйте RAII-обёртку **`QSignalBlocker`**:

```cpp
void MyWidget::loadData(int age)
{
    QSignalBlocker blocker(ageSpinBox); // Блокирует сигналы ageSpinBox
    ageSpinBox->setValue(age);          // Сигнал valueChanged НЕ будет отправлен
} // При выходе из функции деструктор blocker автоматически вернёт прежнее состояние
```

`QSignalBlocker` гарантирует разблокировку даже при досрочном `return` или выбросе исключения.
