This design guide should give advice and good rationals and examples when creating a new component, that should fit into the fritz2 component space. Every single rule or advice is given as one unique numbered item. If a component complies to all items, it will offer a very good usable API, that will work well together with all fritz2's core components and all other components compliant to those rules. 

All items result from deep thoughts and lessons learned from the core team of fritz2 and are applied to all built-in components of fritz2. They are carefully crafted in order to examine all different aspects of component design, from technical source code organisation, to core functionalities towards visual appearance by styling and theming topics.

In order to enable you to communicate with the number of an item, those will remain *stable*!

- [100: Coding structure](#100-coding-structure)
  - [Item 101: Choose right Package](#item-101-choose-right-package)
  - [Item 102: Create at least one Factory Function](#item-102-create-at-least-one-factory-function)
  - [Item 103: Create at least one Component Class](#item-103-create-at-least-one-component-class)
  - [Item 104: Provide API documentation](#item-104-provide-api-documentation)
- [200: Factory Functions](#200-factory-functions)
  - [Item 201: Do not use an HTML Tag Name](#item-201-do-not-use-an-html-tag-name)
  - [Item 202: Choose return Type appropriately](#item-202-choose-return-type-appropriately)
  - [Item 203: Add additional Parameters between first and second Standard Parameter](#item-203-add-additional-parameters-between-first-and-second-standard-parameter)
  - [Item 204: Use Standard Naming Conventions for additional Parameters](#item-204-use-standard-naming-conventions-for-additional-parameters)
  - [Item 205: Offer a Store for automatic State Handling](#item-205-offer-a-store-for-automatic-state-handling)
  - [Item 206: Add mandatory parameters to Factory Function](#item-206-add-mandatory-parameters-to-factory-function)
  - [Item 207: Respect additional Parameter Sequence](#item-207-respect-additional-parameter-sequence)
  - [Item 208: Consider the Store's Id as Default Value for Id Parameter](#item-208-consider-the-stores-id-as-default-value-for-id-parameter)
- [300: Component Classes](#300-component-classes)
  - [Item 301: Use the base Types for Components](#item-301-use-the-base-types-for-components)
  - [Item 302: Try to make a Component Class open for Extension](#item-302-try-to-make-a-component-class-open-for-extension)
  - [Item 303: Pass additional Parameters into Constructor](#item-303-pass-additional-parameters-into-constructor)
  - [Item 304: Consider to separate Configuration from Rendering](#item-304-consider-to-separate-configuration-from-rendering)
- [400: Configuration DSL](#400-configuration-dsl)
  - [Item 401: Choose correct Syntax for Properties](#item-401-choose-correct-syntax-for-properties)
  - [Item 402: Avoid to expose public Vars](#item-402-avoid-to-expose-public-vars)
  - [Item 403: Use basic Helper Types for Configuration](#item-403-use-basic-helper-types-for-configuration)
  - [Item 404: Hide Enums in Configuration DSL](#item-404-hide-enums-in-configuration-dsl)
  - [Item 405: Use built-in Mixins wherever possible](#item-405-use-built-in-mixins-wherever-possible)
  - [Item 406: Consider to create custom Mixins for shared Properties](#item-406-consider-to-create-custom-mixins-for-shared-properties)
  - [Item 407: Prefer static Properties over dynamic Properties](#item-407-prefer-static-properties-over-dynamic-properties)
  - [Item 408: Property Declarations must be commutative](#item-408-property-declarations-must-be-commutative)
  - [Item 409: Group related Properties into Sub Contexts](#item-409-group-related-properties-into-sub-contexts)
  - [Item 410: Comply to Naming Conventions](#item-410-comply-to-naming-conventions)
  - [Item 411: Always expose an explicit Event Context](#item-411-always-expose-an-explicit-event-context)
  - [Item 412: Use existing Mixin for exposing native Event Context](#item-412-use-existing-mixin-for-exposing-native-event-context)
  - [Item 413: Expose a custom Event Context for Domain specific Events](#item-413-expose-a-custom-event-context-for-domain-specific-events)
  - [Item 414: Never expose an internal Store](#item-414-never-expose-an-internal-store)
  - [Item 415: Consider to expose the wrapped HTML Element for thin Wrappers](#item-415-consider-to-expose-the-wrapped-html-element-for-thin-wrappers)
  - [Item 416: Never provide Parameters within Component's Main Context](#item-416-never-provide-parameters-within-components-main-context)
  - [Item 417: Try to mimic Tags when exposing some Custom Content](#item-417-try-to-mimic-tags-when-exposing-some-custom-content)

- [500: Styling and Theme Usage](#500-styling-and-theme-usage)
  - [Item 501: Strive to move Styling Facilities to the Theme](#item-501-strive-to-move-styling-facilities-to-the-theme)
  - [Item 502: Strive for consistent API within Components Styling Facilities](#item-502-strive-for-consistent-api-within-components-styling-facilities)

# 100: Coding structure

## Item 101: Choose right Package
Within fritz2 choose the package `dev.fritz2.components` for new components.
```kotlin
package dev.fritz2.components
```

- at least put the factory function into this package, so the client only needs to refer to this one package to use it.
- try to avoid putting too much into this base package!
- prefer to use sub-packages specific to a component's name:
    ```kotlin
    dev.fritz2.components/
    ├─ someComponent.kt
    ├─ .someConponent/
       ├─ component.kt
       ├─ otherRelatedStuff.kt

    ```
- put at least the component class into the specific sub-package!
- try to share component's code if reasonable by establishing a deeper package nesting: Have a look at the `form` package which offers a common base for `FormControl` and `FormGroup`

## Item 102: Create at least one Factory Function
- The factory function for a component *must* be an extension function of `RenderContext` interface!
- It should at least offer the following parameters strictly following the seqeunce and default values:
    ```kotlin
    package dev.fritz2.components

    fun RenderContext.genericThing(
        styling: BasicParams.() -> Unit = {},
        // additional arguments are placed here, e.g. stores, lists of items, ...
        baseClass: StyleClass? = StyleClass.None,
        id: String? = null,
        prefix: String = "genericThing",
        build: GenericThingComponent.() -> Unit = {}
    ) : Tag // specific type like `Div`, `P` or alike
    ```
- it should be part of the main component's package `dev.fritz2.components`
- respect the details in section [200: Factory Functions](#200-factory-functions).

## Item 103: Create at least one Component Class
- create a sub-package with the name of the factory function as package name:
    ```kotlin
    // file for corresponding component class
    package dev.fritz2.components.genericThing
    //                            ^^^^^^^^^^^^
    //                            use name of the (main) factory function

    open class GenericThingComponent() : ParentInterface {
    }
    ```
    Remember the factory function is:
    ```kotlin
    package dev.fritz2.components
    fun RenderContext.genericThing(
    )
    ```
- the name should follow this pattern: `FactoryFunctionComponent` so name of the factory function as PascalCase followed be Component suffix. Remember the `build` parameter of the factory function, which uses this as receiver!
- respect the details in section [300: Component Classes](#300-component-classes)

## Item 104: Provide API documentation
A component should comply to the API documentation standards of fritz2 in general:
- use [KDoc](https://kotlinlang.org/docs/kotlin-doc.html) and its markup
- document at least all public, none trivial code components (classes, functions, methods, fields)

Apply the following special requirements for components:
- write a rather small documentation with a common usage example at the factory function in order to enable the user to get started (like the first usage section within the KitchenSink demos!). Add a ``@see`` targeting the corresponding component class
- write a full and exhaustive documentation with edge case examples and so on at the component class.

This way the user gets basic knowledge about a component by just hovering the factory function within the IDE (so no navigation action is needed at first sight!). For deeper knowledge he must then follow the `@see` links, which is totally acceptable.

# 200: Factory Functions

## Item 201: Do not use an HTML Tag Name
Avoid to choose a name for a factory function that collides with HTML default elements:
- bad: `input`
- good: `inputField`

## Item 202: Choose return Type appropriately
- explain sense / importance of return value
- see issue #378

## Item 203: Add additional Parameters between first and second Standard Parameter
If a component needs additional parameters, always insert them between the first parameter (`styling`) and the second standard parameter (`baseClass`). This fosters a consistent API usage throughout the whole framework and supports clients to memoize the sequence.

Example:
```kotlin
fun <T> RenderContext.selectField(
    styling: BasicParams.() -> Unit = {},
    // additional parameters starts here
    items: List<T>,
    value: Store<T>? = null,
    // and ends here; no other than the standard parameters might follow!
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "selectField",
    build: SelectFieldComponent<T>.() -> Unit,
) {
    // ...
}
```

## Item 204: Use Standard Naming Conventions for additional Parameters
- `value` or `values` for central state store or initial value. Examples are [Checkbox](https://components.fritz2.dev/#Checkbox) or [CheckboxGroup](https://components.fritz2.dev/#Checkbox) or [Slider](https://components.fritz2.dev/#Slider) for both variants.
- `items` for a list of items, the user will have to choose from. Examples are [RadioGroup](https://components.fritz2.dev/#RadioGroup) for a static list and [TypeAhead](https://components.fritz2.dev/#TypeAhead) for a `Flow` based list.
- use domain specific names, if those fit best. Example is `rows` (instead of `values`) of [DataTable](https://components.fritz2.dev/#DataTable) component.

## Item 205: Offer a Store for automatic State Handling
- If a component depends on external state, like an innitial value and the final result value, consider to offer a `Store<T>` as optional or even mandatory parameter. 
- Choose an appropriate type for `T`; prefer a standard type over some custom type.
- You could also let `T` remain generic if this fits best! (Example: [SelectField](https://components.fritz2.dev/#SelectField))
- Offer even more than one store, if this is reasonable! (Example: separate selection store of [DataTable](https://components.fritz2.dev/#DataTable))

Example
```kotlin
val userNameStore = storeOf("admin") // initial value of store will be used to show initial data
                                     // But also later changes are automatically reflected by the InputField!
inputField(value = userNameStore) {
    //             ^^^^^^^^^^^^^^
    //             the InputField will write user input back into the store automtically
    placeholder("Enter text")
}
```

## Item 206: Add mandatory parameters to Factory Function
If a component could not work properly without some external data / configuration, add a mandatory parameter into the parameter list of the factories of your component!

Example: A [SelectField](https://components.fritz2.dev/#SelectField) could not work without a list of items to choose from. So it requires this as parameter:
```kotlin
fun <T> RenderContext.selectField(
    styling: BasicParams.() -> Unit = {},
    items: List<T>, // mandatory parameter!
    value: Store<T>? = null,
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "selectField",
    build: SelectFieldComponent<T>.() -> Unit,
) {
    SelectFieldComponent(items, value).apply(build).render(this, styling, baseClass, id, prefix)
}
```

Do therefore not allow to set those within the component's configuration DSL:

Bad:
```kotlin
val someItems = listOf("Dos", "Donts")
selectField() {
    // Do NOT offer this
    items(someItems)
}
```

Good:
```kotlin
val someItems = listOf("Dos", "Donts")
selectField(items = someItems) {
}
```

## Item 207: Respect additional Parameter Sequence
Additonal parameters should follow this ruleset:
1. mandatory parameters
2. optional parameters

## Item 208: Consider the Store's Id as Default Value for Id Parameter
If the component accepts an optional store, consider to take its `id` property and pass it down to the component's `render` method. This way the client is not forced to pass an Id, but gains automatically functionality depending on the correct usage of an Id.

Of course the client must pass an Id into its `Store`, but for the common use case when working with sub-stores and `FormControl`s, this works out of the box:
```kotlin
@Lenses
data class Account(
    val username: String,
    val passphrase: String,
    val interests: List<String>,
    val confirmation: Boolean
)

val accountStore = object : RootStore<Account>(
    Account("", "", emptyList(), false),
    "Account" // Could be left out, sub-stores Ids would then start `.`
)

val nameStore = accountStore.sub(L.Account.username) // Id = Account.username
val passphraseStore = accountStore.sub(L.Account.passphrase) // Id = Account.passphrase
val interestStore = accountStore.sub(L.Account.interests) // Id = Account.interests
val confirmationStore = accountStore.sub(L.Account.confirmation) // // Id = Account.confirmation
```

Example: The `for` attribute of the `label` tag! Have a look at the wrapped factory methods of the [FormControl](https://components.fritz2.dev/#FormControl)-component: They passes down the Id, so the appropriate renderes can use them to set the *relation* between the label and its control:

```kotlin
open fun inputField(
    styling: BasicParams.() -> Unit = {},
    value: Store<String>? = null,
    baseClass: StyleClass = StyleClass.None,
    id: String? = value?.id, // take store's id as default if available
    prefix: String = ControlNames.inputField,
    build: InputFieldComponent.() -> Unit = {}
) {
    val validationMessagesBuilder = ValidationResult.builderOf(this, value)
    registerControl(
        id, // memorize the id for later usage
        ControlNames.inputField,
        {
            inputField(styling, value, baseClass, id, prefix) {
                //                                ^^
                //                                pass id into component, so the latter applies it to its relevant tag!
                size { this@FormControlComponent.sizeBuilder(this) }
                severity(validationMessagesBuilder().hasSeverity)
                build()
            }
        },
        { this.validationMessagesBuilder = validationMessagesBuilder }
    )
}
```

# 300: Component Classes

## Item 301: Use the base Types for Components
For a new component class always implement *exactly one* of the following component interfaces:
- `ManagedComponent<T>` for all components, that are rendered beneath a specific, universal DOM node. Examples are [Modals](https://components.fritz2.dev/#Modal) and [Toasts](https://components.fritz2.dev/#Toast). Both are not rendered at the place in DOM, where the component is declared, but beneath an app global DOM node, that manages their rendering and destruction.
- `Component<T>` for all other components. 

Both interfaces enforces the implementation of a `render` method, which should be used as central starting point within the component's whole rendering process. The generic type `T` designates the return type of those `render` methods. See [Item 202](#item-202-choose-return-type-appropriately) for details.

## Item 302: Try to make a Component Class open for Extension
Prefer to decalre a component class `open`, so a client can derive and extend the component. Remember to mark *relevant* properties either as `public` or at least `protected` in order to allow customizations.

A good example is the [FormControl]() component, which needs to be open in order to provide new component factory methods for custome forms:
```kotlin
// original class implementation -> class is `open`
open class FormControlComponent : Component<Unit>, FormProperties by FormMixin() {
    // ...
}

// new, custom FormControl
class ExtendedFormControlComponent : FormControlComponent() {
    // new factory methods can be placed here
}

// new factory function for the new component
fun RenderContext.extendedFormControl(
    styling: BasicParams.() -> Unit = {},
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "extendedFormControl",
    build: ExtendedFormControlComponent.() -> Unit = {}
) {
    val component = ExtendedFormControlComponent().apply(build)
    component.render(styling, baseClass, id, prefix, this)
} 
```

Another example is the [LinkButton]() component, which derives from `PushButtonComponent` class to reuse the whole button properties, but add the typical link properties `href` and `target`. It then overrides the `render` method to wrap the standard button rendering with an anchor:
```kotlin
open class LinkButtonComponent : PushButtonComponent() {
    // properties simplified
    val href: A.() -> Unit = {}
    val target: A.() -> Unit = {}

    override fun render(
        context: RenderContext,
        styling: BoxParams.() -> Unit,
        baseClass: StyleClass,
        id: String?,
        prefix: String
    ) {
        context.apply {
            a {
                this@LinkButtonComponent.href(this)
                this@LinkButtonComponent.target(this)
                // call parent implementation to render the standard button elements
                super.render(this, styling, baseClass, id, prefix)
            }
        }
    }
}
```

## Item 303: Pass additional Parameters into Constructor
If a component needs additional parameters (see [Item 203](#item-203-add-additional-parameters-between-first-and-second-standard-parameter)), always inject those into the constructor of the component class.

Example:
```kotlin
// provide ctor parameters
open class SelectFieldComponent<T>(protected val items: List<T>, protected val value: Store<T>? = null) : Component<Unit> {
}

fun <T> RenderContext.selectField(
    styling: BasicParams.() -> Unit = {},
    items: List<T>, // additional parameter
    value: Store<T>? = null, // additional parameter
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "selectField",
    build: SelectFieldComponent<T>.() -> Unit,
) {
    SelectFieldComponent(items, value).apply(build).render(this, styling, baseClass, id, prefix)
    //                   ^^^^^^^^^^^^                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    //                   pass them here                    respect base interfaces, so no possibilty to inject them here!
}
```

Remember to respect [Item 301](#item-301-use-the-base-types-for-components), so there is no possibility to pass them directly into the `render` method!

## Item 304: Consider to separate Configuration from Rendering
If a component gets too large with lots of different features and configuration options, consider to separate the configuration context from the rendering core functionality.

This can be achieved by a simple pattern, that uses delegation:
```kotlin
// define at least one interface for the configuration aspects
// (all stuff that can be configured within the DSL!)
interface MyComponentContext {
    val propertyA: ComponentProperty<String>
    val propertyB: ComponentProperty<Int>
    // the configuration can be splitted even more in sub contexts!
    val MySpecialSubContext: ComponentProperty<MySpecialSubContext>
}

class MyComponentContextMixin : MyComponentContext {
    // implement all
}

class MyComponent : Component<Div>, MyComponentContext by MyComponentContextMixin() {
//                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                                  implement and delegate!
//                                  no configuration code remains, only rendering stuff!

    // ... and so on
}

// factory function can remain without changes:
fun RenderContext.myComponent(
    styling: BasicParams.() -> Unit = {},
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "dropdown",
    build: MyComponent.() -> Unit, // could also be changed to `MyComponentContext`
) {
    MyComponent().apply(build).render(this, styling, baseClass, id, prefix)
}
```

As example you might take a look at the [DataTable](https://components.fritz2.dev/#DataTable) component.

# 400: Configuration DSL

## Item 401: Choose correct Syntax for Properties
There are two flavours of *syntax* available within the component configuration DSLs:
```kotlin
myComponent { // start of configuration DSL
    // context free values
    enabled(true)
    label("foo")

    // context based values
    size { small } // context is `Sizes` type defined in `Theme`
    items { // context is `RenderContext`
        p { ... }
    }
}
```
- use *function* snytax for context free values
- use *function expression* syntax for context aware values

## Item 402: Avoid to expose public Vars
Configuration must be stored inside a component class during configuration process, that is within the declarative DSL based approach:
```kotlin
myComponent {
    someValue(value)
    someContextBasedValue { small }
}
```
To achieve this, the code relies on some combination of `var` and corresponding `fun`:
```kotlin
MyComponent {
    var someValueHolder: T
    fun someValue(value: T) {
        someValueHolder = value
    }
}
```
This is dangerous, as inside `fun someValue` there might exist additional logic, that could by bypassed by a client quite easily by accessing `someValueHolder` directly.

If there is no way to prevent the `var`, then make it `protected` (remember [Item 302](#item-302-try-to-make-a-component-class-open-for-extension)) or even `private`.

Prefer using built-in helper types for handling properties. See [Itemy 403](#item-403-use-basic-helper-types-for-configuration)

## Item 403: Use basic Helper Types for Configuration
Don't handle properties manually like this:
```kotlin
MyComponent {
    var someValueHolder: T
    fun someValue(value: T) {
        someValueHolder = value
    }
}
```
Prefer to use the fitting built-in type called `ComponentProperty`, which basically enforces the usage:
```kotlin
MyComponent {
    val someValue = ComponentProperty<T>(someInitialT)
}

// later in `render` the value is accessible by the same named attribute:
someValue.value
```

There are three types of such built-in helpers:
- `ComponentProperty<T>` for static values.
- `DynamicComponentProperty<T>` for dynamic `Flow<T>` based values. Static values are accepted and converted into a flow inside.
- `NullableDynamicComponentProperty<T>` like the former but for nullable `T`s.

## Item 404: Hide Enums in Configuration DSL
If a component requires context aware values (compare [Item 401](#item-401-choose-correct-syntax-for-properties)) often some kind of `enum` is used internally to model the possibilities:
```kotlin
MyComponent {
    enum class Importance { HIGH, MIDDLE, LOW }

    // Bad: 
    // - Client needs to know about enum
    // - Access looks kinda cumbersome
    // - Enum's naming conventions clash with fritz2's ones
    val importance = ComponentProperty(Importance.LOW)
}

// would result in such DSL usage:
myComponent {
    importance(Importance.HIGH) // looks ugly, repetitive naming, client needs to know `Importance` type!
}
```
The DSL API should look like this instead:
```kotlin
myComponent {
    importance { high }
}
```
In order to achieve this, add a wrapping type for the enum so each enum value is exposed as property of some `object`:
```kotlin
MyComponent {
    enum class Importance { HIGH, MIDDLE, LOW }

    // wrap each single value to a property of an object
    object ImportanceContext {
        val high = Importance.HIGH
        val middle = Importance.MIDDLE
        val low = Importance.LOW
    }

    // use this wrapping object as receiver for a functional expression
    val importance = ComponentProperty(ImportanceContext.() -> Importance)
}
```
**Remark**: It is still possible for a client to provide an enum value; this can't be prohibited easily. But this is less likely the case, as the IDE will propose the object's properties first:
```kotlin
myComponent {
    importance { Importance.HIGH } // still possible and valid - but unlikely ;-)
}
```

## Item 405: Use built-in Mixins wherever possible
As many components share common behaviour and attributes, there exists some so called [mixins](https://en.wikipedia.org/wiki/Mixin) that can be used to add functionality without effort to a component. Their usage is also encouragaed as the API of the configuration DSL of all components sharing the same mixin code will be consistent and can be changed or enhanced at a central place. A client will have to write only the code within its rendering sections, where it uses those provided properties.

Two of such mixins have already been mentioned in [Item 301](#item-301-use-the-base-types-for-components): The base types for components.

Other built-in mixins are:
- `ElementProperties` with `ElementMixin`: This exposes the inner element of a component, if it is a thin wrapper. See [Item 415](#item-415-consider-to-expose-the-wrapped-html-element-for-thin-wrappers)
- `EventProperties` with `EventMixin`: This should be used to expose the native events of the underlying HTML element. This is often used together with the above mentioned `ElementMixin`. See [Item 412](#item-412-use-existing-mixin-for-exposing-native-event-context)
- `FormProperties` with `FormMixin`: Adds the fields `disabled` and `enabled` to a component. As the name suggests, best applied to all form components.
- `InputFormProperties` with `InputFormMixin`: Adds a `readonly` property to `FormProperties`; useful for some input alike controls like the [InputField](https://components.fritz2.dev/#InputField)
- `InputFieldProperties` with `InputFieldMixin`: Add properties `variant`, `size` and `placeholder`. Quite specific for [InputField](https://components.fritz2.dev/#InputField) controls.
- `SeverityProperties` with `SeverityMixin`: Adds a property `severity` to a component and a method `severityClassOf` that can be used within rendering code in order to dynamically apply the current severity class of a control in order to visualize a validation result. Have a look at [Alerts](https://components.fritz2.dev/#Alert) to gain knowledge about the four states and [FormControl](https://components.fritz2.dev/#FormControl) in order to see it in action.
- `CloseButtonProperty` with `CloseButtonMixin`: Adds some helpful features for all overlay components, that offer a close button. See [Modal](https://components.fritz2.dev/#Modal) for example.
- `OrientationContext`with `OrientationMixin`: Add a property for chosing the orientation of a component's context: `horizontal` or `vertical`. Lots of form controls use this like the [Slider](https://components.fritz2.dev/#Slider).

Such mixins are used like this:
```kotlin
open class MyComponent : Component<Unit>, InputFormProperties by InputFormMixin() {

    override fun render(/* params omitted */) {
        input {
            // from `FormProperties` inherited by `InputFormProperties`
            disabled(this@MyComponent.disabled.values)
            // from `InputFormProperties`
            readOnly(this@MyComponent.readonly.values)
    }
}
```
This would offer the following configuration DSL:
```kotlin
val toggle = storeOf(true)
// imagine some way to change the store → the component will dynamically change ist disabled state!
myComponent {
    disabled(toggle.data) // inject a Flow<Boolean>
    readonly(false) // pass a static value
}
```

## Item 406: Consider to create custom Mixins for shared Properties
If two or more components share some proteries, then consider to create a mixin for those. Such a mixin consists of an interface and one implementation class. The former should end with suffix `Properties`, the latter with suffix `Mixin`:
```kotlin
interface MyParamsAandBProperties {
    val a: ComponentProperty<Int>
    val b: ComponentProperty<String>
}

class MyParamsAandBMixin : MyParamsAandBProperties {
    override val a = ComponentProperty(0) // provide some default value or require passing in ctor
    override val b = ComponentProperty("")
}
```

This can then be applied like shown in [Item 405](#item-405-use-built-in-mixins-wherever-possible)

## Item 407: Prefer static Properties over dynamic Properties
In order to make a part of a component dynamic, there must be some kind of `Flow` passed into the component. This is the well known basic way, fritz2 realizes reactive behaviour. As this complicates the overall state managing within a component and will require more resources, prefer to stick to static values for offered properties. You should follow those decision thoughts:
- Is a property directly related to the core dynamic functionality of a component? (for example the `value` of an input, which might change from the outside, a validation message for a form, which is definitly dependent from the input, etc.)
- Is there a common use case, that some additional property will need to react to some external `Flow`? (Imagine the label of a [FormControl](https://components.fritz2.dev/#FormControl) that probably can change due to some former input of a user)

If those questions can be answered by *"yes"*, then enable the component to also accept a `Flow<T>` additionally to a static `T`. This will prohibit the complete re-rendering of the whole component and is therefore a good trade-off!

If the reaction to some flow is rather an edge case, then prefer to stick with a static property value! (As example think of the selection mode of a [DataTable](https://components.fritz2.dev/#DataTable): this will in general be a design decision and is not common to change based upon some application state!) A re-rendering of the component will be the consequence, but this will not happen for most cases. The easier internal rendering, code structure and the much lower memory footprint counts much more!

## Item 408: Property Declarations must be commutative
The configuration DSL should be commutative and not require a certain sequence!
```kotlin
// this declaration...
someComponent {
    a { ... }
    b { ... }
}
// ... should be equivalent to
someComponent {
    b { ... }
    a { ... }
}
```

For all independent properties this is no problem, but if two or more properties are dependent on each other, sequential coupling arises. There are two known variants of such a dependency:
- A.) Two properties hold the data, that the component should use
- B.) A pure *calculated* property depends on the value of two or more others

Examples for option (A) can be found in [FormControl](https://components.fritz2.dev/#FormControl) component: The validation messages can either be automatically taken from the store of a control or explicitly defined within the DSL of `FormControlComponent` class. As only one source can finally be taken as result, the choice taking must be deferred until all configuration is finished, so not the *first* apperance within the DSL wins, but a clear and deterministic (and of course documented!) sequence of choice can be applied:
```kotlin
// simplified example from FormControlComponent

// properties of FormControl
val validationMessage = ComponentProperty<() -> Flow<ComponentValidationMessage?>?> { null }
val validationMessages = ComponentProperty<() -> Flow<List<ComponentValidationMessage>>?> { null }
// store is property of emebedded control

class ValidationResult(val messages: Flow<List<ComponentValidationMessage>>?) {
    companion object {
        fun <T> builderOf(formControl: FormControlComponent, store: Store<T>? = null): () -> ValidationResult = {
            //                                                                         ^^^^^^^^^^^^^^^^^^^^^^^
            //                                                                         create a closure, so execution 
            //                                                                         is deferred!
            ValidationResult(
                // at first try to grab a single explicit defined message form `validationMessage` property
                (formControl.validationMessage.value()?.map { if (it == null) emptyList() else listOf(it) }
                    // if first is null, try at second to grab multiple explicit defined 
                    // messages form `validationMessages` property
                    ?: formControl.validationMessages.value()) 
                    // if this is also null, use the messages from the store of a control
                    ?: store?.validationMessages())
        }
    }
}
```

Example (B) can be found within the [DataTable](https://components.fritz2.dev/#DataTable) component. The selection mode is dependent either on the `single` or `multi` sub-contexts. The choice is based upon the determined semantic to always prefer the `SelectionMode.Single`, no matter if both properties are provided:

```kotlin
class SelectionContext<T, I> {
    // sub contexts `Single` and `Multi` omitted

    internal var single: Single<T>? = null
    fun single(value: Single<T>.() -> Unit) {
        single = Single<T>().apply(value)
    }

    internal var multi: Multi<T>? = null
    fun multi(value: Multi<T>.() -> Unit) {
        multi = Multi<T>().apply(value)
    }

    // purely calculated property: Must be deferred until first access,
    // so all configuration has been done and can be considered
    val selectionMode by lazy {
        when {
            // `single` context always beats `multi`!
            // it does not matter, if a client would provide both
            // and the sequence does not matter either!
            single != null -> {
                SelectionMode.Single
            }
            multi != null -> {
                SelectionMode.Multi
            }
            else -> {
                SelectionMode.None
            }
        }
    }
}

// example configurations:
selection {
    multi { /* ... */ }
    single { /* ... */ }
}

selection {
    single { /* ... */ }
    multi { /* ... */ }
}

// resultselectionMode == SelectionMode.Single in both cases!
```

## Item 409: Group related Properties into Sub Contexts
If a component has many properties, try to group those into related sub contexts. This avoids lots of *prefixes* that otherwise would be used for semantic grouping and offers a far better user experience:
```kotlin
myComponent {
    // Bad: grouping by name prefix
    headerStyling { ... }
    headerContent { ... }
    headerSpacing { ... }
    footerStyling { ... }
    footerContent { ... }
    footerSpacing { ... }

    // Good: grouping by sub context
    header {
        styling { ... }
        content { ... }
        spacing { ... }
    }
    footer {
        styling { ... }
        content { ... }
        spacing { ... }
    }
}
```
Have a look at [DataTable](https://components.fritz2.dev/#DataTable) and its sub-contexts like `columns` for all column related configuration and `selection` for all stuff related to selecting an item.

## Item 410: Comply to Naming Conventions
Try to respect the following established naming conventions, so that the configuration DSL of different components appears consistent and are easier to learn.

- Styling:
  - `color`
  - `variant`
  - `size`
  - `spacing`
  - `placement` - also as  suffix `{property}Placement` like `iconPlacement`
  - `orientation` (by `OrientationProperty` and `OrientationMixin` see [Item 405](#item-405-use-built-in-mixins-wherever-possible))
  - `icon`
  - use `Style` suffix for sub-components stylings and unspecific styling properties: `{property}Style` like `labelStyle`, `checkedStyle`
  - prefer active participle like `resizing` instead ``resizeBehavior``; try to avoid suffix `Behaviour` for styling aspects!
- Structure:
  - `header`
  - `footer`
  - `content`
  - `items`
  - `has{Foo}` as prefix for boolean otpional sub-components like `hasCloseButton` or `hasArrow`
    - analogous ``is{Foo}``
    - use a noun after ``has`` and ``is``!
    - but prefer participles over prefixes; `enabled` over `isEnabled`
  - Have a look at the following examples from built-in components:
  ```
  stackUp {
      reversed(true)
  }
  pushButton {
      loading(flowOfLoadingState)
  }
  modal {
      hasCloseButton(false)
  }
  popover {
      hasArrow(false)
  }
  ```
- prefer `text` over `label`. Use the latter only for form labeling (often as real HTML label)
    - use `text` also as suffix like for `helperText`
    - consider `message` for highly flow based texts; also as suffix like `errorMessage`
- Uncategorized:
  - `trigger`
  - `required`
  - `disabled` - provide always `enabled` too (by `FormProperties` with `FormMixin` see [Item 405](#item-405-use-built-in-mixins-wherever-possible))
  - `selected` - also as prefix like `selectedRow` or `selectedRows`
- prefer a domain specific name if that fits best! Often this is the case for the specific functionality a component offers for example `columns` or `header` of [DataTable](https://components.fritz2.dev/#DataTable)

## Item 411: Always expose an explicit Event Context
If inteactivity is *essential* for a component - like for all forms for example - offer an explicit ``events`` context within the DSL of a component:
```kotlin
pushButton {
    // offer a specific context for event handling!
    events {
        clicks handledBy ...
    }
}
```

## Item 412: Use existing Mixin for exposing native Event Context
If a component acts more or less like a wrapper of a native HTML element, then it make sense not to reinvent the wheel, but to simply expose the native events. With resepct to [Item 411](#item-411-always-expose-an-explicit-event-context) there should be a separate context for those events. For this situation there is the built-in interface `EventProperties<T : Element>` with its corresponding mixin implementation `EventMixin<T : Element>`.

Usage:
```kotlin
// Apply the appropriate HTML tag of the wrapped element as type parameter; in this case `HTMLInputElement`
open class MyComponentClass : EventProperties<HTMLInputElement> by EventMixin() {
    // and so on...
}

// now `MyComponentClass` context automatically offers an events context:
myComponent {
    events {
        // all events from `HTMLInputElement` are available
        changes.values handledBy someHandler
    }
}
```

## Item 413: Expose a custom Event Context for Domain specific Events
If a component should offer its own, domain specific events, create a custom events context within the component's DSL. With respect to [Item 411](#item-411-always-expose-an-explicit-event-context) there should be a separate context for those events. For this situation there exists a feasable pattern to create a custom `EventsContext` class that *absolutly must* implement the `EventContext<out T : Element>` interface. Just use the element rendered out by the component as unrestrictive `RenderContext` type in order to provide a mixin.

This example shows ther overall construct:
```kotlin
open class MyComponentClass : /* ... */ {
    // pass the available element as parameter -> this can only be instanciated within the `render` method call stack!
    class EventsContext(private val element: RenderContext, /* pass Flows / Stores as needed */) :
        EventContext<HTMLElement> by element // apply injected element as mixin

    // expose an events context within the configuration DSL
    val events = ComponentProperty<EventsContext<T>.() -> Unit> {}
}
```

There are two different flavors, how the custom events can be exposed:
- pass them directly into the context class
- pass an internal state store into the context class and derive the flows from it:
```kotlin
// pass flows directly into the class (example taken from `SelectField` component):
class EventsContext<T>(private val element: RenderContext, val selected: Flow<T>) :
    EventContext<HTMLElement> by element //                ^^^^^^^^^^^^^^^^^^^^^
                                         //                events {
                                         //                    selected handledBy someHandler
                                         //                }

// pass a whole store and derive the events from it (example taken from `DataTable` component):
class EventsContext<T, I>(element: RenderContext, rowSelectionStore: RowSelectionStore<T, I>) :
    EventContext<HTMLElement> by element {
    val selectedRows: Flow<List<T>> = rowSelectionStore.selectedData
    val selectedRow: Flow<T?> = rowSelectionStore.selectedData.map { it.firstOrNull() }
    val dbClicks: Flow<T> = rowSelectionStore.dbClickedRow
}
// leads to:
// events {
//     selectedRows handledBy ...
//     selectedRowhandledBy ...
//     dbClickshandledBy ...
// }

Of course both approaches can be combined!
```

## Item 414: Never expose an internal Store
Do not expose an internal store, so a client is never forced nor tempted to rely upon such a construct!
(TODO: Better rational needed!)

Instead accept an external client side store and synchronize it with your internal state handling and / or expose a specific `events` context (see [Item 411](#item-411-always-expose-an-explicit-event-context))

Bad:
```kotlin
open class MyComponentClass : Component<T> {
    // provide public access to internal store
    // Don't allow that (NEVER EVER!!!)
    val myState: storeOf("")
}

var grabState: Store<String>? = null
myComponent {
    grabState = myState // grab the store to use it outside 
}
// use `grabState` somehow
grabState.data.render { ... }
```

Good:
```
// Enable this instead:
myComponent(value = grabState) {
}

// or enable this:
myComponent {
    events {
        changes handledBy grabState.update
    }
}
```

## Item 415: Consider to expose the wrapped HTML Element for thin Wrappers
If a component only acts more or less as a thin wrapper for a native HTML element, you should expose this element within a separate `element` context to clients. This way enables clients to access specific events or properties of the tag, that otherwise would not be available. This can make sense for special edge cases, often if a component is reused within anonter component, that needs to tweak some very specific properties.

Have a look at the [TypeAhead](https://components.fritz2.dev/#TypeAhead) component class, which uses an [InputField](https://components.fritz2.dev/#InputField) internally to offer the same styling and overall functionality but must link the based `input` element with the `datalist` by setting the [list](https://developer.mozilla.org/de/docs/Web/HTML/Element/Input#attr-list) attribute. This is only possible, as the element is exposed by the `InputFieldComponent` class:
```kotlin
open class TypeAheadComponent(/* ... */) : /* ... */ {

    override fun render(
        // omitted
    ) {
        // ...
        inputField {
            // lots of code omitted

            // we can tune the underlying input, because `InputComponent` exposes the `<input>` tag!
            element {
                attr("list", proposalsId)
                autocomplete("off") // needed for FF
            }
        }
    }
}
```

Be aware that this `element context` does **not substitute** the native `events` contexts from [Item 412](#item-412-use-existing-mixin-for-exposing-native-event-context)!

It is acceptable, that a client might override component's configuration by setting native attributes within the `element` context. This is a well known dilemma, but the feature defeats the danger in this case!

If a component absolutely needs to expose more than one base element, the context should be renamed to use the plural form `elements` and offer domain specific named sub-contexts for each element context. Have a look at the following (completely hypothetically!) example:
```kotlin
checkBoxGroup {
    elements {
        group { // ``Div -> Unit``
        }
        inputs { // ``Input -> Unit``
        }
    }
}
```

## Item 416: Never provide Parameters within Component's Main Context
Don't provide some parameters within a component's main context! This is irritating for clients, as it remains too vague, where and how the parameters should be used. Often this technique is needed to provide some sensible access to component's internal state by some specific handler. But also other parameters are possible of course. As they appear on the top level context, the user could theoretically use them everywhere within, even though the component's designer had a special use case in mind.
```kotlin
// Dont't do this:
myComponent { handler ->
    events {
        someEvent handledBy handler // self wiring does not make sense, but is possible!
    }

    items {
        // use handler here too; probably what the designer has had in mind!
    }
}

// Don't do this either
myComponent { a, b, c ->
    // use arbitrary parameters somehow somewhere within the main context
}
```

Prefer to provide those specific parameters only within a small scope; at best only within a specific sub-context. This way the client is guided to the right application of such parameters. Examples are [Modal](https://components.fritz2.dev/#Modal)s where a handler for triggering the closing of the dialog is provided within the `content` sub-section. Another typical use case are just the access to the state value for custom content or styling like for the `trackFilled` or `thumb` property of the [Slider](https://components.fritz2.dev/#Slider) component. Also the custom content of the [DataTable](https://components.fritz2.dev/#DataTable)'s column cell is a good example, where both, the content and the styling expressions gets some state injected, so that the client can customize both aspects content sensitively.

Strive for the following approaches:
```kotlin
// Do this instead:
myComponent {
    events {
        // self wiring is no more possible!
    }

    items { handler -> // provide it only in this limited scope
        // component's API enforces the right scope for usage!
    }
}

// Do this either
myComponent {
    someSubContextForA { a ->
    }
    someSubContextForBAndC { b, c ->
    }
}
```

Have a look at the following generic recipe, how to realize a safe access to some internal state handling:
```kotlin
open class MyComponent : Component<Unit> {

    // simulate some internal state
    val internalStore = storeOf("Some State!")

    // provide specific context property with a handler as parameter, in order to provide
    // a way to change the state by an event from within the context.
    val content = ComponentProperty<RenderContext.(SimpleHandler<String>) -> Unit> {}

    override fun render(
        context: RenderContext,
        styling: BoxParams.() -> Unit,
        baseClass: StyleClass,
        id: String?,
        prefix: String
    ) {
        context.apply {
            this@MyComponent.content.value(this, this@MyComponent.internalStore.update)
            //                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
            //                                   pass an appropriate handler for a client

            // render some default component stuff
            this@MyComponent.internalStore.data.render {
                p { +"State: $it" }
            }
        }
    }
}

fun RenderContext.myComponent(
    styling: BasicParams.() -> Unit = {},
    baseClass: StyleClass = StyleClass.None,
    id: String? = null,
    prefix: String = "myComponent",
    build: MyComponent.() -> Unit
) {
    MyComponent().apply(build).render(this, styling, baseClass, id, prefix)
}

// somewhere within the UI declaration...
myComponent {
    content { state -> // provide injected handler...
        inputField {
            events {
                // ... to safely change component's state
                changes.values() handledBy state
            }
        }
    }
}
```

## Item 417: Try to mimic Tags when exposing some Custom Content
Often components enable a client to specify the content of a part or even the complete space available. This should be the default case for layout centered components like the [AppFrame](https://components.fritz2.dev/#AppFrame), but also other components like the [DataTable's](https://components.fritz2.dev/#DataTable) header or column cell contents.

Consider to combine the content with the styling declaration within one configuration function, that mimics the basic API of every HTML tag or component of fritz2 (see [Item 102](#item-102-create-at-least-one-factory-function)) and that looks like this:
```kotlin
myComponent {
    // fun `someArea` accept at least two parameters:
    // - one for styling DSL
    // - the other for the bare content structure
    subArea({ // styling context
        background { color { primary.main } }
        color { primary.mainContrast }
    }) { // content declaration
        p { +"Some individual structure and content" }
    }
}
```

The following recipe can be used for implementations:
```kotlin
open class MyComponent : Component<Unit> {
    // create simple data structure to hold both values together
    data class SubArea(
        val styling: Style<BasicParams> = {}
        val content: RenderContext.(/* add params as needed*/) -> Unit = {
            // could also provide some real default structure!
        }
    )

    // create some backup field - respect Item 402! (Avoid to expose public Vars)
    protected var subArea = SubArea()

    // provide fun with both parameters:
    fun subArea(styling: Style<BasicParams> = {}, content: RenderContext.() -> Unit) {
        subArea(styling, content)
    }
}
```

If needed you can pass parameters into the functional expressions for styling and content. The [Slider](https://components.fritz2.dev/#Slider) applies this pattern for example, in order to enable a client to override its default thumb appearance:
```kotlin
thumb({ percent -> // styling section as first parameter
    background {
        color {
            when {
                percent < 33 -> danger.highlight
                percent < 66 -> warning.highlight
                else -> success.highlight
            }
        }
    }
    fontSize { smaller }
}) { state -> // content section as second parameter
    +when {
        // add a smiley according to the percent
        state.progress.percent < 33 -> "\uD83D\uDE41" // sad
        state.progress.percent < 66 -> "\uD83D\uDE10" // neutral
        else -> "\uD83D\uDE42" // smiling
    }
}  
```

# 500: Styling and Theme Usage

## Item 501: Strive to move Styling Facilities to the Theme
In order to ease the customization of the visual apperance of components, most styling facilities of a component should get moved outside of the central component class and its rendering section, but instead located within the theme. This way a client can adapt the (default) look and feel of components just with changes of his custom theme. This is far easier to manage, than to inherit from the component's class and change the rendering code. 

Think of the styling facilities as strategies that could vary! By decoupling the actual styling from the core rendering, a kind of [strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern) is applied to this aspect of a component.

For each component, there should be at least one (main) interface declared for all styling related stuff of a component. This interface should be added to the theme by adding a property to it:
```kotlin
// within fritz2: put this into `styling/theme/definitions.kt`
interface MyComponentStyles {
    val main: Style<BasicParam>
    val specialAspect: Style<BasicParam>
}

// only within fritz2: add interface to the theme interface itself
// put this into `styling/theme/theme.kt`
// (if outside of fritz2, omit this step!)
interface Theme {
    // probably lots of code omitted

    // add a property; omit the `Styles` suffix in name
    val myComponent: MyComponentStyles 
}
```
Finally the new component styling interface can be implemented within the theme:
```kotlin
class MyTheme: DefaultTheme {
    // probably lots of code omitted

    override val myComponent = object : MyComponentStyles {
        override val main: Style<BasicParams> = {
            // put some default styling here:
            background { color { primary.main } }
        }
        override val specialAspect: Style<BasicParams> = {
            // put some default styling here
        }
    }
}
```
With all styling fragments in place the component class can now refer to the styling by the current theme:
```kotlin
open class MyComonent: Component<Unit> {
    // probably lots of code omitted
    
    override fun render(/* params omitted */) {
        // focus on structure:
        div({
            // refer to external styling (if added to custom theme, cast is needed!)
            Theme().myComponent.main()
        }) {
            p({
                // refer to other, independent styling facilities
                Theme().myComponent.specialAspect()
            }) { +"Some content" }
        }
    }
}
```

## Item 502: Strive for consistent API within Components Styling Facilities
Some aspects of components styling facilities are commonly needed throughout multiple different components. This is espcially true for most form controls. They support the reaction to validation results so the client can design some visual effect like coloring the border red in error case or alike. Also their sizes are categorized in `small`, `normal` and `large`. Both aspects are identically concerning the configuration API, which is provided by the two Mixins `InputFieldProperties` and `SeverityProperties` (see [Item 405](#item-405-use-built-in-mixins-wherever-possible)). Besides the uniform configuration API, also the internal API of the theme should be based upon some common contract, so it is easier for a client to customize the theme. 

There is often a correlation between shared configuration properties and their theming facilities! Consider to apply the following pattern if such a situation appears.

First encapsulate the common styling properties into one interface:
```kotlin
// within fritz2 put this into `/styling/theme/definitions.kt`
interface SeverityStyles {
    val info: Style<BasicParams>
    val success: Style<BasicParams>
    val warning: Style<BasicParams>
    val error: Style<BasicParams>
}
```
Then create a kind of mixable interface to group those properties and make all components main styling interfaces implement the former:
```kotlin
// within fritz2 put this into `/styling/theme/definitions.kt`
// Suffix `Aware` fits good - consider to use it too!
interface SeverityAware {
    val severity: SeverityStyles
}

// make some components stylings inherit this:
interface CheckboxStyles : SeverityAware {
    // now `CheckboxStyles` offer `severity` property
    val sizes: FormSizes
    val input: Style<BasicParams>
    val icon: Style<BasicParams>
    val label: Style<BasicParams>
    val default: Style<BasicParams>
    val checked: Style<BasicParams>
}
```
With this preparation in place the implementation of the components styling must implement the styling for those aspects too.

If two or more components are similar enough, this enables also implementation sharing! Consider this artificial example with some simplifications to reduce noise:
```kotlin
// common facility
interface SizesStyles {
    val small: Style<BasicParams>
    val large: Style<BasicParams>
}

// grouping interface for common facility
interface SizesAware {
    val sizes: SizesStyles
}

// two custom components
interface MyComponent : SizesAware {
    // some specific stylings
}

interface MyOtherComponent : SizesAware {
    // some specific stylings
}

// custom theme (within fritz2 add components properties to `Theme` interface directly!)
class MyTheme : DefaultTheme() {

    // implement styling behaviour only once within the theme 
    // (in order to gain easy access other theme's properties if needed, colors eg.)
    val sizesStyles = object : SizesStyles {
        override val small: Style<BasicParams> = {
            height { small }
        }
        override val large: Style<BasicParams> = {
            height { large }
        }
    }

    val myComponent = object : MyComponent {
        // just reference implementation!
        override val sizes = sizesStyles

        // implement specific stylings
    }

    val myOtherComponent = object : MyOtherComponent {
        // just reference implementation!
        override val sizes = sizesStyles

        // implement specific stylings
    }
}
```