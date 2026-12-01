# Конспект: Команда `find_package`

 - [Команды CMake](README.md)
 - [На главную](../README.md)

## Содержание

`find_package` ищет установленные в системе или указанных директориях внешние пакеты и импортирует их цели (targets), переменные и настройки компиляции в текущий проект.

## 1. Базовый синтаксис

```cmake
find_package(<PackageName> [version] [EXACT] [QUIET] [REQUIRED]
             [COMPONENTS <components>...]
             [OPTIONAL_COMPONENTS <components>...])
```

* **`<PackageName>`** — имя пакета (регистрозависимое, например: `Boost`, `OpenCV`, `Threads`).
* **`[version]`** — минимальная требуемая версия (например, `1.75` или `3.20.0`).
* **`EXACT`** — требовать точного совпадения версии.
* **`REQUIRED`** — прервать конфигурацию с ошибкой, если пакет не найден.
* **`QUIET`** — не выводить сообщения в консоль, если пакет не найден (игнорируется при `REQUIRED`).
* **`COMPONENTS`** — список обязательных модулей/компонентов внутри большого пакета (например, `filesystem`, `system` для Boost).

---

## 2. Режимы работы

CMake ищет пакеты в двух основных режимах (по умолчанию пробует оба):

1. **Module Mode (Режим модуля)**:
   * CMake ищет файл `Find<PackageName>.cmake` в путях из переменной `CMAKE_MODULE_PATH` и в стандартной папке модулей самого CMake.
   * Используется для библиотек, которые сами не поставляют файлы конфигурации CMake (например, `FindZLIB.cmake`, `FindThreads.cmake`).
2. **Config Mode (Режим конфигурации)**:
   * CMake ищет файл `<PackageName>Config.cmake` или `<lowercase-package-name>-config.cmake`, который создали и установили авторы самой библиотеки.
   * Современный и предпочтительный способ (так работают `Qt6`, `Eigen3`, `fmt`, `OpenCV`).

---

## 3. Практические примеры

### А. Современный подход (через Imported Targets) — Рекомендуемый
Большинство современных пакетов создают специальные цели вида `Namespace::Target`. Подключение такой цели автоматически добавляет заголовочные файлы (`include`), флаги компиляции и линкует библиотеку.

```cmake
cmake_minimum_required(VERSION 3.15)
project(MyApp)

# Ищем библиотеку fmt (обязательна, версия не ниже 8.0)
find_package(fmt 8.0 REQUIRED)

add_executable(my_app main.cpp)

# Подключаем библиотеку к нашей цели
target_link_libraries(my_app PRIVATE fmt::fmt)
```

### Б. Поиск пакета с компонентами (на примере Boost или Qt)

```cmake
find_package(Boost 1.74 REQUIRED COMPONENTS filesystem thread)

add_executable(server server.cpp)
target_link_libraries(server PRIVATE 
    Boost::filesystem 
    Boost::thread
)
```

### В. Опциональный пакет (если библиотека не обязательна)

```cmake
find_package(OpenMP)

add_executable(compute compute.cpp)

if(OpenMP_CXX_FOUND)
    message(STATUS "OpenMP найден, включаем многопоточность")
    target_link_libraries(compute PRIVATE OpenMP::OpenMP_CXX)
else()
    message(WARNING "OpenMP не найден, сборка в один поток")
endif()
```

### Г. Устаревший подход (через переменные)
Старые модули `Find*.cmake` могут не создавать цели `::`, а вместо этого определять переменные `<NAME>_FOUND`, `<NAME>_INCLUDE_DIRS`, `<NAME>_LIBRARIES`.

```cmake
find_package(SomeOldLib REQUIRED)

if(SomeOldLib_FOUND)
    target_include_directories(my_app PRIVATE \${SomeOldLib_INCLUDE_DIRS})
    target_link_libraries(my_app PRIVATE \${SomeOldLib_LIBRARIES})
endif()
```

---

## 4. Как указать CMake, где искать пакеты

Если библиотека установлена в нестандартную папку (не в `/usr/local` или `C:/Program Files`), подскажите CMake путь при запуске конфигурации:

1. **Через `CMAKE_PREFIX_PATH` (Универсальный способ)**:
   Указывается корневая директория установки библиотеки (где лежат папки `include`, `lib`, `share`).
   ```bash
   cmake -B build -DCMAKE_PREFIX_PATH="/opt/my_libs;/home/user/custom_opencv"
   ```
2. **Через переменную `<PackageName>_DIR`**:
   Указывается точный путь к папке, где лежит `<PackageName>Config.cmake`.
   ```bash
   cmake -B build -DOpenCV_DIR="/opt/opencv/lib/cmake/opencv4"
   ```

---

## 5. Полезные советы и частые ошибки

* **Регистр имеет значение**: `find_package(OpenCV)` сработает, а `find_package(opencv)` — скорее всего нет (особенно в Linux).
* **Используйте `PRIVATE` / `PUBLIC` / `INTERFACE`**: при вызове `target_link_libraries` всегда указывайте область видимости. Если ваша библиотека использует заголовки найденного пакета в своих `.h` файлах, ставьте `PUBLIC`, иначе — `PRIVATE`.
* **Для собственных проектов**: если вам нужно скачать и собрать библиотеку из исходников (например, с GitHub) прямо во время сборки вашего проекта, вместо `find_package` используйте модуль **`FetchContent`**.
