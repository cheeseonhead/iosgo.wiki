## Socket IO Transport Unknown
### Symptom
Using the socketio library, and initializing the socket, when calling `.connect()` the console keeps throwing `Transport Unknown` errors.
### Solution
Initialize the socket with the config `forceWebSocket`.
```swift
let socket = SocketIOClient(socketURL: URL(string: "https://online-go.com")!, config: [.forceWebsockets(true)])
```
## TableView in CollectionView
### Problem
Trying to mimic tableview behavior in CollectionView, the tough part was the filing width.
### Solution
You can use a flow layout subclass, set the estimated width of the cells to the collectionView's width in `prepare`
```swift
fileprivate class TableViewLayout: UICollectionViewFlowLayout
    {
        private var contentWidth: CGFloat
        {
            return collectionView!.frame.size.width
        }

        override func prepare()
        {
            super.prepare()
            estimatedItemSize = CGSize(width: contentWidth, height: Style.estimatedCellSize.height)
        }
    }
```
## Selector
### Symptom
When using a `#selector` item, and passing in `self.xxxxMethod`. Compiler complains it's not exposed to objc.
### Solution
Make the class conform to `NSObject`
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