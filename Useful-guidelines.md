#### Q: What are xml-doc guidelines?

**A:** Please refer to https://github.com/dotnet/dotnet-api-docs/wiki


#### Q: How breaking changes are documented?

**A:** Any PRs that contain (potentially) breaking changes must be labelled with `documentation: breaking` label.
Furthermore all breaking changes must be documented via https://github.com/dotnet/docs/issues/new?template=doc-breaking-change.md


#### Q: Should interop imports be declared as `public`?

**A:** No, interop imports should all be internal to match the CoreCLR/FX convention. 


#### Q: When to use the `ExactSpelling` field and an explicit `W` in `DllImportAttribute`s?

**A:** If there aren't any `strings` or `char`s then `Charset` isn't useful. `Charset` is `Ansi` by default so we should always be setting it as we'll almost always want it and we'll want to be super explicit when we don't. For the APIs that have a `A/W` it's best to be explicit to avoid the probing.
