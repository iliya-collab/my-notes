# Конспект: Модуль `ProcessorCount`

 - [Модули CMake](README.md)
 - [На главную](../README.md)

## Содержание
 
Модуль `ProcessorCount` предназначен для определения количества доступных логических процессоров (потоков выполнения) на компьютере, где запускается CMake.

## 1. Подключение и синтаксис

Модуль входит в стандартную поставку CMake и подключается через `include()`.

```cmake
include(ProcessorCount)
ProcessorCount(<var>)
```

* **`<var>`** — имя переменной, в которую будет записано количество процессоров.
* **Возвращаемое значение**: целое число больше `0`, если количество удалось определить, или `0`, если определить не удалось.

---

## 2. Базовый пример использования

При работе с модулем всегда рекомендуется проверять, не вернул ли он `0`, и задавать значение по умолчанию (например, `1`).

```cmake
cmake_minimum_required(VERSION 3.10)
project(MyProject)

include(ProcessorCount)
ProcessorCount(N)

if(NOT N EQUAL 0)
    message(STATUS "Обнаружено логических процессоров: \${N}")
else()
    message(WARNING "Не удалось определить число процессоров. Используем 1.")
    set(N 1)
endif()
```

---

## 3. Практические сценарии применения

### А. Параллельный запуск тестов через CTest
Чаще всего `ProcessorCount` используют для передачи количества потоков в `ctest` при добавлении цели тестирования или настройке свойств.

```cmake
include(ProcessorCount)
ProcessorCount(CPU_COUNT)

if(NOT CPU_COUNT EQUAL 0)
    set(CTEST_TEST_ARGS \({CTEST_TEST_ARGS} -j\){CPU_COUNT})
endif()

# Пример создания кастомной цели для запуска тестов в несколько потоков
add_custom_target(check
    COMMAND \({CMAKE_CTEST_COMMAND} --output-on-failure -j\){CPU_COUNT}
    WORKING_DIRECTORY \${CMAKE_BINARY_DIR}
)
```

### Б. Параллельная сборка внешних проектов (`ExternalProject_Add`)
Если ваш проект собирает сторонние библиотеки через `ExternalProject`, можно ускорить их компиляцию, передав флаг `-j`.

```cmake
include(ExternalProject)
include(ProcessorCount)

ProcessorCount(N)
if(N EQUAL 0)
    set(N 1)
endif()

ExternalProject_Add(third_party_lib
    URL https://example.com
    BUILD_COMMAND \({CMAKE_COMMAND} --build . --parallel\){N}
)
```

### В. Передача числа ядер в код C/C++ через макрос
Иногда программе нужно знать количество ядер на этапе компиляции (например, для настройки пула потоков).

```cmake
include(ProcessorCount)
ProcessorCount(N)

if(N EQUAL 0)
    set(N 1)
endif()

# Передаем макрос HOST_CPU_COUNT в компилятор
target_compile_definitions(my_app PRIVATE HOST_CPU_COUNT=\${N})
```

---

## 4. Важные особенности и ограничения

* **Логические, а не физические ядра**: модуль возвращает количество *логических* потоков (с учетом Hyper-Threading / SMT). Например, для 4-ядерного процессора с 8 потоками результат будет `8`.
* **Кросс-компиляция**: `ProcessorCount` определяет характеристики **хост-машины** (на которой идет сборка), а не целевой платформы (Target), под которую собирается бинарный файл.
* **Современная альтернатива для сборки**: начиная с CMake 3.12, для параллельной сборки самого проекта не обязательно использовать `ProcessorCount` внутри `CMakeLists.txt`. Достаточно вызвать сборку из терминала с флагом `--parallel` без указания числа (CMake сам определит количество ядер):
  ```bash
  cmake --build build_dir --parallel
  ```
