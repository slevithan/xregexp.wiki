Items marked as **DONE** are changes since the last official release ([XRegExp 1.5.1](http://xregexp.com/xregexp.js)), and are available via the [HEAD revision](http://git.io/xregexp).

## XRegExp v2.0.0 planned changes
* **DONE.** Fine tuning: Continue to prevent running twice, but don't throw an error when it occurs.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).
* **DONE.** Under the hood: Move the (commented out) backward compatibility layer to a separate file (`backcompat.js`).
* **DONE.** Fine tuning: Make the `apply` and `call` methods run `test` rather than `exec`.
* **DONE.** Fine tuning: Allow `XRegExp()`, equivalent to `XRegExp('')` (following `RegExp`).
* **DONE.** Fine tuning: Rename `XRegExp.copyAsGlobal` as `XRegExp.globalize`. Move the alias `copyAsGlobal` to `backcompat.js`.
* **DONE.** Fine tuning: Rename `XRegExp.execAt` as `XRegExp.exec`. Move the alias `execAt` to `backcompat.js`.
* **DONE.** Fine tuning: Rename `XRegExp.iterate` as `XRegExp.forEach`. Move the alias `iterate` to `backcompat.js`.
* **DONE.** Fine tuning: Make `XRegExp.forEach` return `context` (allows simplified usage).
* **DONE.** Fine tuning: Make `XRegExp(regexp)` and `XRegExp.globalize` copy regexes using the `RegExp` constructor rather than `XRegExp` if the provided regex was not built by `XRegExp` (i.e., don't look for special tokens or add special properties).
* **DONE.** New feature: Add function `XRegExp.install` with options `'natives'` (override native regex methods with fixed/extended versions), `'methods'` (add `call`/`apply` methods to `RegExp.prototype`), and `'extensibility'` (enable `XRegExp.addToken`). Allows you to selectively add these optional features on demand. Use the shorthand `'all'` to install all optional features. `XRegExp.install('natives methods extensibility')` will be added to `backcompat.js`.
* **DONE.** New feature: Add function `XRegExp.uninstall` with options `'natives'`, `'methods'`, and `'extensibility'`. Use the shorthand `'all'` to uninstall all optional features.
* **DONE.** New feature: Add function `XRegExp.isInstalled` as a way of checking whether specific optional features are installed.
* **DONE.** Fine tuning: Move the deprecated `XRegExp.freezeTokens` to `backcompat.js`. Make it run `XRegExp.uninstall('extensibility')`. (If you still want it to be irreversible, you'll need to delete or overwrite `XRegExp.install` afterward.)
* **DONE.** Fine tuning: Move the `apply` and `call` methods from `RegExp.prototype` to `XRegExp.prototype`. `XRegExp.install('methods')` will copy them to `RegExp.prototype`; `backcompat.js` will run this automatically. (`XRegExp.install`/`uninstall` with argument `'methods'` will not affect `XRegExp.prototype`, only `RegExp.prototype`.)
* **DONE.** New feature: Add function `XRegExp.replace`. Via the fixed `String.prototype.replace`, this supports named backreferences in replacement strings and functions, and includes various browser fixes compared to the native `replace`. It additionally includes a `replaceAll` argument that overrides `/g` and works with nonregex searches. Available without having to run `XRegExp.install('natives')`.
* **DONE.** New feature: Add function `XRegExp.split` as an alias of the fixed `String.prototype.split`. Available without having to run `XRegExp.install('natives')`.
* **DONE.** Fix: Core functionality is no longer affected by modifying `XRegExp.INSIDE_CLASS` or `XRegExp.OUTSIDE_CLASS`.
* **DONE.** Distribution: Add `package.json` and NPM support.
* Under the hood: Standardize inline comments, allowing auto-generated API docs.
* Under the hood: Where possible, consider using `XRegExp.exec` with `pos`, rather than relying on `XRegExp.globalize` and `lastIndex`.

## XRegExp v2.1.0 planned changes

* New feature: Add function `XRegExp.test` (same as `RegExp.prototype.test` except it includes optional `pos` and `sticky` arguments, doesn't use `lastIndex` for its own handling, and fixes browser bugs for setting of `lastIndex` compared to the native `test`). Available without having to run `XRegExp.install('natives')`.
* New feature: Add function `XRegExp.matchAll` (same as `String.prototype.match` with `/g` except it returns an empty array if no match is found, doesn't require `/g`, implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`, includes optional `pos` and `sticky` arguments, and fixes browser bugs for setting of `lastIndex` compared to the native `match`). Available without having to run `XRegExp.install('natives')`. There will be no `XRegExp.match` ([rationale](http://blog.stevenlevithan.com/archives/fixing-javascript-regexp)).
* New feature: Add function `XRegExp.search` (same as `String.prototype.search` except it includes optional `pos` and `sticky` arguments, and implicitly converts passed non-`RegExp` objects to `XRegExp` rather than `RegExp`). Available without having to run `XRegExp.install('natives')`.
* New feature: Round out support for optional `pos` and `sticky` arguments by adding them to `XRegExp.forEach`, `XRegExp.replace`, and `XRegExp.split`. (`XRegExp.exec` already includes them.)

## Questionable XRegExp ideas

I'm listing these here for feedback, etc., but I haven't yet decided whether they are good ideas:

* New feature: Add function `XRegExp.addFlagToken`, and internally track any added custom flags. This will allow throwing an error when a regex is compiled with an unknown flag. To go with this, remove `XRegExp.addToken`'s (fourth) `trigger` argument (its major use case is checking for custom flags) and maybe remove `<XRegExp.addToken context>.hasFlag`, too. Would need to account for leading mode modifiers (`'(?imsx)...'`), either by baking their handling into the `XRegExp` constructor, or by allowing token handlers to modify/augment the list of tokens for the regex currently being built only (in which case the handler for leading mode modifiers could selectively add flag tokens to the top of the main token list). It might also make sense to remove `<XRegExp.addToken cotext>.setFlag`, and to let any custom/native flags be added by a leading mode modifier (not just `[imsx]+`).
* Fine tuning: Don't allow flags `{` and `}`, in order to reserve `{..}` for use with possible future multicharacter flags. (Implementation: In `XRegExp`, make `flags = flags === undefined ? '' : nativ.replace.call(flags + '', /[{}]/g, '')`, or add `if (flags.indexOf('{')) throw...`.)
* Fine tuning: Throw a `SyntaxError` when duplicate flags are provided to `XRegExp`, as modern browsers do for `RegExp`. This would require special handling for `<XRegExp.addToken context>.setFlag` (to prevent `XRegExp('(?i)', 'i')` from throwing) and in the internal `copy` function (to prevent `XRegExp('', 'g').globalize()` from throwing).
* New feature: Allow names to optionally be provided with tokens added via `XRegExp.addToken` (and, if it's added, `XRegExp.addFlagToken`), so you could hypothetically check (via some new function) whether a particular token is active (unnamed tokens can be listed as `token-1`, `token-2`, etc.; conflicting names added as `tokenname-2`, etc.).
* Fine tuning: Replace the optional arguments for `XRegExp.addToken` (`scope`, `trigger`, maybe `name`) with an optional, third `options` object argument.
* New feature: Move XRegExp Unicode Base's range inversion to a private function in XRegExp, and make it available via `XRegExp.addToken` handler function context, so that custom addons can take advantage of it, too.
* Fine tuning: Throw a more descriptive error when `XRegExp.matchChain` is passed an empty chain array.
* Fine tuning: Consider the possible benefits of using ES5 writable/enumerable/configurable controls.
* New feature: Add a function that generates regexes for numeric ranges. [Probably not, unless it can be made über-short; e.g., [this](http://groups.google.com/group/comp.lang.javascript/browse_thread/thread/5e634f83454f66e2) is probably too much.]
* New feature: Add a function to combine multiple regexes. This would basically OR them together using `|` while accurately rewriting backreferences. A new set of flags would have to be provided at merge time, and leading mode modifiers would not be supported. (For simplicity, backreference positions could be tracked at regex compile time within `_xregexp`--in which case, regexes not compiled by `XRegExp` would either have to have their source recompiled as an `XRegExp` pattern or throw an error stating that only `XRegExp` objects can be merged.)
    * For XRegExp's Match Recursive addon, this would allow supporting backreferences within delimiter patterns when using `escapeChar`.

## XRegExp Unicode Base v1.0.0 planned changes

* **DONE.** New feature: Add scripted range inversion to allow negated Unicode tokens in character classes. There are no longer any restrictions on where Unicode tokens can be used.
* **DONE.** New feature: Add support for Unicode token aliases, and use this to add `\p{Letter}` as an alias of `\p{L}`.
* **DONE.** Fine tuning: Make `XRegExp.addUnicodePackage` throw an error if extensibility is not installed.
* **DONE.** Under the hood: If extensibility is not already installed, run `XRegExp.install('extensibility')` before adding new functionality, and then uninstall it again afterward.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).
* **DONE.** Tools: Add Unicode category and script range generators, to allow more easily updating when new versions of Unicode are released.

## Questionable XRegExp Unicode Base ideas

Not yet sure whether these are good ideas:

* New feature: Add support for Unicode astral characters, using surrogate pairs.
* Fine tuning: Cache all token/alias ranges on first use, not just inverted ranges.
* New feature: Add flag `u`, that when passed to the `XRegExp` constructor, causes `\d`, `\D`, `\w`, and `\W` to use Unicode-based interpretations of *digit* and *word character*. This is probably a bad idea since `\b` and `\B` can't be translated in a Unicode-aware way without native lookbehind support. Note that `\s`, `\S`, `.`, `^`, and `$` already use Unicode-based interpretations of *whitespace* and *newline*.

## XRegExp Unicode Categories/Scripts/Blocks v1.2.0 planned changes
* **DONE.** New feature: Add the official aliases for all Unicode categories (e.g., `\p{Uppercase Letter}` for `\p{Lu}`).
* **DONE.** Under the hood: If extensibility is not already installed, run `XRegExp.install('extensibility')` before adding new functionality, and then uninstall it again afterward.
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).

## XRegExp Match Recursive v0.2.0 planned changes

* **DONE.** New feature: Allow flag `m` when using `escapeChar` (previous versions throw a descriptive error).
* **DONE.** Under the hood: Use ECMAScript 5 strict mode (`'use strict'`).
* **DONE.** Under the hood: Use `XRegExp.exec` with `pos` and `sticky`, rather than relying on the fixed/extended `RegExp.prototype.exec`, `lastIndex`, and string slicing.
* **DONE.** Under the hood: Use `XRegExp.globalize` rather than the deprecated `XRegExp.copyAsGlobal` alias.
* **DONE.** Fine tuning: Remove the (never officially supported) ability to provide delimiters as regex objects.

## XRegExp tests and docs planned changes

* Tests: Add more XRegExp unit tests. Some aspects don't yet have tests (marked in `tests.js` with `// TODO: Add tests`).
* Tests: Split XRegExp test modules into separate `.js` files.
* Tests: Add Unicode Base addon unit tests.
* Tests: Add Match Recursive addon unit tests.
* Docs: Update documentation on [xregexp.com](http://xregexp.com/) for v2.0.0 (pending release).
* Docs: Add a changelog for the Unicode Base addon, going back to at least v0.2.1.
* Docs: Add a changelog for the Match Recursive addon, going back to at least v0.1.1.

## Miscellaneous

Not yet sure whether this is a good idea:

* Addon: Create a new addon called, e.g., `xregexp-moretokens.js`, `xregexp-tokenexamples.js`, or `xregexp-kitchensink.js`, that adds support for a collection of features from other regex flavors (see [API/#addToken](http://xregexp.com/api/#addToken) and [API/token_examples/](http://xregexp.com/api/token_examples/) for starters/ideas).