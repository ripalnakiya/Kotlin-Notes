# Sealed classes and interfaces
<show-structure depth="2"/>

> Why sealed class ?
> 
> Normal Inheritance:
> ```kotlin
> open class UiState
> 
> class Loading : UiState()
> class Success : UiState()
> class Error : UiState()
> ```
> 
> Nothing stops someone from later creating:
> 
> ```kotlin
> class SomethingElse : UiState()
> ```
> 
> The compiler doesn't know what all possible UiStates are.
> 
> With a sealed class:
> 
> ```kotlin
> sealed class UiState {
>     class Loading : UiState()
>     class Success : UiState()
>     class Error : UiState()
> }
> ```
> 
> Now `UiState` has a restricted set of subclasses.
> 

**Sealed** classes and interfaces provide controlled inheritance of your class hierarchies.

All **direct subclasses** of a sealed class are known at compile time. 

No other subclasses may appear outside the module and package within which the sealed class is defined. 

The same logic applies to sealed interfaces and their implementations:
once a module with a sealed interface is compiled, no new implementations can be created.

> Direct subclasses are classes that immediately inherit from their superclass.
>
> Indirect subclasses are classes that inherit from more than one level down from their superclass.
>
{style="note"}

When you combine sealed classes and interfaces with the `when` expression, you can cover the behavior of all possible
subclasses and ensure that no new subclasses are created to affect your code adversely.

Sealed classes are best used for scenarios when:

