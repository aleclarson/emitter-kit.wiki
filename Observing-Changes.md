
### **Change**

Every `NSObject` is bestowed an `on()`, `once()`, and `removeListeners()` instance method.

This makes traditional Objective-C key-value observation much prettier on the eyes while programming with Swift.

```Swift
let myView = UIView()
let myProperty = "layer.bounds" // supports dot-notation!

listeners += myView.on(myProperty) {
  (values: Change<NSValue>) in
  println(values)
}
```

[Check out the `Change` class](https://github.com/aleclarson/emitter-kit/blob/master/src/ChangeListener.swift#L36-L56) to see what wonders it contains. It even implements the `CustomStringConvertible` protocol for easier debugging!

&nbsp;

-

##### NSKeyValueObservingOptions

The `NSKeyValueObservingOptions` you know and love are also supported!

Valid values are `.Old`, `.New`, `.Initial`, `.Prior`, and `nil`.

```Swift
myView.once("backgroundColor", .Prior | .Old | .New) {
  (change: Change<UIColor>) in
  println(change)
}
```

If you don't pass a value at all, it defaults to `.Old | .New`.

&nbsp;

-

##### Clean-Up

To prevent memory leaks, you must call `removeListeners(listeners)` before the `NSObject` is deallocated.

If your object subclasses `UIView`, take advantage of `willMoveToWindow()` as the time to remove your change listeners.

Otherwise, the `deinit` statement is also an ideal spot for clean-up.

&nbsp;