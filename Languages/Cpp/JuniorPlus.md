# C++ JuniorPlus Interview Questions

Question-answer interview preparation file for C++ at JuniorPlus level.

## Question 001

### Question
What are lvalues and rvalues?

### Answer
Value categories classify expressions. An lvalue designates an object with identity that persists beyond the expression: named variables, `*ptr`, `arr[i]`, and functions returning `T&`; you can take its address. An rvalue is a temporary or a value about to expire: literals like `42`, results like `a + b`, and functions returning by value. C++11 refined this into lvalues, prvalues (pure rvalues such as `42` or `make()`), and xvalues ("expiring values", such as `std::move(x)`), with glvalue and rvalue as umbrella categories. The distinction matters because overload resolution uses it: `T&&` parameters bind to rvalues, enabling move semantics, while `T&` binds only to lvalues. A key subtlety is that a named rvalue reference variable is itself an lvalue, so it must be moved again explicitly.

## Question 002

### Question
What is an rvalue reference?

### Answer
An rvalue reference, written `T&&`, binds to rvalues — temporaries and objects cast with `std::move` — but not to ordinary lvalues. It was introduced in C++11 to enable move semantics: a function overloaded on `const T&` and `T&&` can detect that its argument is a temporary and steal its resources instead of copying them. For example, `std::vector::push_back` has both overloads, so `v.push_back(std::string("x"))` moves while `v.push_back(s)` copies. Inside a function, a parameter declared `T&& x` is an lvalue because it has a name, so passing it on requires `std::move(x)`. Note that `T&&` in a template where `T` is deduced is not an rvalue reference but a forwarding reference, which follows different rules.

## Question 003

### Question
What are the move constructor and move assignment operator?

### Answer
The move constructor `Widget(Widget&& other) noexcept` and move assignment operator `Widget& operator=(Widget&& other) noexcept` transfer resources from an object that is about to expire instead of copying them. For a class owning a heap buffer, a move copies the pointer and size, then sets the source's pointer to `nullptr` so its destructor does not free the buffer: O(1) instead of O(n). The moved-from object must remain in a valid state — destructible and assignable — though its value is unspecified. Move assignment must release the target's current resources and handle self-move safely. The compiler generates move operations automatically if the class declares no copy operations, move operations, or destructor. Marking them `noexcept` is essential for containers like `std::vector` to use them during reallocation.

## Question 004

### Question
What are the Rule of Five and the Rule of Zero?

### Answer
The Rule of Five extends the Rule of Three for C++11: if a class defines any of the destructor, copy constructor, copy assignment, move constructor, or move assignment, it should consider all five, because they are related. Declaring a destructor or copy operation suppresses the implicit move operations, so a class with a user-defined destructor silently falls back to copying, which is a common performance trap. The Rule of Zero recommends designing classes so they need none of these functions: hold resources in members that already manage themselves — `std::vector`, `std::string`, `std::unique_ptr`, RAII handle wrappers — and let the compiler generate correct copy, move, and destruction automatically. Custom special members should be confined to small, dedicated resource-managing classes. Base classes declaring a virtual destructor should explicitly default the other operations.

## Question 005

### Question
Why should move operations be `noexcept`?

### Answer
When `std::vector` reallocates, it must transfer existing elements to the new buffer while providing the strong exception guarantee: if something throws, the vector must remain unchanged. If an element's move constructor might throw, a failure halfway would leave some elements moved out of the old buffer with no way to restore them. Therefore, `std::vector` uses `std::move_if_noexcept`: it moves elements only if the move constructor is `noexcept` (or the type is not copyable) and otherwise copies them. A class with a move constructor not marked `noexcept` will be copied on every reallocation, potentially much slower. Compiler-generated move operations are `noexcept` automatically when all members' moves are. You can verify with `static_assert(std::is_nothrow_move_constructible_v<Widget>);`.

## Question 006

### Question
What is copy elision, and what are RVO and NRVO?

### Answer
Copy elision is an optimization in which the compiler constructs an object directly in its final location, skipping copy or move constructors entirely. Return Value Optimization (RVO) applies when returning a temporary: `return Widget(args);`. Since C++17, this case is guaranteed: a prvalue initializes the target directly, so it even works for non-copyable, non-movable types. Named Return Value Optimization (NRVO) applies when returning a local variable, `Widget w; ...; return w;`, and is allowed but not guaranteed; compilers perform it in most simple cases. If NRVO does not happen, the return value is moved implicitly. Therefore, writing `return std::move(w);` is counterproductive: it disables NRVO and forces a move. Returning by value is efficient and idiomatic in modern C++.

## Question 007

### Question
What is a forwarding (universal) reference?

### Answer
When `T&&` appears in a function template where `T` is deduced — `template <typename T> void wrap(T&& arg)` — or as `auto&&`, it is a forwarding reference rather than an rvalue reference. It binds to both lvalues and rvalues thanks to special deduction rules and reference collapsing: if an lvalue of type `Widget` is passed, `T` is deduced as `Widget&`, and `Widget& &&` collapses to `Widget&`; if an rvalue is passed, `T` is `Widget` and the parameter is `Widget&&`. This lets a single template accept any argument while preserving its value category, which is essential for generic wrappers. It only applies to exact `T&&` with deduction: `const T&&` or `std::vector<T>&&` are ordinary rvalue references. `auto&&` in range-based `for` loops uses the same mechanism.

## Question 008

### Question
What does `std::forward` do?

### Answer
`std::forward<T>(arg)` passes a forwarding reference parameter on with its original value category: it casts to an rvalue if the original argument was an rvalue, and leaves it as an lvalue otherwise. This is called perfect forwarding: `template <typename... Args> auto make(Args&&... args) { return Widget(std::forward<Args>(args)...); }` constructs `Widget` exactly as if the caller had passed the arguments directly, moving temporaries and copying lvalues. `std::make_unique`, `emplace_back`, and `std::thread`'s constructor use it. Compared to `std::move`, which always casts to an rvalue, `std::forward` is conditional. Mistakes include using `std::move` on forwarding references, which steals from callers' lvalues, and forwarding the same argument twice, because the first use may already have moved it away.

## Question 009

### Question
What is `std::weak_ptr`?

### Answer
`std::weak_ptr<T>` is a non-owning reference to an object managed by `std::shared_ptr`. It does not increase the strong reference count, so it does not keep the object alive. To use the object, call `lock()`, which returns a `shared_ptr` that is empty if the object has already been destroyed; `expired()` checks without locking, but the result can be stale in multi-threaded code, so prefer `lock()`. Its main uses: breaking reference cycles, such as children holding a `weak_ptr` to their parent while parents hold `shared_ptr` to children; caches that should not prevent cleanup; and observer lists where subscribers may disappear. Note that the control block remains allocated until all weak pointers are gone, so with `make_shared`, the object's memory may stay allocated longer.

## Question 010

### Question
Why prefer `std::make_shared` and `std::make_unique` over using `new` directly?

### Answer
`std::make_shared<T>(args)` allocates the object and the reference-counting control block in a single allocation, whereas `std::shared_ptr<T>(new T(args))` needs two allocations, so `make_shared` is faster and more cache-friendly. Both `make_` functions avoid writing `new` explicitly, keep the type name in one place, and historically prevented leaks in expressions like `f(std::shared_ptr<A>(new A), g())`, where a throwing `g()` could leak the `A` under pre-C++17 evaluation rules. Drawbacks of `make_shared`: custom deleters cannot be specified, and because the object and control block share one allocation, the object's memory is not freed until all `weak_ptr`s are gone, which matters for large objects. `make_unique` has no downside except that it cannot use custom deleters.

## Question 011

### Question
What is `std::enable_shared_from_this`?

### Answer
Sometimes an object managed by `std::shared_ptr` needs to produce a `shared_ptr` to itself, for example to pass itself to an asynchronous callback that must keep it alive. Writing `std::shared_ptr<Session>(this)` is a serious bug: it creates a second, independent control block, so the object will be deleted twice. Deriving from `std::enable_shared_from_this<Session>` solves this: the class gains `shared_from_this()`, which returns a `shared_ptr` sharing ownership with the existing one. It is widely used in asynchronous networking code such as Boost.Asio sessions. Caveats: `shared_from_this()` works only if the object is already owned by a `shared_ptr`; calling it in a constructor or on a stack object throws `std::bad_weak_ptr` since C++17. `weak_from_this()` provides a non-owning variant.

## Question 012

### Question
What are custom deleters for smart pointers?

### Answer
By default, smart pointers call `delete` on the managed pointer, but you can supply a custom deleter to manage resources that require different cleanup. For `std::unique_ptr`, the deleter type is part of the type: `std::unique_ptr<FILE, decltype(&fclose)> f(fopen("a.txt", "r"), &fclose);`, or more efficiently with a stateless functor or a lambda type, which adds no size overhead, whereas a function pointer deleter doubles the pointer's size. For `std::shared_ptr`, the deleter is type-erased and passed to the constructor: `std::shared_ptr<SDL_Window> w(SDL_CreateWindow(...), SDL_DestroyWindow);`, so pointers with different deleters have the same type. Custom deleters turn C library handles — files, sockets, OpenGL objects, database connections — into RAII objects, eliminating manual cleanup paths.

## Question 013

### Question
How should smart pointers be passed to functions?

### Answer
The C++ Core Guidelines recommend expressing ownership intent in signatures. If a function only uses the object and does not care about ownership, take `T&` or `const T&`, or `T*` if null is allowed — not a smart pointer, so callers with any ownership model can call it. Take `std::unique_ptr<T>` by value to express that the function takes ownership (callers must `std::move`). Take `std::unique_ptr<T>&` only if the function may reseat the caller's pointer. Take `std::shared_ptr<T>` by value when the function will store a copy and share ownership. Taking `const std::shared_ptr<T>&` is rarely justified: it neither shares ownership nor generalizes the interface. Passing `shared_ptr` by value without needing ownership costs atomic reference-count operations.

