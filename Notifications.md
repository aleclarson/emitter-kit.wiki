
### **Notification**

**NOTE:** This API is only valid for Swift 2 and under.

`Notification` wraps around `NSNotification` to provide backwards-compatibility with Apple's frameworks (e.g. `UIKeyboardWillShowNotification`) and third party frameworks.

Use it to create `NotificationListener`s that will remove themselves when deallocated.
Now, you no longer have to call `removeObserver()` in your deinit phase!

```Swift
// Feel free to create `Notification` objects on-the-fly.
// Only store them in a variable if you plan to call more than one method.
Notification(UIKeyboardWillShowNotification).once { data in
  println("keyboard showing. data: \(data)")
}

// Remember, you need to retain a `NotificationListener` if it's created with the `on` method.
listeners += Notification(UIApplicationWillResignActiveNotification).on { data in
  println("leaving application. data: \(data)")
}
```

&nbsp;