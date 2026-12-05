# @brickhouse-tech/xml2js (archived)

> **Archived — use upstream [`xml2js@^0.6.2`](https://www.npmjs.com/package/xml2js). The CVE-2023-0842 fix shipped upstream in 0.5.0.**
> This fork is no longer maintained and will not receive further releases.

## Migrating back to upstream

```bash
npm uninstall @brickhouse-tech/xml2js
npm install xml2js@^0.6.2
```

The parser and builder options are the same. This fork is ESM, while upstream is CommonJS. If you switched to `import` for this fork, `import xml2js from 'xml2js'` works with upstream too.

Documentation: https://github.com/Leonidas-from-XIV/node-xml2js#readme

## Why this fork is archived

Earlier versions of this README made several claims that were wrong:

- **"Upstream is abandoned and unpatched."** Upstream fixed [CVE-2023-0842](https://github.com/advisories/GHSA-776f-qx25-q3cc) in `xml2js@0.5.0` (April 2023). It later replaced that fix with the `defineProperty` approach in 0.6.1 (July 2023). Upstream is still committing; the most recent master commits are from 2026.
- **"Critical" severity.** CVE-2023-0842 is rated medium (CVSS 5.3) and affects `< 0.5.0`. The vulnerable behaviour: a `<__proto__>` element replaces the prototype of the parsed result object. It does not pollute the global `Object.prototype`.
- **"We fixed it."** This fork's parser is an ESM translation of upstream 0.6.2's `defineProperty` fix. It adds no security code of its own.
- **"Comprehensive regression tests."** The three tests this fork added only check whether the global `Object.prototype` is polluted. Because the CVE never did that, those tests pass on vulnerable upstream 0.4.23 too.

One residual issue remains in both 0.6.2 and this fork: `<__proto__>` or `<constructor>` elements can place `Object.prototype` or `Object` into the parsed output. It is fixed on upstream master by [#720](https://github.com/Leonidas-from-XIV/node-xml2js/pull/720), but that fix has not been released yet.

## License

MIT, same as upstream. Original package by Marek Kubica and the [xml2js contributors](https://github.com/Leonidas-from-XIV/node-xml2js/graphs/contributors).
