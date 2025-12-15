# Обработка ошибок

## Философия
Язык использует два механизма для обработки ошибок:
1. **`Error[T]`** — для восстанавливаемых ошибок с автоматическим распространением
2. **`panic()`** — для невосстанавливаемых ошибок, которые завершают программу

## Тип Error

`Error[T]` — это обобщённая структура-маркер, которая сигнализирует компилятору об ошибке:

```
let Error = struct[T: type] { value: T };
```

Функции возвращают объединение успешного результата и ошибки:

```
let divide = (a: i32, b: i32) -> i32 | Error[string] {
    if (b == 0) {
        return Error { value: "Division by zero" };
    }
    return a / b;
};
```

## Автоматическое распространение ошибок

По умолчанию ошибки распространяются автоматически на месте вызова:

```
let compute = (a: i32, b: i32, c: i32) -> i32 | Error[string] {
    let x = divide(a, b);  // x имеет тип i32
    let y = divide(x, c);  // y имеет тип i32
    return y + 10;
};
```

**Как это работает:**
- Компилятор видит, что `divide()` возвращает `i32 | Error[string]`
- В переменную `x` попадает только `i32` (успешный результат)
- Если `divide()` возвращает `Error[string]`, функция `compute()` немедленно возвращает эту ошибку
- Тип возврата `compute()` автоматически включает `Error[string]`

### Вывод типа возврата

Компилятор автоматически определяет тип возврата на основе вызываемых функций:

```
let f1 = () -> i32 | Error[string];
let f2 = () -> f64 | Error[i32];

// Тип возврата выводится как i32 | Error[string] | Error[i32]
let combined = () {
    let x = f1();  // Добавляет Error[string] к типу возврата
    let y = f2();  // Добавляет Error[i32] к типу возврата
    return (x as f64 + y) as i32;
};
```

Если тип возврата указан явно, компилятор проверяет совместимость:

```
// Ошибка: тип возврата не включает Error[string]
let bad = () -> i32 {
    let x = divide(10, 5);  // divide возвращает i32 | Error[string]
    return x;
};

// Ok: явно указан совместимый тип
let good = () -> i32 | Error[string] {
    let x = divide(10, 5);
    return x;
};
```

## Явная обработка ошибок с `try`

Оператор `try` останавливает автоматическое распространение и возвращает полное объединение:

```
let safeCompute = (a: i32, b: i32) -> i32 {
    let result = try divide(a, b);
    // result имеет тип i32 | Error[string]
    
    if (result is Error[string]) {
        log("Error occurred: " + result.value);
        return 0;  // Возвращаем значение по умолчанию
    }
    
    return result * 2;
};
```

**Ключевые моменты:**
- `try` возвращает полный тип объединения `T | Error[E]`
- Ошибка НЕ распространяется автоматически
- Необходимо явно обработать все варианты
- Функция может не иметь `Error` в типе возврата, если все ошибки обработаны

## Множественные типы ошибок

Функция может возвращать несколько разных типов ошибок:

```
let FileError = struct { path: string, message: string };
let ParseError = struct { line: usz, column: usz, message: string };

let readFile = (path: string) -> string | Error[FileError];
let parseData = (text: string) -> Data | Error[ParseError];

// Тип возврата: Data | Error[FileError] | Error[ParseError]
let loadData = (path: string) {
    let text = readFile(path);      // Добавляет Error[FileError]
    let data = parseData(text);     // Добавляет Error[ParseError]
    return data;
};

// Обработка разных типов ошибок
let safeLoad = (path: string) -> Data {
    let result = try loadData(path);
    
    if (result is Error[FileError]) {
        log("Failed to read file: " + result.value.path);
        return Data.default();
    }
    
    if (result is Error[ParseError]) {
        log("Parse error at line: " + result.value.line);
        return Data.default();
    }
    
    return result;
};
```

## Вложенные ошибки

`Error[T]` может содержать другой `Error` внутри, создавая вложенность:

```
let inner = () -> i32 | Error[string];

// Явно оборачиваем ошибку в другую ошибку
let outer = () -> i32 | Error[Error[string]] {
    let result = try inner();
    
    if (result is Error[string]) {
        // Явно создаём Error[Error[string]]
        return Error { value: result };
    }
    
    return result;
};

// При вызове outer() ошибка распространяется как Error[Error[string]]
let caller = () -> i32 | Error[Error[string]] {
    let x = outer();  // x: i32, Error[Error[string]] распространяется
    return x;
};

// Разворачиваем вложенные ошибки с помощью try
let handler = () -> i32 {
    let result = try outer();
    
    if (result is Error[Error[string]]) {
        let inner_error = try result.value;
        
        if (inner_error is Error[string]) {
            log("Inner error: " + inner_error.value);
        }
        
        return 0;
    }
    
    return result;
};
```

**Важно:** Вложенность ошибок возможна, но должна быть явной. Автоматическое распространение не создаёт вложенности — ошибки распространяются "как есть".

## Проверка типов и сужение

После проверки типа с помощью `is`, компилятор сужает тип переменной:

```
let result = try divide(10, 5);
// result: i32 | Error[string]

if (result is Error[string]) {
    // Здесь result имеет тип Error[string]
    log(result.value);
    return;
}

// Здесь result имеет тип i32 (Error[string] исключён)
let doubled = result * 2;
```

## Композиция функций с ошибками