## Question 014

### Question
What does `explicit` do, and why use it?

### Answer
A constructor callable with a single argument acts as an implicit conversion: given `class Buffer { public: Buffer(size_t size); };`, the code `Buffer b = 1024;` and a call `process(1024)` to `void process(Buffer)` compile silently, possibly not what the author intended. Marking the constructor `explicit` disables these implicit conversions, requiring `Buffer b(1024);` or `process(Buffer(1024))`. The guideline is to make single-argument constructors `explicit` by default, unless the conversion is natural and lossless, such as `std::string` from `const char*`. `explicit` also applies to conversion operators: `explicit operator bool() const` allows `if (obj)` but prevents accidental use in arithmetic. C++20 added conditional `explicit(condition)`, useful in generic wrapper types such as `std::pair`.

## Question 015

### Question
What are conversion operators?

### Answer
A conversion operator defines how an object converts to another type: `operator double() const { return value_; }` lets a `Fraction` be used where a `double` is expected. They are useful for wrapper types and smart handles, but implicit conversions can trigger unexpectedly, causing ambiguous overloads or silent precision loss, so they should usually be `explicit`, requiring `static_cast<double>(f)`. The classic case is `explicit operator bool() const`, used by smart pointers, streams, and `std::optional`: it works in boolean contexts like `if (ptr)` and `!ptr`, called contextual conversion, but prevents nonsense like `int x = ptr + 1;`. Before C++11, the "safe bool idiom" emulated this with member pointers. Prefer named functions like `toString()` when a conversion is expensive or lossy.

## Question 016

### Question
What do `= default` and `= delete` do?

### Answer
`= default` explicitly requests the compiler-generated implementation of a special member function: `Widget() = default;` or `virtual ~Base() = default;`. It documents intent, keeps the function trivial when possible, which matters for performance and aggregate rules, and lets you restore functions suppressed by other declarations, such as move operations after declaring a destructor. `= delete` removes a function: `Widget(const Widget&) = delete;` makes a type non-copyable, as `std::unique_ptr` and `std::mutex` are. Deleted functions participate in overload resolution, so you can also delete specific overloads to block unwanted conversions: `void setSize(double) = delete;` alongside `void setSize(int)` prevents calls with doubles. Deleting is clearer than the old practice of declaring copy operations private and leaving them undefined.

## Question 017

### Question
What are delegating and inheriting constructors?

### Answer
Delegating constructors (C++11) let one constructor call another of the same class in its initializer list, avoiding duplicated initialization logic: `Rect() : Rect(0, 0) {}` delegates to `Rect(int w, int h)`. When delegating, the target constructor completes first, and the object is considered constructed at that point, so if the delegating constructor's body then throws, the destructor runs. A delegating constructor cannot also initialize members in its list. Inheriting constructors, `using Base::Base;` inside a derived class, make the base class constructors available for the derived class, which is useful when the derived class adds no new data members needing initialization, such as wrappers adding behavior. Any members added by the derived class are default-initialized in that case, so give them default member initializers.

## Question 018

### Question
What is object slicing?

### Answer
Object slicing occurs when a derived object is copied into a base class object by value: only the base part is copied, and the derived data and behavior are lost. For example, `void draw(Shape s)` called with a `Circle` receives a plain `Shape`, so virtual calls inside invoke `Shape`'s implementations, not `Circle`'s. Similarly, `std::vector<Shape> shapes; shapes.push_back(circle);` stores sliced objects, and catching exceptions by value (`catch (std::exception e)`) slices derived exception types. To preserve polymorphism, pass and store objects by reference or pointer: `const Shape&`, `std::unique_ptr<Shape>`. A useful defensive measure for polymorphic base classes is to delete or protect their copy operations, so accidental slicing becomes a compile error, providing a virtual `clone()` method if copying is needed.

## Question 019

### Question
What is the diamond problem, and how does virtual inheritance solve it?

### Answer
With multiple inheritance, if `B` and `C` both derive from `A`, and `D` derives from both `B` and `C`, then `D` contains two separate `A` subobjects. Accessing `A`'s members from `D` is ambiguous, and the state is duplicated. Virtual inheritance (`class B : virtual public A`) makes `B` and `C` share a single `A` subobject in the most derived class. The cost is complexity: the most derived class is responsible for constructing the virtual base directly, object layout includes extra pointers or offsets for locating the shared base, and casts become more expensive. The standard library's `std::iostream`, deriving from both `istream` and `ostream`, is the classic example. In application code, prefer multiple inheritance only from interface-like classes without data, which avoids the diamond problem altogether.

## Question 020

### Question
How are virtual functions typically implemented?

### Answer
Although the standard does not specify it, all major compilers use vtables. Each polymorphic class has a static table of function pointers — the vtable — with one entry per virtual function, pointing to the most derived override. Each object of such a class contains a hidden pointer, the vptr, typically at the beginning of the object, set by constructors to the class's vtable. A virtual call loads the vptr, loads the function pointer from the right slot, and calls it indirectly. Costs: an extra pointer per object (8 bytes on 64-bit platforms), an indirect call that may be mispredicted, and, mainly, the loss of inlining. During construction and destruction, the vptr points to the vtable of the class currently being constructed, which is why virtual calls from constructors do not reach derived overrides.

## Question 021

### Question
What is RTTI, and when should you use `dynamic_cast`?

### Answer
Run-time type information lets programs query an object's dynamic type: `typeid(obj)` returns a `std::type_info`, and `dynamic_cast<Derived*>(basePtr)` performs a checked downcast, returning `nullptr` if the object is not a `Derived` (or throwing `std::bad_cast` for references). It requires polymorphic types, meaning at least one virtual function. `dynamic_cast` is relatively expensive, since it may walk the class hierarchy and compare type information, especially with multiple or virtual inheritance. Frequent downcasting usually signals a design problem: behavior that depends on the concrete type should typically be a virtual function, or the visitor pattern or `std::variant` should be used. Some projects, such as LLVM and many game engines, disable RTTI (`-fno-rtti`) for size and speed, implementing custom type identification instead.

## Question 022

### Question
What is name hiding in derived classes?

### Answer
If a derived class declares a function with the same name as a function in a base class, it hides all base class overloads with that name, regardless of their parameters. For example, if `Base` has `void process(int)` and `void process(double)`, and `Derived` declares `void process(std::string)`, then `derived.process(42)` fails to compile or calls the wrong function via conversion, because only `Derived::process` is found by name lookup before overload resolution happens. To bring the base overloads into scope, add `using Base::process;` in the derived class. This often bites when overriding one virtual overload out of several. Compilers can warn about it (`-Woverloaded-virtual`). Hiding also applies to non-function members such as variables and nested types with the same name.

## Question 023

### Question
What is a `friend`, and when is it appropriate?

### Answer
A `friend` declaration grants a function or another class access to a class's private and protected members: `friend std::ostream& operator<<(std::ostream&, const Matrix&);` or `friend class MatrixIterator;`. Friendship is not inherited, not transitive, and not mutual. Appropriate uses include operators that must be free functions but need internal access, such as stream output and symmetric binary operators; tightly coupled helper classes like iterators or builders that are logically part of the same abstraction; and test fixtures in some codebases. The hidden friend idiom — defining the friend function inside the class body — makes it findable only through argument-dependent lookup, reducing overload set pollution and compile times. Overusing `friend` weakens encapsulation and suggests the class's responsibilities should be reconsidered.

## Question 024

### Question
What is the three-way comparison operator (`<=>`)?

### Answer
C++20's spaceship operator `a <=> b` returns an ordering object indicating whether `a` is less than, equal to, or greater than `b`. The result type expresses the comparison's strength: `std::strong_ordering` for total orders where equal values are interchangeable (integers), `std::weak_ordering` where equivalent values may differ (case-insensitive strings), and `std::partial_ordering` where some values are incomparable (floating point with NaN). Declaring `auto operator<=>(const Point&) const = default;` generates a lexicographic member-by-member comparison, and the compiler rewrites `<`, `<=`, `>`, and `>=` in terms of it. Defaulting `<=>` also implicitly defaults `operator==`. This replaces writing six comparison operators by hand, which was tedious and error-prone. A custom `<=>` should be consistent with `==`.

## Question 025

### Question
What are function objects (functors)?

### Answer
A function object is any object that can be called like a function because its class defines `operator()`. Unlike plain functions, functors can hold state, such as a threshold or counter, and their type uniquely identifies the operation, which lets the compiler inline calls when they are passed to templates such as `std::sort`. Standard examples include `std::less<>`, `std::plus<>`, and `std::hash<T>`; containers like `std::map` take comparators as functor types. Lambdas are syntactic sugar for function objects: each lambda expression creates an unnamed class with an `operator()` and members for captured variables. Before C++11, functors were the primary way to customize algorithms; today lambdas are usually preferred for brevity, while named functor classes remain useful for reusable, stateful, or template-configured behavior.

## Question 026

### Question
What is `std::function`, and what are its costs?

### Answer
`std::function<R(Args...)>` is a type-erased wrapper that can store any callable with a compatible signature: free functions, lambdas with captures, functors, and bound member functions. It is useful for storing callbacks in containers or class members when the concrete callable types vary: `std::vector<std::function<void(Event)>> handlers;`. The costs come from type erasure: calls go through an indirection that typically cannot be inlined, and callables larger than a small internal buffer are heap-allocated. It also requires the callable to be copyable, so lambdas capturing `std::unique_ptr` cannot be stored; C++23's `std::move_only_function` fixes this. Calling an empty `std::function` throws `std::bad_function_call`. In performance-critical code or template APIs, accept a generic callable template parameter instead, such as `template <typename F> void each(F&& f)`.

