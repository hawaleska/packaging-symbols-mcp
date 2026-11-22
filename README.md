# QYSLEY PackagingSymbols MCP

PackagingSymbols is a hosted reference service for identifying EU packaging
material codes. It covers 31 assigned codes from Commission Decision
97/129/EC and provides source-linked results in English, Simplified Chinese,
Japanese and Korean. See [data sources and coverage](docs/DATA_SOURCES.md).

## Tools

| Tool | What it does | Example input |
| --- | --- | --- |
| `packaging_lookup` | Identifies a material by its packaging code and returns the source reference. | Code `PET 1` |
| `packaging_search` | Searches the catalog by material, category or descriptive terms. | Query `glass` |
| `packaging_categories` | Lists material categories and the number of codes in each. | Language `ja` |
| `packaging_explain` | Explains a code, its context and the limits of what it tells you about recycling. | Code `84` |

The tools describe packaging markings. Follow local collection guidance
when deciding how to dispose of an item.

## Connect and get access

Add [https://packaging.qysley.se/mcp](https://packaging.qysley.se/mcp) as a
remote server in an MCP client that supports Streamable HTTP and OAuth.
Follow the client's sign-in prompt for QYSLEY Auth.

**A free QYSLEY Auth account alone does not unlock any of the four tools.**
Tool access requires a separate active PackagingSymbols entitlement.

Commercial access is planned through Agensi at **USD 5 as a one-time
purchase**. Sales are not open. This documentation repository does not sell
or activate access.

## Contact

| Topic | Address |
| --- | --- |
| General inquiries, legal and privacy | [contact@qysley.se](mailto:contact@qysley.se) |
| Technical support and customer assistance | [support@qysley.se](mailto:support@qysley.se) |
| Orders, payments and subscription inquiries | [orders@qysley.se](mailto:orders@qysley.se) |

For security reports, see the [security policy](SECURITY.md).

## Rights

Copyright (c) 2026 Kim Andreas Hawaleska. All rights reserved.

This repository contains public documentation for the hosted service.
See [LICENSE](LICENSE) for documentation rights and
[data sources](docs/DATA_SOURCES.md) for source attribution and reuse terms.
