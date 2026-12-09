# Demo

A short walkthrough of the tool running end to end.

## Record a short demo (2 to 3 minutes)
Show these steps on screen (a screen recording, or a few clear screenshots):

1. Install and configure:
   ```
   pip install -r requirements.txt
   export QWEN_BASE_URL="http://your-server:8000/v1"
   export QWEN_API_KEY="your-api-key"
   ```
2. Show the help so viewers see the options:
   ```
   python logtriage.py --help
   ```
3. Run it on a real log and generate a rule:
   ```
   python logtriage.py --input apache_access_log.txt --output results.csv --rule sigma --rule-out rule.txt
   ```
4. Open `results.csv` and `rule.txt` to show the output.
5. Run the tests to show they pass:
   ```
   python -m pytest
   ```
6. Run the Semgrep static analysis scan:
   ```
   semgrep scan --config auto logtriage.py
   ```

## Example run

```
$ python logtriage.py --input apache_access_log.txt --output results.csv --json results.json --rule sigma --rule-out rule.txt
Connected. Model: qwen3.5-122b-a10b
Assessing 200 entries from apache_access_log.txt ...
  BENIGN     140
  MALICIOUS  32
  SUSPICIOUS 28
Wrote results.csv
Wrote results.json
Wrote rule.txt
```

**Demo video:** https://utsacloud-my.sharepoint.com/:v:/g/personal/aidan_delatorre_my_utsa_edu/IQA5IjbF02SPRqsKOxEUL0lSATM9Uylu6RWZfNwBhNcHP00?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=0zlCD4

LogHero reads a security log file, uses a Qwen model to label each entry BENIGN, SUSPICIOUS or MALICIOUS with a severity and reason, and can generate a Sigma detection rule from what it finds. Next, I would add a `--severity-min` filter and test the generated rule against a real SigmaHQ rule.
