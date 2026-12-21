# Errata

Corrections to *Building AI Agents with C# and .NET 10*, Second Edition, and to its companion code. Each row names
where the problem is, how serious it is, what to read or change instead, and the release that fixes it.

To report a problem, use the [errata form](https://github.com/RachidD68/building-ai-agents-with-csharp-and-dotnet-10/issues/new?template=errata.yml).

**Severity.** **A**: a fresh clone does not restore or build, a sample returns a wrong result, or the text gives advice
that is unsafe to follow. **B**: anything else worth correcting in the next update.

## Second edition

| Section | Page | Severity | Correction | Fixed in |
|---|---|---|---|---|
| Companion code (Chapters 9, 17 and 18; Contoso v6 and v7) | n/a | A | From 10 December 2026, `dotnet restore` fails with `NU1903` in 14 projects: `Microsoft.Bcl.Cryptography` 10.0.2, which `Microsoft.AspNetCore.Authentication.JwtBearer` pulls in, has a known high severity vulnerability ([GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg)). The fix pins `Microsoft.Bcl.Cryptography` 10.0.16 in `Directory.Packages.props` and references it from each project that references JwtBearer. The book's text and listings are unchanged. | v2.0.1-maf-1.28.0 |

## First edition

The first edition's errata, including its v1.0.1, v1.0.2 and v1.1.0 code corrections, are kept with its code under the
tag `v1.1.0-maf-1.28.0`:

```bash
git show v1.1.0-maf-1.28.0:ERRATA.md
```

Their chapter numbers and project names are the first edition's. [`docs/first-edition-map.md`](./docs/first-edition-map.md)
shows where each of those projects lives now.
