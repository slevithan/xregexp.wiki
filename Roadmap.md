Uncompleted planned changes for XRegExp and addons have moved to the [issue tracker](https://github.com/slevithan/XRegExp/issues).

See the [changelog](http://xregexp.com/history/) for released versions.

---

## XRegExp v2.1.0-dev completed changes

* **New feature:** Added function `XRegExp.replaceEach` for batch replacements. (#20)
* **New feature:** Added function `XRegExp.matchAll`, which works similar to `String.prototype.match` with flag `/g`. The main differences are that the provided regex does not require flag `/g`, and an empty array is returned if no matches are found. Browser bugs with the setting of `lastIndex` are also fixed. This was the last place where flag `/g` and `lastIndex` were relevant when working with XRegExp; now you can write programs that never deal with such issues. (#16)
* **New feature:** Added the optional/installable feature `'astral'`. (#28)
* **Fine tuning:** Major performance optimization for `XRegExp.exec`/`test`/`replace`/`forEach`. (#23)
* **Fine tuning:** Performance optimization for creating and copying regexes in browsers that support `__proto__`. (#24)
* **Fine tuning:** Using the same name for multiple named capturing groups in a single regex is now a `SyntaxError`. (#22)
* **Fine tuning:** Removed the `'all'` shortcut used by `XRegExp.install`/`uninstall`. (#27)
* **Fine tuning:** XRegExp now overwrites itself when loaded twice, rather than silently skipping the script. (#17)

### Addons

* **New addon:** *XRegExp Unicode Categories Astral* supports full 21-bit Unicode categories, thanks to [Mathias Bynens](http://mathiasbynens.be/). (#25)
* **New feature:** *XRegExp Prototype Methods*: Added method `XRegExp.prototype.matchAll`. (#16)
* **Fix:** *XRegExp.matchRecursive*: When providing a `valueNames` array, the `value` and `name` properties of the result objects were reversed (v0.2.0 only). (#26)

## XRegExp tests and docs planned changes

* Complete the XRegExp unit test suite. Some aspects don't yet have tests.
* Split XRegExp test modules into separate `.js` files.
* Fill out the changelogs for XRegExp Unicode Base and XRegExp.matchRecursive, going back as far as possible.

## Questionable ideas

I haven't yet decided whether the following are good ideas for future versions:

### XRegExp

* New feature: Add function `XRegExp.search`. This would work the same as `String.prototype.search`, except it wouldn't implicitly convert passed non-`RegExp` objects, and it would fix any global or nonglobal `lastIndex` browser bugs that might exist.
  * This doesn't offer a lot of differentiation from the native `String.prototype.search`, not to mention that the `search` method is rarely used, compared to all other regex methods. The main reason to add this would be if it also included `pos` and `sticky` arguments (see below).
* New feature: Add support for optional `pos` and `sticky` arguments to `XRegExp.forEach`/ `matchAll`/ `replace`/ `replaceEach`/ `search`. `XRegExp.replaceEach` would support the `pos` and `sticky` arguments for each replacement array. The `pos` and `sticky` arguments are already supported by `XRegExp.exec`/ `test`.
  * If flag `y` is added (see below), it would make sense to also add the `pos` and `sticky` arguments to `XRegExp.split`. It would not make sense to add the arguments to `XRegExp.matchChain`.
* New feature: Optionally allow specifying the optional `pos` and `sticky` arguments for `XRegExp.exec`/ `test`/ `replace`/ `replaceEach`/ `search`/ `split`/ `matchAll`/ `forEach` using an options object. `XRegExp.replace` would additionally use this for its optional `scope` argument, and `XRegExp.forEach` for its optional `context` argument. Usage example: `XRegExp.replace(str, search, repl, {scope:'all', pos:0, sticky:true});`
  * It might make sense to allow `XRegExp.exec`/ `test`/ `replace`/ `replaceEach`/ `forEach` to accept their existing optional arguments via an options object, even if `pos` and `sticky` are not added to any additional functions.
* New feature: Add flag `y` from Firefox 3+ and ES6 proposals. By default, this would work only via XRegExp functions, for browsers that don't support it natively. Using `XRegExp.install('natives')` would bring `y` flag support to native methods in all browsers. The `<regexp>.sticky` property would be present only when supported natively. Flag `y` would work by implicitly setting the `sticky` argument built into XRegExp functions (the argument would override when explicitly set).
  * Downsides of this are that it might be a footgun, and might make the distinction between XRegExp and native regexes more confusing.
* New feature: Add function `XRegExp.addReplacementTextToken` ([details](https://github.com/slevithan/XRegExp/commit/e7c3b362cd95355a54a232c38d1e4cdc19aee557#L1L433)) to allow extenting XRegExp replacement text syntax. Use this internally to handle XRegExp's existing syntax.
  * The argument against doing this is that it would probably see very little use. It would also add some performance overhead.
* New feature: Add support for multicharacter flags that start with `:`, à la Perl 6. E.g., `XRegExp('regex', 'gimnsx:myflag1:myflag2')`. This would probably not be used for any built-in flags, but could be used by XRegExp addons. As of v2.0.0, there are four things that would need to be updated to account for this: the `XRegExp` constructor, the `this.hasFlag` method available to token definition functions, the `customFlags` property of the `XRegExp.addToken` options object, and the mode modifier syntax (e.g., `(?im:myflag)`). It would also need to be accounted for in the *XRegExp.matchRecursive* and *XRegExp.build* addons.
  * The argument against doing this is that it would probably see very little use.

### XRegExp Unicode Base

* New feature: Add support for reparsing Unicode token output (related: #18), so e.g. `\p{N}` could be implemented to simply return `\p{Nd}\p{Nl}\p{No}`. This could lead to major file-size savings in `unicode-categories.js`. However, it would require new processing to merge code point ranges so that overlapping ranges continue to work correctly when inverted. E.g., merging inverted ranges of `\x01-\x10` and `\x05-\x15` should result in `\x00\x16-\uFFFF`, not `\x00\x11-\uFFFF\x00-\x04\x16-\uFFFF`. This would work in BMP mode only.
  * I don't see any downside to this. However, it would be nontrivial to implement the `merge`/`union` function efficiently, and I don't consider this important enough to work on right now. Pull requests welcome.

### XRegExp.matchRecursive

* Change/new feature: Allow unbalanced delimiters in the target string, and add an option called, e.g., `requireBalance` to the options argument that lets you revert to the handling where scanning past an unbalanced delimiter throws an error.
  * I don't see any downside to this. I just don't consider it important enough to work on right now. Pull requests welcome.

## Share your ideas

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, or fork the repo and start hacking.