Uncompleted planned changes for XRegExp and addons have moved to the [issue tracker](https://github.com/slevithan/XRegExp/issues). See [version history](http://xregexp.com/history/) for released versions.

---

## XRegExp 3.0.0-pre completed changes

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
* **Fine tuning:** Removed `extensibility` as an installable/uninstallable option, since it did little more than add hassle for addons. The functionality it provided is now always installed.
* **Fix:** *XRegExp.matchRecursive*: When providing a `valueNames` array, the `value` and `name` properties in results were reversed. (#26)
* **Fix:** *XRegExp.build*: A trailing unescaped `$` in named subpatterns was stripped even when a leading `^` wasn't present. (#35)
* **Fix:** A `ReferenceError` is now thrown when accessing an unknown backreference via `XRegExp.matchChain`.
* **Fix:** A `TypeError` is now thrown when given a `null` or `undefined` subject string for `XRegExp.replace`/`split`, and for `null` or `undefined` context for `String.prototype.replace`/`split`/`match` when overridden and in ES5 strict mode.
* **Fix:** A `SyntaxError` is now thrown if the reserved words `length` or `__proto__` are used as capture names.
* **Other:** Harmonized the version numbers for XRegExp and all addons.
* **Other:** Converted QUnit tests to Jasmine, and added several thousand new tests.
* **Other:** Added performance tests in `tests/perf/`.

## Questionable ideas

I haven't yet decided whether the following are good ideas for future versions:

* New feature: Add function `XRegExp.search`. This would work the same as `String.prototype.search`, except it wouldn't implicitly convert passed non-`RegExp` objects, it would fix any global or nonglobal `lastIndex` browser bugs that might exist, and it would accept optional `pos` and `sticky` arguments.
  * The argument against this is that the `search` method is rarely used, compared to all other regex methods. The same result can easily be derived using `XRegExp.exec`. It might make sense to add this anyway if it can be implemented as an extremely minimal wrapper around `XRegExp.exec`.
* New feature: Add support for optional `pos` and `sticky` arguments to `XRegExp.match`, following `XRegExp.exec`/`test`. It might also make sense to add `pos` and `sticky` to `XRegExp.forEach`/`replace`/`replaceEach`/`split`. `XRegExp.replaceEach` would support the arguments for each replacement array. Add `pos` and `sticky` to the existing options object of `XRegExp.matchRecursive`.
  * It would be easy to do this for the `forEach` and `match` methods, but I'm concerned about adding more optional arguments unless an options object is added (see below), since `forEach` and `match` already include optional arguments. As for the other methods, `pos` and `sticky` would probably see very little use with them, and might add significant complexity.
* New feature: Optionally allow specifying the optional `pos` and `sticky` arguments of `XRegExp.exec`/`test` (and any others) using an options object. Do the same for the optional `scope` argument of `XRegExp.replace`/`replaceEach`/`match`, and the optional `context` argument of `XRegExp.forEach`.
  * The only downside I see to this is some potential API confusion, at least during a transitional period.
* New feature: Add function `XRegExp.addReplacementTextToken` ([details](https://github.com/slevithan/XRegExp/commit/e7c3b362cd95355a54a232c38d1e4cdc19aee557#L1L433)) to allow extenting XRegExp replacement text syntax. Use this internally to handle XRegExp's existing syntax.
  * The argument against doing this is that it would probably see very little use. It would also add some performance overhead.
* New feature: Add support for multicharacter flags that start with `:`, à la Perl 6. E.g., `XRegExp('regex', 'gimnsx:myflag1:myflag2')`. This would probably not be used for any built-in flags, but could be used by XRegExp addons. As of v2.0.0, there are four things that would need to be updated to account for this: the `XRegExp` constructor, the `this.hasFlag` method available to token definition functions, the `customFlags` property of the `XRegExp.addToken` options object, and the mode modifier syntax (e.g., `(?im:myflag)`). It would also need to be accounted for in the *XRegExp.matchRecursive* and *XRegExp.build* addons.
  * The argument against doing this is that it would probably see very little use. Also, the meaning of `(?im:myflag)` would conflict with other regex flavors, so a character other than `:` might need to be used.
* Under the hood: *Unicode Base, Categories*: Let the BMP ranges for base categories be generated using their subcategories. This could lead to significant file-size savings. New processing would be required to merge code point ranges so that overlapping ranges continue to work correctly when inverted. E.g., merging inverted ranges of `\x01-\x10` and `\x05-\x15` should result in `\x00\x16-\uFFFF`, not `\x00\x11-\uFFFF\x00-\x04\x16-\uFFFF`.
  * Possible implementation: Let `XRegExp.addUnicodeData` optionally accept BMP data as an array of token names, e.g., `{name: 'L', alias: 'Letter', bmp: ['Ll', 'Lm', 'Lo', 'Lt', 'Lu'], astral: '...'}`. It could then loop over the BMP data for all referenced tokens, and add their code points to an array which is then sorted and converted to a string with code unit ranges.
  * Because `unicode-base.js` currently includes only `L`/`Letter` and not its subcategories (which are included in `unicode-categories.js`), maintaining this setup would mean that the change could not be made for `L`. It could be made for categories `C`, `M`, `N`, `P`, `S`, and `Z`.
* Change/new feature: *XRegExp.matchRecursive*: Allow unbalanced delimiters in the target string, and add an option called, e.g., `isBalanceRequired` to the options argument that lets you revert to the handling where scanning past an unbalanced delimiter throws an error.
  * I don't see any downside to this. Pull requests welcome.

## Share your ideas

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, or fork the repo and start hacking.