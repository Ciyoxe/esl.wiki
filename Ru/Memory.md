# Управление памятью

## Философия
Язык использует ручное управление памятью с явным контролем, как в C. Автоматическая сборка мусора отсутствует.
Модель памяти аналогична таковой в C, за исключением отсутствия неопределённого поведения (неявного).

Например, если пользователь разыменовывает нулевой указатель - компилятор будет обязан включить этот код в результирующую программу.
Таким образом, оптимизации не могут использовать факт неопределённого поведения, и хотя, результат выполнения программы по-прежнему может быть непредсказуем - он будет всегда соответствовать написанному коду.

К такому типу поведения применим термин "Implementation defined". 
Например, если программист уверен, что его код выполняется на заданных ОС и архитектуре - он может безопасно использовать неинициализированную память, максимум, что он получит - случайное начальное значение, это не приведёт к ненужным "оптимизациям".

Неопределённое поведение может быть явно задано программистом, используя синтаксис `assume`:
```
let some_dangerous_func = (a: i32) -> {
    assume a > 0;

    //...some ops with a
};
```

В таком случае компилятор будет считать, что имеет "карт-бланш" на оптимизации исходя из условий `assume`, и поведение, нарушающее их, становится в полной мере "неопределённым" (за исключением дебаг-режима).

## Размещение в памяти

### Стек (по умолчанию)
Все объявленные переменные размещаются на стеке:

```
let x = 5;                    // На стеке
let s = SomeStruct { a: 1 };  // На стеке
let arr = [1, 2, 3, 4, 5];    // На стеке
```

### Куча (явное выделение)
Для размещения в куче используются функции стандартной библиотеки:

```
let ptr = Memory.alloc(SomeStruct);  // Выделяет память в куче
// ptr имеет тип Ref[SomeStruct]

// Освобождение памяти - вручную
Memory.free(ptr);
```

**Важно:** Программист несёт ответственность за освобождение выделенной памяти.

## Ссылки (Ref)

`Ref[T]` — это обычный указатель, идентичный указателям в C.

### Создание ссылок

```
var x = 42;
var x_ref = ref x;  // x_ref: Ref[i32], указывает на x

let y = 10;
let y_ref = ref y;  // y_ref: imm Ref[i32], неизменяемая привязка
```

### Размер и представление

`Ref[T]` — это машинный указатель (8 байт на 64-битных платформах, 4 байта на 32-битных).

### Множественные ссылки

На одно значение может указывать произвольное количество ссылок:

```
var x = 5;
var r1 = ref x;
var r2 = ref x;
var r3 = ref x;

r1 += 1;  // x теперь равен 6
r2 += 2;  // x теперь равен 8
// r3 также указывает на обновлённое значение
```

### Семантика присваивания

Присваивание через ссылку изменяет значение, а не перенаправляет ссылку:

```
var x = 5;
var y = 10;
var x_ref = ref x;

x_ref = ref y;  // Ошибка: нельзя переприсвоить неявно
x_ref = y;      // Записывает значение y в x (x становится 10)

// Для переприсваивания ссылки:
x_ref = ref y;  // Требуется явное ref
```

## Изменяемость ссылок

### Ссылки на неизменяемые значения

```
let x = 5;
var x_ref = ref x;  // Ошибка: нельзя создать var для ref на imm значение

let x_ref = ref x;  // Ok: imm Ref[i32]
x_ref += 1;         // Ошибка: нельзя изменить через imm ref
```

### Ссылки на изменяемые значения

```
var x = 5;
let x_ref = ref x;  // imm Ref[i32] - привязка неизменяемая
x_ref += 1;         // Ok: можно изменить значение

var y = 10;
var y_ref = ref y;  // Ref[i32] - привязка изменяемая
y_ref = ref x;      // Ok: можно переприсвоить ссылку
y_ref += 1;         // Ok: можно изменить значение
```

### Правила изменяемости

| Привязка | Значение | Тип          | Может изменить значение | Может переприсвоить |
|----------|----------|--------------|-------------------------|---------------------|
| `let`    | `let`    | `imm Ref[T]` | Нет                     | Нет                 |
| `let`    | `var`    | `imm Ref[T]` | Да                      | Нет                 |
| `var`    | `var`    | `Ref[T]`     | Да                      | Да                  |

## Время жизни и безопасность

### Висячие ссылки

Компилятор **не проверяет** время жизни ссылок. Висячие ссылки возможны:

```
var x_ref: Ref[i32];
{
    var x = 5;
    x_ref = ref x;
}
// x_ref теперь указывает на освобождённую память стека
x_ref += 1;  // Предупреждение или ошибка (зависит от реализации)
```