## Question 027

### Question
What advanced lambda capture features exist?

### Answer
Beyond simple captures, C++14 added init captures, which create new variables in the closure: `[p = std::move(ptr)]` moves a `unique_ptr` into the lambda, and `[count = 0]() mutable { return ++count; }` creates closure-owned state. Generic lambdas use `auto` parameters, `[](const auto& x) { ... }`, making `operator()` a template; C++20 allows explicit template parameters, `[]<typename T>(const std::vector<T>& v)`. Capturing `this` gives access to members by reference, which dangles if the lambda outlives the object; C++17's `[*this]` captures a copy of the whole object instead. C++20 deprecated implicit capture of `this` via `[=]`, requiring `[=, this]` for clarity. Lambdas can be `constexpr` and, since C++20, can appear in unevaluated contexts and be default-constructed when they have no captures.

## Question 028

### Question
What is template specialization?

### Answer
Template specialization provides a custom implementation of a template for specific arguments. Full (explicit) specialization replaces the template for an exact set of arguments: `template <> struct Hash<std::string> { ... };` or `template <> void print<bool>(bool v)`. Partial specialization, available only for class and variable templates, customizes a subset of cases: `template <typename T> struct IsPointer<T*> : std::true_type {};` matches all pointer types. The compiler picks the most specialized matching version. Specialization is used for type traits, optimized implementations like `std::vector<bool>`, and customizing library behavior by specializing `std::hash` or `std::formatter` for your own types. Function templates cannot be partially specialized; overloading is usually the better tool for functions, since explicit function specializations interact confusingly with overload resolution.

## Question 029

### Question
What are non-type template parameters?

### Answer
Templates can be parameterized by values as well as types: `template <typename T, std::size_t N> class FixedVector { T data_[N]; ... };`. Non-type parameters must be compile-time constants. Traditionally allowed types were integers, enums, pointers, and references; C++20 extended this to floating-point values and literal class types with public members, enabling things like compile-time strings as template arguments. `auto` non-type parameters (C++17) let the type be deduced: `template <auto Value>`. Uses include fixed-size containers like `std::array<T, N>`, compile-time configuration such as buffer sizes or alignment, matrix dimensions checked at compile time, and dispatching on enum values. Each distinct value creates a separate instantiation, so using many different values increases code size and compile time.

## Question 030

### Question
What are variadic templates and fold expressions?

### Answer
Variadic templates accept any number of template arguments via parameter packs: `template <typename... Args> void log(const Args&... args)`. A pack can be expanded with `...`, for example `f(args...)` or `std::forward<Args>(args)...`, and `sizeof...(Args)` gives its size. Before C++17, processing packs required recursion: a function handling the first argument and calling itself with the rest, plus a base case. Fold expressions (C++17) apply a binary operator across a pack directly: `(args + ...)` sums all arguments, `(std::cout << ... << args)` prints them, and `(validate(args) && ...)` checks all. Variadic templates power `std::make_unique`, `std::tuple`, `std::variant`, `emplace_back`, and type-safe formatting. Errors can be verbose, and large packs increase compile times.

## Question 031

### Question
What is SFINAE?

### Answer
SFINAE, "Substitution Failure Is Not An Error", is the rule that when substituting template arguments into a function template's signature produces an invalid type or expression, that template is silently removed from the overload set instead of causing a compile error. Before C++20, this was the main technique for constraining templates: `template <typename T, typename = std::enable_if_t<std::is_integral_v<T>>> void f(T);` exists only for integral types. Detection idioms using `decltype` and `std::void_t` check whether an expression is valid, for instance whether a type has a `size()` method. SFINAE applies only to the immediate context of the signature; errors in function bodies are hard errors. It works but is notoriously hard to read and produces poor error messages, so C++20 concepts and `if constexpr` replace most uses.

## Question 032

### Question
What are concepts in C++20?

### Answer
Concepts are named compile-time predicates on template arguments that express requirements directly: `template <std::integral T> T gcd(T a, T b);` or `void sort(std::random_access_iterator auto first, ...)`. You can define your own with `requires` expressions: `template <typename T> concept Drawable = requires(T t) { t.draw(); { t.bounds() } -> std::convertible_to<Rect>; };`. Benefits: interfaces document what types must provide, errors point to the unsatisfied requirement at the call site instead of deep inside template instantiations, and overloads can be selected by constraint, with more constrained overloads preferred. The standard library provides many concepts in `<concepts>` and `<iterator>`, such as `std::same_as`, `std::regular`, and `std::ranges::range`. Concepts check syntax only; semantic requirements, such as complexity or ordering properties, remain documentation.

## Question 033

### Question
What are type traits?

### Answer
Type traits, from `<type_traits>`, are templates that query or transform types at compile time. Query traits yield a boolean: `std::is_integral_v<T>`, `std::is_pointer_v<T>`, `std::is_trivially_copyable_v<T>`, `std::is_base_of_v<Base, D>`, and `std::is_nothrow_move_constructible_v<T>`. Transformation traits produce a new type: `std::remove_reference_t<T>`, `std::decay_t<T>`, `std::remove_cvref_t<T>`, `std::conditional_t<cond, A, B>`, and `std::underlying_type_t<E>`. The `_v` and `_t` aliases (C++14/17) replace the older `::value` and `::type` syntax. Traits are used in `static_assert` to validate assumptions, in `if constexpr` to choose implementations, in concepts, and by the standard library itself, for example to use `memcpy` for trivially copyable types. You can write custom traits using partial specialization.

## Question 034

### Question
What is `if constexpr`?

### Answer
`if constexpr (condition)` (C++17) evaluates its condition at compile time, and in templates, the discarded branch is not instantiated. This allows type-dependent code that would otherwise fail to compile: `template <typename T> std::string toText(const T& v) { if constexpr (std::is_arithmetic_v<T>) return std::to_string(v); else return v.toString(); }` compiles for both numbers and types with a `toString()` method, because only the relevant branch is instantiated. It replaces many uses of SFINAE and tag dispatch with readable code. The condition must be a constant expression. Outside templates, both branches are still fully checked. A subtlety: `static_assert(false)` in a discarded branch used to fail anyway; C++23 changed the rule so this now works as expected.

## Question 035

### Question
What are `decltype` and `decltype(auto)`?

### Answer
`decltype(expr)` yields the type of an expression without evaluating it. For a plain name, it gives the declared type, including references: `decltype(x)` for `int& x` is `int&`. For other expressions, it reflects the value category: lvalue expressions yield `T&`, so `decltype((x))` with extra parentheses is `int&` even for an `int` variable — a famous gotcha. It is used for trailing return types in templates (`auto add(T a, U b) -> decltype(a + b)`) and type traits. `auto` return type deduction drops references, while `decltype(auto)` deduces using `decltype` rules, preserving references and constness. This makes it suitable for perfect return forwarding in wrappers: `decltype(auto) get() { return container[i]; }` returns a reference. Misuse can return dangling references, for example `decltype(auto)` returning `(local)`.

## Question 036

### Question
What is `std::variant`, and how do you use it?

### Answer
`std::variant<A, B, C>` (C++17) is a type-safe union: it holds exactly one value of one of the listed types at a time and knows which one, via `index()` or `std::holds_alternative<T>(v)`. Access is done with `std::get<T>(v)`, which throws `std::bad_variant_access` on mismatch, `std::get_if` returning a pointer, or most idiomatically `std::visit`, which calls a visitor with the active value. The "overloaded" lambda pattern makes visitation concise: `std::visit(overloaded{ [](int i){...}, [](const std::string& s){...} }, v);`. Variants model closed sets of alternatives — tokens, messages, AST nodes, state machines — without heap allocation or inheritance, and the compiler checks that all alternatives are handled. Its size equals the largest alternative plus a discriminator, so very large alternatives waste space.

## Question 037

### Question
What is `std::any`, and how does it differ from `std::variant`?

### Answer
`std::any` (C++17) can hold a single value of any copyable type, with the type erased; you retrieve it with `std::any_cast<T>(a)`, which throws `std::bad_any_cast` if the type is wrong, or returns `nullptr` for the pointer overload. It is useful when the set of possible types is open and unknown at compile time, such as property bags, plugin data, or generic message payloads. `std::variant`, by contrast, has a fixed, known set of types, enabling exhaustive visitation with compile-time checks and storage without heap allocation. `std::any` may allocate on the heap for larger types, requires exact type matches when casting, and loses compile-time safety. In most designs, `variant`, templates, or virtual interfaces are better choices; `any` is a last resort for truly open type sets.

## Question 038

### Question
What is `std::span`?

### Answer
`std::span<T>` (C++20) is a non-owning view of a contiguous sequence of elements: a pointer and a size. It can be constructed from C arrays, `std::array`, `std::vector`, or a pointer and length, making it the ideal parameter type for functions that process contiguous data: `void normalize(std::span<float> values)` works with all those containers without templates or copies. `std::span<const T>` provides read-only access. It supports iteration, `size()`, `subspan`, `first`, and `last`. A static extent, `std::span<T, 4>`, encodes the size in the type. Like `string_view`, a span does not own data, so it dangles if the underlying container is destroyed or a vector reallocates. `operator[]` is unchecked, although C++26 hardening adds checks. It replaces the error-prone C-style pointer-plus-length pairs.

## Question 039

### Question
What is `std::expected`?

