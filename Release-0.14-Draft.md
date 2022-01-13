## Breaking Changes

### PR #544: Rework RenderContext
- ``RenderContext`` now is an Interface offering all functions to render things (dynamic and static)
- A ``Tag`` is an implementation of this interface (adding everything to handle a DOM-element)
- ``TagContext`` has been removed
- ``render*``-methods now *by default* add a new ``Div``-Tag into the DOM, which acts as the mountpoint. Those ``div``s get a marker attribute ``data-mount-point`` and the static default class ``mount-point`` which simply sets the ``display: contents`` rule in order to hide this element from the visual rendering:
    ```kotlin
    data.render {
        // render something
    }
    ```
    will result in the following HTML structure:
    ```html
    <div class="mount-point" data-mount-point=""
        <!-- your dynamic content -->
    </div>
    ```
- the ``render*``-methods of ``RenderContext`` now offers a new parameter ``into``, which could be used to bypass the creation of a default parent ``Div``-tag as described just above. Whenever there is already exist some element, which could and should be used as mountpoint, then simply pass its ``Tag<HTMLElement>`` as ``into`` parameter. As rule of thumb: Just pass ``this``, as the call to ``render`` should almost always appear directly below the desired parent element:
    ```kotlin
    ul { // this == Tag<Ul>
        items.data.render(into = this) {
        //                ^^^^^^^^^^^
        //                pass the parent tag to use it as mount-point
            li { +it }
        }
    }
    ```
    This results in the following DOM:
    ```
    <ul data-mount-point=""> // no more CSS-class, as the tag *should* appear on screen in most cases
        <li>...</li>
        ...
        <li>...</li>
    </ul>
    ```
    But beware that the mount-point *controls* its siblings, so that all other static content will be removed entirely by every update of the flow! So never apply the ``into = this`` pattern if multiple different flows should be rendered below such a parent or a mixture of dynamic and static content.
- instead of ``asText`` use ``renderText``. It will create a ``Span``-Tag as parent element and renders the text as text-node beneath
- analogous to the ``render*``-methods of ``RenderContext`` the former also accept the ``into = this`` parameter idiom, which renders the text directly as text-node into the parent provided, so no ``<span>`` is created anymore.

### PR #559: Apply KSP as substitute for KAPT for automatic lenses generation

Lenses are still automatically created by the `@Lenses` annotation for *data class*es. So the creational aspect has not really changed, besides one has to declare a companion object (even though it might be left empty!) and the new processor now supports *generic* data classes as a new feature!

But the API for accessing a lens has changed:
- there is no more `L`-object holding all lenses for all domain types anymore
- the lens is now created by a factory function instead by a property

For accessing a lens, consider the following example:
```kotlin
// somewhere in commonMain
@Lenses
data class Language(
    val name: String,
    val supportsFP: Boolean
) {
    companion object // important to declare - KSP can't create this afterwards!
}

// accessing code - could also be in jsMain
val language = storeOf(Language("Kotlin", true))
// old: val name = kotlin.sub(L.Language.name)
val name = language.sub(Language.name())
```
The lenses are created as extension functions of the companion object, so there is no more need for a dedicated object! We believe this is much more comfortable to work with, as the domain type is already present in places where one requires a lens and therefore an easy to grasp concept.

(The `L`-object was not really complex too, but it appears to new users a little bit of "magical" and also the name was kinda artificial)

To get the lens, just call a function named exactly like the corresponding property!

This aspect also defines one restriction upon the design of a custom implemented companion object: You are not allowed to implement such a function yourself! The name is required by the processor and defiance will lead to an expressive compilation error.

#### Migration guide

##### Tweak buildfile

The following changes must be applied to the `build.gradle.kts`
```kotlin
plugins {
    // Kotlin 1.6.x version!
    kotlin("multiplatform") version "1.6.10"
    // Add KSP support
    id("com.google.devtools.ksp") version "1.6.10-1.0.2"
    // Remove fritz2-plugin!
}

// somewhere down add further settings for KSP support:
dependencies {
    add("kspMetadata", "dev.fritz2:lenses-annotation-processor:$fritz2Version")
}
kotlin.sourceSets.commonMain { kotlin.srcDir("build/generated/ksp/commonMain/kotlin") }
tasks.withType<org.jetbrains.kotlin.gradle.dsl.KotlinCompile<*>>().all {
    if (name != "kspKotlinMetadata") dependsOn("kspKotlinMetadata")
}
// needed to work on Apple Silicon. Should be fixed by 1.6.20 (https://youtrack.jetbrains.com/issue/KT-49109#focus=Comments-27-5259190.0-0)
rootProject.plugins.withType<org.jetbrains.kotlin.gradle.targets.js.nodejs.NodeJsRootPlugin> {
    rootProject.the<org.jetbrains.kotlin.gradle.targets.js.nodejs.NodeJsRootExtension>().nodeVersion = "16.0.0"
}
```

##### Code Migration
Migrating the code can be done quite easily and reliable with simple regular expression based "search-and-replace":

- remove all imports of the `L`-object:
  - search: ``^import .*\.L$``
  - replace: by nothing
