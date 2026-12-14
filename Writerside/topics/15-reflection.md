# Reflection
<show-structure depth="2"/>

**Reflection** is a set of language and library features that allows you 
to introspect the structure of your program at runtime. 

For example, you can read or update a property, call a function, 
or invoke a class constructor to create an instance. 
This is helpful when you don't know the declarations at compile time.

Reflection provides runtime objects that describe compiled declarations. 
For example, a class is represented by `KClass`, a type by `KType`, 
and a property or function by a subtype of `KCallable`. 
You can inspect these objects and use them to access a value or invoke a function.

## How reflection works

The reflection API represents compiled declarations through Kotlin types such as `KClass` or `KFunction`.

A reflection object represents the declaration itself, not the value of the declared object. 
For example, you can use a `KProperty` to get a property's name and return its type 
without reading that property from an object.

### 1. "Compiled declarations" vs. "Values"

When you write code, you write declarations (blueprints/definitions):

```kotlin
class Car(val speed: Int) {
    fun honk() { println("Beep!") }
}
```

Here, `Car`, `speed`, and `honk` are declarations. 
They describe what a car is, not a specific car driving down the street.

When your app runs and you execute `val myCar = Car(120)`, 
you create an instance (an actual object) holding a value (`120`).

### 2. "A reflection object represents the declaration itself, not the value"

When you use reflection—like` Car::speed`—Kotlin gives you a `KProperty` object.

That `KProperty` object does not hold the number `120`. 
In fact, you can inspect `Car::speed` even if you haven't created a single `Car` object in your entire program!

Instead, the `KProperty` object represents the idea of the `speed` property on the `Car` class:
- What is this property named? (`speed`)
- What data type does it hold? (`kotlin.Int`)
- Is it `val` or `var`? (`val`)
- Is it `private` or `public`? (`PUBLIC`)

### 3. Seeing this in code

Look at the difference between inspecting the declaration (no `Car` instance needed) 
versus reading a value (requires a specific `Car` instance):

```kotlin
class Car(val speed: Int)

fun main() {
    // 1. Get the reflection object (the blueprint for 'speed')
    // Notice: Zero Car objects have been created!
    val speedDeclaration = Car::speed 

    // Inspecting the DECLARATION (works without any Car object):
    println(speedDeclaration.name)       // Prints: "speed"
    println(speedDeclaration.returnType) // Prints: "kotlin.Int"

    // 2. Now create actual Car instances with values
    val slowCar = Car(30)
    val fastCar = Car(150)

    // Reading the VALUE requires passing a specific instance into the blueprint:
    println(speedDeclaration.get(slowCar)) // Prints: 30
    println(speedDeclaration.get(fastCar)) // Prints: 150
}
```

## Obtain a runtime class

Most reflection operations begin with a `KClass`. 
How you obtain it depends on whether the class is known at compile time:

- Use `ClassName::class` to reference a class known at compile time.
- Use `value::class` to obtain the actual class of a runtime value, which may be more specific than its declared type.

```kotlin
import kotlin.reflect.KClass

class User(val name: String)

open class Language
class Kotlin : Language()

fun main() {
    // Returns a KClass that represents User.
    val userClass: KClass<User> = User::class
    println(userClass.simpleName) // User
    
    val language: Language = Kotlin()

    // Returns a KClass that represents the concrete class of the value at runtime
    val runtimeClass: KClass<out Language> = language::class
    println(runtimeClass.simpleName) // Kotlin
}
```

## Inspect types

`KClass` and `KType` represent different information. 

A `KClass` represents a class without preserving type arguments or nullability.
For example, `List<String>` and `List<Int>` share the same `List::class` representation, 
and `String` and `String?` share `String::class`. 

Therefore, use the `typeOf<T>()` function to obtain a `KType` for the statically known type `T`, 
including its type arguments and nullability.

In the following example, 
the `classifier` property connects the type to its class or type parameter. 
The `arguments` collection contains its type arguments. 
Therefore, the code can inspect `String?` separately from `List`:

```kotlin
import kotlin.reflect.typeOf

fun main() {
    val type = typeOf<List<String?>>()

    println(type.classifier) // class kotlin.collections.List
    println(type.arguments.single().type) // kotlin.String?
}
```

## Check values

The `is`, `as`, and `as?` operators work when you write the target type directly in the code. 
However, if you store the target class in a `KClass`, use:

- The `isInstance()` function, to check if a value is an instance of the class. It returns true or false.
- The `cast()` function, to return the value with the target type. It throws an exception if the value is `null` or has an incompatible type.
- The `safeCast()` function, to return the value with the target type, or `null` if the value is `null` or has an incompatible type.

