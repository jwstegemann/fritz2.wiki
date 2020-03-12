Writing a Single Page Application (SPA), you might need a way to render a certain view depending on url-parameters. This is called routing. Therefore fritz2 uses url-hashes which started with a `#` instead of a `?`. Url-parameters (`?`) getting handled by the server and url-hashes (`#`) instead getting handled by the browser.

Fritz2 offers a general mechanism for using client-site routing in your SPA. Therefore it has a class called `Router` wich register itself on the needed dom-events for listening on hash changes. But a `Router` needs also a `Route` wich is an interface and when using it you must implement the following:
```kotlin
interface Route<T> {

    val default: T

    fun unmarshal(hash: String): T

    fun marshal(route: T): String
}
```
A `Route` have always a default route to start with. Then it needs a way to unmarshal and marshal a url-hash string to the kotlin data class and vice versa.

To make it more easier to use this mechanism we already have implemented to ways of handling routing for you. You can actual choose between:
* `StringRoute` uses the url-hash how it is.
* `MapRoute` marshals and unmarshals the url-hash to `Map<String,String>` where `&` is the separator between the entries.

If no one of these two fits your needs you are free to implement your own `Route` for your own data type instead.

When you want to use a `Router` in your app then you only must do the following:

For a `StringRoute`:
```kotlin
val router = router("welcome")

html {
  section {
    router.routes.map { site ->
      when(site) {
          "welcome" -> div { +"Welcome" }
          "pageA" -> div { +"Page A" }
          "pageB" -> div { +"Page B" }
          else -> div { +"not found" }
      }
    }.bind()
  }
}       
```

For a `MapRoute`:
```kotlin
val router = router(mapOf("page", "welcome"))

html {
  section {
    router.select("page") {
      val (name, rest) = it
      when(name) {
          "welcome" -> div { +"Welcome" }
          "pageA" -> div { +"Page A" }
          "pageB" -> div { +"Page B" }
          else -> div { +"not found" }
      }
    }.bind()
  }
}       
```
For a router wich uses a `MapRoute` it gives an extra `select` method which extract the values to the given key (here `"page"`) and needs a function for mapping the value. Therefore it gives you a `Pair` of the actual value and the complete `Map` for deciding what to do.

If you want to use your own special `Route` instead, you can do the following:
```kotlin
class SetRoute(override val default: Set<String>) : Route<Set<String>> {
  override fun unmarshal(hash: String): Set<String> {
      TODO("Not yet implemented")
  }

  override fun marshal(route: Set<String>): String {
      TODO("Not yet implemented")
  }
}

val router = router(SetRoute(setOf("welcome")))

html {
  section {
    router.routes.map { set ->
      TODO("Not yet implemented")
    }.bind()
  }
}  
```
So you have all possibilities in fritz2 to get your routing done.

If you want to change your current route when an event is fired you can do this by calling `navTo`. 
Like its done here:
```
button {
    +"Navigate to Page A"
    router.navTo <= clicks.map { mapOf("page" to "pageA") }
}
```
Also you can set the url-hash on an initial page request, then this route is used.

For example: `https://mysite.com/myapp#page=welcome`
