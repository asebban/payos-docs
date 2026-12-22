# XML validator

There is no `xml-validator-service` configuration block — the `XmlValidator` helper (`payos-kernel`, package `ma.s2m.payos.xmlvalidation`) is stateless and takes every file path it needs as a call argument, so there is nothing to configure or enable ahead of time. It is always available to scripts as `$XmlValidator`, the same way `$Types` is.

It exposes two independent operations:

| Method | Purpose |
| --- | --- |
| `transform(xmlPath, xsltPath)` | Applies an XSLT template to an XML document and returns the transform's output as text. A generic transform, not a validation. |
| `validate(xmlPath, xsdPath)` | Validates an XML document against a W3C XSD schema, reporting every violation. |

Both `xmlPath`/`xsltPath`/`xsdPath` are resolved exactly like any other configured file path (`PayOSConfig.resolveRuntimePath`): an absolute path is used as-is, a relative one is resolved against the runtime base directory. Neither method caches anything — every call re-reads and re-compiles every file from disk.

## `$XmlValidator` binding in scripts

`ApiResourceHandler`/`HookEngine` put a fresh `XmlValidator` directly into scope as `$XmlValidator` for every API script and hook, unconditionally, right alongside `$Cache`. Not injected for Vue pages (same scoping as `$Cache`/`$SlidingWindow`).

```javascript
// Transform: apply an XSLT template, get the output text
const output = $XmlValidator.transform(xmlPath, xsltPath);

// Validate: check against an XSD schema
const result = $XmlValidator.validate(xmlPath, xsdPath);
if (!result.isValid()) {
    // result.getErrors() is a Java List<String> — one message per schema violation
    throw new Error("XML validation failed: " + result.getErrors().join(", "));
}
```

`XmlValidationResult` (returned by `validate`) exposes `isValid(): boolean` and `getErrors(): List<String>` (empty when valid) — plain getters, reachable directly from script via `HostAccess.ALL`, the same as other PayOS-defined return types. `transform` returns a plain `String`.

## `validate` — schema validation semantics

`validate(xmlPath, xsdPath)` compiles the XSD with a standard `javax.xml.validation.SchemaFactory` (W3C XML Schema language) and runs a `Validator` over the parsed document, collecting every reported violation via a custom `ErrorHandler` rather than stopping at the first one. A warning is not a violation and does not affect `isValid()`.

This replaces an earlier, XSLT-based "validation" convention that inspected a transform's output for `<error>` elements — that convention is gone; `transform` is now a plain transform with no special meaning attached to its output, and real schema validation is a separate, dedicated method.

## Security

Both operations parse the input XML with external DTDs, external general/parameter entities and `DOCTYPE` declarations all disabled (classic XXE hardening) before doing anything else with it — a hostile external-entity payload in the document is rejected as malformed input (`XmlValidatorException`), never resolved. The XSLT template and the XSD schema are each compiled with external DTD/stylesheet/schema access disabled on their respective factories.

## Next

- [../developer/xml-validator-usage.md](../developer/xml-validator-usage.md) — using `$XmlValidator` from a script, with more examples.