```kotlin
import kotlin.reflect.cast
import kotlin.reflect.safeCast

fun main() {
    val expectedClass = String::class
    val value: Any = "Kotlin"

    // Checks the value without casting it
    println(expectedClass.isInstance(value)) // true

    // Return the value as a String
    val text = expectedClass.cast(value)
    println(text.length) // 6

    // An incompatible cast throws an exception
    val failedCast = runCatching {
        Int::class.cast(value)
    }
    println(failedCast.isFailure) // true

    // A safe cast represents the same mismatch with null
    val number = Int::class.safeCast(value)
    println(number) // null
}
```

## Inspect a class

After obtaining a `KClass`, you can inspect its members. 

This way, you learn which declarations exist before using them.
Use the `members` property to inspect functions and properties of a class. 
It contains a collection of `KCallable` objects with all declarations accessible in the class, 
including inherited declarations.

```kotlin
import kotlin.reflect.full.memberFunctions
import kotlin.reflect.full.memberProperties

class Robot(val model: String, private val batteryLevel: Int) {
    fun dance() = println("$model is dancing!")
}

fun inspectObject(target: Any) {
    val kClass = target::class

    println("Class name: ${kClass.simpleName}")
    println("Properties: ${kClass.memberProperties.map { it.name }}")
    println("Functions: ${kClass.memberFunctions.map { it.name }}")
}

fun main() {
    val bot = Robot("RX-78", 85)
    inspectObject(bot)
}
```

```text
Class name: Robot
Properties: [batteryLevel, model]
Functions: [dance, equals, hashCode, toString]
```

For example, the following code lists the functions and properties accessible in a data class:

```kotlin
data class User(val name: String, val age: Int)

fun main() {
    println(User::class.members.map { it.name }.sorted())
    // [age, component1, component2, copy, equals, hashCode, name, toString]
}
```

## Read a property

Reflection allows you to read a property selected at runtime. 

For example, you have a UI configuration that specifies `name` as the property to display from a `User` object. 

For that, the application must find the matching property declaration and then invoke its getter:

```kotlin
import kotlin.reflect.full.memberProperties

data class User(val name: String, val age: Int)

fun readProperty(instance: Any, propertyName: String): Any? {
    // Inspect the runtime class
    val runtimeClass = instance::class

    // Find the property declaration
    val property = runtimeClass.memberProperties
        .firstOrNull { it.name == propertyName }
        ?: error("Unknown property: $propertyName")

    // Call the getter with the object as a receiver
    return property.getter.call(instance)
}

fun main() {
    val user = User("Jane Doe", 22)

    println(readProperty(user, "name")) // Jane Doe
    println(readProperty(user, "age")) // 22
}
```

This example uses `memberProperties` to return unbound property objects. 

These objects describe properties that belong to the class but aren't attached to a particular instance. 
Therefore, `getter.call()` needs instance as its receiver. 

The result has the `Any?` type because a property selected at runtime can return any type.

## Call a function

Dynamic function calls follow the same pattern as properties. 

If all arguments are available in their declared order, you can use `call()`. 

Declare an unbound member function with its object instance first, then add its regular arguments:

```kotlin
import kotlin.reflect.full.memberFunctions

class Formatter {
    fun format(text: String, uppercase: Boolean): String =
        if (uppercase) text.uppercase() else text
}

fun main() {
    val formatter = Formatter()

    // Find the function by its name at runtime
    val function = Formatter::class.memberFunctions
        .single { it.name == "format" }

    // Supply the receiver first, then the declared arguments in order
    val result = function.call(formatter, "Kotlin", true)

    println(result) // KOTLIN
}
```

In this example, the call contains three values: the `Formatter` receiver, `text`, and `uppercase`. 
It also returns the `Any?` type and reports an incompatible receiver or argument at runtime.

## Reading Annotations (How Libraries Like Gson Work)

JSON parsers and dependency injection frameworks inspect annotations on your classes at runtime to map data automatically.

```kotlin
import kotlin.reflect.full.findAnnotation
import kotlin.reflect.full.memberProperties

@Target(AnnotationTarget.PROPERTY)
annotation class JsonKey(val name: String)

data class User(
    @JsonKey("user_id") val id: Int,
    @JsonKey("full_name") val name: String
)

fun toJsonMap(obj: Any): Map<String, Any?> {
    val map = mutableMapOf<String, Any?>()

    for (prop in obj::class.memberProperties) {
        // Check if the property has our @JsonKey annotation
        val annotation = prop.findAnnotation<JsonKey>()
        val key = annotation?.name ?: prop.name
        map[key] = prop.getter.call(obj)
    }
    return map
}

fun main() {
    val user = User(id = 42, name = "Aarav")
    println(toJsonMap(user)) // Prints: {user_id=42, full_name=Aarav}
}
```