# Inline functions
<show-structure depth="2"/>

Using higher-order functions imposes certain runtime penalties: each function is an object, and it captures a closure.

> A closure is a scope of variables that can be accessed in the body of the function.
>
{style="tip"}

Memory allocations (both for function objects and classes) and virtual calls introduce runtime overhead.

```Kotlin
// Define a higher-order function that takes a function as a parameter
fun doOperation(x: Int, operation: (Int) -> Int): Int {
    return operation(x)
}

fun main() {
    val multiplier = 10

    // Define a lambda that captures a variable from its enclosing scope
    val multiplyByMultiplier: (Int) -> Int = { it * multiplier }

    // Call the higher-order function with the lambda
    val result = doOperation(5, multiplyByMultiplier)

    println("Result: $result")  // Output: Result: 50
}
```

The lambda `multiplyByMultiplier` is an object. When you pass it to `doOperation`, an **object is created**.

Invoking the function object inside `doOperation` involves **a virtual call**, 
which is generally slower than direct method calls.

But it appears that in many cases this kind of **overhead can be eliminated** by **inlining the lambda expressions**.

<note>
Inlining is a compiler optimization that <b>replaces a function call with the actual code</b> of the function. 
This can eliminate the overhead of the function call and potentially allow for further optimizations.
</note>

Suppose you have a `lock` function that takes a lock and a lambda, like this:

```Kotlin
fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    } finally {
        lock.unlock()
    }
}
```

You might call it like this:

```Kotlin
lock(l) { foo() }
```

Normally, this would create a function object for `{ foo() }` and make a call to `lock`

By adding the inline modifier, you tell the compiler to replace the lock function call with its actual code at each call site:

```Kotlin
inline fun <T> lock(lock: Lock, body: () -> T): T {
    lock.lock()
    try {
        return body()
    } finally {
        lock.unlock()
    }
}
```

Instead of generating a function call, the compiler will emit the code directly:

```Kotlin
l.lock()
try {
    foo()
} finally {
    l.unlock()
}
```

This way, no function object is created, and the function call overhead is eliminated.

Inlining may cause the generated code to grow. However, if you do it in a reasonable way (avoiding inlining large functions), it will pay off in performance, especially at "megamorphic" call-sites inside loops.

## noinline

If you don't want all of the lambdas passed to an inline function to be inlined, mark some of your function
parameters with the `noinline` modifier:

```kotlin
inline fun foo(
    inlined: () -> Unit, 
    noinline notInlined: () -> Unit
) { 
    
}
```

> `noinline` tells the compiler to keep a specific lambda parameter as a normal `Function` object while still inlining the rest of the function.

Inlinable lambdas can only be called inside inline functions or passed as inlinable arguments. 
`noinline` lambdas, however, can be manipulated in any way you like, including being stored in fields or passed around.

### 1. The Problem: Passing or Storing a Lambda Inside an inline Function

```kotlin
// Standard (non-inline) registry that stores callbacks in memory
object TaskRegistry {
    private val callbacks = mutableListOf<() -> Unit>()
    fun register(callback: () -> Unit) {
        callbacks.add(callback)
    }
}

// ❌ COMPILER ERROR: Illegal usage of inline-parameter 'onComplete'
inline fun runTransaction(
    action: () -> Unit,
    onComplete: () -> Unit
) {
    action()
    TaskRegistry.register(onComplete) // Error: 'onComplete' has no object instance to pass!
}
```

### 2. The Fix: noinline

Marking `onComplete` as `noinline` keeps `action` inlined at the call site 
while compiling `onComplete` as a regular `Function0` object that `TaskRegistry` can store:

```kotlin
// ✅ Compiles cleanly
inline fun runTransaction(
    action: () -> Unit,
    noinline onComplete: () -> Unit
) {
    println("Starting transaction")
    action() // Inlined directly here (zero allocation)
    println("Transaction committed")

    TaskRegistry.register(onComplete) // Legal: 'onComplete' is a real Function0 object
}
```

### 3. Call-Site Behavior

Because `action` is inlined and `onComplete` is not, their `return` rules differ at the call site:

```kotlin
fun processOrder(orderId: String?) {
    runTransaction(
        action = {
            if (orderId == null) return // ✅ Non-local return allowed: exits processOrder()
            saveToDatabase(orderId)
        },
        onComplete = {
            // return // ❌ Compile error: bare 'return' not allowed in a noinline lambda
            println("Cleanup finished")
        }
    )
}
```

