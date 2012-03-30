Items marked as **DONE** are changes since the last official release ([XRegExp 1.5.1](http://xregexp.com/xregexp.js)), and are available via the [HEAD revision](http://git.io/xregexp).

XRegExp v2.0.0 planned changes
------------------------------

* **DONE.** New feature: Expose `XRegExp` as `exports.XRegExp` for CommonJS enviroments.
* **DONE.** New feature: Add function `XRegExp.install` with options `'natives'`, `'methods'`, and `'extensibility'` (accepted as an object or string). Allows you to selectively add these optional features on demand. Use the shorthand `'all'` to install all optional features. `XRegExp.install('natives methods extensibility')` will be added to `backcompat.js`.
  * Option `'natives'` overrides native methods `RegExp.prototype.exec`/`test` and `String.prototype.match`/`replace`/`split` with fixed/extended versions that support named backreferences and fix a variety of cross-browser bugs.
  * Option `'methods'` copies the `XRegExp.prototype.apply`/`call` methods to `RegExp.prototype`.
  * Option `'extensibility'` enables `XRegExp.addToken`, which is used by addons to extend XRegExp syntax and flags.
* **DONE.** New feature: Add function `XRegExp.uninstall` with options `'natives'`, `'methods'`, and `'extensibility'` (accepted as an object or string). Use the shorthand `'all'` to uninstall all optional features.
* **DONE.** New feature: Add function `XRegExp.isInstalled` as a way of checking whether specific optional features are installed.
* **DONE.** New feature: Add new regex flag `n` (also supported via a leading `(?n)`), based on .NET's `ExplicitCapture`/`(?n)` flag. When regexes are built with flag `n`, only explicitly named groups of the form `(?<name>…)` capture a value. This allows unnamed parentheses to act as noncapturing groups without the syntactic clumsiness of `(?:…)`.
* **DONE.** New feature: Add function `XRegExp.replace`. Like the fixed `String.prototype.replace` (which is available only after running `XRegExp.install('natives')`), this supports named backreferences in replacement strings and functions, and includes various browser fixes compared to the native `replace`. `XRegExp.replace` additionally includes an optional fourth `scope` argument (accepts values `'one'` [default] and `'all'`) that overrides `/g` when explicitly specified and allows global replacements with nonregex searches.
* **DONE.** New feature: Add function `XRegExp.split` as an alias of the fixed `String.prototype.split` (which is available only after running `XRegExp.install('natives')`).
* **DONE.** New feature: Make `XRegExp.forEach` return `context` (allows simplified usage).
* **DONE.** New feature: Throw a `SyntaxError` on any use of octals (except `\0` not followed by 0-9) or as-yet-undefined backreferences in an XRegExp pattern, to avoid having the sky fall on your head when you do so. (ES3 removed octals except `\0` from regex syntax, but browsers still support them.)
* **DONE.** New feature: Make letter identity escapes without native functionality (e.g., `\p`) throw a `SyntaxError`, unless they are overridden by XRegExp addons. Make the same apply for `\u` not followed by four hex numbers, `\x` not followed by two hex numbers, and `\c` not followed by A-Z or a-z. This makes letter escapes safe for future use with new functionality. XRegExp will automatically allow future native handling to take over if an escaped letter does not natively match itself or an escaped version of itself.
* **DONE.** New feature: Let any native and custom flags except `g` or `y` be added using a leading mode modifier, not just `[imsx]+`.
* **DONE.** Fine tuning: Rename `XRegExp.iterate` as `XRegExp.forEach`. Move the alias `iterate` to `backcompat.js`.
* **DONE.** Fine tuning: Rename `XRegExp.execAt` as `XRegExp.exec`. Move the alias `execAt` to `backcompat.js`.
* **DONE.** Fine tuning: Rename `XRegExp.copyAsGlobal` as `XRegExp.globalize`. Move the alias `copyAsGlobal` to `backcompat.js`.
* **DONE.** Fine tuning: Move `XRegExp.freezeTokens` to `backcompat.js`. Calling it will run `XRegExp.uninstall('extensibility')`. (If you still want it to be irreversible, you'll need to `delete XRegExp.install` afterward.)
* **DONE.** Fine tuning: Change `XRegExp.addToken` to accept the optional `scope` and `trigger` arguments via an options object.
* **DONE.** Fine tuning: Remove bitflags `XRegExp.INSIDE_CLASS` and `XRegExp.OUTSIDE_CLASS`. Change token scopes to `'default'`, `'class'`, and `'all'`.
* **DONE.** Fine tuning: Add `XRegExp.prototype.apply`/`call` methods (moved from `RegExp.prototype`). `RegExp` objects copied via `XRegExp(regexp)` or `XRegExp.globalize` will also automatically get these methods. (`XRegExp.install('methods')` will copy `apply`/`call` to `RegExp.prototype`; `backcompat.js` will run this automatically.)
* **DONE.** Fine tuning: Make the `apply` and `call` methods run `test` rather than `exec`.
* **DONE.** Fine tuning: Continue to prevent running the XRegExp source script twice, but don't throw an error when it occurs.
* **DONE.** Fine tuning: Make `XRegExp(regexp)` and `XRegExp.globalize` copy regexes using the `RegExp` constructor rather than `XRegExp` if the provided regex was not built by `XRegExp` (i.e., don't look for special tokens).
* **DONE.** Fine tuning: Make `XRegExp.exec`'s fourth argument (`sticky`) officially support the string `'sticky'` as a way to enable sticky mode, as a more readable alternative to Boolean `true`. (Already works in previous versions since nonempty strings are truthy.)
* **DONE.** Fine tuning: Allow `XRegExp()`, equivalent to `XRegExp('')` (following `RegExp`).
* **DONE.** Fine tuning: Move the (commented out) backward compatibility layer to a separate file (`backcompat.js`).
* **DONE.** Fix: Throw a `SyntaxError` if a bare integer is used as a capture name (e.g., `(?<1>…)`), to avoid incorrect lookups since named backreferences are added as properties of match arrays.
* **DONE.** Fix: Make `\k<1>` (where `1` is any integer) reference capturing group number 1 (even if the first capturing group has a defined name). Previously, it could only reference a capturing group explicitly named `1`.
* **DONE.** Fix: Make `\k<…>` with a number or name that references an as-yet-undefined group an error. Previously, `\k<name>(?<name>…)` was not an error but did not work as expected.
* **DONE.** Fix: Correct the handling of `split` when it's provided a very large number as its `limit` argument (e.g., `Infinity` or `Math.pow(2,32)+1`), converting to a very small number per the spec rules.
* **DONE.** Under the hood: Make it easy for XRegExp to be renamed, by simply editing the variable definition at the top of the file.
* **DONE.** Under the hood: Standardize and flesh out inline comments.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).
* Fine tuning: Add a `customFlags` option to the `XRegExp.addToken` options object, which registers any custom flags used by the token. Use as a hook to internally track any added custom flags, and throw a `SyntaxError` when a regex is compiled with an invalid/unknown flag. Continue to allow flags `y` and `u` when supported natively (future-proofing for ES6).
* Fine tuning: Throw a `SyntaxError` when duplicate flags are provided to `XRegExp`, as recent browsers do for `RegExp`.
* Fine tuning: If and when `\u{…}` (code point matching) and `(?<=` or `(?<!` (lookbehind) are supported natively in future browsers (both are accepted ES6 proposals), let them be handled correctly in edge cases where their syntax partly overlaps with user-provided custom tokens (future-proofing for ES6).
* Under the hood: Where possible, consider using `XRegExp.exec` with `pos`, rather than relying on `XRegExp.globalize` and `lastIndex`.

XRegExp v2.1.0 planned changes
------------------------------

* New feature: Add function `XRegExp.test` (same as `RegExp.prototype.test` except it includes optional `pos` and `sticky` arguments, doesn't use `lastIndex` for its own handling, and fixes browser bugs for setting of `lastIndex` compared to the native `test`). Available without having to run `XRegExp.install('natives')`.
* New feature: Add function `XRegExp.matchAll` (same as `String.prototype.match` with `/g` except it returns an empty array if no match is found, doesn't require `/g`, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, includes optional `pos` and `sticky` arguments, and fixes browser bugs for setting of `lastIndex` compared to the native `match`). Available without having to run `XRegExp.install('natives')`. There will be no `XRegExp.match` ([rationale](http://blog.stevenlevithan.com/archives/fixing-javascript-regexp)).
* New feature: Add function `XRegExp.search` (same as `String.prototype.search` except it includes optional `pos` and `sticky` arguments, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, and fixes any `lastIndex` browser bugs). Available without having to run `XRegExp.install('natives')`.
* New feature: Round out support for optional `pos` and `sticky` arguments by adding them to `XRegExp.forEach`, `XRegExp.replace`, and `XRegExp.split`. (`XRegExp.exec` already includes them.)
* New feature: Optionally allow specifying the optional `pos` and `sticky` arguments for `XRegExp.exec`/ `test`/ `replace`/ `search`/ `split`/ `matchAll`/ `forEach` using an options object. `XRegExp.replace` will additionally use this for its optional `scope` argument, and `XRegExp.forEach` for its optional `context` argument. E.g.:
```js
XRegExp.replace(str, search, replacement, {
	scope: 'all',
	pos: 0,
	sticky: true
});
```
* New feature: Add flag `y` from Firefox 3+ and ES6 proposals. By default, this will work only via XRegExp functions for browsers that don't support it natively. Using `XRegExp.install('natives')` will bring `y` flag support to native methods in all browsers (though the `<regexp>.sticky` property will be present only when supported natively). Flag `y` will work by implicitly setting the `sticky` argument built into XRegExp functions to `true` (though the argument will override when explicitly specified).
* New feature: Add function `XRegExp.addReplacementTextToken` to allow extenting XRegExp replacement text syntax. Will look like ([details](https://github.com/slevithan/XRegExp/commit/e7c3b362cd95355a54a232c38d1e4cdc19aee557#L1L433)):
```js
XRegExp.addReplacementTextToken(
	/regex/,
	function (tokenMatch, strMatchArgs) {
		// can access this.postproc (null; can set as func) and this.captureNames
		return "replacement-str";
	},
	{trigger: function () {return bool;}}
);
```

XRegExp Unicode Base v1.0.0 planned changes
-------------------------------------------

* **DONE.** New feature: Add scripted range inversion to allow negated Unicode tokens in character classes.
* **DONE.** New feature: Add support for Unicode token aliases, and use this to allow `\p{Letter}` in addition to `\p{L}`.
* **DONE.** Fine tuning: Make `XRegExp.addUnicodePackage` throw an error if extensibility is not installed.
* **DONE.** Under the hood: Add support for XRegExp v2.0.0 making extensibility an optional feature.
* **DONE.** Under the hood: Make it easy to augment XRegExp when it's been renamed, by simply editing the variable passed in.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).
* **DONE.** Tools: Add Unicode category and script range generators, to allow more easily updating when new versions of Unicode are released.
* New feature: Add function `String.fromCodePoint(cp0, cp1, …)`, if not already present. Comes from accepted ES6 proposals. Accepts integers between `0` and `0x10FFFF`. If the integer is in the surrogate range, it will produce an unpaired surrogate.
* New feature: Add function `String.prototype.codePointAt(pos)`, if not already present. Comes from accepted ES6 proposals. Here `pos` is the code *unit* position. If it's the second surrogate of a pair or an unpaired starting surrogate, it will return the code unit of the surrogate.
* New feature: Add XRegExp syntax token `\u{…}` for code point matching (via surrogate pairs for astral characters). Takes a hex number from `0` to `10FFFF`.

XRegExp Unicode addon packages planned changes
----------------------------------------------

* **DONE.** New package: Add file `unicode-properties.js` that includes the remaining properties required for Level 1 Unicode support (detailed in UTS#18 RL1.2): `Alphabetic`, `Uppercase`, `Lowercase`, `White_Space`, `Noncharacter_Code_Point`, `Default_Ignorable_Code_Point`, `ANY`, `ASCII`, and `ASSIGNED`.
* **DONE.** New feature: Allow use of official full Unicode category names (e.g., `\p{Uppercase Letter}` instead of `\p{Lu}`).
* **DONE.** Under the hood: Add support for XRegExp v2.0.0 making extensibility an optional feature.
* **DONE.** Under the hood: Make it easy to augment XRegExp when it's been renamed, by simply editing the variable passed in.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).

XRegExp.matchRecursive v0.2.0 planned changes
----------------------------------------------

* **DONE.** New feature: Allow flag `m` when using `escapeChar` (previous versions throw a descriptive error).
* **DONE.** Fine tuning: Remove the (never officially supported) ability to provide delimiters as regex objects.
* **DONE.** Fix: Throw a descriptive error if using `escapeChar` and the right delimiter uses backreferences.
* **DONE.** Under the hood: Use `XRegExp.exec` with `pos` and `sticky`, rather than relying on the fixed/extended `RegExp.prototype.exec`, `lastIndex`, and string slicing.
* **DONE.** Under the hood: Make it easy to augment XRegExp when it's been renamed, by simply editing the variable passed in.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).

XRegExp tests and docs planned changes
--------------------------------------

* Tests: Complete the XRegExp unit test suite. Some aspects don't yet have tests (marked in `tests.js` with `// TODO: Add tests`).
* Tests: Split XRegExp test modules into separate `.js` files.
* Tests: Add unit tests for the XRegExp Unicode Base addon.
* Tests: Add unit tests for the XRegExp.matchRecursive addon.
* Tests: Add unit tests for the XRegExp.build addon.
* Docs: Update documentation on [xregexp.com](http://xregexp.com/) for v2.0.0 (pending release).
* Docs: Add a changelog for XRegExp Unicode Base, going back to at least v0.2.1.
* Docs: Add a changelog for XRegExp Match Recursive, going back to at least v0.1.1.

Questionable XRegExp ideas
--------------------------

Not yet sure whether these are good ideas:

* New feature: Add a function to merge multiple regexes. This would basically `join` them using `|` while accurately rewriting backreferences (including `<xregexp>.xregexp.captureNames`). Existing flags and leading mode modifiers would be ignored in favor of a new set of flags provided at merge time. (Note: This would allow XRegExp Match Recursive to support backreferences in delimiter patterns when using `escapeChar`.)
* New feature: Add support for atomic groups: `(?>…)`. Because atomic groups would be translated into backreferences to captures within lookahead, they could be supported only when using explicit capture mode (flag `n`). (This would require the ability for token handlers to modify the full dynamic pattern under construction. Recursive parsing could be avoided by tracking the number of open subgroups and their positions on the token handler context object.)
* New feature: Add a `name` option to the `XRegExp.addToken` options object. Overload `XRegExp.isInstalled` to allow checking whether a particular token is active via `XRegExp.isInstalled('token:name')`. Overload `XRegExp.uninstall` to allow removing specific tokens via `XRegExp.uninstall('token:name')`. Overload `XRegExp.install` to allow re-adding built-in tokens via `XRegExp.install('token:name')`. (No special handling for unnamed tokens or name conflicts.)
* New feature: Add new replacement text tokens for `XRegExp.replace`: `$#` (auto-incrementing number with index `1`; also `${##}`, `${###}`, etc. for `0`-padded incrementing numbers), `$u` (uppercase the next character), `$U` (uppercase until `$E`), `$l` (lowercase the next character), `$L` (lowercase until `$E`), `$E` (end `$U` and `$L`), and `$+` (highest-numbered participating group). Case-changing tokens are useful with backreferences.

Questionable XRegExp Unicode Base ideas
---------------------------------------

* Fine tuning: If the character preceding or following a Unicode token is contextually a range-creating hyphen in a character class, throw a `SyntaxError`. The check would require XRegExp to add `pattern`/`pos` or `leftContext`/`rightContext` properties (based on the dynamic rather than original pattern) to token handler context.
* Under the hood: Build and cache all token/alias ranges on first use, not just inverted ranges.

Have a great idea?
------------------

Open a [new issue](https://github.com/slevithan/XRegExp/issues/new) here on GitHub, [tweet](http://twitter.com/slevithan) me, or [email](mailto:steves_list@hotmail.com) me.