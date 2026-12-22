# XML validator usage (`$XmlValidator`)

`$XmlValidator` is always available to scripts — a fresh `XmlValidator`, put directly into scope, no configuration or enabling needed. It exposes two independent, stateless methods, each taking every file path it needs as an argument:

- `transform(xmlPath, xsltPath)` — applies an XSLT template, returns the output as text.
- `validate(xmlPath, xsdPath)` — validates against an XSD schema, returns a result rather than throwing on a violation.

Both paths in either method are resolved like any other configured file path: absolute as-is, relative against the runtime base directory.

## Transforming a document

```javascript
function execute(request, controlData) {
    var output = $XmlValidator.transform(controlData.xmlPath, "config/transforms/to-invoice.xslt");
    // output is a plain String — the transform's serialized result
    return $Response.ok(output);
}
```

`transform` is a generic transform, not a validation — whatever the template produces is returned as-is. It throws only if either file does not exist, the XML is not well-formed, the XSLT does not compile, or the transform itself fails.

## Validating a document against an XSD

```javascript
function execute(request, controlData) {
    var result = $XmlValidator.validate(controlData.xmlPath, "config/schemas/payment.xsd");

    if (!result.isValid()) {
        // getErrors() is a Java List<String> — one message per schema violation, not just the first
        return $Response.badRequest({ errors: Array.from(result.getErrors()) });
    }

    // ... proceed, the document matches the schema
}
```

`result.isValid()` and `result.getErrors()` are the only two members — `getErrors()` is empty when `isValid()` is `true`. Every violation found is collected, not just the first.

## What throws vs. what is reported as invalid

- A schema violation is **not** an exception — it shows up as `result.isValid() === false` with one or more messages in `result.getErrors()`.
- `validate(xmlPath, xsdPath)` **throws** only when it cannot even attempt validation: either file does not exist, the XML is not well-formed, or the XSD itself does not compile. Treat this the same as any other unexpected script error — it is a setup/input problem, not business data.

```javascript
try {
    var result = $XmlValidator.validate(maybeMissingXmlPath, xsdPath);
} catch (e) {
    $Logger.error("XML could not be validated: " + e.message);
    throw e;
}
```

## Next

- [configuration/xml-validator-service.md](../configuration/xml-validator-service.md) — security hardening and schema-validation semantics in full.