* **Limited class inheritance is desired:** You have a predefined, finite set of subclasses that extend a class, all of which are known at compile time.
* **Type-safe design is required:** Safety and pattern matching are crucial in your project. Particularly for state management or handling complex conditional logic. For an example, check out [Use sealed classes with when expressions](#use-sealed-classes-with-when-expression).
* **Working with closed APIs:** You want robust and maintainable public APIs for libraries that ensure that third-party clients use the APIs as intended.

For more detailed practical applications, see [Use case scenarios](#use-case-scenarios).

> Java 15 introduced [a similar concept](https://docs.oracle.com/en/java/javase/15/language/sealed-classes-and-interfaces.html#GUID-0C709461-CC33-419A-82BF-61461336E65F),
> where sealed classes use the `sealed` keyword along with the `permits` clause to define restricted hierarchies.
>
{style="tip"}

## Declare a sealed class or interface

To declare a sealed class or interface, use the `sealed` modifier:

```kotlin
// Create a sealed interface
sealed interface Error

// Create a sealed class that implements sealed interface Error
sealed class IOError(): Error

// Define subclasses that extend sealed class 'IOError'
class FileReadError(val file: File): IOError()
class DatabaseError(val source: DataSource): IOError()

// Create a singleton object implementing the 'Error' sealed interface 
object RuntimeError : Error
```

This example could represent a library's API that contains error classes to let library users handle errors that it can throw.
If the hierarchy of such error classes includes interfaces or abstract classes visible in the public API, then nothing
prevents other developers from implementing or extending them in the client code.
Since the library doesn't know about errors declared outside of it, it can't treat them consistently with its own classes.
However, with a **sealed** hierarchy of error classes, library authors can be sure that they know all the possible error
types and that other error types can't appear later.

The hierarchy of the example looks like this:

![Hierarchy illustration of sealed classes and interfaces](sealed-classes-interfaces.svg){width=700}

### Constructors

A sealed class itself is always an [abstract class](01-classes.md#abstract-classes), and as a result, can't be instantiated directly.

However, it may contain or inherit constructors. 
These constructors aren't for creating instances of the sealed class itself but for its subclasses. 

Consider the following example with a sealed class called `Error` and its several subclasses, which we instantiate:

```kotlin
sealed class Error(val message: String) {
    class NetworkError : Error("Network failure")
    class DatabaseError : Error("Database cannot be reached")
    class UnknownError : Error("An unknown error has occurred")
}

fun main() {
    val errors = listOf(Error.NetworkError(), Error.DatabaseError(), Error.UnknownError())
    errors.forEach { println(it.message) }
}
```

```text
Network failure
Database cannot be reached
An unknown error has occurred
```

You can use [`enum`](09-enum-classes.md) classes within your sealed classes to use enum constants to represent states and provide additional detail. 

Each enum constant exists only as a **single** instance, while subclasses of a sealed class may have **multiple** instances.

In the example, the `sealed class Error` along with its several subclasses, employs an `enum` to denote error severity.
Each subclass constructor initializes the `severity` and can alter its state:

```kotlin
enum class ErrorSeverity { MINOR, MAJOR, CRITICAL }

sealed class Error(val severity: ErrorSeverity) {
    class FileReadError(val file: File): Error(ErrorSeverity.MAJOR)
    class DatabaseError(val source: DataSource): Error(ErrorSeverity.CRITICAL)
    object RuntimeError : Error(ErrorSeverity.CRITICAL)
    // Additional error types can be added here
}
```

Constructors of sealed classes can have one of two [visibilities](02-visibility-modifiers.md): `protected` (by default) or
`private`:

```kotlin
sealed class IOError {
    // A sealed class constructor has protected visibility by default. It's visible inside this class and its subclasses 
    constructor() { /*...*/ }

    // Private constructor, visible inside this class only. 
    // Using a private constructor in a sealed class allows for even stricter control over instantiation, enabling specific initialization procedures within the class.
    private constructor(description: String): this() { /*...*/ }

    // This will raise an error because public and internal constructors are not allowed in sealed classes
    public constructor(code: Int): this() {} 
}
```

## Inheritance

Direct subclasses of sealed classes and interfaces must be declared in the same package. 

They may be top-level or nested inside any number of other named classes, named interfaces, or named objects. 

Subclasses can have any [visibility](02-visibility-modifiers.md) as long as they are compatible with normal inheritance rules in Kotlin.

Subclasses of sealed classes must have a properly qualified name. They can't be local or anonymous objects.

> `enum` classes can't extend a sealed class, or any other class. However, they can implement sealed interfaces:
>
> ```kotlin
> sealed interface Error
> 
> // enum class extending the sealed interface Error
> enum class ErrorType : Error {
>     FILE_ERROR, DATABASE_ERROR
> }
>
> ```
>
{style="note"}

These restrictions don't apply to indirect subclasses. 
If a direct subclass of a sealed class is not marked as sealed,
it can be extended in any way that its modifiers allow:

```kotlin
// Sealed interface 'Error' has implementations only in the same package and module
sealed interface Error

// Sealed class 'IOError' extends 'Error' and is extendable only within the same package
sealed class IOError(): Error

// Open class 'CustomError' extends 'Error' and can be extended anywhere it's visible
open class CustomError(): Error
```

## Use sealed classes with when expression

The key benefit of using sealed classes comes into play when you use them in a [`when`](01-conditions.md#when-expressions-and-statements) expression.

The `when` expression, used with a sealed class, allows the Kotlin compiler 
to check exhaustively that all possible cases are covered.
In such cases, you don't need to add an `else` clause:

```kotlin
// Sealed class and its subclasses
sealed class Error {
    class FileReadError(val file: String): Error()
    class DatabaseError(val source: String): Error()
    object RuntimeError : Error()
}

// Function to log errors
fun log(e: Error) = when(e) {
    is Error.FileReadError -> println("Error while reading file ${e.file}")
    is Error.DatabaseError -> println("Error while reading from database ${e.source}")
    Error.RuntimeError -> println("Runtime error")
    // No `else` clause is required because all the cases are covered
}

// List all errors
fun main() {
    val errors = listOf(
        Error.FileReadError("example.txt"),
        Error.DatabaseError("usersDatabase"),
        Error.RuntimeError
    )

    errors.forEach { log(it) }
}
```

```text
Error while reading file example.txt
Error while reading from database usersDatabase
Runtime error
```

When using sealed classes with `when` expressions, you can also add guard conditions 
to include additional checks in a single branch.
For more information, see [Guard conditions in when expressions](01-conditions.md#guard-conditions-in-when-expressions).

## Use case scenarios

Let's explore some practical scenarios where sealed classes and interfaces can be particularly useful.

### State management in UI applications

You can use sealed classes to represent different UI states in an application.
This approach allows for structured and safe handling of UI changes.
This example demonstrates how to manage various UI states:

```kotlin
sealed class UIState { 
    data object Loading : UIState()
    data class Success(val data: String) : UIState()
    data class Error(val exception: Exception) : UIState()
}

fun updateUI(state: UIState) { 
    when (state) {
        is UIState.Loading -> showLoadingIndicator()
        is UIState.Success -> showData(state.data)
        is UIState.Error -> showError(state.exception) 
    }
}
```

### Payment method handling

In practical business applications, handling various payment methods efficiently is a common requirement.
You can use sealed classes with `when` expressions to implement such business logic.

By representing different payment methods as subclasses of a sealed class, it establishes a clear and manageable
structure for processing transactions:

```kotlin
sealed class Payment {
    data class CreditCard(val number: String, val expiryDate: String) : Payment()
    data class PayPal(val email: String) : Payment()
    data object Cash : Payment()
}

fun processPayment(payment: Payment) { 
    when (payment) {
        is Payment.CreditCard -> processCreditCardPayment(payment.number, payment.expiryDate)
        is Payment.PayPal -> processPayPalPayment(payment.email)
        is Payment.Cash -> processCashPayment() 
    }
}
```

`Payment` is a sealed class that represents different payment methods in an e-commerce system:
`CreditCard`, `PayPal`, and `Cash`. Each subclass can have its specific properties, like `number` and `expiryDate` for
`CreditCard`, and `email` for `PayPal`.

The `processPayment()` function demonstrates how to handle different payment methods.
This approach ensures that all possible payment types are considered, and the system remains flexible for new payment
methods to be added in the future.

### API request-response handling

You can use sealed classes and sealed interfaces to implement a user authentication system that handles API requests and responses.

The user authentication system has login and logout functionalities.

The `ApiRequest` sealed interface defines specific request types: `LoginRequest` for login, and `LogoutRequest` for logout operations.

The sealed class, `ApiResponse`, encapsulates different response scenarios: 
`UserSuccess` with user data, `UserNotFound`for absent users, and `Error` for any failures. 

The `handleRequest` function processes these requests in a type-safe manner using a `when` expression, while `getUserById` simulates user retrieval:

```kotlin
// Import necessary modules
import io.ktor.server.application.*
import io.ktor.server.resources.*

import kotlinx.serialization.*

// Define the sealed interface for API requests using Ktor resources
@Resource("api")
sealed interface ApiRequest

@Serializable
@Resource("login")
data class LoginRequest(val username: String, val password: String) : ApiRequest


@Serializable
@Resource("logout")
object LogoutRequest : ApiRequest

// Define the ApiResponse sealed class with detailed response types
sealed class ApiResponse {
    data class UserSuccess(val user: UserData) : ApiResponse()
    data object UserNotFound : ApiResponse()
    data class Error(val message: String) : ApiResponse()
}

// User data class to be used in the success response
data class UserData(val userId: String, val name: String, val email: String)

// Function to validate user credentials (for demonstration purposes)
fun isValidUser(username: String, password: String): Boolean {
    // Some validation logic (this is just a placeholder)
    return username == "validUser" && password == "validPass"
}

// Function to handle API requests with detailed responses
fun handleRequest(request: ApiRequest): ApiResponse {
    return when (request) {
        is LoginRequest -> {
            if (isValidUser(request.username, request.password)) {
                ApiResponse.UserSuccess(UserData("userId", "userName", "userEmail"))
            } else {
                ApiResponse.Error("Invalid username or password")
            }
        }
        is LogoutRequest -> {
            // Assuming logout operation always succeeds for this example
            ApiResponse.UserSuccess(UserData("userId", "userName", "userEmail")) // For demonstration
        }
    }
}

// Function to simulate a getUserById call
fun getUserById(userId: String): ApiResponse {
    return if (userId == "validUserId") {
        ApiResponse.UserSuccess(UserData("validUserId", "John Doe", "john@example.com"))
    } else {
        ApiResponse.UserNotFound
    }
    // Error handling would also result in an Error response.
}

// Main function to demonstrate the usage
fun main() {
    val loginResponse = handleRequest(LoginRequest("user", "pass"))
    println(loginResponse)

    val logoutResponse = handleRequest(LogoutRequest)
    println(logoutResponse)

    val userResponse = getUserById("validUserId")
    println(userResponse)

    val userNotFoundResponse = getUserById("invalidId")
    println(userNotFoundResponse)
}
```

## What can be a direct child?

```kotlin
sealed class Result {

    class Loading : Result() // it can be `object` type, since it doesn't carry any data

    data class Success(val data: String) : Result()

    object Error : Result()

    data object Empty : Result()

    sealed class NetworkError : Result() {
        data object Timeout : NetworkError()
        data object NoInternet : NetworkError()
    }
}
```

| Type               | Example                                           | Use                                                                 |
|--------------------|---------------------------------------------------|---------------------------------------------------------------------|
| `class`            | `class Loading : Result()`                        | State needs behavior/identity, but doesn't need data-class features |
| `data class`       | `data class Success(val data: String) : Result()` | State carries data                                                  |
| `object`           | `object Loading : Result()`                       | Exactly one instance                                                |
| `data object`      | `data object Loading : Result()`                  | Singleton + proper `toString()`, `equals()`, `hashCode()`           |
| `sealed class`     | `sealed class Error : Result()`                   | Group another finite set of states                                  |
| `sealed interface` | possible in a hierarchy                           | Further categorization                                              |

## Sealed Class vs Sealed Interface

### sealed class: Sharing State & Constructor Logic

Use a `sealed class` when every subtype needs to inherit common properties with backing fields, default state, or `init` block logic. 
A `sealed interface` cannot hold state or have constructors.

```kotlin
sealed class NetworkResult<out T>(
    val timestamp: Long = System.currentTimeMillis() // Shared backing field & default value
) {
    data class Success<T>(val data: T) : NetworkResult<T>()

    data class Error(
        val code: Int,
        val message: String
    ) : NetworkResult<Nothing>() {
        init {
            require(code in 400..599) { "Invalid HTTP error code: $code" }
        }
    }

    data object Loading : NetworkResult<Nothing>()
}

fun <T> handleResponse(result: NetworkResult<T>) {
    // Every branch automatically inherits 'timestamp' without redeclaring it
    println("Event at ${result.timestamp}")

    when (result) {
        is NetworkResult.Success -> println("Data: ${result.data}")
        is NetworkResult.Error -> println("HTTP ${result.code}: ${result.message}")
        NetworkResult.Loading -> println("Loading...")
    }
}
```

### sealed interface: Multiple Hierarchy Membership

A class can extend only one `sealed class`, but it can implement multiple `sealed interfaces`. 
This avoids duplicating common states (like network errors or loading states) across different screens.

```kotlin
// Screen 1 states
sealed interface LoginUiState {
    data object Idle : LoginUiState
    data class Authenticated(val userId: String) : LoginUiState
}

// Screen 2 states
sealed interface CheckoutUiState {
    data class CartReady(val totalCents: Long) : CheckoutUiState
    data object OrderPlaced : CheckoutUiState
}

// Shared error hierarchy that belongs to BOTH screens cleanly
sealed interface CommonError : LoginUiState, CheckoutUiState {
    data object Offline : CommonError
    data class ServerError(val code: Int) : CommonError
}

// Both 'when' blocks are exhaustive without an 'else' branch!
fun renderLogin(state: LoginUiState) = when (state) {
    LoginUiState.Idle -> showLoginForm()
    is LoginUiState.Authenticated -> navigateToHome(state.userId)
    CommonError.Offline -> showOfflineBanner()
    is CommonError.ServerError -> showRetryDialog(state.code)
}

fun renderCheckout(state: CheckoutUiState) = when (state) {
    is CheckoutUiState.CartReady -> showPayButton(state.totalCents)
    CheckoutUiState.OrderPlaced -> showReceipt()
    CommonError.Offline -> showOfflineBanner()
    is CommonError.ServerError -> showRetryDialog(state.code)
}
```

### sealed interface: Supporting enum class and value class Subtypes

Because `enum class` and `@JvmInline value class` cannot extend any class 
(they implicitly extend `java.lang.Enum` or `Any`), 
they cannot be part of a `sealed class` hierarchy—but they can implement a `sealed interface`.

```kotlin
sealed interface PaymentMethod

// 1. An enum class implementing the sealed interface
enum class CashOrWallet : PaymentMethod {
    CASH,
    APPLE_PAY,
    GOOGLE_PAY
}

// 2. A zero-allocation value class implementing the sealed interface
@JvmInline
value class CardToken(val token: String) : PaymentMethod

// 3. A standard data class implementing the sealed interface
data class BankTransfer(val iban: String, val reference: String) : PaymentMethod

fun processPayment(method: PaymentMethod) = when (method) {
    CashOrWallet.CASH -> collectPhysicalCash()
    CashOrWallet.APPLE_PAY, CashOrWallet.GOOGLE_PAY -> triggerDigitalWallet(method)
    is CardToken -> chargeToken(method.token)
    is BankTransfer -> initiateWire(method.iban, method.reference)
}
```

### Quick Rule of Thumb

**Start with `sealed interface`** by default—it gives you multiple-hierarchy composition 
and works with `enum` and `value` classes.

**Switch to `sealed class`** only when subtypes share stateful properties (with backing fields), 
constructor parameters, or `init` validation logic.
