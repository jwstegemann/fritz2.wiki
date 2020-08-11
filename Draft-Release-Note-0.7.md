## breaking changes

This release contains changes that break code written with earlier versions:

* `Handler`s are now suspendable, so you can call suspend-methods directly inside your `Handler`. There is no need for `Applicator` anymore. Therefore this class and it's utility-functions have been removed. ([PR#124](https://github.com/jwstegemann/fritz2/pull/124) & [PR#126](https://github.com/jwstegemann/fritz2/pull/126))
* `FormateStore` and interface `Format` have been removed. Use `format`-factory-function inside `lenses` package to create a formatting `Lens` and create a normal `SubStore` (by using `sub`). 
```kotlin

```
([PR#139](https://github.com/jwstegemann/fritz2/pull/139))

## new features
* added `storeOf()` function to create a minimal `RootStore` (without `Handler`s) ([PR#143](https://github.com/jwstegemann/fritz2/pull/144))
* added convenience-funtion `render` on `Seq`, so you can directly write `each(...).render { ... }` (and leave out `map`) ([PR#142](https://github.com/jwstegemann/fritz2/pull/142))
* added functions to deal with errors in `Handler`s ([PR#137](https://github.com/jwstegemann/fritz2/pull/137))
* snapshots are now provided on oss.jfrog.org ([PR#128](https://github.com/jwstegemann/fritz2/pull/128))
* added `append` function to remote ([PR#127](https://github.com/jwstegemann/fritz2/pull/127))
* changed `IdProvider` to generic type ([PR#123](https://github.com/jwstegemann/fritz2/pull/123))
* use Inspector to navigate through your model in validation and test and have data and corresponding ids available at any point ([PR#118](https://github.com/jwstegemann/fritz2/pull/118))

## fixed bugs

* added `isValid` on JVM ([PR#135](https://github.com/jwstegemann/fritz2/pull/135))
* added missing factories for `<dt>` and `<dd>` ([PR#134](https://github.com/jwstegemann/fritz2/pull/134))
* added missing `SelectedAttribteDelegate` ([PR#131](https://github.com/jwstegemann/fritz2/pull/131))
*
