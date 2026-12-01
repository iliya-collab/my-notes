# CMake: Модуль `ExternalProject`

 - [Модули CMake](README.md)
 - [На главную](../README.md)

## Содержание
 
**`ExternalProject`** – это встроенный модуль CMake, позволяющий скачивать, настраивать, компилировать и устанавливать сторонние зависимости **на этапе сборки** основного проекта.

* **Подключение:** `include(ExternalProject)`
* **Основная функция:** `ExternalProject_Add()`
* **Применение:** Создание «суперсборок» (superbuilds) и интеграция библиотек со сторонними системами сборки (Autotools, Meson, Makefile).

---

## Этапы жизненного цикла

Функция `ExternalProject_Add()` создает цель (target), которая при компиляции основного проекта последовательно выполняет шаги:

1. **Download** — скачивание исходников (Git, SVN, Mercurial или архив по URL).
2. **Update / Patch** — обновление репозитория или применение патчей.
3. **Configure** — настройка сборки зависимости (`cmake`, `./configure` и т.д.).
4. **Build** — компиляция библиотеки.
5. **Install** — копирование заголовочных файлов и бинарников в целевую папку.
6. **Test** — опциональный прогон тестов зависимости.

---

## Ключевые особенности

* **Время выполнения:** Работает на этапе сборки (`cmake --build`), а не конфигурации (`cmake ..`). Из-за этого файлы зависимости недоступны до начала компиляции.
* **Изоляция:** Внешний проект собирается в своем изолированном окружении и не засоряет глобальные переменные и цели основного проекта.
* **Отличие от `FetchContent`:** `FetchContent` скачивает код на этапе конфигурации и встраивает его через `add_subdirectory()` (работает только с CMake-проектами). `ExternalProject` изолирует сборку и поддерживает любые сборочные системы.

---

## Пример 1: Сборка CMake-библиотеки

Подключение внешней библиотеки `fmt` из Git-репозитория и линковка с основным приложением:

```cmake
cmake_minimum_required(VERSION 3.16)
project(MyApp CXX)

include(ExternalProject)

set(EXTERNAL_INSTALL_DIR \${CMAKE_BINARY_DIR}/external)

ExternalProject_Add(
    fmt_lib                                          # Имя цели в CMake
    GIT_REPOSITORY https://github.com # Источник
    GIT_TAG        10.2.1                            # Версия / тег / коммит
    PREFIX         \${CMAKE_BINARY_DIR}/_deps/fmt     # Рабочая директория
    
    # Аргументы для CMake внешней библиотеки
    CMAKE_ARGS     -DCMAKE_INSTALL_PREFIX=\${EXTERNAL_INSTALL_DIR}
                   -DFMT_TEST=OFF
                   -DFMT_DOC=OFF
)

add_executable(my_app main.cpp)
add_dependencies(my_app fmt_lib)

# Папка include должна существовать на этапе конфигурации
file(MAKE_DIRECTORY \${EXTERNAL_INSTALL_DIR}/include)

target_include_directories(my_app PRIVATE \${EXTERNAL_INSTALL_DIR}/include)
target_link_directories(my_app PRIVATE \${EXTERNAL_INSTALL_DIR}/lib)
target_link_libraries(my_app PRIVATE fmt)
```

---

## Пример 2: Сборка не-CMake библиотеки (Autotools / Make)

Если у библиотеки нет `CMakeLists.txt` (используется `./configure` и `make`), стандартные шаги переопределяются через `CONFIGURE_COMMAND`, `BUILD_COMMAND` и `INSTALL_COMMAND`.

* `<SOURCE_DIR>` — встроенный плейсхолдер `ExternalProject`, который автоматически подставляет путь к распакованным исходникам.
* `BUILD_IN_SOURCE 1` — указывает собирать проект прямо в папке с исходниками (многие старые `Makefile` требуют этого).

```cmake
ExternalProject_Add(
    legacy_lib
    URL               https://example.com
    PREFIX            \${CMAKE_BINARY_DIR}/_deps/legacy_lib
    BUILD_IN_SOURCE   1
    
    # 1. Конфигурация (аналог запуска ./configure в терминале)
    CONFIGURE_COMMAND <SOURCE_DIR>/configure --prefix=\${EXTERNAL_INSTALL_DIR} --enable-static
    
    # 2. Сборка (используем make с многопоточностью)
    BUILD_COMMAND     make -j4
    
    # 3. Установка в папку EXTERNAL_INSTALL_DIR
    INSTALL_COMMAND   make install
)
```

> **Примечание:** Если у библиотеки вообще нет шага конфигурации или установки (например, это простой набор `.c` файлов с одним `Makefile`), соответствующему параметру можно передать пустую строку: `CONFIGURE_COMMAND ""` или `INSTALL_COMMAND ""`.

---

## Основные параметры `ExternalProject_Add`

| Параметр | Описание |
| :--- | :--- |
| `GIT_REPOSITORY` / `URL` | Ссылка на Git-репозиторий или архив с исходным кодом. |
| `GIT_TAG` | Фиксация версии (хеш коммита, тег или имя ветки). |
| `PREFIX` | Корневая папка для скачивания, распаковки и временных файлов сборки. |
| `CMAKE_ARGS` | Флаги и переменные (`-DVAR=VAL`), передаваемые во внешний CMake-проект. |
| `BUILD_IN_SOURCE` | Если `1`, сборка идет в папке исходников (нужно для многих проектов на Make). |
| `CONFIGURE_COMMAND` | Своя команда конфигурации (например, `./configure` или `meson setup`). |
| `BUILD_COMMAND` | Своя команда сборки (например, `make` или `ninja`). |
| `INSTALL_COMMAND` | Своя команда установки (передайте `""`, чтобы пропустить установку). |