- change invocation of the lens:
  - search: ``L\.([\w\.]+)`` (with activated case sensitivity!)
  - replace: ``$1\(\)``

There is one known error-prone trap: If you have some generic class inside your code, that consists or ends of a big "L", this will be mistakenly removed if used as receiver:
```kotlin
class Foo<L> {
    fun L.doSomething() = ... // The regexp will mistakenly change this line too!
}
```

It might be possible that there are more false positives. So watch out for compiler errors after applying those regexps.

#### Further Cross-functional Constraints

- fritz2 requires now Kotlin 1.6.10 in order to run
- fritz2 now again supports all Java versions (up to 17 right now)

For more information about the motivation to switch to KSP, have a look at the PR #559!

### PR #543: Router is now a Store
Internally a `Router` is now a `Store`. Therefore, you can now use everything what a `Store` offers and create your own `Handler`s at your specific `Router` instance (compared to `RootStore`):

```kotlin
object MyRouter : MapRouter(mapOf("page" to "overview")) {

    val overview = handle {
        it + ("page" to "overview")
    }

    val details = handle<String> { route, id ->
        route + mapOf("page" to "details", "detailsId" to id)
    }
}


// navigate to overview page
clicks handledBy MyRouter.overview
// navigate to details page with detailsId=12
clicks.map { "12" } handledBy MyRouter.details
```


### Smaller API breaking changes
- PR #560: Removed deprecated uniqueId() function → use Id.next() instead

## New Features

### PR #556: Improve Shortcut Handling of KeyboardEvents
This PR improves the handling of shortcuts when dealing with `KeyboardEvent`s:
* remove `Key`-class
* add improved `Key`-class named `Shortcut` based upon a new concept of `Modifier`-interface, which enables constructing nice shortcuts like "Strg + K" or "Shift + Alt + F" or alike.
* add improved `Keys`-object with predefined common keys like `Tab`, `Enter` but also the modifier keys like `Alt`, `Shift`, `Meta` and `Control`
* mark the special interest functions `key()` as _deprecated_ in favor of relying on standard flow functions like `filter` or `map`.

The new shortcut API allows easily defining combinations of shortcuts with modifier shortcuts, constructing those from a `KeyboardEvent` and prevents meaningless combinations of different shortcuts:

```kotlin
// constructing a shortcut by hand
Shortcut("K") 
// -> Shortcut(key = "K", ctrl = false, alt = false, shift = false, meta = false)

// or use factory function:
shortcutOf("K")

// set modifier states, need to use constructor:
Shortcut("K", ctrl = true) // Shortcut(key= "K", ctrl = true, alt = false, shift = false, meta = false)

// constructing a shortcut from a KeyboardEvent
div {
    keydowns.map { shortcutOf(it) } handledBy { /* use shortcut-object for further processing */ }
    //                        ^^
    //                        use KeyboardEvent to construct a Shortycut-object with all potentially 
    //                        modifier key states reflected!
}

// using predefined shortcuts from Keys object
Keys.Enter // named-key for the enter key stroke, is a `Shortcut`
Keys.Alt // `ModifierShortcut` -> needs to be combined with a "real" shortcut in order to use it for further processing
// the same but more cumbersome and open to typos
Shortcut("Enter")
// not the same (!)
Shortcut("Alt") // -> Shortcut(key= "Alt", ..., alt = false)
Keys.Alt // -> ModifierKey-object with alt = true property!

// constructing a shortcut with some modifier shortcuts
Shortcut("K") + Keys.Control
// same result, but much more readable the other way round:
Keys.Control + "K"

// defining some common combination:
val searchKey = Keys.Control + Keys.Shift + "F"
//              ^^^^^^^^^^^^
//              You can start with a modifier shortcut!
//              Appending a String to an ModifierKey will finally lead to a `Shortcut`

val tabbing = setOf(Keys.Tab, Keys.Shift + Keys.Tab)

// API prevents accidently usage: WON'T COMPILE!
Shortcut("F") + Shortcut("P") // cannot combine real shortcuts!

// Shortcut is a data class → equality is total:
Keys.Control + Keys.Shift + "K" == Shortcut("K", shift = true, ctrl= true, alt = false, meta = false)
// But
Keys.Control + Keys.Shift + "K" == Shortcut("K", shift = false, ctrl= true, alt = false, meta = false)
//             ^^^^^^^^^^                        ^^^^^^^^^^^^^
//                 +-----------------------------------+

// case sensitive too:
shortcutOf("k") != shortcutOf("K")
// → has further impatcs, see next section!
```