### Answer
`std::expected<T, E>` (C++23) holds either a value of type `T` or an error of type `E`, similar to Rust's `Result`. A function like `std::expected<Config, ParseError> parse(std::string_view)` returns either the result or `std::unexpected(ParseError::BadSyntax)`. Callers check with `has_value()` or `if (result)`, then access `*result` or `result.error()`. Monadic operations `and_then`, `transform`, `or_else`, and `transform_error` allow chaining fallible steps without nested checks. Compared to exceptions, errors are explicit in the function signature, have predictable performance, and work in codebases with exceptions disabled. Compared to error codes with output parameters, the value and error cannot be confused. Before C++23, `tl::expected` or similar libraries provide the same functionality. Mark such functions `[[nodiscard]]` to prevent ignored errors.

## Question 040

### Question
What are the exception safety guarantees?

### Answer
Exception safety describes what state remains after an exception. The no-throw guarantee means the operation never throws: destructors, swap functions, move operations, and deallocation should provide it. The strong guarantee means the operation either succeeds completely or has no effect, as if it never happened; `std::vector::push_back` provides it when moves are `noexcept`. The basic guarantee means that after an exception, invariants hold and no resources leak, but the state may have changed in unspecified ways. Some code provides no guarantee, which is a bug. Techniques for stronger guarantees include RAII for all resources, performing all operations that may throw before modifying state, and the copy-and-swap idiom: build the new state in a temporary, then swap it in with a non-throwing swap.

## Question 041

### Question
What does `noexcept` do?

### Answer
`noexcept` declares that a function does not throw exceptions. If an exception does escape a `noexcept` function, `std::terminate` is called immediately, without guaranteeing stack unwinding. Benefits: the compiler can generate smaller, faster code without unwinding paths; and standard library code queries it with the `noexcept(expr)` operator to choose faster algorithms, most importantly moving instead of copying during `vector` reallocation. Destructors are implicitly `noexcept`, as are compiler-generated special members when all members' corresponding operations are. Conditional specifications like `noexcept(noexcept(a.swap(b)))` propagate guarantees in generic code. Mark move constructors, move assignments, swap functions, and simple accessors as `noexcept`. Do not mark functions that allocate or call throwing code, since a later exception would terminate the program.

## Question 042

### Question
What are the iterator invalidation rules for common containers?

### Answer
For `std::vector`, any insertion that causes reallocation invalidates all iterators, pointers, and references; insertion without reallocation invalidates those at or after the insertion point; erasure invalidates those at or after the erased element. `std::deque` insertion at either end invalidates iterators but not references to elements, while insertion in the middle invalidates everything. For `std::list` and node-based associative containers (`std::map`, `std::set`), insertion invalidates nothing, and erasure invalidates only iterators to the erased elements. For unordered containers, rehashing invalidates iterators but not references or pointers to elements. Common bugs include erasing elements from a vector in a loop without using the iterator returned by `erase`, and storing pointers to vector elements while adding more elements.

## Question 043

### Question
How do you use custom types as keys in `std::unordered_map`?

### Answer
An unordered container needs two operations for keys: a hash function and an equality comparison. For custom types, either specialize `std::hash<MyKey>` in namespace `std` or pass a hash functor as the third template argument, and define `operator==` (which C++20 can default). Combining member hashes requires care: XOR-ing hashes, `h1 ^ h2`, causes collisions for symmetric values such as `(a, b)` and `(b, a)`; use a mixing combine like Boost's `hash_combine`, which multiplies and shifts. Hash and equality must be consistent: equal keys must produce equal hashes. For ordered containers like `std::map`, you instead need a strict weak ordering via `operator<` or a comparator, which `operator<=>` defaulting provides. Poor hash functions degrade lookups to O(n).

## Question 044

### Question
What is heterogeneous lookup in associative containers?

### Answer
With `std::map<std::string, int>`, calling `find("key")` or `find(someStringView)` historically constructed a temporary `std::string`, which allocates for longer keys. Heterogeneous lookup allows searching with a different but comparable type without conversion. For ordered containers (C++14), declare the map with a transparent comparator: `std::map<std::string, int, std::less<>>`; then `find`, `count`, `lower_bound`, and others accept `std::string_view` or `const char*` directly. For unordered containers (C++20), both the hasher and the equality predicate must be transparent, declaring an `is_transparent` member type, and the hash must produce identical values for `std::string` and `std::string_view`. This is a common, easy optimization in hot lookup paths such as parsers, caches, and configuration lookups.

## Question 045

### Question
What are ranges and views in C++20?

### Answer
The Ranges library (`<ranges>`) lets algorithms operate on whole ranges instead of iterator pairs, `std::ranges::sort(v)`, and introduces views: lightweight, lazily evaluated adaptors composed with the pipe operator. For example, `auto evens = v | std::views::filter([](int x) { return x % 2 == 0; }) | std::views::transform([](int x) { return x * x; });` computes nothing until iterated. Views like `take`, `drop`, `reverse`, `keys`, `values`, `iota`, and `split` create pipelines without intermediate containers; C++23 adds `zip`, `enumerate`, `chunk`, and `std::ranges::to` for collecting results. Caveats: views referring to temporaries can dangle; some views, such as `filter`, cache their `begin` and cannot be iterated through `const` references; and complex pipelines increase compile times and can be harder to debug.

## Question 046

### Question
What are projections in range algorithms?

### Answer
Range algorithms in `std::ranges` accept an optional projection: a callable applied to each element before the comparison or predicate. This removes much boilerplate. Instead of writing a comparator lambda, `std::ranges::sort(people, {}, &Person::age);` sorts by the `age` member, where `{}` means the default comparator `std::ranges::less`. Similarly, `std::ranges::find(people, "Anna", &Person::name)` searches by name, and `std::ranges::max_element(items, {}, &Item::price)` finds the most expensive item. Projections can be member pointers, member function pointers, or lambdas, all invoked via `std::invoke`. They make code more declarative and reduce errors from writing comparison logic manually, such as inconsistent comparisons across fields. Range algorithms also support sentinels and return richer results, such as both an iterator and a value.

## Question 047

### Question
What is a strict weak ordering, and why does `std::sort` require it?

### Answer
Sorting algorithms and ordered containers require comparators that implement a strict weak ordering: irreflexive (`comp(a, a)` is false), asymmetric (if `comp(a, b)` then not `comp(b, a)`), transitive, and with transitive equivalence. Violating these rules causes undefined behavior: `std::sort` may crash, loop forever, or read out of bounds, and `std::map` may lose elements. Common mistakes: using `<=` instead of `<`, which breaks irreflexivity; comparing floating-point values containing NaN; inconsistent multi-field comparisons, such as comparing field `a` with `<` and falling back to field `b` in a non-lexicographic way; and comparators depending on mutable external state. Correct multi-key comparisons can use `std::tie(a.x, a.y) < std::tie(b.x, b.y)` or a defaulted `operator<=>`. Debug modes of standard libraries can detect some violations.

## Question 048

### Question
What are container adaptors such as `std::stack`, `std::queue`, and `std::priority_queue`?

### Answer
Container adaptors provide restricted interfaces on top of an underlying container. `std::stack<T>` offers LIFO operations `push`, `pop`, and `top`, using `std::deque` by default. `std::queue<T>` offers FIFO operations `push`, `pop`, `front`, and `back`. `std::priority_queue<T>` is a binary heap over a `std::vector` that always gives access to the largest element in O(1), with O(log n) insertion and removal; for a min-heap, use `std::priority_queue<T, std::vector<T>, std::greater<T>>`. Note that `pop()` returns `void`, so you read the element with `top()` or `front()` first — a design choice for exception safety. Adaptors do not support iteration. Priority queues are used in schedulers, Dijkstra's algorithm, event simulations, and top-k problems.

## Question 049

### Question
How do you write efficient string-handling code?

### Answer
Strings are a frequent source of hidden allocations. Pass read-only strings as `std::string_view` or `const std::string&` instead of by value. Use `reserve` before building long strings in loops, and use `+=` or `append` rather than repeated `a = a + b`, which creates temporaries. Small string optimization means strings up to around 15 characters (libstdc++, MSVC) or 22 characters (libc++) avoid heap allocation, so short keys are cheap. Use heterogeneous lookup to avoid constructing temporary strings for map lookups, `std::from_chars` and `std::to_chars` for fast number conversion, and `std::format` instead of `std::stringstream`, which is slow and allocates. Avoid `substr` for read-only slicing, since it copies; use `string_view::substr`. In hot loops, reuse a buffer string by calling `clear()`, which keeps capacity.

## Question 050

### Question
What is the difference between logical and physical constness, and what does `mutable` do?

### Answer
Physical (bitwise) constness means no bits of the object change. Logical constness means the object's observable state does not change, even if internal implementation details do. C++ `const` member functions enforce physical constness on members, but sometimes logically const operations need to modify internal state: caching an expensive computed value, updating access statistics, or locking a mutex to make a const getter thread-safe. The `mutable` keyword exempts specific members from constness, so they can be modified in `const` member functions: `mutable std::mutex mtx_;` and `mutable std::optional<double> cachedArea_;`. Use `mutable` sparingly and only for implementation details invisible to users. Since C++11, const member functions of standard library types are expected to be thread-safe for concurrent calls, so mutable caches must be synchronized.

## Question 051

### Question
What are the storage durations in C++?

### Answer
Every object has one of four storage durations. Automatic: local variables created when execution reaches their declaration and destroyed at the end of the enclosing block, typically on the stack. Static: global variables, namespace-scope variables, `static` class members, and `static` local variables, which live for the entire program; globals are initialized before `main` (or lazily for function-local statics) and destroyed after `main` returns, in reverse order of construction. Thread: variables declared `thread_local`, with one instance per thread, created when the thread starts or on first use and destroyed when the thread ends. Dynamic: objects created with `new` or allocators, living until explicitly deleted. Understanding storage duration is essential to avoid dangling references, initialization-order problems, and destruction-order problems such as using a destroyed global logger from another global destructor.

