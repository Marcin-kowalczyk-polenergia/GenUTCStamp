# GenUTCStamp

Write a UTC timestamp into a log line or status record with `utc_ts()`. It returns
a string such as `2026-01-15T16:30:00Z`, using only the Python standard library.
The trailing `Z` means UTC wherever the program runs.

## Installation

```sh
python -m pip install GenUTCStamp
```

With conda-forge, use `conda install -c conda-forge genutcstamp`.

This version requires Python 3.11 or newer. For a script that still runs on
Python 3.9 or 3.10, version 1.0.3 supports the same calls shown here.

## Timestamp a log record

```python
import GenUTCStamp as utc

event = {"at": utc.utc_ts(), "event": "import_finished"}
print(event["at"], event["event"])
```

For a run at 16:30 UTC on January 15, 2026, this prints the following line.

```text
2026-01-15T16:30:00Z import_finished
```

Timestamps have one-second resolution. Two records written within the same
second can have the same timestamp. If the underlying clock or formatter
raises an exception, the helper returns `1970-01-01T00:00:00Z`. The string
alone cannot distinguish that fallback from a reading at the Unix epoch.

## Read the timestamp back into Python

```python
from datetime import datetime, timezone
from genutcstamp import utc_ts

recorded_at = datetime.strptime(utc_ts(), "%Y-%m-%dT%H:%M:%SZ")
recorded_at = recorded_at.replace(tzinfo=timezone.utc)
```

Both `import GenUTCStamp` and `import genutcstamp` work, including on
case-sensitive filesystems. Existing scripts can keep any of these zero-argument
names from either import.

- `utc_ts`, `GenerateUTCTimestampPortable`, `GenerateUTCTimestamp`, `GenerateTimestamp`
- `gen_ts`, `GenTs`, `gen_utc`, `GenerUTC`, `GenUTC`
- `GenUTCToString`, `gen_utc_str`, `UTCToString`, `utc_to_str_threadsafe`, `GenUTCStamp`

## Print timestamps from a shell

```sh
python -m GenUTCStamp
python -m GenUTCStamp --count 3
python -m genutcstamp --n 3
```

Run `python -m GenUTCStamp --help` for the installed command's usage.
Each command writes one timestamp per line. The default count is one.
`-n`, `--count` and the older `--n` accept a positive integer.

## Project links

[PyPI](https://pypi.org/project/GenUTCStamp/) ·
[Source](https://github.com/Marcin-kowalczyk-polenergia/GenUTCStamp) ·
[Issues](https://github.com/Marcin-kowalczyk-polenergia/GenUTCStamp/issues) ·
[Changelog](https://github.com/Marcin-kowalczyk-polenergia/GenUTCStamp/blob/main/CHANGELOG.md) ·
[MIT license](https://github.com/Marcin-kowalczyk-polenergia/GenUTCStamp/blob/main/LICENSE)

Report Python or CLI issues upstream. For conda recipe and build changes, see
the [conda-forge feedstock](https://github.com/conda-forge/genutcstamp-feedstock).

For maintainers, Release Please collects changes on `main`. The release workflow
tests installed distributions and publishes the tagged artifacts to PyPI with
Trusted Publishing. In **Test and release → Run workflow**, leave the tag empty
for a test run or select `main` and enter an existing release tag to retry publication.
