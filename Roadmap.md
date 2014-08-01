# Roadmap

## 1.0

jCCV has been around for more than 2 years. It’s proved to be stable so it’s time to make it a version 1.0.

### Planned changes

There are no backwards incompatible changes planned for 1.0.

* Binding optional
  `validateCreditCard()` function returns the result of validation if the first argument is not a callback.

* Add `result.valid` property
  Set to `true` only if both length and Luhn checks pass. It’s a shortcut for `result.length_valid && result.luhn_valid`.

* Events attached using jQuery’s `on` method, instead of deprecated `bind`.

* Add `bower.json`

* MIT licence

## 1.1 (?)

* Support non-american JCB IINs.