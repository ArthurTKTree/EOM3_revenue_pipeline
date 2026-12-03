# Incident note: store revenue pipeline

**Your name: Arthur Tree**
**Date: 03/12/2026**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

Target gbp and percent of target would show as Not a number,
Loaded only £55,069.98 from 13,102 instead of £60,797.68 from 14,414.
Found no unreturned dvds


## Faults found

Copy the block below once for every fault you fixed.

### Fault 1

- **Symptom:** what someone saw, and which message it explains.
- double value in summary.
- **Root cause:** the file and function, and why the code gave the wrong result.
- load function using append
- **Fix:** what you changed.
- Change append to replace
- **Prevention:** a test, a check or a habit that would catch this next time.
- check values against previous rows.

### Fault 2

- **Symptom:** what someone saw, and which message it explains.
- report doesn't show target values
- **Root cause:** the file and function, and why the code gave the wrong result.
- merge function within transform - add targets not functioning for due to toDatetime converting with assumtion of month first rather than day first
- **Fix:** what you changed.
- to datetime function changed to dayfirst true so that data could be parsed into the merge function correctly
- **Prevention:** a test, a check or a habit that would catch this next time.
- check for datatime assumptions on data extractions

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```
Totals match the source: False.
platform win32 -- Python 3.9.13, pytest-8.4.2, pluggy-1.6.0
rootdir: C:\Users\Arthu\Documents\GitHub\EOM3_revenue_pipeline
configfile: pytest.ini
testpaths: tests
collected 4 items                                                                                                                                                               

tests\test_transform.py ....   

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