**Рекомендация:** Избегайте создания ссылок на локальные переменные, которые выходят из области видимости.

### Возврат ссылок из функций

```
let dangling = () -> Ref[i32] {
    var x = 5;
    return ref x;  // Предупреждение/ошибка: возврат ссылки на локальную переменную
};

// Правильный вариант - возврат по значению или выделение в куче
let correct = () -> Ref[i32] {
    let ptr = Memory.alloc(i32);
    ptr = 42;
    return ptr;  // Ok: память в куче
};
```

### Дереференсирование недействительных ссылок

Дереференсирование ссылки на освобождённую или недействительную память приводит к получению случайного значения. Язык **не гарантирует** обнаружение таких ошибок:

```
let ptr = Memory.alloc(i32);
ptr = 42;
Memory.free(ptr);

let value = ptr;  // Неопределённое значение, но без краха программы
```

## Перемещение и ссылки

### Ссылки на перемещаемые типы

```
var x = MovableStruct {};
var x_ref = ref x;

let y = x;      // x перемещён
x_ref.method(); // Предупреждение/ошибка: x больше недействителен
```

После перемещения значения, ссылки на него становятся недействительными.

### Ссылки предотвращают перемещение

Пока существует ссылка, значение не должно перемещаться (проверка на уровне линтера/предупреждений).

## Ссылки в структурах

### Рекурсивные структуры

Для рекурсивных структур необходимы ссылки:

```
let Node = struct[T: type] {
    value: T,
    next: Ref[Node[T]]
};

// Создание списка в куче
var head = Memory.alloc(Node[i32]);
head.value = 1;
head.next = Memory.alloc(Node[i32]);
head.next.value = 2;
head.next.next = null_ptr;  // Потребуется специальное значение

// Освобождение вручную
Memory.free(head.next);
Memory.free(head);
```

### Циклические ссылки

Циклические ссылки допустимы, но могут привести к утечкам памяти:

```
let Node = struct { next: Ref[Node] };

var a = Memory.alloc(Node);
var b = Memory.alloc(Node);

a.next = b;
b.next = a;  // Цикл

// Необходимо вручную разорвать цикл и освободить память
a.next = null_ptr;
Memory.free(a);
Memory.free(b);
```

## Вложенные ссылки

Допускается создание ссылок на ссылки:

```
var x = 5;
var r1 = ref x;      // Ref[i32]
var r2 = ref r1;     // Ref[Ref[i32]]

r2 = 10;             // Изменяет x через два уровня
```

Автоматическое разыменование работает только на один уровень при вызове методов (через `deref()`).

## Передача в функции

### По значению (перемещение)

```
let consume = (x: SomeStruct) -> {
    // x перемещён в функцию
};

var s = SomeStruct {};
consume(s);
// s больше недействителен
```

### По ссылке

```
let modify = (x: Ref[i32]) -> {
    x += 10;
};

var value = 5;
modify(ref value);  // value теперь 15
```

### Неизменяемые ссылки

```
let read = (x: Ref[imm i32]) -> i32 {
    return x + 1;
};

let value = 5;
read(ref value);  // Ok

var mut_value = 10;
read(ref mut_value);  // Ok: можно передать изменяемое в неизменяемый контекст
```

## Возврат ссылок

### Ссылки на поля структур

```
let Vec.getX = (v: Ref[this]) -> Ref[this.T] {
    return ref v.x;
};

var vec = Vec[i32] { x: 1, y: 2 };
let x_ref = vec.getX();  // Время жизни привязано к vec
x_ref += 5;              // vec.x теперь 6
```

### Ссылки на параметры

```
let identity = (x: Ref[i32]) -> Ref[i32] {
    return x;  // Возвращает ту же ссылку
};
```

Время жизни возвращаемой ссылки определяется временем жизни параметра.

## Приведение типов

Явное приведение между типами ссылок недопустимо напрямую:

```
var x: i32 = 5;
var x_ref = ref x;            // Ref[i32]
var y_ref: Ref[i64] = x_ref;  // Ошибка

// Необходимо явное приведение
var y_ref = (ref x).cast(Ref[i64]);  // Зависит от std lib
```

## Нулевые ссылки

`Ref[T]` предполагается всегда действительным. Для опциональных ссылок используйте объединения:

```
let Optional = struct[T: type] {
    value: Ref[T] | void
};

var opt: Optional[i32];
opt.value = void;  // "Нет значения"

var x = 42;
opt.value = ref x;  // "Есть значение"
```

## Умные указатели

