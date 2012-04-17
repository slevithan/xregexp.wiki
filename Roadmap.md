The changelog for older versions is [here](http://xregexp.com/history/).

Items marked as **DONE** are changes since the last official release (XRegExp 1.5.1), and are available via the [HEAD revision](http://git.io/xregexp).

See also the [release details in Issue #11](https://github.com/slevithan/XRegExp/issues/11#issuecomment-4546884).

XRegExp v2.0.0 planned changes
------------------------------

* **DONE.** Major change: Don't override native methods or allow syntax extensions by default.
* **DONE.** New feature: Add function `XRegExp.install` with options `'natives'` and `'extensibility'` (accepted as an object or string). Allows you to selectively add these optional features on demand. Use the shorthand `'all'` to install all optional features.
  * Option `'natives'` overrides the native methods `RegExp.prototype.exec`/`test` and `String.prototype.match`/`replace`/`split` with fixed/extended versions that support named backreferences and fix numerous cross-browser bugs.
  * Option `'extensibility'` enables `XRegExp.addToken`, which is used by addons to extend XRegExp syntax and flags.
* **DONE.** New feature: Add function `XRegExp.uninstall` with options `'natives'` and `'extensibility'` (accepted as an object or string). Use the shorthand `'all'` to uninstall all optional features.
* **DONE.** New feature: Add function `XRegExp.isInstalled` as a way of checking whether specific optional features are installed.
* **DONE.** New feature: Add new regex flag `n` (also supported via a leading `(?n)`), based on .NET's `ExplicitCapture`/`(?n)` flag. When regexes are built with flag `n`, only explicitly named groups of the form `(?<name>…)` capture a value. This makes unnamed `(…)` parentheses act as noncapturing groups without the syntactic clumsiness of `(?:…)`.
* **DONE.** New feature: Add function `XRegExp.union`, for safely merging strings and regexes into a single pattern. Comes from Ruby. Unlike Ruby, XRegExp officially supports rewriting backreferences in merged patterns.
* **DONE.** New feature: Add function `XRegExp.replace`. Like the fixed `String.prototype.replace` (which is available only after running `XRegExp.install('natives')`), this supports named backreferences in replacement strings and functions, and includes various browser fixes compared to the native `replace`. `XRegExp.replace` additionally includes an optional fourth `scope` argument (accepts values `'one'` [default] and `'all'`) that overrides `/g` when explicitly specified and allows global replacements with nonregex searches.
* **DONE.** New feature: Add function `XRegExp.split` as an alias of the fixed `String.prototype.split` (which is available only after running `XRegExp.install('natives')`).
* **DONE.** New feature: Add function `XRegExp.test`. Like the fixed `RegExp.prototype.test` (which is available only after running `XRegExp.install('natives')`), this fixes browser bugs for the setting of `lastIndex`. It additionally includes optional `pos` and `sticky` arguments, and doesn't use `lastIndex` for its own handling of regexes with `/g`.
* **DONE.** New feature: Make `XRegExp.forEach` return the provided `context` object (allows simplified usage).
* **DONE.** New feature: Expose `XRegExp` as `exports.XRegExp` for CommonJS enviroments.
* **DONE.** New feature: Allow `$0` (not followed by 1-9) and `$00` in replacement text to insert the full match, as alternatives to `$&` and `${0}` (which continue to work).
* **DONE.** Fine tuning: Rename `XRegExp.iterate` as `XRegExp.forEach`.
* **DONE.** Fine tuning: Rename `XRegExp.execAt` as `XRegExp.exec`.
* **DONE.** Fine tuning: Rename `XRegExp.copyAsGlobal` as `XRegExp.globalize`.
* **DONE.** Fine tuning: Remove `XRegExp.freezeTokens` (replaced by `XRegExp.uninstall`).
* **DONE.** Fine tuning: Remove `RegExp.prototype.apply`/`call` (replaced by `XRegExp.prototype.apply`/`call` in the XRegExp Prototype Methods addon).
* **DONE.** Fine tuning: Throw a `SyntaxError` on any use of octals (except `\0` not followed by 0-9) or as-yet-undefined backreferences in an XRegExp pattern, to avoid having the sky fall on your head when you do so. (ES3 removed octals except `\0` from regex syntax, but browsers still support them.)
* **DONE.** Fine tuning: Make escaped letters without native functionality throw a `SyntaxError` (e.g., `\z` throws rather than matching `'z'`), unless they are overridden by XRegExp addons. Make the same apply for `\u` not followed by four hex digits, `\x` not followed by two hex digits, and `\c` not followed by A-Z or a-z. This makes letter escapes safe for future use with new functionality.
* **DONE.** Fine tuning: Make e.g. `$10` in replacement text throw a `SyntaxError` unless there are at least 10 capturing groups. Use e.g. `${1}0` for backreference 1 followed by a literal `0`.
* **DONE.** Fine tuning: Make `$` folllowed by anything that does not make a valid replacement token (e.g., `$!` or `${undefined_name}`) throw a `SyntaxError`, rather than being handled as literal text.
* **DONE.** Fine tuning: Change `XRegExp.addToken` to accept the optional `scope` and `trigger` arguments via an options object.
* **DONE.** Fine tuning: Remove the bitflags `XRegExp.INSIDE_CLASS`/`OUTSIDE_CLASS`. Change token scopes to `'default'`, `'class'`, and `'all'`.
* **DONE.** Fine tuning: Continue to prevent running the XRegExp source script twice, but don't throw an error when it occurs.
* **DONE.** Fine tuning: Make `XRegExp(regexp)` and `XRegExp.globalize` copy regexes using the `RegExp` constructor rather than `XRegExp` if the provided regex was not built by `XRegExp` (i.e., don't look for special tokens).
* **DONE.** Fine tuning: Throw a `SyntaxError` when a regex is compiled with an invalid/unregistered flag. Also applies to flags set via a mode modifier.
* **DONE.** Fine tuning: Add a `customFlags` option to the `XRegExp.addToken` options object, which registers any custom flags used by the token. This avoids throwing a `SyntaxError` when the new flag or flags are used.
* **DONE.** Fine tuning: Throw a `SyntaxError` when duplicate flags are provided to the `XRegExp` constructor, as recent browsers do for `RegExp`.
* **DONE.** Fine tuning: Make `XRegExp.exec`'s fourth argument (`sticky`) officially support the string `'sticky'` as a way to enable sticky mode, as a more readable alternative to Boolean `true`. (Already works in previous versions since nonempty strings are truthy.)
* **DONE.** Fine tuning: Allow `XRegExp()`, equivalent to `XRegExp('')` (following `RegExp`).
* **DONE.** Fine tuning: Move the (commented out) backward compatibility layer for v1.x.x to the new script `backcompat.js`.
* **DONE.** Fix: Assign any added `XRegExp.prototype` properties to new XRegExp regex instances. (This didn't automatically work before because of JavaScript's rules about constructors that return nonprimitive values.) `RegExp` objects copied via `XRegExp(regexp)` or `XRegExp.globalize` will also automatically get these properties.
* **DONE.** Fix: Make named backreferences consistently refer to the last group with a given name, if more than one named capture uses the same name. `XRegExp("(?<n>a)(?<n>b)\\k<n>").test("abb") == true`, `result.n` is `'b'`, etc.
* **DONE.** Fix: Let user-added custom flags be included in a leading mode modifier.
* **DONE.** Fix: Throw a `SyntaxError` if a bare integer is used as a capture name (e.g., `(?<1>…)`), to avoid incorrect lookups since named backreferences are added as properties of match arrays.
* **DONE.** Fix: Make `\k<1>` (where `1` is any integer) reference capturing group number 1 (even if the first capturing group has a defined name). Previously, it could only reference a capturing group explicitly named `1`.
* **DONE.** Fix: Make `\k<…>` with a number or name that references an as-yet-undefined group an error. Previously, `\k<name>(?<name>…)` was not an error but did not work as expected.
* **DONE.** Fix: Make backreferences in replacement text that use the curly brace syntax and refer to nonparticipating capturing groups return an empty string rather than `'undefined'`.
* **DONE.** Fix: Make the `sticky` argument of `XRegExp.exec` override flag `y` when explicitly specified as `false`.
* **DONE.** Fix: Correct the handling of `split` when it's provided a very large number as its `limit` argument (e.g., `Infinity` or `Math.pow(2,32)+1`), converting to a very small number per the spec rules.
* **DONE.** Under the hood: Make it easy for XRegExp to be renamed, by simply editing the variable definition at the top of the file.

XRegExp Unicode Base v1.0.0 planned changes
-------------------------------------------

* **DONE.** New feature: Add support for `\u{…}` in XRegExp regexes. Performs Unicode code point matching (via surrogate pairs for astral characters). Takes a 1-6 digit hex number from `0` to `10FFFF`. (Comes from accepted ES6 proposals.)
* **DONE.** New feature: Add support for Unicode property aliases, and use this to allow `\p{Letter}` in addition to `\p{L}`.
* **DONE.** Fine tuning: Make `XRegExp.addUnicodePackage` throw an error if extensibility is not installed.
* **DONE.** Fix: Add scripted range inversion to allow negated Unicode properties in character classes. No more need to use `[^\p{L}\p{N}]` instead of `[\P{L}\P{N}]`.
* **DONE.** Under the hood: Add support for XRegExp v2.0.0 making extensibility an optional feature.
* **DONE.** Tools: Add Unicode category and script range generators, to allow more easily updating when new versions of Unicode are released.

XRegExp Unicode Categories/Scripts/Blocks v1.2.0 planned changes
----------------------------------------------------------------

* **DONE.** New feature: Allow use of the official full Unicode category names (e.g., `\p{Uppercase_Letter}` instead of `\p{Lu}`).
* **DONE.** Under the hood: Add support for XRegExp v2.0.0 making extensibility an optional feature.

XRegExp.matchRecursive v0.2.0 planned changes
----------------------------------------------

* **DONE.** Fine tuning: Make results in detail mode more user friendly by returning an array of objects with named properties rather than an array of arrays.
* **DONE.** Fine tuning: Remove the (never officially supported) ability to provide delimiters as regex objects.
* **DONE.** Fix: Allow flag `m` when using `escapeChar` (previously threw a descriptive error).
* **DONE.** Fix: Allow backreferences in the `left` and `right` delimiters when using `escapeChar`.

XRegExp new planned addons
--------------------------

* **DONE.** New addon: Add *XRegExp Unicode Properties* that includes the remaining nine properties required for Level-1 Unicode support: `Alphabetic`, `Uppercase`, `Lowercase`, `White_Space`, `Noncharacter_Code_Point`, `Default_Ignorable_Code_Point`, `Any`, `ASCII`, and `Assigned`.
* **DONE.** New addon: Add *XRegExp.build* (based on Lea Verou's [RegExp.create](http://lea.verou.me/2011/03/create-complex-regexps-more-easily/)) for building regexes using named subpatterns.
* **DONE.** New addon: Add *XRegExp Prototype Methods* that adds a collection of methods to be inherited by XRegExp regexes: `apply`, `call`, `forEach`, `globalize`, `xexec`, and `xtest`.
* **DONE.** New addon: Add *XRegExp BackCompat* for backward compatibility with XRegExp v1.x.x.

XRegExp tests and docs planned changes
--------------------------------------

* Docs: Update the documentation on [xregexp.com](http://xregexp.com/) for XRegExp v2.0.0 and the latest addons (pending final release).

The rest of these may be delayed until after the v2.0.0 release:

* Tests: Complete the XRegExp unit test suite. Some aspects don't yet have tests.
* Tests: Split XRegExp test modules into separate `.js` files.
* Tests: Add unit tests for all XRegExp addons.
* Docs: Add changelogs for XRegExp Unicode Base and XRegExp.matchRecursive, going back as far as possible.

XRegExp v2.1.0 planned changes
------------------------------

* New feature: Add function `XRegExp.matchAll` (same as `String.prototype.match` with `/g` except it returns an empty array if no match is found, doesn't require `/g`, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, includes optional `pos` and `sticky` arguments, and fixes browser bugs for setting of `lastIndex` compared to the native `match`). Available without having to run `XRegExp.install('natives')`. There will be no `XRegExp.match` ([rationale](http://blog.stevenlevithan.com/archives/fixing-javascript-regexp)).
* New feature: Add function `XRegExp.search` (same as `String.prototype.search` except it includes optional `pos` and `sticky` arguments, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, and fixes any `lastIndex` browser bugs). Available without having to run `XRegExp.install('natives')`.
* New feature: Round out support for optional `pos` and `sticky` arguments by adding them to `XRegExp.forEach`/`replace`/`split`. (`XRegExp.exec`/`test` already include them.)
* New feature: Optionally allow specifying the optional `pos` and `sticky` arguments for `XRegExp.exec`/ `test`/ `replace`/ `search`/ `split`/ `matchAll`/ `forEach` using an options object. `XRegExp.replace` will additionally use this for its optional `scope` argument, and `XRegExp.forEach` for its optional `context` argument. E.g.: `XRegExp.replace(str, search, replacement, {scope:'all', pos:0, sticky:true});`
* New feature: Add flag `y` from Firefox 3+ and ES6 proposals. By default, this will work only via XRegExp functions for browsers that don't support it natively. Using `XRegExp.install('natives')` will bring `y` flag support to native methods in all browsers (though the `<regexp>.sticky` property will be present only when supported natively). Flag `y` will work by implicitly setting the `sticky` argument built into XRegExp functions to `true` (though the argument will override when explicitly specified).
* New feature: Add function `XRegExp.addReplacementTextToken` ([details](https://github.com/slevithan/XRegExp/commit/e7c3b362cd95355a54a232c38d1e4cdc19aee557#L1L433)) to allow extenting XRegExp replacement text syntax. Use this internally to handle XRegExp's existing syntax.

&c
---

Questionable XRegExp ideas:

* New feature: Add an option to the `XRegExp.addToken` options object (perhaps bool `reparseOutput`) that lets a token's output be reprocessed. This would allow more complex/robust chaining of new syntax tokens. E.g., `[:alnum:]` could return `\p{L}\p{M}\p{Nd}`, and the actual range generation could thus be deferred to the Unicode Categories addon.
* New feature: Add a function to merge multiple regexes. This would basically `join` them using `|` while accurately rewriting backreferences (including `<xregexp>.xregexp.captureNames`). Existing flags and leading mode modifiers would be ignored in favor of a new set of flags provided at merge time. (Note: This would allow addon XRegExp.matchRecursive to support backreferences in delimiter patterns when using `escapeChar`.)

Questionable XRegExp Unicode addon ideas:

* New feature: Add support for reparsing tokens, so e.g. `\p{N}` could be implemented to simply return `\p{Nd}\p{Nl}\p{No}`. This could lead to major file-size savings in `unicode-categories.js`. However, it would require new processing to merge code point ranges so that overlapping ranges continue to work correctly when inverted. I.e., ranges `\x01-\x10` and `\x05-\x15` should become `\x00\x16-\x20`, not `\x00\x11-\x20\x00-\x04\x16-\x20`.
* Under the hood: Build and cache all token/alias ranges on first use, not just inverted ranges.

Questionable XRegExp.matchRecursive addon ideas:

* New feature/change: Allow unbalanced delimiters in the target string, and add an option called e.g. `requireBalance` to the options argument that lets you revert to the handling where passing an unbalanced delimiter throws an error.

Share your ideas
----------------

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, [tweet](http://twitter.com/slevithan) me, [email](mailto:steves_list@hotmail.com) me, or fork the repo and start hacking. :)