## Question 052

### Question
What is linkage, and how do `static`, `extern`, and anonymous namespaces affect it?

### Answer
Linkage determines whether a name declared in different translation units refers to the same entity. External linkage means the name is visible to the linker across translation units: non-static functions and global variables have it by default. Internal linkage means the name is private to its translation unit: `static` functions and variables at namespace scope, `const` and `constexpr` namespace-scope variables (unless `inline` or `extern`), and everything in an anonymous namespace. `extern int counter;` declares a variable defined elsewhere without defining it. Giving helper functions internal linkage via an anonymous namespace prevents name collisions between files, avoids accidental ODR violations, and lets the compiler optimize more aggressively, for example by inlining and removing unused functions. Anonymous namespaces are preferred over `static` for this purpose in modern C++.

## Question 053

### Question
What is the static initialization order fiasco, and how do you avoid it?

### Answer
Within a single translation unit, global objects are initialized in definition order, but across translation units, the order is unspecified. If the constructor of a global `Logger` in `a.cpp` uses a global `Config` defined in `b.cpp`, it may run before `Config` is constructed, reading uninitialized or zeroed data, with behavior that may change after unrelated build changes. Solutions: replace the global with a function-local static, the "Meyers singleton": `Config& config() { static Config instance; return instance; }`, initialized on first use, and thread-safe since C++11. Use `constexpr` or `constinit` (C++20) for globals that can be initialized at compile time, since constant initialization happens before any dynamic initialization. Destruction order can cause the mirror problem at shutdown, which is sometimes solved by intentionally leaking such objects.

## Question 054

### Question
How do forward declarations reduce compile-time dependencies?

### Answer
A forward declaration, `class Engine;`, tells the compiler a type exists without providing its definition. It is sufficient when a header only uses pointers or references to the type, function declarations with it as a parameter or return type, or `std::unique_ptr<Engine>` members (with the destructor defined in the `.cpp` file). Replacing `#include "engine.h"` with a forward declaration in a header means files including that header no longer depend on `engine.h`, so changes to it trigger fewer recompilations, and fewer headers are parsed per translation unit. In large projects, this significantly reduces build times. The full definition is still included in the `.cpp` file that needs it. Limitations: you cannot forward declare types used by value, base classes, or standard library types such as `std::string`.

## Question 055

### Question
What is the pimpl idiom?

### Answer
Pimpl ("pointer to implementation") hides a class's private members behind a pointer to a forward-declared implementation struct: the header declares `class Widget { public: Widget(); ~Widget(); void draw(); private: struct Impl; std::unique_ptr<Impl> impl_; };`, and the `.cpp` file defines `Impl` with all data members and helper dependencies. Benefits: changing private implementation details does not require recompiling users of the header; heavy dependencies, such as platform headers or third-party libraries, stay out of the public header; and the class layout remains stable, which preserves binary compatibility for shared libraries. Costs: an extra heap allocation and pointer indirection per object, and boilerplate. With `std::unique_ptr<Impl>`, the destructor and move operations must be declared in the header and defined in the `.cpp` file, where `Impl` is complete; otherwise compilation fails.

## Question 056

### Question
What are alignment and padding, and what does `alignas` do?

### Answer
Each type has an alignment requirement, typically equal to its size for scalars: a `double` must be stored at an address divisible by 8. To satisfy this, the compiler inserts padding bytes between struct members and at the end, so `struct { char a; double b; char c; }` usually occupies 24 bytes, while reordering to `double b; char a; char c;` reduces it to 16. Padding wastes memory and cache space in large arrays, so ordering members from largest to smallest alignment often helps. `alignof(T)` queries alignment, and `alignas(N)` increases it: `struct alignas(64) Counter { ... };` places each counter on its own cache line to avoid false sharing between threads, and SIMD types often require 16- or 32-byte alignment. Misaligned access through casts is undefined behavior.

## Question 057

### Question
What is the strict aliasing rule?

### Answer
The strict aliasing rule says you may access an object only through an lvalue of its own type (or a compatible variant such as signed/unsigned or const-qualified), or through `char`, `unsigned char`, or `std::byte`. Reading a `float`'s bits via `*reinterpret_cast<int*>(&f)` is undefined behavior. The rule lets compilers assume that pointers of unrelated types do not point to the same memory, so values can be kept in registers and loads reordered, which enables important optimizations. Violations produce bugs that appear only at higher optimization levels. To reinterpret bits safely, use `std::memcpy` into a variable of the target type, which compilers optimize to a simple move, or `std::bit_cast` (C++20), which is also `constexpr`. Unions for type punning are allowed in C but undefined in C++.

## Question 058

### Question
How do you create and manage threads with `std::thread`?

### Answer
`std::thread t(func, args...);` starts a new OS thread running `func`. Arguments are copied into the thread's storage by default; to pass by reference, wrap them in `std::ref`, while ensuring the referenced object outlives the thread. Before a `std::thread` object is destroyed, you must call either `join()`, which waits for completion, or `detach()`, which lets the thread run independently; destroying a joinable thread calls `std::terminate`. Detached threads are risky because they may access destroyed objects during shutdown. Exceptions thrown inside a thread function that are not caught terminate the program; to transfer results or exceptions, use `std::promise`/`std::future` or `std::async`. `std::thread::hardware_concurrency()` reports the number of hardware threads. C++20's `std::jthread` joins automatically and is generally preferable.

## Question 059

### Question
What are `std::mutex`, `std::lock_guard`, `std::unique_lock`, and `std::scoped_lock`?

### Answer
`std::mutex` provides mutual exclusion: only one thread can hold it at a time. Calling `lock()` and `unlock()` manually is error-prone because an exception or early return can leave the mutex locked forever, so RAII wrappers are used. `std::lock_guard` locks in its constructor and unlocks in its destructor, the simplest choice for a scope. `std::unique_lock` is more flexible: it can be unlocked and relocked, created with deferred locking, moved, and used with condition variables, at a small cost. `std::scoped_lock` (C++17) can lock several mutexes at once using a deadlock-avoidance algorithm: `std::scoped_lock lock(m1, m2);`. Keep critical sections short, never call unknown code while holding a lock, and use `std::shared_mutex` with `std::shared_lock` when many readers and few writers access data.

## Question 060

### Question
What is the difference between a data race and a race condition?

### Answer
A data race is a specific, formally defined situation: two threads access the same memory location concurrently, at least one access is a write, and the accesses are not ordered by synchronization (locks, atomics). In C++, a data race is undefined behavior: the program may see torn values, stale values cached in registers, or completely unexpected results after optimization. A race condition is a broader logical bug in which the program's correctness depends on the timing or interleaving of operations, even if every individual access is properly synchronized. For example, checking `if (!map.contains(k))` and then inserting, with a lock taken separately for each step, has no data race but is a race condition, because another thread can insert between the steps. Fixing races requires making compound operations atomic.

## Question 061

### Question
What is `std::atomic`, and when should you use it?

### Answer
`std::atomic<T>` provides operations on a single variable that are indivisible and free of data races without a mutex. For integral types and pointers, it supports `load`, `store`, `exchange`, `compare_exchange_weak/strong`, and arithmetic like `fetch_add` or `++`. It is ideal for counters, flags such as a "stop requested" signal, reference counts, and simple statistics. By default, operations use `std::memory_order_seq_cst`, the strongest and easiest ordering to reason about; weaker orderings such as `relaxed`, `acquire`, and `release` are faster but require careful reasoning. Atomics protect only individual operations: two separate atomic operations together are not atomic, so invariants involving multiple variables still require a mutex. `std::atomic<T>` for large types may use an internal lock; check with `is_lock_free()`.

## Question 062

### Question
How does `std::condition_variable` work?

### Answer
A condition variable lets threads wait efficiently until another thread signals that some condition on shared data may have changed. The waiting thread locks a mutex with `std::unique_lock`, then calls `cv.wait(lock, predicate)`, which atomically releases the mutex and sleeps; when woken, it reacquires the mutex and re-checks the predicate. The notifying thread modifies the shared data while holding the mutex, then calls `notify_one()` or `notify_all()`. The predicate version is essential because of spurious wakeups — threads may wake without notification — and lost wakeups, where a notification sent before the waiter starts waiting would otherwise be missed. Typical uses are producer-consumer queues and thread pools. Forgetting to modify the condition under the mutex is a common source of subtle bugs.

## Question 063

### Question
What are `std::async`, `std::future`, and `std::promise`?

### Answer
A `std::future<T>` represents a value that will be available later; `get()` blocks until it is ready and either returns the value or rethrows the exception that occurred. A `std::promise<T>` is the producing side: a thread calls `set_value` or `set_exception`, and the associated future receives it, which is useful for passing results out of manually created threads. `std::async(std::launch::async, func, args...)` runs a function asynchronously and returns a future for its result, propagating exceptions automatically. Pitfalls: with the default launch policy, the implementation may defer execution until `get()` is called, so specify `std::launch::async` when real concurrency is required; and the destructor of a future returned by `std::async` blocks until the task completes, so discarding the future makes the call synchronous. `std::shared_future` allows multiple consumers.

## Question 064

### Question
What are `std::jthread` and `std::stop_token`?