Be aware of the fact, that the `key`-property is taken from the event as it is. This is important for all *upper case* keys: The browser will always send an event with `shift`-property set to `true`! So in order to match it, you must construct the matching shortcut with `Shift`-Modifier:
```kotlin
// Goal: Match upper case "K" (or to be more precise: "Shift + K")
keydowns.events.filter { shortcutOf(it) == shortcutOf("K") } handledBy { /* ... */ }
//                       ^^^^^^^^^^^^^^    ^^^^^^^^^^^^^^^
//                       |                 Shortcut(key = "K", shift = false, ...)
//                       |                                     ^^^^^^^^^^^^
//                       |                                 +-> will never match the event based shortcut!
//                       |                                 |   the modifier for shift needs to be added!
//                       Shortcut("K", shift = true, ...)--+
//                       upper case "K" is (almost) always send with enabled shift modifier!

// working example
keydowns.events.filter { shortcutOf(it) == Keys.Shift + "K" } handledBy { /* ... */ }
```

As most of the time you will use keys within the handling of some `KeyboardEvent`, there are some common pattern relying on the standard `Flow` functions like `filter`, `map` or `mapNotNull` to apply:
```kotlin
// all examples are located within some Tag<*> or WithDomNode<*>

// Pattern #1: Only execute something for some specific shortcut:
keydowns.events.filter { shortcutOf(it) == Keys.Shift + "K"}.map { /* further processing if needed */ } handledBy { /* ... */ }

// Pattern #2: Handle a group of shortcuts with similar tasks (navigation for example)
keydowns.events.mapNotNull{ event -> // better name "it" in order to reuse it
    when (shortcutOf(event)) {
        Keys.ArrowDown -> // create / modify something to be handled
        Keys.ArrowUp -> // 
        Keys.Home -> // 
        Keys.End -> // 
        else -> null // all other key presses should be ignored, so return null to stop flow processing!
    }.also { if(it != null) event.preventDefault() // page itself should not scroll up or down! }
    //          ^^^^^^^^^^
    //          only if some shortcut was matched!
} handledBy { /* ... */ }
```

(The final result is based upon the PR #565 too)

### PR #558: Add Middleware support to html API + pre-build stateless Authentication middleware

In the fritz2 `http` API you can now add `Middleware`s which have the following definition:
```kotlin
interface Middleware {
    suspend fun enrichRequest(request: Request): Request
    suspend fun handleResponse(response: Response): Response
}
```
You can add an `Middleware` to all your http calls by using the new `use(middleware: Middleware)` function.
```kotlin
val logging = object : Middleware {
    override suspend fun enrichRequest(request: Request): Request {
        console.log("doing request: $request")
        return request
    }

    override suspend fun handleResponse(response: Response): Response {
        console.log("getting response: $response")
        return response
    }
}

val myAPI = http("/myAPI").use(logging)
...
```

You can add multiple `Middleware`s in one row by `.use(mw1, mw2, mw3)`. The `enrichRequest` functions will be called from left to right (mw1,mw2,mw3), the `handleResponse` functions back from right to left (mw3, mw2, mw1). You can stop the processing of a `Response` by `Middleware`s further down the chain by `return response.stopPropagation()`.

Also we build a pre-implemented `Authentication` middleware to enrich all request with authentication information and handle bad authentication responses in general.
```kotlin
abstract class Authentication<P> : Middleware {

    // list of status codes forcing authentication
    open val statusCodesEnforcingAuthentication: List<Int> = listOf(401, 403)

    // add your authentication information to all your request (e.g. append header value) 
    abstract fun addAuthentication(request: Request, principal: P?): Request

    // start your authentication process (e.g. open up a login modal)
    abstract fun authenticate()

    // manually start your authentication process before response with forcing status code returns
    fun start()
    
    // complete the authentication process by setting a new principal
    fun complete(principal: P)
    
    // clear current authentication information (principal)
    fun clear()

    val authenticated: Flow<Boolean>
   
    val principal: Flow<P?>
}
```

### PR #544: Rework RenderContext
The nearest ``MountPoint`` now is available on scope when rendering (some convenience methods to access it). The former allows the registration of lifecycle-handlers after mounting and before unmounting a Tag from the DOM:
```kotlin
div {
    afterMount(someOptionalPayload) { tag, payload ->
        //do something here
    }

    beforeUnmount(someOptionalPayload) { tag, payload ->
        //do something here
    }   
}
```

This new feature is used for the transition support (see next item).

### PR #545: Transitions (css-animations on DOM manipulation)
This PR adds transition-support to fritz2.

You now can define a css-transition by the css classes describing the transition itself as well as the start- and endpoint like

```kotlin
val fade = Transition(
    enter = "transition-all duration-1000", 
    enterStart = "opacity-0",
    enterEnd = "opacity-100",
    leave = "transition-all ease-out duration-1000",
    leaveStart = "opacity-100",
    leaveEnd = "opacity-0"
)
```

and apply it to a tag:

```kotlin {
div {
    inlineStyle("margin-top: 10px; width: 200px; height: 200px; background-color: red;").   
    transition(fade)
}
```

**Recommendation:** Do not apply transitions to tags that are also styled dynamically (`Flow` based)! This might lead to race conditions and therefore unwanted visual effects.

## Improvements
- PR #564: Provide annex context for creating elements as direct sibling of a tag

## Fixed Bugs
- PR #557: Removed touchends-event scrolling from appFrame component
- PR #546: Use a SharedFlow for Web Component attribute changes (Many thanks to @tradeJmark for his great work!)