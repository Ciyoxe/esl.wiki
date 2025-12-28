# Обработка ошибок

## Философия

Язык использует два механизма для обработки ошибок:

1. `Error[T]` — для восстанавливаемых ошибок
2. `panic()` — для критических ситуаций,которые завершают программу

## Тип Error

`Error[T]` — это структура-маркер, которая сигнализирует, что функция возвращает ошибку:

```
let Error = struct[T: type] { data: T, message: string };
```

Тип является маркером, который используется компилятором для автоматического проброса ошибки.
Например:

```
// Тип возврата: Error[void] | i32
let some_throwing_function = () -> {
    if (random_chance()) {
        return Error.new('Error message');
    }
    return 0;
};
let test = () -> {
    let result = some_throwing_function();
    // здесь result имеет тип i32.
    // компилятор автоматически пробросил ошибку
    print(result);
}
// но тип самой функции test становится Error[void] | void
```

Таким образом, если `some_throwing_function` возвращает ошибку, то `test` автоматически прокинет её наверх.

## Обработка ошибок

Для отключения автоматического проброса ошибок используется оператор `try`.
Например:

```
let test = () -> {
    let result = try some_throwing_function();
    // здесь result имеет тип Error[void] | i32
}
```

### Try-else

Конструкция `try-else` позволяет игнорировать ошибку и установить значение по умолчанию:

```
let result = try some_throwing_function() else 0;
// можно использовать аналог unwrap в Rust
let result = try some_throwing_function() else panic();
// или полностью игнорировать ошибку, если мы уверены в её отсутствии
// UB при ошибке!
let result = try some_throwing_function() else unreachable;
```
