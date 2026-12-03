# bizhub OpenAPI Tools

**Export, restore, and migrate Konica Minolta bizhub settings using XML.**

Two small Python command-line tools share the `openapi.py` library:

| Script | Purpose |
| --- | --- |
| `bizhub-get.py` | Reads supported settings from a printer and exports them as XML. |
| `bizhub-set.py` | Imports XML settings into a printer, skipping read-only or unknown settings. |

Both support selecting settings by name, HTTPS, and reading or writing configuration through standard streams or a file.

## Quick migration example

Copy selected settings (`Bonjour`, `Ldap` and `Snmp`) directly from `old-printer` to `new-printer`, without an intermediate file:

```sh
python bizhub-get.py https://old-printer:50003/openapi --insecure --filter Bonjour Ldap Snmp --password 12345678 \
  | python bizhub-set.py https://new-printer:50003/openapi --insecure --password 12345678
```

The export is piped as XML into the import; `bizhub-set.py` prints successfully applied setting names. Errors are reported on stderr.

> **Note:** `--insecure` disables TLS certificate verification. Use it only on trusted networks when the printers' certificates cannot be validated. Replace the example URLs with the actual OpenAPI endpoints.

## Save and restore

```sh
# Export all supported settings
python bizhub-get.py https://printer/openapi --config backup.xml

# Restore writable settings from the export
python bizhub-set.py https://printer/openapi --config backup.xml
```

Omit `--config` to write XML to stdout (`bizhub-get.py`) or read XML from stdin (`bizhub-set.py`).

## Common options

| Option | Description |
| --- | --- |
| `--filter NAME [NAME ...]` | Handle only the named settings (case-insensitive). |
| `--config FILE` | Read or write XML from a file instead of standard streams. |
| `--password PASSWORD` | Supply the administrator password instead of prompting. |
| `--insecure` | Disable HTTPS certificate verification. |
| `--timeout SECONDS` | Request timeout, from 10 to 60 seconds (default: 60). |

## Notes

- Requires **Python 3.11+**; uses only the standard library.
- The tools authenticate as an administrator; imports also acquire a device lock.
- Export continues past individual OpenAPI errors, reporting them on stderr. An export can therefore be incomplete.
- Import skips read-only and unrecognized settings, and continues past individual OpenAPI errors.
- **Import changes device configuration.** List-based settings are deleted and recreated, so a failed import can leave a partial configuration. Review the selected settings before migrating.
- Printer models and firmware may support different settings; successful migration is not guaranteed across devices.
