# DebateArchiveTools


Usage:
```bash
python3 debate_archive_tools.py [filename] [format]
```

format should be "XML", "CSV" or "JSON"

## Archive transport

The converter reads and writes local files. For archives transferred over a
network, verify hybrid key exchange in the transfer client and the archive
endpoint before sending private data. See the
[APDA post-quantum migration inventory](https://github.com/APDA-Tech-Committee/.github/blob/main/security/post-quantum-migration.md).
