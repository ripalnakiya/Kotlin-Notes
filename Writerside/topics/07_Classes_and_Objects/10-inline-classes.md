# Inline value classes
<show-structure depth="2"/>

Sometimes it is useful to wrap a value in a class to create a more domain-specific type. 

However, it introduces runtime overhead due to additional heap allocations. 
Moreover, if the wrapped type is primitive, the performance hit is significant, 
because primitive types are usually heavily optimized by the runtime, 
while their wrappers don't get any special treatment.

To declare an inline class, use the value modifier before the name of the class:

```kotlin
value class Password(
    private val s: String
)
```

An inline class must have a single property initialized in the primary constructor. 
At runtime, instances of the inline class will be represented using this single property.

```kotlin
// No actual instantiation of class 'Password' happens
// At runtime 'securePassword' contains just 'String'
val securePassword = Password("Don't try this in production")
```

This is the main feature of inline classes, 
which inspired the name inline: data of the class is **inlined** into its usages 
(similar to how the content of inline functions is inlined to call sites).

## Representation

In generated code, the Kotlin compiler keeps a **wrapper** for each inline class. 
Inline class instances can be represented at runtime either as wrappers or as the underlying type. 
This is similar to how Int can be represented either as a primitive int or as the wrapper Integer.

The Kotlin compiler will prefer using underlying types instead of wrappers to produce 
the most performant and optimized code. However, sometimes it is necessary to keep wrappers around. 

As a rule of thumb, inline classes are boxed whenever they are used as another type.

```kotlin
interface I

@JvmInline
value class Foo(val i: Int) : I

fun asInline(f: Foo) {}
fun <T> asGeneric(x: T) {}
fun asInterface(i: I) {}
fun asNullable(i: Foo?) {}

fun <T> id(x: T): T = x

fun main() {
    val f = Foo(42)

    asInline(f)    // unboxed: used as Foo itself
    asGeneric(f)   // boxed: used as generic type T
    asInterface(f) // boxed: used as type I
    asNullable(f)  // boxed: used as Foo?, which is different from Foo

    // below, 'f' first is boxed (while being passed to 'id') and then unboxed (when returned from 'id')
    // In the end, 'c' contains unboxed representation (just '42'), as 'f'
    val c = id(f)
}
```

> Because inline classes may be represented both as the underlying value and as a wrapper, 
> referential equality is pointless for them and is therefore prohibited.

### Mangling

Since inline classes are compiled to their underlying type, 
it may lead to various obscure errors, for example, unexpected platform signature clashes:

```kotlin
@JvmInline
value class UInt(val x: Int)

// Represented as 'public final void compute(int x)' on the JVM
fun compute(x: Int) { }

// Also represented as 'public final void compute(int x)' on the JVM!
fun compute(x: UInt) { }
```

To mitigate such issues, functions using inline classes are **mangled** 
by adding some stable hashcode to the function name. 
Therefore, `fun compute(x: UInt)` will be represented as `public final void compute-<hashcode>(int x)`, 
which solves the clash problem.

## Inline classes vs type aliases

At first sight, inline classes seem very similar to type aliases. 
Indeed, both seem to introduce a new type and both will be represented as the underlying type at runtime.

However, the crucial difference is that **type aliases** 
are assignment-compatible with their underlying type (and with other type aliases with the same underlying type), 
while **inline classes** are not.

In other words, **inline classes introduce a truly new type**, 
contrary to type aliases which only introduce an alternative name (alias) for an existing type:

```kotlin
@JvmInline
value class Minutes(val amount: Int)

@JvmInline
value class Dollars(val amount: Int)

fun takeANap(duration: Minutes) {
    println("Sleeping for ${duration.amount} minutes...")
}

fun main() {
    val napTime = Minutes(20)
    val lunchMoney = Dollars(20)

    takeANap(napTime)     // Works! Has the "Minutes" sticker.
    // takeANap(lunchMoney) // ERROR! Kotlin catches the wrong sticker before the app even runs.
}
```

### My Notes

#### The Cardboard Box vs. The Magic Sticker

- **A Regular Class (The Heavy Cardboard Box):** 
To stop yourself from mixing them up, you could put the apple inside a sturdy cardboard box 
and write "MINUTES" on the outside. 
Now you can't mix it up with the "DOLLARS" box! 
  - **The problem:** Every time your program runs, the computer has to build, 
  carry, and throw away millions of cardboard boxes. That takes up memory and slows everything down.

