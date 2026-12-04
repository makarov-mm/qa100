# PHP — Junior

## Question 001

### Question
How does a submitted form value reach a PHP handler?

### Answer
For a typical URL-encoded POST form, the handler reads named fields from the POST data. A field can be absent, so validate its presence and type before use.

## Question 002

### Question
How does PHP handle a web request?

### Answer
A web server passes the request to PHP through PHP-FPM or a module. The script runs, builds a response, and by default all objects are discarded when the request ends. Each request starts with a fresh state unless you use a persistent runtime.

## Question 003

### Question
What are PHP's main data types?

### Answer
`int`, `float`, `string`, `bool`, `array`, `object`, `null`, `callable`, and `iterable`, plus enums since PHP 8.1. Arrays are ordered maps that serve as lists and dictionaries.

## Question 004

### Question
What does `declare(strict_types=1)` do?

### Answer
In the file where it is declared, scalar type declarations on function calls are enforced strictly, so passing `"5"` to an `int` parameter throws a `TypeError` instead of being coerced. It makes type errors visible early.

## Question 005

### Question
What is the difference between `==` and `===`?

### Answer
`==` compares after type juggling; `===` requires identical types and values. PHP 8 made string-to-number comparisons saner, but `===` is still the safe default.

## Question 006

### Question
How do you read query string and form values?

### Answer
`$_GET` holds query parameters and `$_POST` holds URL-encoded or multipart form fields. Frameworks wrap them in request objects. Values are strings or arrays and may be missing, so validate them.

## Question 007

### Question
How do you check whether an array key exists?

### Answer
`array_key_exists('name', $data)` checks the key even if the value is null; `isset($data['name'])` returns false for null values. The null coalescing operator `$data['name'] ?? 'default'` reads safely.

## Question 008

### Question
How do you define a class with typed properties?

### Answer
`class User { public function __construct(public readonly int $id, public string $name) {} }` uses constructor property promotion and readonly properties. Typed properties throw errors when assigned values of the wrong type.

## Question 009

### Question
What are namespaces?

### Answer
They organize classes and functions to avoid name collisions, declared with `namespace App\Billing;` and imported with `use`. They map to directory structure through PSR-4 autoloading.

## Question 010

### Question
What is Composer?

### Answer
PHP's dependency manager. `composer.json` declares dependencies and autoloading rules, `composer.lock` pins exact versions, and `vendor/autoload.php` loads classes automatically.

## Question 011

### Question
What is autoloading?

### Answer
Classes are loaded on demand when first used instead of with manual `require` statements. Composer generates PSR-4 autoloaders that map namespaces to directories.

## Question 012

### Question
How do you handle errors and exceptions?

### Answer
Throw and catch exceptions with `try`/`catch`/`finally`. Since PHP 7, many engine errors are thrown as `Error` objects; both `Exception` and `Error` implement `Throwable`. Log errors and show generic messages in production.

## Question 013

### Question
How do you prevent XSS in PHP templates?

### Answer
Escape output for HTML with `htmlspecialchars($value, ENT_QUOTES, 'UTF-8')`, or use a templating engine like Twig or Blade that escapes automatically. Escape according to the output context.

## Question 014

### Question
How do sessions work in PHP?

### Answer
`session_start()` reads a session ID from a cookie and loads stored data into `$_SESSION`. Regenerate the ID after login with `session_regenerate_id(true)` and configure cookies as `HttpOnly`, `Secure`, and `SameSite`.

## Question 015

### Question
How should passwords be stored?

### Answer
Use `password_hash($password, PASSWORD_DEFAULT)` and `password_verify`. They handle salts and secure algorithms, currently bcrypt by default with Argon2id available. Use `password_needs_rehash` to upgrade hashes.

## Question 016

### Question
What are common array functions?

### Answer
`array_map`, `array_filter`, `array_reduce`, `in_array`, `array_keys`, `array_values`, `usort`, `array_merge`, and `array_column`. Pass `true` as the third argument of `in_array` for strict comparisons.

## Question 017

### Question
What is the difference between `include` and `require`?

### Answer
Both insert and run another file. `require` causes a fatal error if the file is missing; `include` only emits a warning. The `_once` variants prevent repeated inclusion. Autoloading removes most manual includes.

## Question 018

### Question
What are PHP enums?

### Answer
Introduced in PHP 8.1, enums define a fixed set of cases, optionally backed by strings or integers: `enum Status: string { case Active = 'active'; }`. They replace class constants for closed sets of values.

## Question 019

### Question
What is the `match` expression?

### Answer
A PHP 8 expression that compares with strict equality, returns a value, has no fall-through, and throws `UnhandledMatchError` when no arm matches. It is safer than `switch` for mapping values.

## Question 020

### Question
What are named arguments?

### Answer
Passing arguments by parameter name, like `htmlspecialchars($text, double_encode: false)`, skipping optional parameters and making calls self-documenting.

## Question 021

### Question
How do you connect to a database?

### Answer
Use PDO with a DSN, enable exceptions with `PDO::ERRMODE_EXCEPTION`, and use prepared statements with bound parameters. Frameworks provide ORMs such as Eloquent or Doctrine.

## Question 022

### Question
What is PSR?

### Answer
PHP Standards Recommendations from PHP-FIG, such as PSR-4 for autoloading, PSR-12 and PER for coding style, PSR-7 for HTTP messages, and PSR-3 for logging. They enable interoperable libraries.

## Question 023

### Question
What are popular PHP frameworks?

### Answer
Laravel and Symfony are the most widely used, providing routing, ORM, templating, validation, queues, and security features. They encourage structured applications instead of scattered scripts.

## Question 024

### Question
How do you write tests in PHP?

### Answer
Use PHPUnit or Pest to write unit and feature tests, run them with `vendor/bin/phpunit`, and use framework testing tools to simulate HTTP requests and databases.

## Question 025

### Question
How do you debug PHP applications?

### Answer
Use Xdebug with an IDE for breakpoints and step debugging, framework debug toolbars, structured logs, and `var_dump` only during local development. Never expose debug output in production.
