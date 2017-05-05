# Singletons in Swift
The Swift programming language allows for implementation of the singleton design pattern. In Swift singletons can be lazily instantiated. According to Apple, the lazy initialization of a global variable is run the first that global variable is accessed and is launched as `dispatch_once` to ensure atomic initialization. A singleton can be lazily instantiated by creating a global variable with private initializer. The following code is the easiest way to create and lazily instantiate a singleton in Swift: 

```
class Singleton {
    static let sharedInstance = Singleton()
    private init() {} // Marking init private launches as dispatch_once
}

private var Singleton: Singleton
``` 

Using this method ensures that `dispatch_once` is used on the singleton and ensures that the singleton is both unique and thread safe.

# Singletons in Golang
Singletons can be implemented in Go and can be made thread safe by implementing atomic locking. The following code shows how a thread safe singleton is created in the Go language:

By carefully implementing locking, a singleton can be lazily instantiated.

