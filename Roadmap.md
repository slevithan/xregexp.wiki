See [version history](http://xregexp.com/history/) for released versions.

## XRegExp 3.1.0-next: completed changes

The following changes have been completed and are available via the latest build here on GitHub:

* Fine tuning: Include lookbehind prefixes `(?<=` and `(?<!` in list of native tokens, to avoid splitting up this prefix in any custom addons.
* Fine tuning: Remove repeated empty groups in generated native regex patterns.
* Fix: Avoid runaway backtracking with very bad performance during first-time compilation of some regexes that use whitespace or comments with the `x` flag. (#129)
* Fix: Work around bug in ES6 `y` flag support in Safari Technology Preview 9.1.1. (#135)

## Share your ideas

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, or fork the repo and start hacking.