Items marked as **DONE** are changes since the last official release ([XRegExp 1.5.1](http://xregexp.com/xregexp.js)), and are available via the [HEAD revision](http://git.io/xregexp).

## XRegExp 1.6 planned changes
* **DONE.** Fine tuning: Continue to prevent running twice, but don't throw an error when it occurs.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`"use strict"`).
* **DONE.** Under the hood: Move the (commented out) backward compatibility layer to a separate file (`backcompat.js`).
* **DONE.** Fine tuning: Make the `apply` and `call` methods run `test` rather than `exec`.
* **DONE.** Fine tuning: Allow `XRegExp()`, equivalent to `XRegExp("")` (following `RegExp`).
* **DONE.** Fine tuning: Rename `XRegExp.copyAsGlobal` as `XRegExp.globalize`. Keep `copyAsGlobal` as a deprecated alias.
* **DONE.** Fine tuning: Rename `XRegExp.iterate` as `XRegExp.forEach`. Keep `iterate` as a deprecated alias.
* **DONE.** Fine tuning: Rename `XRegExp.execAt` as `XRegExp.exec`. Keep `execAt` as a deprecated alias.
* **DONE.** Fine tuning: Make `XRegExp.forEach` return `context` (allows simplified usage).
* **DONE.** Fine tuning: Make `XRegExp(regexp)` and `XRegExp.globalize` copy regexes using the `RegExp` constructor rather than `XRegExp` if the provided regex was not built by `XRegExp` (i.e., don't look for special tokens or add special properties).
* New feature: Add `XRegExp.replace`, and deprecate the use of alias `RegExp.prototype.replace` for its browser fixes and named/delimited backreferences (preparing for v2.0).
* New feature: Add `XRegExp.split`, and deprecate the use of alias `String.prototype.split` for its browser fixes (preparing for v2.0).
* New feature: Add `XRegExp.test` (with `pos` and `anchored` arguments, and not using `lastIndex` for its own handling, like `XRegExp.exec`), and deprecate the use of `RegExp.prototype.test` for its browser fixes (preparing for v2.0).
* New feature: Add `package.json` and npm support.
* Under the hood: Standardize inline comments, allowing auto-generated API docs.
* Under the hood: Where possible, use `XRegExp.exec` with `pos`, rather than relying on `XRegExp.globalize` and `lastIndex`.

## XRegExp 2.0 planned changes

* New feature: Don't override native methods by default. Add a new method called `XRegExp.extendNatives` (other possible names are `overrideNatives`, `fixNatives`, or `install('native-extensions')`) for people who still want to do this. `backcompat.js` will run `XRegExp.extendNatives` automatically.
    * There will be no `XRegExp.match` ([rationale](http://blog.stevenlevithan.com/archives/fixing-javascript-regexp)), but rather `XRegExp.matchAll` (see below). The fixed/extended version of `RegExp.prototype.match` will no longer be accessible unless you run `XRegExp.extendNatives`.
    * After running `XRegExp.extendNatives`, `RegExp.prototype.exec` and `RegExp.prototype.test` will not get `pos` and `anchored` arguments like `XRegExp.exec` and `XRegExp.test` do.
    * After running `XRegExp.extendNatives`, `RegExp.prototype.exec` and `RegExp.prototype.test` will continue to use `lastIndex` for their own handling per the ES spec, unlike the explicitly controlled (less "magical") `XRegExp.exec` and `XRegExp.test`.
* New feature: Add `XRegExp.matchAll` (same as `match` with `/g` except it returns an empty array if no match is found, and of course doesn't require `/g`).
* Fine tuning: Make `XRegExp` a proper subclass of `RegExp`.
* Fine tuning: Move the `apply` and `call` methods from `RegExp.prototype` to `XRegExp.prototype`. Only regexes created with `new XRegExp(..)` will have these methods. `backcompat.js` will add them back to `RegExp.prototype`.
* Fine tuning: Move the deprecated aliases `XRegExp.copyAsGlobal`, `XRegExp.iterate`, and `XRegExp.execAt` to `backcompat.js`.

### Questionable XRegExp ideas

I'm listing these here for feedback, etc., but I haven't yet decided whether they are good ideas:

* New feature: Store native methods at `XRegExp.natives` (e.g., `XRegExp.natives.split`), which would still be available after running `XRegExp.extendNatives`.
* New feature: Add a method that generates regexes for numeric ranges.
* Fine tuning: Throw a more descriptive error when `XRegExp.matchChain` is passed an empty chain array.
* Fine tuning: Make `_xregexp` properties originate from `XRegExp.prototype`.
* Fine tuning: Don't allow flags `{` and `}`, to reserve `{..}` for use with possible future multicharacter flags. (Implementation: In `XRegExp`, make `flags = flags ? flags.replace(/[{}]/g, "") : ""`.)
* Fine tuning: Throw a `SyntaxError` when duplicate flags are provided to `XRegExp`, as modern browsers do for `RegExp`. This would require special handling for `<context>.setFlag` (to prevent `new XRegExp("(?i)", "i")` from throwing) and in the internal `clone` function (to prevent `new XRegExp("", "g").globalize()` from throwing).
* New feature: Allow names to optionally be provided with tokens added via `XRegExp.addToken`, so you can check whether a particular token is active (unnamed tokens can be listed as `token-1`, `token-2`, etc.; conflicting names added as `tokenname-2`, etc.).
* Fine tuning: Replace the optional arguments for `XRegExp.addToken` (`scope`, `trigger`, maybe `name`) with an optional, third `options` object argument.
* Fine tuning: Add a new internal `addFlag` function, remove `this.hasFlag` from `XRegExp.addToken` context, and re-engineer things to track any custom flags added in tokens, to allow throwing errors on unknown flags. This would also allow running flag handlers first (probably a good idea) and testing for flags before running their search patterns.
* Fine tuning: Consider the possible benefits of using ES5 writable/enumerable/configurable controls.
* New feature: Add a `sticky` argument to `XRegExp.forEach` (following `XRegExp.exec`).
* New feature: Add `XRegExp.search` (following `String.prototype.search`).
* New feature: Add a method to combine multiple regexes. This would basically OR them together (`|`) while accurately rewriting backreferences. For simplicity, backreference positions could be tracked at regex compile time within `_xregexp` (in which case, regexes not compiled by `XRegExp` would either have to have their source recompiled as an `XRegExp` pattern or throw an error stating that only `XRegExp`s can be merged). A new set of flags would have to be provided at merge time.
    * For XRegExp's Match Recursive addon, this would allow supporting backreferences within delimiter patterns when using `escapeChar`.
* <del>New feature: Add manual support for flag `y` (`sticky`) in all XRegExp methods, for browsers that don't support it natively. This might be a bad idea since, unlike other nonnative XRegExp flags, it wouldn't automatically work with nonextended native methods (not to mention the added complexity).</del>
* <del>New feature: Add support for *leading* positive and negative lookbehind ([rough implementation strategy](http://blog.stevenlevithan.com/archives/mimic-lookbehind-javascript)). This is probably a bad idea since, unlike other nonnative XRegExp syntax (excluding named capture), it wouldn't automatically work with nonextended native methods, it would require significant added complexity (partly due to the necessity of recursively matching the lookbehind pattern's parentheses with support for nested groups), it wouldn't support backreferences to captures within lookahead, and it would likely create confusion since it would only support lookbehind that appears at the very beginning and/or end of a pattern.</del>

## XRegExp Unicode Base 1.0 planned changes

* **DONE.** Fine tuning: Use ECMAScript 5 strict mode (`"use strict"`).
* New feature: Add scripted range inversion to allow negated Unicode tokens in character classes.

### Questionable XRegExp Unicode Base ideas

Not yet sure whether these are good ideas:

* New feature: Add support for Unicode astral characters, using surrogate pairs.
* New feature: Add flag `u`, that when passed to the `XRegExp` constructor, causes `\d`, `\D`, `\w`, and `\W` to use Unicode-based interpretations of *digit* and *word character*. This might be a bad idea since `\b` and `\B` can't be translated in a Unicode-aware way without native lookbehind support. Note that `\s`, `\S`, `.`, `^`, and `$` already use Unicode-based interpretations of *whitespace* and *newline*.

### Implementation strategy for negated Unicode tokens in character classes

Untested/incomplete code changes to make this work:

* In `XRegExp.addUnicodePackage`:
	* Remove: `codePoint = /\w{4}/g`
	* Remove: `unicode[name] = pack[p].replace(codePoint, "\\u$&");`
	* Add: `unicode[name] = expand(pack[p]); unicode["^" + name] = expand(invert(pack[p]));`
* Add function `expand`: `function (str) {return str.replace(/\w{4}/g, "\\u$&");}`
* Add function `invert`:
```js
function (range) {
	var regex = /(\w{4})(?:-(\w{4}))?/, output = [], lastValue = 0, m;
	while (m = regex.exec(range)) {
		/* TODO: Add range inversion code here to make this work */
		lastValue = dec(m[2] || m[1]);
	}
	return output.join("");
}
```
* Add function `dec`: `function (hex) {return parseInt(hex, 16);}`
* Add function `hex`: `function (dec) {return pad(parseInt(dec, 10).toString(16));}`
* Add function `pad`: `function (str) {while (str.length < 4) str = "0" + str; return str;}`
* In the Unicode class handler token function:
	* Add: `var inv = negated ? "^" : "";`
	* Remove: `if (negated && scope === XRegExp.INSIDE_CLASS) throw...`
	* Remove: `return scope === XRegExp.OUTSIDE_CLASS ? "[" + (negated ? "^" : "") + unicode[item] + "]" : unicode[item];`
	* Add: `return scope === XRegExp.INSIDE_CLASS ? unicode[inv + item] : "[" + inv + unicode[item] + "]";`

## XRegExp Match Recursive 0.2 planned changes

* **DONE.** New feature: Allow flag `m` when using `escapeChar` (previous versions throw a descriptive error).
* **DONE.** Fine tuning: Use ECMAScript 5 strict mode (`"use strict"`).
* **DONE.** Fine tuning: Use `XRegExp.exec` with `pos` and `anchored`, rather than relying on the fixed/extended `RegExp.prototype.exec`, `lastIndex`, and string slicing.
* **DONE.** Fine tuning: Use `XRegExp.globalize` rather than the deprecated `XRegExp.copyAsGlobal` alias.
* **DONE.** Fine tuning: Remove the (never officially supported) ability to provide delimiters as regex objects.

## XRegExp tests and docs planned changes

* Tests: Add more XRegExp unit tests. Some aspects don't yet have tests (marked in `tests.js` with `// TODO: Add tests`).
* Tests: Split XRegExp test modules into separate `.js` files.
* Tests: Add Unicode Base addon unit tests.
* Tests: Add Match Recursive addon unit tests.
* Docs: Update documentation on [xregexp.com](http://xregexp.com/).
* Docs: Add a changelog for the Unicode Base addon, going back to at least v0.2.1.
* Docs: Add a changelog for the Match Recursive addon, going back to at least v0.1.1.

## Miscellaneous

Not yet sure whether this is a good idea:

* Addon: Create a new addon called, e.g., `xregexp-moretokens.js`, `xregexp-tokenexamples.js`, or `xregexp-kitchensink.js`, that adds support for a collection of features from other regex flavors (see [API/#addToken](http://xregexp.com/api/#addToken) and [API/token_examples/](http://xregexp.com/api/token_examples/) for starters/ideas).