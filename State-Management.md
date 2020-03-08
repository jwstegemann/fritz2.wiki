Building your `Store`, you can add `Handler`s to respond to actions and adjust your model accordingly:

```kotlin
val store = RootStore<String>("") {
    val append = handle { model: String, action: String ->
        "$model$action"
    }
}
```
Whenever a `String` is send to this `Handler` it updates the model by append the text to it's actual model.

Since everything in fritz2 is reactive, you won't call the handle actively most of the time but connect a `Flow` of actions to it:

```kotlin
val stringsToAppend: Flow<String> = ... //we will see, where you get this stream from later on.
store.append <= stringsToAppend
``` 

Each `Store` inherits a `Handler` called `update` accepting the same type as the `Store` as it`s action. It just updates the `Store`'s valued to the new value it receives. You can use this handle to conveniently implement _two-way-databinding_ by using the `changes` event-flow of an `input`-`Tag` for example:

```kotlin
val store = RootStore<String>("")

val myComponent = html {
    input {
        value = store.data
        store.update = changes
    }
}
```

`changes` is a flow of `String` created by listening to the `Change`-Event of the underlying input-element. Whenever this event is raised, a new value appears on the `Flow` and is processed by the `update`-Handler of the `Store` to update the model. The new value is offered on the `data`-`Flow`. 