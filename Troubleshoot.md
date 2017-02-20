## OGSDiskManager
### Symptom
`*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: '*** -[NSDictionary initWithObjects:forKeys:]: count of objects (0) differs from count of keys (2)'`
when trying to read the data payload back with `NSUnarchiver`
### Solution
Problem Code:
```swift
guard let testHey = aDecoder.decodeObject(forKey:"hey") as? Int,
 let testHo = aDecoder.decodeObject(forKey:"ho") as? Int
    else { return nil }
```
`hey` and `ho` are actually `Int` objects, they should be using `decodeInteger`