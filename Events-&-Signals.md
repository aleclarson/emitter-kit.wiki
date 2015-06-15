
### **Event**

An `Event` is a type-safe data emitter. It subclasses the internal `Emitter` class.

When constructing an `Event`, you must provide a generic parameter (eg: `Event<String>`). This determines which data type can be emitted.

All listeners are automatically removed when an `Event` deallocates.

```Swift
let didLogin = Event<User>()

didLogin.once { user in
  println("Successfully logged in as \(user.name)!")
}

didLogin.emit(user)
```

If necessary, you can associate an `Event` with a specific `AnyObject`. This is called a **target**.

This is useful for classes you can't add properties to (eg: `UIView`).

When calling `emit` with a target, you must also call `on` or `once` with the same target in order to receive the emitted data.

```Swift
let myView = UIView()
let didTouch = Event<UITouch>()

didTouch.once(myView) {
  println("We have a winner! \($0)")
}

didTouch.emit(myView, touch)
```

&nbsp;

-

### **Signal**

A `Signal` is a subclass of `Emitter` that cannot pass data.

```Swift
let didLogout = Signal()

didLogout.once {
  println("Logged out successfully... :(")
}

didLogout.emit()
```

&nbsp;