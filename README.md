# csvlite

Small, dependency-free CSV parser and writer for Node.js with a ready-made command line tool.

## What it does

- Strict RFC 4180 quoting: quoted fields with embedded commas, quotes and line breaks are parsed correctly.
- Three pure functions: `parseCsv`, `toCsv`, `parseRecords` (first row as header).
- Command line: `to-json` (CSV to JSON records) and `to-csv` (JSON arrays to CSV), custom delimiter.
- Error messages name row and column.
- One library file, no dependencies, no install scripts, no network access, no telemetry.

## Example

```
echo 'name,age
Ann,30' | node vendor/csvlite/bin/csvlite.mjs to-json
```

## Who it is for

Node.js developers who need to read or write CSV in a script or service and do not want to pull in a dependency tree for it.

## Good to know

There are good free CSV libraries. csvlite is for people who want one small file they can read in full and vendor into a project.

## Get it

One-time purchase, 19 USD, download after payment: https://faber-digital.de/p/01MAFYEBNVAX31XMHB2YDCTMY4

Runs only on your own system. Nothing is sent to the seller. Published by STAVRON (faber-digital.de).