Используя метод `deref()` из Magic.md, можно создавать умные указатели:

```
let RcPointer = struct[T: type] {
    data: Ref[T],
    ref_count: Ref[usz]
};

let RcPointer.deref = (rc: Ref[this]) -> Ref[this.T] {
    return rc.data;
};

let RcPointer.new = (value: T) -> RcPointer[T] {
    let data = Memory.alloc(T);
    data = value;
    let count = Memory.alloc(usz);
    count = 1;
    return RcPointer { data: data, ref_count: count };
};

let RcPointer.clone = (rc: Ref[this]) -> this {
    rc.ref_count++;
    return rc.copy();
};

let RcPointer.drop = (rc: Ref[this]) -> void {
    rc.ref_count--;
    if (rc.ref_count == 0) {
        Memory.free(rc.data);
        Memory.free(rc.ref_count);
    }
};

// Использование
var rc = RcPointer.new(42);
rc.someMethod();  // Автоматически разыменовывается через deref()

var rc2 = rc.clone();  // Увеличивает счётчик
rc.drop();   // Уменьшает счётчик
rc2.drop();  // Освобождает память
```

## Рекомендации

1. **Предпочитайте стек** — используйте кучу только когда необходимо
2. **Освобождайте память** — всегда вызывайте `Memory.free()` для выделенной памяти
3. **Избегайте висячих ссылок** — не возвращайте ссылки на локальные переменные
4. **Документируйте время жизни** — указывайте в комментариях связь между параметрами и возвращаемыми ссылками
5. **Используйте умные указатели** — для автоматического управления памятью
6. **Будьте осторожны с циклами** — циклические ссылки требуют явного разрыва
7. **Проверяйте валидность** — перед дереференсированием убедитесь, что ссылка действительна

## Примеры

### Пример 1: Связный список

```
let Node = struct[T: type] {
    value: T,
    next: Ref[Node[T]] | void
};

let List = struct[T: type] {
    head: Ref[Node[T]] | void
};

let List.push = (list: Ref[this], value: this.T) -> void {
    let new_node = Memory.alloc(Node[this.T]);
    new_node.value = value;
    new_node.next = list.head;
    list.head = new_node;
};

let List.free = (list: Ref[this]) -> void {
    var current = list.head;
    
    while (current is Ref[Node[this.T]]) {
        let next = current.next;
        Memory.free(current);
        current = next;
    }
    
    list.head = void;
};

// Использование
var list = List[i32] { head: void };
list.push(1);
list.push(2);
list.push(3);
list.free();
```

### Пример 2: Арена аллокатор

```
let Arena = struct {
    buffer: Ref[u8],
    size: usz,
    used: usz
};

let Arena.new = (size: usz) -> Arena {
    return Arena {
        buffer: Memory.alloc_array(u8, size),
        size: size,
        used: 0
    };
};

let Arena.alloc = (arena: Ref[this], T: type) -> Ref[T] {
    let align = sizeof(T);
    let offset = (arena.used + align - 1) / align * align;
    
    if (offset + sizeof(T) > arena.size) {
        panic("Arena out of memory");
    }
    
    arena.used = offset + sizeof(T);
    return (arena.buffer + offset).cast(Ref[T]);
};

let Arena.free = (arena: Ref[this]) -> void {
    Memory.free(arena.buffer);
    arena.used = 0;
};

// Использование
var arena = Arena.new(4096);
let obj1 = arena.alloc(SomeStruct);
let obj2 = arena.alloc(OtherStruct);
// ... использование объектов
arena.free();  // Освобождает всё разом
```

### Пример 3: Подсчёт ссылок

```
let Rc = struct[T: type] {
    ptr: Ref[RcInner[T]]
};

let RcInner = struct[T: type] {
    value: T,
    count: usz
};

let Rc.new = (value: T) -> Rc[T] {
    let inner = Memory.alloc(RcInner[T]);
    inner.value = value;
    inner.count = 1;
    return Rc { ptr: inner };
};

let Rc.clone = (rc: Ref[this]) -> this {
    rc.ptr.count++;
    return Rc { ptr: rc.ptr };
};

let Rc.drop = (rc: Ref[this]) -> void {
    rc.ptr.count--;
    if (rc.ptr.count == 0) {
        Memory.free(rc.ptr);
    }
};

let Rc.deref = (rc: Ref[this]) -> Ref[this.T] {
    return ref rc.ptr.value;
};

// Использование
var rc1 = Rc.new(42);
var rc2 = rc1.clone();  // count = 2

rc1.drop();  // count = 1
rc2.drop();  // count = 0, память освобождена
```