# Перегрузки и приведение типов

[Сигналы и слоты](README.md)

## Содержание

При использовании современного синтаксиса `QObject::connect` (через указатели на методы) компилятор должен однозначно понимать, какую именно функцию вы передаёте. Если сигнал или слот имеет **несколько перегрузок** (например, `QSpinBox::valueChanged(int)` и `QSpinBox::valueChanged(const QString &)`), компиляция завершится ошибкой неоднозначности (`unresolved overloaded function type`).

## Решение через `qOverload` (C++14 и выше)

Самый чистый и современный способ выбрать нужную перегрузку — использовать шаблонную функцию **`qOverload<Args...>`**:

```cpp
QComboBox *combo = new QComboBox(this);

// Выбираем перегрузку currentIndexChanged(int)
connect(combo, qOverload<int>(&QComboBox::currentIndexChanged),
        this, &MyWidget::onIndexChanged);

// Если слот также перегружен, применяем qOverload и к нему
connect(combo, qOverload<int>(&QComboBox::currentIndexChanged),
        this, qOverload<int>(&MyWidget::processValue));
```

### Варианты для `const`-методов

Если перегружены `const` и не-`const` версии метода, используются специальные помощники:

| Хелпер | Когда применять |
| :--- | :--- |
| `qOverload<Args...>(&Class::method)` | Обычные (не-`const`) методы и сигналы. |
| `qConstOverload<Args...>(&Class::method)` | Методы с модификатором `const`. |
| `qNonConstOverload<Args...>(&Class::method)` | Явный выбор не-`const` версии при наличии обеих. |

## Устаревшие способы (C++11 / старый код)

В проектах до C++14 или в кодовой базе Qt 5 встречаются более громоздкие аналоги, которые сегодня заменяются на `qOverload`:

- **`QOverload<int>::of(&QSpinBox::valueChanged)`** — прямой предшественник `qOverload` (работает в C++11).
- **`static_cast<void (QSpinBox::*)(int)>(&QSpinBox::valueChanged)`** — ручное приведение типа указателя на метод класса. Читается тяжело, поэтому в новом коде не рекомендуется.