> If an inline function has no inlinable function parameters and no
> [reified type parameters](#reified-type-parameters), the compiler will issue a warning, since inlining such functions
> is very unlikely to be beneficial (you can use the `@Suppress("NOTHING_TO_INLINE")` annotation to suppress the warning
> if you are sure the inlining is needed).
>
{style="note"}

## Non-local jump expressions

### Returns

In Kotlin, you can only use a normal, unqualified `return` to exit a named function or an anonymous function.
To exit a lambda, use a [label](03-returns.md#return-to-labels). A bare `return` is forbidden
inside a lambda because a lambda cannot make the enclosing function `return`:

```kotlin
fun ordinaryFunction(block: () -> Unit) {
    println("hi!")
}

fun foo() {
    ordinaryFunction {
        return // ERROR: cannot make `foo` return here
    }
}
```

But if the function the lambda is passed to is inlined, the return can be inlined, as well. So it is allowed:

```kotlin
inline fun inlined(block: () -> Unit) {
    println("hi!")
}

fun foo() {
    inlined {
        return // OK: the lambda is inlined
    }
}
```

Such returns (located in a lambda, but exiting the enclosing function) are called **non-local returns**. This sort of
construct usually occurs in loops, which inline functions often enclose:

```kotlin
fun hasZeros(ints: List<Int>): Boolean {
    ints.forEach {
        if (it == 0) return true // returns from hasZeros
    }
    return false
}
```

Note that some inline functions may call **the lambdas passed to them as parameters** not directly from the function body,
but **from another execution context**, such as a local object or a nested function. 

In such cases, non-local control flow is also not allowed in the lambdas. 
**To indicate that the lambda parameter of the inline function cannot use non-local returns**, 
mark the lambda parameter with the `crossinline` modifier:

```kotlin
inline fun f(crossinline body: () -> Unit) {
    val f = object: Runnable {
        override fun run() = body()
    }
    // ...
}
```

#### 1. The Problem: Illegal Non-Local Returns

In an `inline` function, 
a bare `return` inside the lambda exits the outer function where the lambda was written (a non-local return). 
This works only when the lambda runs synchronously inside the `inline` function's own body.

If the `inline` function puts that lambda inside a callback, listener, or background object that runs later, 
the outer function has already finished executing—so returning from it is impossible.

```kotlin
// ❌ COMPILER ERROR: Can't inline 'onClick' here: it may contain non-local returns
inline fun View.setDebouncedClick(onClick: () -> Unit) {
    setOnClickListener { // Anonymous object / SAM wrapper (different execution context)
        onClick() 
    }
}
```

If Kotlin allowed this, someone could write:

```kotlin
fun setupScreen() {
    button.setDebouncedClick {
        if (!isUserLoggedIn) return // Tries to return from setupScreen() 5 minutes later when clicked!
        openDashboard()
    }
    println("Screen setup complete")
}
```

When `setupScreen()` runs, it only registers the listener and immediately finishes. 
Five minutes later, when the user taps the button, `setupScreen()` is no longer on the call stack
—there is nothing left to `return` from.

#### 2. The Fix: crossinline

Adding `crossinline` tells the compiler: 
"Still inline this lambda so we avoid allocating a `Function0` object at runtime, 
but forbid bare `return` statements inside it."

```kotlin
// ✅ Compiles cleanly and avoids extra lambda wrapper allocation
inline fun View.setDebouncedClick(
    debounceMs: Long = 500L,
    crossinline onClick: () -> Unit
) {
    var lastClickTime = 0L
    setOnClickListener {
        val now = System.currentTimeMillis()
        if (now - lastClickTime >= debounceMs) {
            lastClickTime = now
            onClick() // Safe: guaranteed not to contain a non-local return
        }
    }
}
```

Now, at the call site:

```kotlin
fun setupScreen() {
    button.setDebouncedClick {
        // return           // ❌ Compile error: 'return' is not allowed here
        if (!isUserLoggedIn) return@setDebouncedClick // ✅ Labeled local return works fine
        openDashboard()
    }
}
```

### Break and continue

Similar to non-local `return`, you can apply `break` and `continue` [jump expressions](03-returns.md) in lambdas passed
as arguments to an inline function that encloses a loop:

```kotlin
fun processList(elements: List<Int>): Boolean {
    for (element in elements) {
        val variable = element.nullableMethod() ?: run {
            log.warning("Element is null or invalid, continuing...")
            continue
        }
        if (variable == 0) return true
    }
    return false
}
```

## Reified type parameters

Sometimes you need to access a type passed as a parameter:

```kotlin
fun <T> TreeNode.findParentOfType(clazz: Class<T>): T? {
    var p = parent
    while (p != null && !clazz.isInstance(p)) {
        p = p.parent
    }
    @Suppress("UNCHECKED_CAST")
    return p as T?
}
```

Here, you walk up a tree and use reflection to check whether a node has a certain type.
It's all fine, but the call site is not very pretty:

```kotlin
treeNode.findParentOfType(MyTreeNode::class.java)
```

A better solution would be to simply pass a type to this function. You can call it as follows:

```kotlin
treeNode.findParentOfType<MyTreeNode>()
```

To enable this, inline functions support *reified type parameters*, so you can write something like this:

```kotlin
inline fun <reified T> TreeNode.findParentOfType(): T? {
    var p = parent
    while (p != null && p !is T) {
        p = p.parent
    }
    return p as T?
}
```

The code above qualifies the type parameter with the `reified` modifier to make it accessible inside the function,
almost as if it were a normal class. Since the function is inlined, no reflection is needed and normal operators like `!is`
and `as` are now available for you to use. Also, you can call the function as shown above: `myTree.findParentOfType<MyTreeNodeType>()`.

Though reflection may not be needed in many cases, you can still use it with a reified type parameter:

```kotlin
inline fun <reified T> membersOf() = T::class.members

fun main(s: Array<String>) {
    println(membersOf<StringBuilder>().joinToString("\n"))
}
```

Normal functions (not marked as inline) cannot have reified parameters.
A type that does not have a run-time representation (for example, a non-reified type parameter or a fictitious type like
`Nothing`) cannot be used as an argument for a reified type parameter.

### My Notes

On the JVM, generic type arguments are erased at runtime—meaning 
a standard function `<T>` has no idea what class `T` actually is when the code runs.

Combining `inline` with `reified` solves this because the compiler copies the function's bytecode directly 
to each call site and replaces `T` with the concrete type used at that call site.

#### 1. The Problem: Type Erasure in Standard Generics

Without `reified`, you have to manually pass `Class<T>` (or `KClass<T>`) as a parameter:

```kotlin
// ❌ COMPILER ERROR: Cannot check for instance of erased type: T
fun <T> List<Any>.filterByType(): List<T> {
    return this.filterIsInstance<T>() 
}

// Clunky Java-style workaround without reified:
fun <T : Any> List<Any>.filterByType(clazz: Class<T>): List<T> {
    return this.filter { clazz.isInstance(it) }.map { clazz.cast(it) }
}

// Usage:
val mixed = listOf("Kotlin", 42, "Android", 3.14, true)
val strings: List<String> = mixed.filterByType(String::class.java) // ["Kotlin", "Android"]
```

#### 2. Example 1: Clean Type Filtering (is and as)

With inline and reified, `T` behaves like a normal, concrete class inside the function body:

```kotlin
// ✅ Compiles cleanly
inline fun <reified T> List<Any>.filterByType(): List<T> {
    val result = mutableListOf<T>()
    for (item in this) {
        if (item is T) { // Legal because T is reified
            result.add(item)
        }
    }
    return result
}

// Usage:
val mixed = listOf("Kotlin", 42, "Android", 3.14, true)
val strings: List<String> = mixed.filterByType<String>() // ["Kotlin", "Android"]
```

#### 3. Example 2: JSON Parsing & API Clients (Eliminating ::class.java)

Libraries like Gson, Moshi, and Retrofit normally require `MyModel::class.java`. 
A reified extension hides that boilerplate:

```kotlin
// Standard Java-interop library method
class JsonParser {
    fun <T> fromJson(json: String, clazz: Class<T>): T {
        // Deserialization logic...
        TODO()
    }
}

// Clean Kotlin wrapper using reified
inline fun <reified T> JsonParser.fromJson(json: String): T {
    return fromJson(json, T::class.java) // T::class.java is accessible!
}

// Usage:
data class User(val name: String, val age: Int)

val parser = JsonParser()
val user = parser.fromJson<User>("""{"name": "Ada", "age": 36}""")
```

#### 4. Example 3: Android startActivity & System Services

Android APIs frequently require `Class<T>` tokens for Intents and system services:

```kotlin
// Launching an Activity cleanly
inline fun <reified T : Activity> Context.startActivity() {
    val intent = Intent(this, T::class.java)
    startActivity(intent)
}

// Usage:
context.startActivity<SettingsActivity>()
```

> Reified (literally "made concrete" or "made real") is a Kotlin modifier 
> for **generic type parameters** on **inline functions** that preserves the actual type argument at runtime, 
> bypassing standard JVM type erasure.
> 
> Because the compiler copies an inline function's bytecode directly to each call site 
> where the concrete type is known, marking a type parameter reified 
> allows the compiler to substitute the real class directly 
> into the generated code—enabling runtime operations like `is T`, `as T`, and `T::class` 
> without passing a `Class<T>` parameter.

## Inline properties

The `inline` modifier can be used on accessors of properties that don't have [backing fields](13-properties.md#backing-fields).
You can annotate individual property accessors:

```kotlin
val foo: Foo
    inline get() = Foo()

var bar: Bar
    get() = ...
    inline set(v) { ... }
```

You can also annotate an entire property, which marks both of its accessors as `inline`:

```kotlin
inline var bar: Bar
    get() = ...
    set(v) { ... }
```

At the call site, inline accessors are inlined as regular inline functions.

## Restrictions for public API inline functions

When an inline function is `public` or `protected` but is not a part of a `private` or `internal` declaration,
it is considered a [module](02-visibility-modifiers.md#modules)'s public API. It can be called in other modules and is
inlined at such call sites as well.

This imposes certain risks of binary incompatibility caused by changes in the module that declares an inline function in
case the calling module is not re-compiled after the change.

To eliminate the risk of such incompatibility being introduced by a change in a *non*-public API of a module, public
API inline functions are not allowed to use non-public-API declarations, i.e. `private` and `internal` declarations and
their parts, in their bodies.

An `internal` declaration can be annotated with `@PublishedApi`, which allows its use in public API inline functions.
When an `internal` inline function is marked as `@PublishedApi`, its body is checked too, as if it were public.
