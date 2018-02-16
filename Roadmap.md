# Roadmap

## 1.0 (released)

[Changelog](https://github.com/PawelDecowski/jquery-creditcardvalidator/blob/v1.0.0/CHANGELOG.md).

## 1.1 (released)

* <del>Support non-american JCB IINs</del> ([delayed](https://github.com/PawelDecowski/jquery-creditcardvalidator/issues/37#issuecomment-157864979))
* Detection for Dankort and Visa Dankort
* Allowing Visa cards with length = 13
* Engine change: use [[Trie]] for matching number prefixes

## 1.2 (release by end of March ‘18)

TBC

## 2.0

* Use ECMAScript 6 instead of CoffeeScript
* Pull core validation functionality into own JS module, on which jCCV will depend. That way it’ll be easier to create framework-specific validators like an AngularJS directive, etc.