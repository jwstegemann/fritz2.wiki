## breaking changes

This release contains changes that break code written with earlier versions:

* `Handler`s are now suspendable, so you can call suspend-methods directly inside your `Handler`. There is no need for `Applicator` anymore. Therefore this class and it's utility-functions have been removed. ([PR#124](https://github.com/jwstegemann/fritz2/pull/124) & [PR#126](https://github.com/jwstegemann/fritz2/pull/126))
* `FormateStore` and interface `Format` have been removed. Use `format`-factory-function inside `lenses` package to create a formatting `Lens` and create a normal `SubStore` (by using `sub`). ([PR#139](https://github.com/jwstegemann/fritz2/pull/139) & [PR#146](https://github.com/jwstegemann/fritz2/pull/146))
```kotlin
val dateFormat: DateFormat = DateFormat("yyyy-MM-dd")
// converts a Date into String in vice versa
val dateLens: Lens<Date, String> = format(
    parse = { dateFormat.parseDate(it) },
    format = { dateFormat.format(it) }
)

//using the dateLens
val birthday = personStore.sub(L.Person.birthday + dateLens)
// or
val birthday = personStore.sub(L.Person.birthday).sub(dateLens)
```
* Validation has been extracted as a service and refactored to be more concise. ([PR#149](https://github.com/jwstegemann/fritz2/pull/149) & [#157](https://github.com/jwstegemann/fritz2/pull/157))

in `commonMain`
```kotlin
data class Message(val id: String, val status: Status, val text: String) : ValidationMessage {
    override fun isError(): Boolean = status > Status.Valid // renamed from failed() -> isError()
}

object PersonValidator : Validator<Person, Message, String>() {
   // return your validation messages here
   override fun validate(data: Person, metadata: String): List<Message> {
       ...
   }
}
```
in `jsMain`
```kotlin
val personStore = object : RootStore<Person>(Person()) {    
    // only update when it's valid
    val addOrUpdate = handle<Person> { oldPerson, newPerson ->
        if (PersonValidator.isValid(newPerson, "update")) new else oldPerson
    }
}
...

// then render the validation message list in your html
PersonValidator.msgs.render { msg ->
    ...
}.bind()
```
in `jvmMain`
```kotlin
if (PersonValidator.isValid(newPerson , "add")) {
    //e.g. save your new Person to Database
    ...
} else {
   // get the messages, only available after isValid() was called
   val msgs = PersonValidator.msgs
   ...
}
```

## new features
* added tracking-service to access process state of `Handler`s (e.g. to show process indicator). ([PR#147](https://github.com/jwstegemann/fritz2/pull/147))
* added history-service to keep track of historical values in `Store`s and provide `back()` function. ([PR#152](https://github.com/jwstegemann/fritz2/pull/152))
* added `Repository` to offer CRUD-functionality for entities and dealing with queries. Implementations are available for REST and LocalStorage. ([PR#141](https://github.com/jwstegemann/fritz2/pull/141), [PR#144](https://github.com/jwstegemann/fritz2/pull/144), [PR#155](https://github.com/jwstegemann/fritz2/pull/153) & [PR#153](https://github.com/jwstegemann/fritz2/pull/155))
* added `storeOf()` function to create a minimal `RootStore` (without `Handler`s) ([PR#144](https://github.com/jwstegemann/fritz2/pull/144))
* added convenience-funtion `render` on `Seq`, so you can directly write `each(...).render { ... }` (and leave out `map`) ([PR#142](https://github.com/jwstegemann/fritz2/pull/142))
* added convenience-funtion `render` on `Flow`, so you can directly write `flow.render { ... }` (and leave out `map`) ([PR#154](https://github.com/jwstegemann/fritz2/pull/154))
* added functions to deal with errors in `Handler`s ([PR#137](https://github.com/jwstegemann/fritz2/pull/137))
* snapshots are now provided on oss.jfrog.org ([PR#128](https://github.com/jwstegemann/fritz2/pull/128))
* added `append` function to remote ([PR#127](https://github.com/jwstegemann/fritz2/pull/127))
* changed `IdProvider` to generic type ([PR#123](https://github.com/jwstegemann/fritz2/pull/123))
* use `Inspector` (created by `inspect()`-function) to navigate through your model in validation and test and have data and corresponding ids available at any point ([PR#118](https://github.com/jwstegemann/fritz2/pull/118))

## fixed bugs

* added `isValid` on JVM ([PR#135](https://github.com/jwstegemann/fritz2/pull/135))
* added missing factories for `<dt>` and `<dd>` ([PR#134](https://github.com/jwstegemann/fritz2/pull/134))
* added missing `SelectedAttribteDelegate` ([PR#131](https://github.com/jwstegemann/fritz2/pull/131))
* fixed some bugs in `Router` and minor API changes ([PR#151](https://github.com/jwstegemann/fritz2/pull/151))
