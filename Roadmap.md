Uncompleted planned changes for XRegExp and addons have moved to the [issue tracker](https://github.com/slevithan/XRegExp/issues). See [version history](http://xregexp.com/history/) for released versions.

---

## XRegExp 3.0.0-pre: completed changes

* **New feature:** *Unicode*: Added opt-in support via the new flag `A` (A for astral) for full 21-bit (up to `U+10FFFF`) code points via `\p` and `\P`. This applies to all Unicode categories, scripts, blocks, and properties. Thanks to [Mathias Bynens](http://mathiasbynens.be/) for generating the supporting data. Previously, `\p` and `\P` supported only 16-bit Unicode code units (up to `U+FFFF`). Flag `A` also enables support for astral-only script and block names, and disables the use of `\p` and `\P` within character classes. (JavaScript character classes can match only code units and not code points. In astral mode, use e.g. `(?:\p{L}|\p{M}|[0-9])`.) (#25, #29, #33)
* **New feature:** Added the `'astral'` feature to `XRegExp.install`/`uninstall`, which implicitly sets the new flag `A` for all regexes. (#28)
* **New feature:** Added function `XRegExp.replaceEach` for batch replacements. (#20)
* **New feature:** Added function `XRegExp.match`, as a re-implementation of `String.prototype.match` that gives you the result types you actually want, lets you override flag `g` and ignore `lastIndex`, and fixes browser bugs. (#32)
* **New feature:** *Prototypes*: Added method `XRegExp.prototype.match`, which implicitly calls `XRegExp.match`. (#32)
* **New feature:** *XRegExp All*: Can now be loaded as a RequireJS AMD module that creates no globals. (#38)
* **New feature:** *XRegExp All*: Can now be imported in Node.js using `require('xregexp')`, as an alternative to the CommonJS-compatible `require('xregexp').XRegExp`.
* **New feature:** *Unicode*: Single-letter Unicode tokens can now be referenced without curly brackets, e.g., `\pL` or `\PL`. (#15)
* **New feature:** Added the `reparse` option to the `XRegExp.addToken` options object, which allows simplified syntax and flag tokens. (#18)
* **New feature:** Added function `XRegExp.cache.flush`. Generally, it should not be necessary to use this.
* **Fine tuning:** Performance optimization for the `XRegExp` constructor when repeatedly provided the same pattern and flag combination. Because pattern details are now cached, custom syntax tokens that return different results based on factors external to the regex are no longer supported.
* **Fine tuning:** Performance optimization for `XRegExp.exec`/`test`/`replace`/`forEach`/`split`. (#23)
* **Fine tuning:** Performance optimization for creating and copying regexes in browsers that support `__proto__`. (#24)
* **Fine tuning:** Replaced `XRegExp.addToken`'s `trigger` and `customFlags` options with new `flag` and `optionalFlags` options that provide easier-to-use replacements for the same functionality.
* **Fine tuning:** Removed the `this.hasFlag` function previously available within token definition functions. In its place, you can use the new third argument (`flags`) that is passed into token handler functions.
* **Fine tuning:** Using the same name for multiple named capturing groups in a single regex is now a `SyntaxError`. (#22)
* **Fine tuning:** Removed the `'all'` shortcut used by `XRegExp.install`/`uninstall`. (#27)
* **Fine tuning:** XRegExp now overwrites itself when loaded twice, rather than silently skipping the script. (#17)
* **Fine tuning:** *Unicode*: Updated Unicode data from version 6.1.0 to 6.2.0. (#39)
* **Fine tuning:** *Unicode*: Changed the format for providing Unicode data, via `XRegExp.addUnicodeData`. (#29)
* **Fine tuning:** Removed `extensibility` as an installable/uninstallable option, since it did little more than add hassle for addons. The functionality it provided is now always available.
* **Fix:** *XRegExp.matchRecursive*: When providing a `valueNames` array, the `value` and `name` properties in results were reversed. (#26)
* **Fix:** *XRegExp.build*: A trailing unescaped `$` in named subpatterns was stripped even when a leading `^` wasn't present. (#35)
* **Fix:** A `ReferenceError` is now thrown when accessing an unknown backreference via `XRegExp.matchChain`.
* **Fix:** A `TypeError` is now thrown when given a `null` or `undefined` subject string for `XRegExp.replace`/`split`, and for `null` or `undefined` context for `String.prototype.replace`/`split`/`match` when overridden and in ES5 strict mode.
* **Fix:** A `SyntaxError` is now thrown if the reserved words `length` or `__proto__` are used as capture names.
* **Fix:** A quantifier now applies to the preceding nonignorable token even when separated by a *combination* of inline comments and free-spacing.
* **Other:** Harmonized the version numbers for XRegExp and all addons.
* **Other:** Converted QUnit tests to Jasmine, and added several thousand new tests.
* **Other:** Added performance tests in `tests/perf/`.

## Potential changes
I'm incubating the following ideas, and haven't yet determined whether to include them in v3.0.0.

* Change `XRegExp.matchRecursive` to allow unbalanced delimiters in the target string. Add an option called `requireBalance` to the options object that lets you revert to the handling where scanning past an unbalanced delimiter throws an error. In `backcompat.js`, add an `XRegExp.matchRecursive` wrapper that applies the `requireBalance` option by default, but still lets it be explicitly set.
* Allow an options object as the first non-required argument for `XRegExp.exec`/`test`/`replace`/`match`/`forEach`, and allow an options object for each `XRegExp.replaceEach` replacement array. This will overload/supersede the following optional arguments: `pos` and `sticky` of `XRegExp.exec`/`test`, `scope` of `XRegExp.replace`/`replaceEach`/`match`, and `context` of `XRegExp.forEach`. `XRegExp.forEach`'s `context` argument can be a plain object; in such cases backward compatibility cannot be maintained.
* Add support for `pos` and `sticky` to `XRegExp.match`/`matchRecursive`/`forEach`, via their options objects.
* Stop providing the regex being used to iterate over the string as the fourth argument to `XRegExp.forEach` callback functions.

## Share your ideas

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, or fork the repo and start hacking.