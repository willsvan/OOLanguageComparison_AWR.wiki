# Singletons in Swift
The Swift programming language allows for implementation of the singleton design pattern. There are many ways to go about doing this in Swift, but the simplest and cleanest way to do so is as follows:

Singletons can be lazily instantiated and made thread safe be ensuring that the the initialization of the singleton is wrapped in a "dispatch_once" block. The following is an example of such an implementation:

# Singletons in Golang
Singletons can be implemented in Go and can be made thread safe by implementing atomic locking. The following code shows how a thread safe singleton is created in the Go language:

By carefully implementing locking, a singleton can be lazily instantiated.