### Answer
`std::jthread` (C++20) is an improved thread class that automatically requests cancellation and joins in its destructor, eliminating the `std::terminate` problem of forgetting to join a `std::thread`. It also integrates cooperative cancellation: if the thread function takes a `std::stop_token` as its first parameter, the `jthread` passes one in, and the function can check `token.stop_requested()` periodically to exit cleanly. Calling `request_stop()`, or destroying the `jthread`, signals the token. `std::stop_callback` registers a callback that runs when stop is requested, for example to wake a blocking operation, and `std::condition_variable_any::wait` accepts a stop token to interrupt waits. Cancellation is cooperative, so threads must check the token; it does not forcibly kill them. Prefer `jthread` in new code.

## Question 065

### Question
What does `thread_local` do?

### Answer
A variable declared `thread_local` has a separate instance for each thread, created when the thread first uses it (or at thread start) and destroyed when the thread exits. Because each thread works with its own copy, no synchronization is needed. Typical uses are per-thread caches, scratch buffers reused across calls to avoid allocation, random number generators (`thread_local std::mt19937 rng{std::random_device{}()};`), error state like `errno`, and per-thread statistics merged later. Caveats: accessing thread-local variables can be slightly slower than ordinary globals, especially in shared libraries; destructors of thread-locals run at thread exit, which can surprise when threads are pooled and never exit; and thread-locals do not work as context in code where tasks migrate between threads, such as coroutines or task schedulers.

## Question 066

### Question
Which unit testing frameworks are common in C++, and how are tests organized?

### Answer
GoogleTest (with GoogleMock) is the most widely used framework: tests are written as `TEST(SuiteName, TestName) { EXPECT_EQ(add(2, 3), 5); }`, fixtures with `TEST_F` provide shared setup, `EXPECT_*` records failures and continues, while `ASSERT_*` stops the test. Parameterized and typed tests cover many inputs. Catch2 offers a more expressive style: `TEST_CASE("addition") { REQUIRE(add(2, 3) == 5); }` with nested `SECTION`s and BDD macros. doctest is a lightweight, fast-compiling alternative, and Boost.Test is used in Boost-based projects. Tests are typically built as separate executables registered with CTest (`add_test`, or `gtest_discover_tests`) so `ctest` runs them in CI. Good practice: test public behavior rather than private implementation, keep tests fast and deterministic, and run them under sanitizers.

## Question 067

### Question
What are sanitizers, and why should you use them?

### Answer
Sanitizers are compiler-based runtime checkers available in Clang, GCC, and partly MSVC. AddressSanitizer (`-fsanitize=address`) detects out-of-bounds accesses, use-after-free, double free, and memory leaks, with roughly a 2x slowdown. UndefinedBehaviorSanitizer (`-fsanitize=undefined`) catches signed overflow, invalid shifts, null dereferences, misaligned accesses, and invalid enum values. ThreadSanitizer (`-fsanitize=thread`) detects data races; it cannot be combined with AddressSanitizer. MemorySanitizer (Clang only) detects reads of uninitialized memory. Sanitizers find bugs at the moment they happen and report precise stack traces, whereas the same bugs often cause silent corruption or crashes far away. Running unit and integration tests under sanitizers in CI is one of the most effective quality measures for C++ projects. They are not intended for production builds.

## Question 068

### Question
What static analysis tools are used for C++?

### Answer
Static analyzers examine code without running it. clang-tidy is the most popular: it provides hundreds of checks grouped by category — `bugprone-*`, `modernize-*` (for example replacing `NULL` with `nullptr`), `performance-*` (unnecessary copies), `cppcoreguidelines-*`, and `readability-*` — and many checks can fix code automatically. The Clang Static Analyzer performs path-sensitive analysis to find null dereferences, leaks, and logic errors. cppcheck is a standalone analyzer with low false-positive rates. MSVC offers `/analyze` and Core Guidelines checkers, and commercial tools such as PVS-Studio, Coverity, SonarQube, and Klocwork are common in enterprise and safety-critical domains. Integrate analysis into CI using a compilation database (`compile_commands.json`, generated by CMake) and enable checks gradually to avoid overwhelming teams with warnings in legacy code.

## Question 069

### Question
How do C++ package managers like vcpkg and Conan work?

### Answer
C++ historically lacked a standard package manager, so dependencies were vendored, built manually, or installed via system package managers. vcpkg, from Microsoft, builds libraries from source using portfiles; in manifest mode, a `vcpkg.json` lists dependencies and versions, and its CMake toolchain file makes `find_package` find them automatically, with binary caching to avoid rebuilds. Conan, from JFrog, is a decentralized package manager with recipes written in Python, rich support for binary packages, profiles describing compiler and settings combinations, and custom remotes. CMake's `FetchContent` downloads and builds dependencies as part of the project, which is simple for small numbers of dependencies. Key concerns are ABI compatibility — compiler, standard library, build type, and flags must match — and reproducibility through pinned versions and lockfiles.

## Question 070

### Question
What is the difference between static and dynamic libraries?

### Answer
A static library (`.a`, `.lib`) is an archive of object files; the linker copies the needed code into the executable at build time. The result is a self-contained binary with no runtime dependency problems and potential for link-time optimization, but it is larger, and updating the library requires relinking every application. A dynamic or shared library (`.so`, `.dll`, `.dylib`) is loaded at runtime and can be shared among processes, reducing memory and disk usage, and it can be updated independently. Drawbacks include deployment issues ("DLL hell"), symbol visibility management (`__declspec(dllexport)` on Windows, `-fvisibility=hidden` on Linux), slightly slower calls through indirection tables, and ABI compatibility requirements: changing class layouts or inline functions in a shared library breaks existing binaries.

## Question 071

### Question
What is name mangling, and what does `extern "C"` do?

### Answer
Because C++ supports overloading, namespaces, and templates, the compiler encodes a function's full signature into its linker symbol name: `void ns::f(int)` might become `_ZN2ns1fEi` with the Itanium ABI used by GCC and Clang, while MSVC uses a different scheme. This is name mangling, and it is why C++ binaries from different compilers often cannot be linked together. `extern "C"` disables mangling and uses C linkage, giving a function a plain, predictable symbol name: `extern "C" int compute(int x);`. It is needed to call C libraries from C++ (C headers typically wrap declarations in `#ifdef __cplusplus extern "C" { ... } #endif`), and to expose C++ functions to C, other languages via FFI, or dynamic loading with `dlsym`/`GetProcAddress`. Overloaded functions cannot be `extern "C"`.

## Question 072

### Question
What are aggregates and designated initializers?

### Answer
An aggregate is a class or array with no user-declared constructors, no private or protected non-static data members, no virtual functions, and no virtual, private, or protected base classes. Aggregates can be initialized with braces listing members in declaration order: `Point p{1.0, 2.0};`. Omitted trailing members are value-initialized, so `Config c{};` zero-initializes all fields. C++20 added designated initializers: `Config c{.width = 800, .height = 600, .vsync = true};`, which makes initialization readable and robust to adding fields. Unlike in C, designators must appear in declaration order, and mixing designated and positional initializers is not allowed. Aggregates combined with default member initializers make lightweight option structs an attractive alternative to builder classes or functions with many parameters. Adding a constructor removes aggregate status.

## Question 073

### Question
What is `std::initializer_list`, and what pitfalls does it have?

### Answer
`std::initializer_list<T>` is a lightweight view of a temporary array created from a braced list, allowing constructors and functions to accept a variable number of values of the same type: `std::vector<int> v{1, 2, 3};` and `void add(std::initializer_list<int> values)`. Its elements are const, so you cannot move out of them; initializing a `vector<std::unique_ptr<T>>` with an initializer list fails because unique pointers cannot be copied, and for expensive types, elements are copied. Its most notorious pitfall is overload priority: in brace initialization, constructors taking `std::initializer_list` are strongly preferred, so `std::vector<int> v{5, 1};` creates two elements, unlike `v(5, 1)`, which creates five ones. Also, the underlying array lives only as long as the list, so storing an `initializer_list` member dangles.

## Question 074

### Question
What are user-defined literals?

### Answer
User-defined literals let you attach custom suffixes to numeric, character, and string literals by defining `operator""` functions: `constexpr Distance operator""_km(long double v) { return Distance{static_cast<double>(v * 1000)}; }` enables `auto d = 3.5_km;`. User suffixes must start with an underscore; names without it are reserved for the standard library. The standard library provides several: `"text"s` for `std::string` and `"text"sv` for `std::string_view` (from `std::literals`), `100ms` and `2h` for `std::chrono` durations, and `1i` for complex numbers. Literal operators can be `constexpr` or `consteval` to validate values at compile time. They improve readability and type safety, especially for units of measurement, but excessive custom literals can make code obscure for newcomers.

## Question 075

### Question
What standard attributes are useful in everyday C++?

### Answer
Attributes give the compiler extra information using `[[...]]` syntax. `[[nodiscard]]` produces a warning when a return value is ignored; it is valuable on functions returning error codes, `std::expected`, or newly allocated resources, and C++20 allows a reason string. `[[maybe_unused]]` suppresses warnings for variables or parameters intentionally unused in some build configurations. `[[deprecated("use foo")]]` warns callers of APIs scheduled for removal. `[[fallthrough]]` marks intentional switch fallthrough. `[[likely]]` and `[[unlikely]]` (C++20) hint branch probabilities for optimization, though misuse can pessimize code. `[[noreturn]]` marks functions that never return, such as fatal error handlers. `[[no_unique_address]]` (C++20) allows empty members, such as stateless allocators, to take no space. Unknown attributes are ignored.

## Question 076

### Question
What is the difference between `constexpr`, `consteval`, and `constinit`?

