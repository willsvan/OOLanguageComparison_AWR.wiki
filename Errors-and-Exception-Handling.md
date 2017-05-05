# Errors and Exception Handling in Swift
The Swift programing language includes server ways of handling errors and exceptions. Swift provides the `Error` protocol for users to represent errors. The `Error` protocol is an empty protocol which allows users can use with enumerations to model error conditions. An `Error` enumeration might look something like this:

```swift
enum ListOfErrors: Error {
    case someError
    case someErrorWithParams(num: Int)
    case anotherError
}
```

# Errors and Exception Handling in Go

The Go language does not implement error or exception handling in the traditional sense. Instead, Go allows programmers to include multiple return values for a function. This functionality allows a programmer to return error codes or messages that can be displayed to the user or propagated to other functions so that they behave appropriately in the event of an error.  