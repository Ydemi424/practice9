# Практическая работа №9. Диаграммы

## Activity-диаграмма прихода и выдачи

```mermaid
flowchart TD
    start([Начало]) --> input["Получить складскую операцию, код позиции и количество"]
    input --> code{"Код заполнен после удаления пробелов по краям?"}
    code -->|Да| lookup["Найти карточку через items.get"]
    code -->|Нет| error["Вернуть ошибку"]
    lookup --> found{"Позиция существует?"}
    found -->|Нет| error
    found -->|Да| operation{"Тип операции"}
    operation -->|Приход| receipt{"Количество положительно и остаток помещается в int?"}
    receipt -->|Да| increase["Увеличить остаток"]
    receipt -->|Нет| error
    operation -->|Выдача| limit{"Количество не больше 35?"}
    limit -->|Нет| error
    limit -->|Да| available{"Количество положительно и не больше остатка?"}
    available -->|Нет| error
    available -->|Да| decrease["Уменьшить остаток"]
    increase --> log["Добавить движение в журнал"]
    decrease --> log
    log --> endNode([Завершение])
    error --> endNode
```

Сводка по категориям вычисляется по актуальным остаткам при вызове `totalsByCategory`.

## Диаграмма классов

```mermaid
classDiagram
    class Warehouse {
        -MAX_ISSUE_QUANTITY int
        -items Map
        -movements List~StockMovement~
        +addItem(StockItem)
        +receive(String, int)
        +issue(String, int)
        +findByCategory(Category) List~StockItem~
        +totalsByCategory() Map
        +codes() Set~String~
        +getMovements() List~StockMovement~
    }
    class StockItem {
        -code String
        -name String
        -category Category
        -quantity int
        +increase(int)
        +decrease(int)
        ~copy() StockItem
        +equals(Object) boolean
        +hashCode() int
    }
    class StockMovement {
        +itemCode() String
        +type() MovementType
        +quantity() int
    }
    class Category {
        <<enumeration>>
        COMPUTER
        DISPLAY
        PERIPHERAL
        NETWORK
    }
    class MovementType {
        <<enumeration>>
        RECEIVE
        ISSUE
    }
    class Main
    class SelfCheck
    Main ..> Warehouse
    SelfCheck ..> Warehouse
    Warehouse "1" *-- "0..*" StockItem
    Warehouse "1" *-- "0..*" StockMovement
    StockItem --> Category
    StockMovement --> MovementType
```

Тип карты позиций — `Map<String, StockItem>`, тип сводки — `Map<Category, Long>`.