### Answer
`constexpr` on a function means it may be evaluated at compile time when called with constant arguments, but it can also run at runtime; on a variable, it means the variable is a compile-time constant and implicitly `const`. `consteval` (C++20) declares an immediate function that must be evaluated at compile time: every call must produce a constant, otherwise compilation fails. It is useful for compile-time validation, such as checking format strings or computing hashes of literals, guaranteeing no runtime cost. `constinit` (C++20) applies to variables with static or thread storage duration and requires that they be initialized at compile time (constant initialization), without making them const. It eliminates the static initialization order problem for that variable while still allowing modification at runtime, for example `constinit int counter = 0;`.

## Question 077

### Question
What does `std::filesystem` provide?

### Answer
`std::filesystem` (C++17) offers portable file system operations. `std::filesystem::path` represents paths and handles platform separators and encodings; the `/` operator joins paths (`base / "data" / "file.txt"`), and methods extract `filename()`, `extension()`, `stem()`, and `parent_path()`. Functions include `exists`, `is_directory`, `file_size`, `last_write_time`, `create_directories`, `copy`, `rename`, `remove`, and `remove_all`. `directory_iterator` and `recursive_directory_iterator` enumerate directory contents. Most functions have two overloads: one throwing `std::filesystem::filesystem_error`, and one taking a `std::error_code&` for non-throwing error handling. Pitfalls: race conditions between checking (`exists`) and acting, since files can change in between; Windows paths are natively UTF-16, so converting to `std::string` may lose characters; and `remove_all` on a wrong path is destructive.

## Question 078

### Question
Why is `std::vector<bool>` considered problematic?

### Answer
`std::vector<bool>` is a specialization that packs booleans as individual bits to save memory, eight per byte. As a consequence, it does not behave like a normal container: `operator[]` cannot return a `bool&`, because individual bits are not addressable, so it returns a proxy object instead. This breaks generic code: `bool& b = v[0];` does not compile, `auto x = v[0];` captures a proxy that refers back into the vector rather than a copy, and `&v[0]` does not give a `bool*`. It is not a container in the strict sense required by the standard, and concurrent modification of different elements by different threads is a data race because they may share bytes. Alternatives are `std::vector<char>` or `std::vector<std::uint8_t>`, `std::bitset<N>` for fixed sizes, or `boost::dynamic_bitset`.

## Question 079

### Question
What is the Curiously Recurring Template Pattern (CRTP)?

### Answer
In CRTP, a class derives from a template instantiated with itself: `class Circle : public Shape<Circle>`. Inside the base template, `static_cast<Derived*>(this)` calls methods of the derived class, providing static polymorphism resolved at compile time: `template <typename D> struct Shape { double area() const { return static_cast<const D*>(this)->areaImpl(); } };`. There are no virtual functions, so calls can be inlined, which matters in performance-critical code like math libraries and game engines. CRTP is also used for mixins that add functionality: `std::enable_shared_from_this<T>`, generating comparison operators from one function, or adding counters. Downsides: no common base type for heterogeneous containers, more complex code, and errors such as passing the wrong derived type. C++23's deducing `this` simplifies many CRTP patterns.

## Question 080

### Question
What are function pointers and member function pointers?

### Answer
A function pointer stores the address of a free or static function: `int (*op)(int, int) = &add; op(2, 3);`, often made readable with an alias such as `using BinaryOp = int(*)(int, int);`. They are used in C APIs, callback tables, and dispatch tables. Lambdas without captures convert implicitly to function pointers. A pointer to member function, such as `void (Widget::*fn)(int) = &Widget::resize;`, must be called on an object with `(obj.*fn)(10)` or `(ptr->*fn)(10)`; it may be larger than a normal pointer because of virtual functions and multiple inheritance. Pointers to data members (`int Point::*px = &Point::x;`) also exist. `std::invoke` (C++17) calls any of these uniformly, which is how standard algorithms and range projections support member pointers.

## Question 081

### Question
Should you use `std::bind` or lambdas?

### Answer
`std::bind` creates a callable by binding some arguments of a function and leaving placeholders for others: `auto f = std::bind(&Server::handle, this, std::placeholders::_1);`. It was introduced in C++11 based on Boost.Bind, but lambdas are now preferred in almost all cases: `[this](const Request& r) { handle(r); }` is clearer, easier to debug, and often generates better code, because compilers can inline lambda calls more readily than calls through bind objects. `std::bind` has surprising behaviors: arguments are copied by default, nested bind expressions are evaluated eagerly, extra arguments are silently ignored, and overloaded functions require casts to select the right overload. C++20's `std::bind_front` and C++23's `std::bind_back` cover simple partial application with fewer pitfalls.

## Question 082

### Question
What is `std::reference_wrapper`, and when is it needed?

### Answer
`std::reference_wrapper<T>`, usually created with `std::ref(x)` or `std::cref(x)`, is a copyable, assignable object that holds a reference to `x`. It exists because references themselves are not objects: you cannot create a `std::vector<int&>`, rebind a reference, or pass references through APIs that copy their arguments. Main uses: passing arguments by reference to `std::thread`, `std::bind`, or `std::async`, which otherwise copy them; storing references in containers, such as `std::vector<std::reference_wrapper<Widget>>`; and making classes with reference-like members assignable. It converts implicitly to `T&`, and `get()` returns the reference explicitly. As with any reference, the referenced object must outlive the wrapper, especially when passed to threads.

## Question 083

### Question
How do move-only types work with containers and algorithms?

### Answer
Move-only types, such as `std::unique_ptr`, `std::thread`, `std::fstream`, and `std::jthread`, can be moved but not copied. They work well with standard containers in C++11 and later: `std::vector<std::unique_ptr<Shape>> shapes; shapes.push_back(std::make_unique<Circle>());` and `shapes.emplace_back(...)` both move into the vector. Operations that require copying fail to compile: copying the whole container, initializing it from an `std::initializer_list`, or algorithms like `std::fill` that copy values. When moving elements out, use `std::move(shapes[i])`, after which the element is empty. Iterating with `for (auto x : shapes)` fails because it copies; use `const auto&` or `auto&`. Capturing move-only objects in lambdas requires init capture, and storing such lambdas requires `std::move_only_function`.

## Question 084

### Question
What is argument-dependent lookup (ADL)?

### Answer
ADL, also called Koenig lookup, means that when calling an unqualified function, the compiler also searches the namespaces associated with the argument types. That is why `std::cout << x;` works without writing `std::operator<<`, and why `swap(a, b)` finds `mylib::swap` when `a` is a `mylib::Widget`. ADL is essential for operators and customization points defined alongside types. It can also cause surprises: an unqualified call may unexpectedly pick up a function from an argument's namespace, possibly a better match than the one you intended, or create ambiguities when libraries add functions. Qualifying calls (`std::sort`) disables ADL. Libraries use hidden friends, defined inside the class and found only via ADL, to control overload sets, and C++20 customization point objects such as `std::ranges::swap` make customization more robust.

## Question 085

### Question
What is the correct way to call `swap` in generic code?

### Answer
In generic code, a custom type may provide its own efficient `swap` in its namespace, while other types rely on `std::swap`, which performs three moves. The traditional idiom, the "two-step", is: `using std::swap; swap(a, b);`. The using-declaration makes `std::swap` available as a fallback, and the unqualified call allows ADL to find a more specialized `swap` in the type's namespace. Calling `std::swap(a, b)` directly would bypass custom overloads. Providing a custom `swap` is useful for types where swapping can be cheaper than three moves, such as pimpl classes swapping one pointer, and for implementing copy-and-swap; it should be `noexcept`. In C++20, `std::ranges::swap(a, b)` performs the two-step internally and is the simplest correct option.

## Question 086

### Question
How does overload resolution choose between templates and non-template functions?

### Answer
When several functions match a call, the compiler ranks them by the conversions needed for each argument: exact match, then promotion, then standard conversion, then user-defined conversion. Between a non-template function and a template specialization that match equally well, the non-template is preferred. Between two templates, the more specialized one wins. However, templates often produce exact matches where non-templates need conversions, leading to surprises: with `void print(const std::string&)` and `template <typename T> void print(const T&)`, calling `print("hello")` selects the template, because `T = char[6]` is an exact match while the non-template requires a user-defined conversion. Constraining templates with concepts, providing overloads for common types, or using `if constexpr` inside one template keeps overload sets predictable.

## Question 087

### Question
What is `std::error_code`, and how does it compare to exceptions?

### Answer
`std::error_code` (from `<system_error>`) represents an error as an integer value plus a pointer to an `std::error_category` that interprets it, such as `std::system_category()` for OS errors or `std::generic_category()` for portable `errno` values. Libraries like `std::filesystem` and Asio offer overloads taking `std::error_code&` as an alternative to throwing. You can define custom categories and enums, registering them with `std::is_error_code_enum`, so library-specific errors integrate with this framework, and `std::error_condition` allows comparing errors portably across categories. Compared to exceptions, error codes make failure explicit at each call site, have predictable cost, and work where exceptions are disabled, but they are easy to ignore and clutter code. `std::expected<T, std::error_code>` combines explicit errors with return values.

## Question 088

### Question
What is a scope guard?

### Answer
A scope guard is a small RAII object that executes a function when the scope exits, ensuring cleanup or rollback without writing a dedicated class for each case. For example, `auto guard = makeScopeExit([&] { fclose(f); });` closes a file however the scope is left. Variants include running only on failure — `scope_fail`, useful for rolling back partial changes when an exception is thrown — or only on success, `scope_success`. They are available in libraries like Boost.Scope, GSL's `finally`, Folly's `SCOPE_EXIT`, and the Library Fundamentals TS. Scope guards are convenient for transactional code, such as undoing a database operation or restoring state if a later step fails. The callback should not throw, because it runs from a destructor, and complex scope guard logic often indicates that a proper RAII type would be clearer.

## Question 089

