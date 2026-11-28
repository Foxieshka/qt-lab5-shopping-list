# ShoppingList — менеджер списка покупок (Model-View + делегат)

Лабораторная работа №5 по дисциплине «Основы кроссплатформенного программирования».

Приложение демонстрирует архитектуру Model-View в Qt: данные хранятся в
`QStringListModel`, показываются через `QListView`, а кнопки «Добавить»,
«Удалить выделенное» и «Очистить» меняют **модель**, а не представление.
Кастомный делегат `PurchaseDelegate` рисует у каждой строки маркер и тонкую
рамку и открывает `QLineEdit` по двойному клику для правки текста с
сохранением обратно в модель.

## Требования

* Qt 5.15 или Qt 6.x (модуль `widgets`);
* компилятор с поддержкой C++17 (MSVC 2019/2022, MinGW, GCC, Clang);
* qmake (входит в Qt).

## Сборка

### Qt Creator

1. `File → Open File or Project…` → выбрать `ShoppingList.pro`.
2. Выбрать комплект (kit) с Qt и C++17.
3. `Build → Clean All`, затем `Build → Rebuild All` (или `Ctrl+B`).

### Командная строка (Windows, MSVC)

```bat
call "C:\Qt\6.8.3\msvc2022_64\bin\qmake.exe" ShoppingList.pro
nmake
```

### Командная строка (Linux/macOS, GCC/Clang)

```sh
qmake ShoppingList.pro
make -j4
```

## Запуск

```bat
build\ShoppingList.exe      :: Windows
./ShoppingList              :: Linux/macOS
```

В `.pro` включён `CONFIG += c++17 console`, поэтому в Windows рядом с окном
открывается консоль: в неё `qDebug()` печатает журнал `[DELEGATE]`, `[INIT]`,
`[PAINT]`, `[CRUD]`, `[EDITOR]`.

## Управление

| Элемент | Действие |
|---|---|
| Поле «Новый товар…» + Enter | добавить строку в модель (`insertRow` + `setData`) |
| Кнопка «Добавить» | то же, что Enter |
| Одиночный клик по строке | выделение; счётчик и кнопка «Удалить выделенное» обновляются |
| «Удалить выделенное» | `removeRow(currentIndex().row())` в модели |
| «Очистить» | `setStringList({})` — полный сброс модели (сигнал `modelReset`) |
| Двойной клик по строке | открывается `QLineEdit` делегата ровно поверх ячейки; Enter или клик мимо сохраняет текст в модель |

Редактирование включено строго по двойному клику:

```cpp
m_view->setEditTriggers(QAbstractItemView::DoubleClicked);
```

## Пример журнала

```
[DELEGATE] создан PurchaseDelegate
[INIT] окно создано; данные живут в модели, view их только показывает
[PAINT] ячейка row= 0  текст= "Молоко"
[PAINT] ячейка row= 1  текст= "Хлеб"
[PAINT] ячейка row= 2  текст= "Яблоки"
[CRUD] addItem: в модель добавлено "Сыр" , всего строк: 4
[PAINT] ячейка row= 3  текст= "Сыр"
[CRUD] removeSelected: удалена строка 1 , осталось: 3
[EDITOR] createEditor: открыт QLineEdit для редактирования
[EDITOR] setEditorData: "Молоко"
[EDITOR] setEditorData: "Молоко 2,5%"
[EDITOR] setModelData: сохранено в модель: "Молоко 2,5%"
[PAINT] ячейка row= 0  текст= "Молоко 2,5%"
[CRUD] clearAll: модель сброшена
```

## Структура проекта

```
shopping-list/
├── .gitignore
├── README.md
├── ShoppingList.pro
├── main.cpp
├── purchase_delegate.h
├── purchase_delegate.cpp
├── mainwindow.h
└── mainwindow.cpp
```

## Замечания

* `PurchaseDelegate` намеренно объявлен **без** `Q_OBJECT`: он только
  переопределяет виртуальные методы `QStyledItemDelegate` и не вводит своих
  сигналов, слотов и свойств. `MainWindow` содержит слоты кнопок, поэтому там
  макрос обязателен.
* В `paint()` базовая отрисовка выполняется первой, оверлей — после, и все
  мутации `QPainter` (перо, кисть, сглаживание) закрыты парой `save()` /
  `restore()`: `QListView` переиспользует один painter для всех видимых ячеек,
  и без восстановления состояния рамка «протекает» на соседние строки.
* `updateEditorGeometry()` ставит редактор на `option.rect`; без него
  `QLineEdit` появляется в углу окна и кажется, что двойной клик не работает.
* Текст пишется в модель через `setData(..., Qt::EditRole)`, а не в элементы
  представления — именно поэтому view перерисовывается сам по сигналу
  `dataChanged`.

## Репозиторий

https://github.com/Foxieshka/qt-lab5-shopping-list
