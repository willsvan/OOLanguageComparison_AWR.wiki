# Multithreading in Swift

The Swift language allows users to implement multithreading with the use of Grand Central Dispatch (GCD) API. The GCD API. Users can create dispatch queue using the "DispatchQueue(label: String)". 

```swift
import Cocoa
import Dispatch
import PlaygroundSupport

// Fix to make Xcode playground stay running until thread finishes execution
PlaygroundPage.current.needsIndefiniteExecution = true

// Operation queue which launches operations to be executed by threads
let queue = OperationQueue()
// Start the first thread
queue.addOperation() {
    var threadName = "Thread 1"
    for i in 0 ... 100 {
        print("\(threadName) is \(i)")
    }
    
}
// Start the second thread
queue.addOperation() {
    var threadName = "Thread 2"
    for i in 0 ... 100 {
        print("\(threadName) is \(i)")
    }

}
```

# Multithreading in Go

The Go language does not support threads like many other languages such as Swift, Java, and C/C++. Instead, Go offers Goroutines, which are a sort of lightweight abstraction of threads. Goroutines require minimal system resources in terms of memory. Upon creation, a single Goroutine will take up 2kB of stack space which can grow by allocating heap storage. This is significantly cheaper than the cost of launching threads which usually take up ~1Mb of space upon creation. This allows Go to easily spawn thousands of Goroutines simultaneously without significant performance impact. The following is an example of spawning two Goroutines which both count to 100 and stop:

```go
package main

import "fmt"

func displayIteration(threadName string) {
        for i := 0; i <= 100; i++ {
                fmt.Println(threadName, ":", i)
        }
}

func main() {
        fmt.Println("Starting Goroutines:")

        go displayIteration("Goroutine 1")
        go displayIteration("Goroutine 2")

        var input string
        fmt.Scanln(&input)
        fmt.Println("Done")
} 
```