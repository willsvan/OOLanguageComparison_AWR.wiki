# Properties in Swift

The Swift language programming language provides the "get" and "set" keywords which can be used inside of declaration to assign values. The "get" and "set" can be used like this:

```swift
class Dog {
    var name : String
    var breed : String
    var _age : Int = 0
    var age :  Int {
        get {
            return _age / 2
        }
        set (newAge) {
            if newAge >= 0 {
                _age = newAge
            }
            else {
                print("Error: Age cannot be less than zero")
            }
        }
    }
    
    init(name:String, breed:String, age: Int) {
        self.name = name
        self.breed = breed
        self.age = age
    }
}

let myDog = Dog(name: "Sherman", breed: "Lab", age: 10)

// Get is triggered for age in the Dog class
print("\(myDog.name) is a \(myDog.age) year old \(myDog.breed)")

// Set is triggered for age in the class
myDog.age = 12;

// Get is triggered for age in the Dog class
print("\(myDog.name) is now \(myDog.age) years old")
```

Swift allows for computed properties using the "get" and "set" keywords to dynamically computed a properties value.  

# Properties in Go

The Go language does not provide getters and setters by default, users must implement them on their own. The following shows how to implement getter and setter methods in Go:

The Go language 