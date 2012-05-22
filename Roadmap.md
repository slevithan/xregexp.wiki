See the [changelog](http://xregexp.com/history/) for released versions.

XRegExp v2.1.0 planned changes
------------------------------

* New feature: Add function `XRegExp.matchAll` (same as `String.prototype.match` with `/g` except it returns an empty array if no match is found, doesn't require `/g`, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, and fixes browser bugs for setting of `lastIndex` compared to the native `match`). Map/alias it as `XRegExp.prototype.matchAll` in the XRegExp Prototype Methods addon.
* Fine tuning: Stop guarding against running twice. It can't prevent all edge cases of broken behavior anyway, and v2.0.0 already made it easier to avoid issues (since native methods aren't overridden by default, and it's easy to rename XRegExp for browser plugins, etc.). Ensure that XRegExp still works if you do load the script a second time after overriding natives (although natives might remain overridden and this might not be undoable).

XRegExp tests and docs planned changes
--------------------------------------

* Tests: Complete the XRegExp unit test suite. Some aspects don't yet have tests.
* Tests: Split XRegExp test modules into separate `.js` files.
* Docs: Fill out the changelogs for XRegExp Unicode Base and XRegExp.matchRecursive, going back as far as possible.

&c
---

Questionable XRegExp ideas:

* New feature: Add function `XRegExp.search` (same as `String.prototype.search` except it implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, and fixes any `lastIndex` browser bugs).
* New feature: Add support for optional `pos` and `sticky` arguments to `XRegExp.forEach`/`matchAll`/`replace`/`split`/`search`. (`XRegExp.exec`/`test` already include them.)
* New feature: Optionally allow specifying the optional `pos` and `sticky` arguments for `XRegExp.exec`/ `test`/ `replace`/ `search`/ `split`/ `matchAll`/ `forEach` using an options object. `XRegExp.replace` would additionally use this for its optional `scope` argument, and `XRegExp.forEach` for its optional `context` argument. E.g., `XRegExp.replace(str, search, repl, {scope: 'all', pos: 0, sticky: true});`
* New feature: Add flag `y` from Firefox 3+ and ES6 proposals. By default, this would work only via XRegExp functions for browsers that don't support it natively. Using `XRegExp.install('natives')` would bring `y` flag support to native methods in all browsers (though the `<regexp>.sticky` property would be present only when supported natively). Flag `y` would work by implicitly setting the `sticky` argument built into XRegExp functions (though the argument would override when explicitly set).
* New feature: Add function `XRegExp.addReplacementTextToken` ([details](https://github.com/slevithan/XRegExp/commit/e7c3b362cd95355a54a232c38d1e4cdc19aee557#L1L433)) to allow extenting XRegExp replacement text syntax. Use this internally to handle XRegExp's existing syntax.
* New feature: Add an option to the `XRegExp.addToken` options object (perhaps bool `reparseOutput`) that lets a token's output be reprocessed. This would allow more complex/robust chaining of new syntax tokens. E.g., `[:alnum:]` could return `\p{L}\p{M}\p{Nd}`, and the actual range generation could thus be deferred to the Unicode Categories addon.

Questionable XRegExp Unicode addon ideas:

* New feature: Add support for reparsing tokens, so e.g. `\p{N}` could be implemented to simply return `\p{Nd}\p{Nl}\p{No}`. This could lead to major file-size savings in `unicode-categories.js`. However, it would require new processing to merge code point ranges so that overlapping ranges continue to work correctly when inverted. (E.g., merging inverted ranges of `\x01-\x10` and `\x05-\x15` should result in `\x00\x16-\x20` for max 0x20, not `\x00\x11-\x20\x00-\x04\x16-\x20`.)
* Under the hood: Build and cache all token/alias ranges on first use, not just inverted ranges.

Questionable XRegExp.matchRecursive addon ideas:

* New feature/change: Allow unbalanced delimiters in the target string, and add an option called, e.g., `requireBalance` to the options argument that lets you revert to the handling where scanning past an unbalanced delimiter throws an error.

Share your ideas
----------------

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, [tweet](http://twitter.com/slevithan) me, [email](mailto:steves_list@hotmail.com) me, or fork the repo and start hacking. :)