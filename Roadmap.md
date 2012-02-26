Changes planned for XRegExp 2.0
-------------------------------

* New feature: Don't override native methods by default. Add a new function called `XRegExp.extendNatives` (other possible names are `overrideNatives` or `fixNatives`) for people who still want to do this.
* New feature: Move the fixed natives to `XRegExp.split`, `XRegExp.replace`, `XRegExp.match`, `XRegExp.exec`, and `XRegExp.test`.
* Fine tuning: Rename `XRegExp.execAt` as `XRegExp.exec`.
* New feature: Add `pos` and `anchored` arguments to `XRegExp.test` (as with `XRegExp.exec`).
* Fine tuning: Make `XRegExp` a subclass of `RegExp`.
* Fine tuning: Move the `apply` and `call` methods from `RegExp.prototype` to `XRegExp.prototype`. Only regexes created with `new XRegExp(...)` will have these methods.
* Fine tuning: Make the `apply` and `call` methods call `XRegExp.test` rather than `XRegExp.exec`.
* Fine tuning: Rename `XRegExp.copyAsGlobal` as `XRegExp.globalize`.
* Fine tuning: Make `XRegExp(regexp)`, `XRegExp.globalize`, and possibly the internal `clone` function use the `RegExp` constructor rather than `XRegExp` if the provided regex was not built by `XRegExp` (i.e., don't reparse the source).
* Fine tuning: Use `if (typeof XRegExp === "undefined") {function (undefined) {...}();}` to prevent running twice, rather than throwing an error.
* Fine tuning: Use ECMAScript 5 strict mode (`"use strict"`).
* Tests: Update tests to support the changes listed here.
* Compatibility: Update the (commented out) compatibility layer, to make upgrading painless for existing users.


Potential XRegExp changes (not yet sure about these)
----------------------------------------------------

* Fine tuning: Rename `XRegExp.iterate` as `XRegExp.forEach`?
* New feature: Add CommonJS support?
* New feature: Store native methods at `XRegExp.natives` (e.g., `XRegExp.natives.split`), which would still be available after running `XRegExp.extendNatives`?
* New feature: Add a function that generates regexes for numeric ranges?
* Fine tuning: Throw a more descriptive error when `XRegExp.matchChain` is passed an empty chain array?
* Fine tuning: Add `{` and `}` to `flagClip`, to reserve `{..}` for use with possible future multicharacter flags?
* Fine tuning: Move `_xregexp` properties to come from `XRegExp.prototype`?
* New feature: Allow names to optionally be provided with tokens added via `XRegExp.addToken`, so you can check whether a particular token is active (unnamed tokens can be listed as token-1, token-2, etc.; conflicting names added as tokenname-2, etc.)?
* Fine tuning: Replace the optional arguments for `XRegExp.addToken` (`scope`, `trigger`, maybe `name`) with an optional, third `options` object argument?
* Fine tuning: Add a new `addFlag` function (either internal or public as `XRegExp.addFlag`), remove `this.hasFlag` from `XRegExp.addToken` context, and re-engineer things to track any custom flags added in tokens, to allow throwing errors on unknown flags? This would also allow running flag handlers first (probably a good idea) and testing for flags before running their search patterns.
* New feature: Add a new plugin called, e.g., xregexp-moretokens.js or xregexp-kitchensink.js, that adds support for a large-ish collection of features from other regex flavors (see [API/#addToken](http://xregexp.com/api/#addToken) and [API/token examples](http://xregexp.com/api/token_examples/) for starters/ideas)?


Changes planned for XRegExp's Unicode plugin 1.0
------------------------------------------------

* New feature: Add scripted range inversion to allow negated Unicode tokens in character classes. Untested/incomplete code changes to make this work:
	* In `XRegExp.addUnicodePackage`:
		* Remove: `codePoint = /\w{4}/g`
		* Remove: `unicode[name] = pack[p].replace(codePoint, "\\u$&");`
		* Add: `unicode[name] = expand(pack[p]); unicode["^" + name] = expand(invert(pack[p]));`
	* Add function `expand`: `function (str) {return str.replace(/\w{4}/g, "\\u$&");}`
	* Add function `invert`:
		function (range) {
			var regex = /(\w{4})(?:-(\w{4}))?/, output = [], lastValue = 0, m;
			while (m = regex.exec(range)) {
				/* TODO: Add range inversion code here to make this work */
				lastValue = dec(m[2] || m[1]);
			}
			return output.join("");
		}
	* Add function `dec`: `function (hex) {return parseInt(hex, 16);}`
	* Add function `hex`: `function (dec) {return pad(parseInt(dec, 10).toString(16));}`
	* Add function `pad`: `function (str) {while (str.length < 4) str = "0" + str; return str;}`
	* In the Unicode class handler token function:
		* Add: `var inv = negated ? "^" : "";`
		* Remove: `if (negated && scope === XRegExp.INSIDE_CLASS) throw...`
		* Remove: `return scope === XRegExp.OUTSIDE_CLASS ? "[" + (negated ? "^" : "") + unicode[item] + "]" : unicode[item];`
		* Add: `return scope === XRegExp.INSIDE_CLASS ? unicode[inv + item] : "[" + inv + unicode[item] + "]";`


Potential XRegExp Unicode plugin changes (not yet sure about these)
-------------------------------------------------------------------

* New feature: Add support for Unicode astral characters, using surrogate pairs?
* Build: Add scripts to generate the Unicode ranges when new versions of Unicode are released?


Changes planned for XRegExp's Match Recursive plugin 0.1.2
----------------------------------------------------------

* Fine tuning: Replace `XRegExp.copyAsGlobal` with `XRegExp.globalize`.


Changes planned for XRegExp's tests and documentation
-----------------------------------------------------

* Tests: Add more unit tests. Many parts of the library don't yet have tests (marked in tests.html with `// TODO: Add tests`).
* Docs: Update and complete documentation on xregexp.com.
* Docs: Add a changelog for the Unicode plugin, going back at least to version 0.2.1.
