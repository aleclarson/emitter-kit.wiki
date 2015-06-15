
### **Event**

An `Event` emits data. Its generic parameter specifies what type of data it emits! This is awesome.

All listeners are removed when an `Event` is deallocated.

```Swift
let didLogin = Event<User>()

didLogin.once { user in
  println("Successfully logged in as \(user.name)!")
}

didLogin.emit(user)
```

`Event` is a subclass of `Emitter`.

I tend to use `Event`s as properties of my Swift classes, when it makes sense.

```Swift
class MyScrollView : UIScrollView, UIScrollViewDelegate {
  let didScroll = Event<CGPoint>()

  override init () {
    super.init()
    delegate = self
  }

  func scrollViewDidScroll (scrollView: UIScrollView) {
    didScroll.emit(scrollView.contentOffset)
  }
}
```

Otherwise, I can use a **target** to associate an `Event` with a specific `AnyObject`. This is useful for classes I cannot add properties to, like `UIView` for example.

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