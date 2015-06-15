
### **Listener**

A `Listener` represents a closure that will be executed when an `Emitter` emits.

When a `Listener` is constructed, it starts listening immediately.

Toggle on and off by setting the `isListening: Bool` property.

If a `Listener`'s `once: Bool` property `== true`, it will stop listening after it executes once.

**Important:** Remember to retain a `Listener` if `once == false`! Make a `[Listener]` property and put it there.

```Swift
var listeners = [Listener]()

// Retain that sucka
listeners += mySignal.on {
  println("beep")
}

// Single-use Listeners retain themselves ;)
mySignal.once {
  println("boop")
}
```

&nbsp;