- **A Value Class (The Magic Sticker):** A Kotlin value class is like slapping a magic sticker 
directly onto the apple that says "MINUTES".
  - **While you write code:** Kotlin acts like a strict teacher. 
  If a function asks for a "MINUTES" sticker and you hand it a "DOLLARS" sticker, Kotlin stops you immediately.
  - **When the program runs:** Right before the app starts, the magic sticker vanishes! 
  The computer only deals with the plain, super-fast apple (5), with zero cardboard boxes slowing it down.

#### Compile Time vs. Runtime

**In your editor (Compile Time):** 
Minutes and Dollars are two completely separate types. 
You can give them their own helper functions, init validation blocks (like checking that amount >= 0), 
and computed properties.

**Inside the CPU (Runtime):** 
Kotlin erases the wrapper class completely. 
In the compiled bytecode, val napTime = Minutes(20) turns into a plain primitive int napTime = 20. 
Because no object is created on the heap, your app avoids extra memory allocations and garbage collection pauses.

## Members

Inline classes support some functionality of regular classes. 

In particular, they are allowed to declare properties and functions, have an `init` block and secondary constructors:

```kotlin
@JvmInline
value class Person(private val fullName: String) {
    init {
        require(fullName.isNotEmpty()) {
            "Full name shouldn't be empty"
        }
    }

    constructor(firstName: String, lastName: String) : this("$firstName $lastName") {
        require(lastName.isNotBlank()) {
            "Last name shouldn't be empty"
        }
    }

    val length: Int
        get() = fullName.length

    fun greet() {
        println("Hello, $fullName")
    }
}

fun main() {
    val name1 = Person("Kotlin", "Mascot")
    val name2 = Person("Kodee")

    // the `greet()` function is called as a static method
    name1.greet() // Hello, Kotlin Mascot

    // property getter is called as a static method
    println(name2.length) // 5
}
```

Inline class properties cannot have backing fields. 

They can only have simple computable properties (no lateinit /delegated properties).

## Inheritance

Inline classes are allowed to inherit from interfaces:

```kotlin
interface Printable {
    fun prettyPrint(): String
}

@JvmInline
value class Name(val s: String) : Printable {
    override fun prettyPrint(): String = "Let's $s!"
}

fun main() {
    val name = Name("Kotlin")
    println(name.prettyPrint()) // Still called as a static method
}
```

It is forbidden for inline classes to participate in a class hierarchy. 
This means that inline classes cannot extend other classes and are always final.

## Why Use Kotlin Value Classes Instead of Better Variable Names?

Good variable names help **humans** read code, 
whereas a `value class` forces the **compiler** to stop bugs before the app even runs.

Relying only on variable names breaks down in a few key scenarios:

### 1. Swapping Arguments of the Same Type

Suppose you have a function that transfers money between two IDs:

```kotlin
fun transfer(fromAccountId: Int, toAccountId: Int, amountInCents: Int)
```

Even with crystal-clear names, nothing stops a developer—or IDE autocomplete—from calling:

```kotlin
// Compiles cleanly, causes a silent bug in production:
transfer(userId, accountId, dollarAmount)
```

With value classes (`AccountId`, `UserId`, `Cents`), that code won't compile at all.

### 2. Reusing Names Across Functions and Return Types

Variable names only exist inside their local scope—
they disappear once a value is returned or passed into a collection:

```kotlin
// What does this function return? Seconds? Milliseconds? Minutes?
fun getTimeout(): Int

// What is inside this list? Usernames? Emails? Product SKUs?
val items: List<String>
```

With value classes, the **type signature itself** documents the code everywhere it travels:

```kotlin
fun getTimeout(): Milliseconds
val items: List<ProductSku>
```

### 3. Built-in Validation ("Parse, Don't Validate")

A variable name like `val validEmail: String` is just a wish—anyone 
can still assign `"not-an-email"` to it. 
A value class can enforce its own rules upon creation:

```kotlin
@JvmInline
value class Email(val value: String) {
    init {
        require(value.contains("@")) { "Invalid email" }
    }
}
```

Once a function accepts `Email` instead of `String`, 
you don't need to re-validate the string inside every function that uses it.

### 4. Scoped Helper Methods Without Polluting Primitives

If you use plain `Int` or `String`, 
any extension function you write shows up on *every* `Int` or `String` in your entire project. 
With a value class, `Minutes(90).toHours()` only exists on `Minutes`—not on `UserId(90)`.

### When You Don't Need One

If a variable is purely local to a small function (e.g., `val retryCount = 3`), 
a descriptive variable name is enough. 

Value classes are most useful at **boundaries**: 
function parameters, 
return types, 
data class properties, 
and public APIs where values cross between different parts of your codebase.
