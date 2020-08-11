## breaking changes

This release contains changes that break code written with earlier versions:

* `Handler`s are now suspendable, so you can call suspend-methods directly inside your `Handler`. There is no need for `Applicator` anymore. Therefore this class and it's utility-functions have been removed. ([PR#124](https://github.com/jwstegemann/fritz2/pull/124))


## new features

* changed `IdProvider` to generic type ([PR#123](https://github.com/jwstegemann/fritz2/pull/123))
* changed `IdProvider` to generic type ([PR#123](https://github.com/jwstegemann/fritz2/pull/123))
* use Inspector to navigate through your model in validation and test and have data and corresponding ids available at any point ([PR#118](https://github.com/jwstegemann/fritz2/pull/118))

## fixed bugs