```
let readConfig = (path: string) -> string | Error[string];
let parseConfig = (text: string) -> Config | Error[string];
let validateConfig = (cfg: Config) -> Config | Error[string];
let applyConfig = (cfg: Config) -> void | Error[string];

// Все ошибки распространяются автоматически
let loadAndApplyConfig = (path: string) -> void | Error[string] {
    let text = readConfig(path);
    let config = parseConfig(text);
    let validated = validateConfig(config);
    applyConfig(validated);
};

// Обработка с частичным восстановлением
let loadWithFallback = (primary: string, fallback: string) -> Config {
    let result = try loadAndApplyConfig(primary);
    
    if (result is Error[string]) {
        log("Primary config failed, trying fallback");
        
        let fallback_result = try loadAndApplyConfig(fallback);
        
        if (fallback_result is Error[string]) {
            log("Fallback also failed, using defaults");
            return Config.default();
        }
    }
    
    return Config.loaded();
};
```

## Panic для невосстанавливаемых ошибок

Некоторые ошибки являются невосстанавливаемыми и сигнализируют о критических проблемах в программе:

```
let panic = (message: string) -> never;
```

`panic()` завершает выполнение программы. Используется для:
- Нарушения инвариантов
- Невозможных состояний
- Критических системных ошибок

```
let getElement = (list: Ref[List[T]], index: usz) -> T {
    if (index >= list.length) {
        panic("Index out of bounds");
    }
    return list.data[index];
};

let divide = (a: i32, b: i32) -> i32 {
    if (b == 0) {
        panic("Division by zero is a programming error");
    }
    return a / b;
};
```

**Когда использовать `panic()` вместо `Error[T]`:**
- Ошибка программиста (индекс вне границ, нарушение контракта)
- Невозможное состояние (unreachable код)
- Критические системные ошибки (нехватка памяти)

**Когда использовать `Error[T]`:**
- Ожидаемые ошибки (файл не найден, неверный ввод)
- Внешние сбои (сеть недоступна, диск полон)
- Ситуации, которые можно обработать и восстановить

## Примеры

### Пример 1: Цепочка операций с файлами

```
let FileError = struct { path: string, reason: string };

let readFile = (path: string) -> string | Error[FileError];
let writeFile = (path: string, content: string) -> void | Error[FileError];

let copyFile = (from: string, to: string) -> void | Error[FileError] {
    let content = readFile(from);    // Ошибка распространяется
    writeFile(to, content);           // Ошибка распространяется
};

let safeCopy = (from: string, to: string) -> bool {
    let result = try copyFile(from, to);
    
    if (result is Error[FileError]) {
        log("Copy failed: " + result.value.reason);
        return false;
    }
    
    return true;
};
```

### Пример 2: Парсинг с множественными ошибками

```
let LexError = struct { position: usz, message: string };
let ParseError = struct { line: usz, message: string };
let ValidationError = struct { field: string, message: string };

let lex = (input: string) -> List[Token] | Error[LexError];
let parse = (tokens: List[Token]) -> Ast | Error[ParseError];
let validate = (ast: Ast) -> Ast | Error[ValidationError];

let compile = (source: string) 
    -> Ast | Error[LexError] | Error[ParseError] | Error[ValidationError] 
{
    let tokens = lex(source);
    let ast = parse(tokens);
    let validated = validate(ast);
    return validated;
};

let prettyCompile = (source: string) -> Ast {
    let result = try compile(source);
    
    if (result is Error[LexError]) {
        log("Lexical error at position " + result.value.position);
        panic("Compilation failed");
    }
    
    if (result is Error[ParseError]) {
        log("Parse error at line " + result.value.line);
        panic("Compilation failed");
    }
    
    if (result is Error[ValidationError]) {
        log("Validation error in field: " + result.value.field);
        panic("Compilation failed");
    }
    
    return result;
};
```

### Пример 3: Обработка с восстановлением

```
let NetworkError = struct { code: i32, message: string };

let fetchData = (url: string) -> Data | Error[NetworkError];

let fetchWithRetry = (url: string, max_retries: i32) -> Data | Error[NetworkError] {
    var retries = 0;
    
    while (retries < max_retries) {
        let result = try fetchData(url);
        
        if (result is Error[NetworkError]) {
            retries++;
            log("Retry " + retries + " of " + max_retries);
            continue;
        }
        
        return result;
    }
    
    return Error { value: NetworkError { 
        code: -1, 
        message: "Max retries exceeded" 
    }};
};
```

### Пример 4: Комбинирование с замыканиями

```
let processItems = (
    items: Ref[List[Item]], 
    processor: Closure[Item -> Item | Error[string], any]
) -> List[Item] | Error[string] {
    var results = List[Item].new();
    
    items.forEach((item) -> {
        let processed = processor(item);  // Ошибка распространяется в processItems
        results.push(processed);
    });
    
    return results;
};

// Использование
let items = List[Item].new();
let result = try processItems(items, (item) -> {
    if (item.valid()) {
        return item.transform();
    } or {
        return Error { value: "Invalid item" };
    }
});

if (result is Error[string]) {
    log("Processing failed: " + result.value);
}
```

## Рекомендации

1. **Используйте `Error[T]` для ожидаемых ошибок** — файловые операции, парсинг, сетевые запросы
2. **Используйте `panic()` для ошибок программиста** — индексы вне границ, нарушения инвариантов
3. **Создавайте специфичные типы ошибок** — вместо `Error[string]` используйте структуры с деталями
4. **Обрабатывайте ошибки на правильном уровне** — не всегда нужно обрабатывать сразу, пусть распространяются
5. **Документируйте возможные ошибки** — указывайте в комментариях, какие ошибки может вернуть функция
6. **Избегайте глубокой вложенности ошибок** — если нужно передать контекст, создайте новый тип ошибки