### Question
What are iterator adaptors like `back_inserter` and `reverse_iterator`?

### Answer
Iterator adaptors modify iterator behavior to integrate algorithms with containers. Insert iterators turn assignments into insertions: `std::copy(src.begin(), src.end(), std::back_inserter(dst));` appends to `dst` via `push_back`, avoiding writing past the end of an empty destination — a classic bug when using `dst.begin()`. `std::front_inserter` and `std::inserter` insert at the front or at a position. `std::reverse_iterator`, returned by `rbegin()` and `rend()`, traverses backwards; converting back with `base()` yields an iterator one position after the referenced element, a frequent source of off-by-one errors when erasing. `std::move_iterator` makes dereferencing yield rvalues, so algorithms move instead of copy: `std::make_move_iterator(v.begin())`. Stream iterators (`std::istream_iterator`, `std::ostream_iterator`) connect algorithms with I/O.

## Question 090

### Question
How do you copy polymorphic objects, and what are covariant return types?

### Answer
Copying through a base class reference slices the object, and copy constructors cannot be virtual. The standard solution is a virtual `clone()` function: `virtual std::unique_ptr<Shape> clone() const = 0;`, implemented in each derived class as `return std::make_unique<Circle>(*this);`. Covariant return types allow an override to return a pointer or reference to a more derived type than the base declaration: if `Base::clone()` returns `Base*`, `Derived::clone()` may return `Derived*`. However, covariance does not work with smart pointers, since `std::unique_ptr<Derived>` is not covariant with `std::unique_ptr<Base>`, so modern code either returns the base smart pointer or uses a non-virtual public `clone()` calling a private virtual implementation. Libraries and C++26's `std::polymorphic` provide value-semantic polymorphic wrappers.

## Question 091

### Question
What is the empty base optimization?

### Answer
In C++, every complete object must have a non-zero size, so even an empty class occupies at least one byte, and as a member it may add more bytes due to padding. However, when an empty class is used as a base class, the compiler may give it zero size within the derived object. This is the empty base optimization (EBO), widely used by standard library implementations to store stateless allocators, comparators, hashers, and deleters without increasing container or `std::unique_ptr` size; this is why `std::unique_ptr` with a stateless deleter is the size of a raw pointer. C++20's `[[no_unique_address]]` attribute achieves the same for data members, allowing cleaner code than inheriting from policy classes. MSVC requires `[[msvc::no_unique_address]]` for this effect, a notable portability detail.

## Question 092

### Question
Why are templates usually defined in headers, and what are explicit instantiations?

### Answer
A template is not code until it is instantiated with specific arguments, and the compiler needs the full template definition at the point of instantiation, in each translation unit that uses it. If the definition lives only in a `.cpp` file, other translation units see only the declaration and the linker reports undefined references. Hence templates are usually defined in headers. Alternatively, explicit instantiation lets you keep definitions in a `.cpp` file and instantiate specific versions there: `template class Matrix<float>; template class Matrix<double>;`, which works when the set of types is known. `extern template class Matrix<float>;` in a header tells other translation units not to instantiate it themselves, which reduces compile time and object file size for heavily used templates.

## Question 093

### Question
How do you profile C++ code?

### Answer
Profiling identifies where a program actually spends time, which is often not where developers expect. Sampling profilers periodically record the call stack with low overhead: `perf` on Linux, Visual Studio's CPU Usage tool, Intel VTune, AMD uProf, and Instruments on macOS. Flame graphs visualize where time goes across call stacks. Instrumentation-based tools like Tracy or Optick, popular in game development, record explicit zones to show frame timelines, threads, and locks. Valgrind's Callgrind counts instructions precisely but runs much slower. Always profile optimized builds with debug symbols (`-O2 -g`, or RelWithDebInfo in CMake), and keep frame pointers if stacks look broken. Beyond CPU time, measure memory allocations (heaptrack), cache misses (`perf stat`), and lock contention. Optimize the hot spots, then measure again.

## Question 094

### Question
What are common pitfalls when benchmarking C++ code?

### Answer
Microbenchmarks are easy to get wrong. The optimizer may remove the code being measured if results are unused, or compute results at compile time; frameworks like Google Benchmark provide `benchmark::DoNotOptimize` and `ClobberMemory` to prevent this. Measuring debug builds gives meaningless results. Timing a single run is noisy; benchmarks should repeat many iterations, report statistics, and warm up caches and branch predictors. CPU frequency scaling, turbo boost, background processes, and thermal throttling distort results, so pin CPUs and disable frequency scaling where possible. Unrealistic data sizes may fit in cache when production data does not, or test only best-case inputs. Finally, a microbenchmark may not reflect whole-program behavior, so confirm improvements with end-to-end measurements and profiles.

## Question 095

### Question
What were the key features of C++11, C++14, C++17, C++20, and C++23?

### Answer
C++11 transformed the language: move semantics and rvalue references, `auto`, lambdas, range-based `for`, smart pointers, `nullptr`, `constexpr`, variadic templates, `enum class`, `override`/`final`, uniform initialization, and the threading library. C++14 refined it with generic lambdas, return type deduction, `std::make_unique`, and relaxed `constexpr`. C++17 added structured bindings, `if constexpr`, `std::optional`, `std::variant`, `std::any`, `std::string_view`, `std::filesystem`, parallel algorithms, fold expressions, CTAD, and guaranteed copy elision. C++20 was another major release: concepts, ranges, coroutines, modules, `<=>`, `std::format`, `std::span`, `consteval`, `std::jthread`, and calendars. C++23 added `std::expected`, `std::print`, `std::mdspan`, deducing `this`, `std::generator`, and more range adaptors. C++26 is adding reflection and contracts.

## Question 096

### Question
What are the C++ Core Guidelines and the GSL?

### Answer
The C++ Core Guidelines, edited by Bjarne Stroustrup and Herb Sutter, are a large set of rules for writing safe, modern, and efficient C++, covering resource management, interfaces, classes, error handling, concurrency, templates, and performance. Examples include "use RAII for resources" (R.1), "never transfer ownership by a raw pointer" (I.11), "prefer `unique_ptr` over `shared_ptr` unless sharing ownership" (R.21), and "make single-argument constructors explicit" (C.46). Many rules are enforceable by tools such as clang-tidy's `cppcoreguidelines-*` checks and the MSVC Core Check. The Guidelines Support Library (GSL), with Microsoft's implementation being the most common, provides supporting types: `gsl::not_null<T*>`, `gsl::owner<T*>` annotations, `gsl::finally`, `gsl::narrow` for checked conversions, and `gsl::span`, now largely superseded by `std::span`.

## Question 097

### Question
What happens when a constructor throws an exception?

### Answer
If a constructor throws, the object is considered never to have been constructed, so its destructor does not run. However, all fully constructed subobjects — base classes and members initialized before the exception — are destroyed automatically in reverse order. This is why RAII members are crucial: if a constructor allocates memory with raw `new` into a pointer member and then throws later, that memory leaks, whereas a `std::unique_ptr` member is cleaned up. When an object is created with `new` and its constructor throws, the memory is freed automatically. A function-try-block (`Widget() try : member_(...) { } catch (...) { }`) can catch exceptions from member initializers, but it cannot suppress them; the exception is rethrown. Throwing is the correct way for constructors to report failure.

## Question 098

### Question
What should you consider when wrapping C APIs in C++?

### Answer
C APIs typically use raw pointers, handles, error codes, and manual lifetime functions such as `create`/`destroy` pairs. A good C++ wrapper converts each handle into an RAII type — a class or `std::unique_ptr` with a custom deleter — so resources are always released, and makes ownership explicit, distinguishing functions that return owned resources from borrowed ones. Translate error codes into exceptions or `std::expected`, and provide type-safe parameters such as `std::span` or `std::string_view` instead of pointer-length pairs, remembering that `string_view` is not null-terminated, so APIs expecting C strings need `std::string` or `c_str()`. Be careful with callbacks: they must be free functions or captureless lambdas, with context passed through a `void*` user data pointer. Exceptions must never propagate through C code, so catch them at the boundary.

## Question 099

### Question
What are common mistakes at the JuniorPlus level in C++?

### Answer
Common mistakes include writing `return std::move(local);`, which prevents copy elision; forgetting `noexcept` on move constructors, making `std::vector` copy instead of move; using `std::move` on forwarding references instead of `std::forward`; and declaring a destructor in a class, which silently disables move operations. Overusing `std::shared_ptr` where `unique_ptr` suffices, creating `shared_ptr` from `this`, and passing smart pointers where references would do are also frequent. Others include returning `std::string_view` or `std::span` to temporaries, keeping iterators across modifications, writing comparators that violate strict weak ordering, ignoring `std::async` future destructor blocking, unprotected shared data and race conditions, and using `std::bind` or `std::function` in performance-critical code. Running sanitizers and clang-tidy catches many of these.

## Question 100

### Question
What should a JuniorPlus C++ developer be comfortable with?

### Answer
A JuniorPlus C++ developer should understand value categories, move semantics, perfect forwarding, copy elision, and the Rule of Five versus the Rule of Zero, and apply `noexcept` correctly. They should choose the right smart pointer and parameter types for ownership, and understand inheritance details: slicing, name hiding, virtual dispatch costs, RTTI, and multiple inheritance. They should use templates beyond the basics — specialization, variadic templates, type traits, `if constexpr`, and concepts — and modern vocabulary types such as `std::optional`, `std::variant`, `std::span`, `std::string_view`, and `std::expected`. They should know exception safety guarantees, iterator invalidation rules, and container trade-offs, write basic multithreaded code with mutexes, atomics, and condition variables, and work productively with CMake, package managers, unit tests, sanitizers, and static analysis.
