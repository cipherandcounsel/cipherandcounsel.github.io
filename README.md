# IOC Enrichment Script

A small Python command line tool that enriches an IPv4 indicator of compromise (IOC) with two free threat intelligence sources and produces a structured risk report. It was built as a GRC learning project to practice API authentication, data retrieval, and a documented risk rating method.

Audience: students and entry level analysts practicing indicator triage. Stack: Python 3, `requests`, AbuseIPDB APIv2, GreyNoise Community API.

Author: Cipher and Counsel | [cipherandcounsel.com](https://www.cipherandcounsel.com)

## What it does

1. Takes an IPv4 address from the command line.
2. Queries AbuseIPDB for an abuse confidence score, report count, country, ISP, and domain.
3. Queries the GreyNoise Community API for a scanner classification.
4. Applies a rule based rating (CRITICAL, HIGH, MEDIUM, LOW, INFO) with a recommended action.
5. Prints a console report and can save the same report as JSON.

## Workflow

```mermaid
flowchart TD
    A[IPv4 address from command line] --> B{Demo mode?}
    B -->|Yes| C[Fixed mock data]
    B -->|No| D[AbuseIPDB check]
    D --> E[GreyNoise Community lookup]
    C --> F[Rule based rating]
    E --> F
    F --> G[Console report]
    F --> H[Optional JSON report]
```

## Requirements

- Python 3.8 or newer
- The `requests` library, installed from `requirements.txt`
- Free API keys from [AbuseIPDB](https://www.abuseipdb.com/account/api) and [GreyNoise](https://viz.greynoise.io/account/)

Demo mode needs no keys.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\activate`.

Open `ioc_enrichment.py` and replace the two placeholder values:

```python
ABUSEIPDB_API_KEY = "YOUR_ABUSEIPDB_KEY_HERE"
GREYNOISE_API_KEY = "YOUR_GREYNOISE_KEY_HERE"
```

Never commit real keys to a public repository. Moving the keys to environment variables is the first item under Next steps.

## Usage

```bash
# Live lookup
python3 ioc_enrichment.py --ip 8.8.8.8

# Live lookup and save the JSON report
python3 ioc_enrichment.py --ip 1.1.1.1 --output report.json

# Demo mode with mock data (no keys needed)
python3 ioc_enrichment.py --ip 203.0.113.10 --demo
```

The `--ip` flag is required, even in demo mode. Demo mode returns fixed mock values. The IP you pass does not change the result.

## Rating logic

Rules are checked in this order, and the first match wins.

| Order | Rating | Condition | Recommendation in report |
|---|---|---|---|
| 1 | CRITICAL | AbuseIPDB score 75 or higher, or GreyNoise classification is `malicious` | Block and escalate to Tier 2 |
| 2 | HIGH | AbuseIPDB score 50 to 74 | Review and consider blocking |
| 3 | MEDIUM | AbuseIPDB score 25 to 49 | Investigate further |
| 4 | LOW | AbuseIPDB score above 0, or GreyNoise classification is `unknown` | Add to watchlist and monitor |
| 5 | INFO | None of the above | No threat indicators |

Two more fields are derived in the report:

- **Confidence:** HIGH when AbuseIPDB shows more than 5 reports, MEDIUM for 1 to 5 reports, LOW for none.
- **Escalate:** `true` for CRITICAL and HIGH.

## Sample output

Produced by `python3 ioc_enrichment.py --ip 203.0.113.10 --demo --output report.json`. The values are mock data.

```json
{
  "report_metadata": {
    "generated_at": "2026-11-25T18:31:44Z",
    "indicator_type": "IPv4",
    "indicator_value": "203.0.113.10",
    "analyst": "Cipher and Counsel IOC Enrichment Script",
    "framework": "NIST SP 800-53 RA-3 (Risk Assessment)"
  },
  "indicator_summary": {
    "ip_address": "203.0.113.10",
    "country": "RU",
    "isp": "Demo ISP LLC",
    "domain": "demo-malicious.example"
  },
  "threat_intelligence": {
    "abuseipdb": {
      "abuse_confidence_score": 85,
      "total_reports_90d": 47,
      "last_reported": "2026-05-15T12:00:00+00:00",
      "source": "AbuseIPDB"
    },
    "greynoise": {
      "classification": "malicious",
      "internet_scanner": true,
      "known_benign": false,
      "entity_name": "Demo Threat Actor Infrastructure",
      "source": "GreyNoise Community"
    }
  },
  "risk_assessment": {
    "risk_level": "CRITICAL",
    "recommendation": "Confirmed malicious. Block and escalate to Tier 2.",
    "confidence": "HIGH",
    "escalate": true
  }
}
```

## GRC alignment

The rating method is modeled on the risk assessment practice in [NIST SP 800-53 Rev. 5, control RA-3](https://csrc.nist.gov/projects/cprt/catalog#/cprt/framework/version/SP_800_53_5_1_1/home?element=RA-3). RA-3 asks an organization to assess the likelihood and impact of harm and to document the results. This script covers a narrow slice of that practice: it turns external reputation data into a documented, repeatable rating with an escalation decision. It is a learning tool and does not implement or certify compliance with RA-3.

## Error handling

- AbuseIPDB errors (invalid key, rate limit, timeout, connection failure) stop the script with a message and exit code 1.
- GreyNoise returns 404 for an IP it has not observed. The script treats that as `unknown`.
- Other GreyNoise errors are returned by the query function. The main routine does not check them yet. See Limitations.

## Limitations

- **IPv4 only.** There is no input validation. A malformed address is sent to the APIs as typed.
- **Two sources.** Ratings reflect AbuseIPDB and GreyNoise only. No internal logs, asset context, or business impact are included.
- **Thresholds are illustrative.** The score cutoffs (75, 50, 25) are set by the author and are not calibrated against real incident data.
- **GreyNoise failures are silent.** If the GreyNoise call fails for a reason other than 404, the classification defaults to `unknown`, which can produce a LOW rating without telling the user.
- **Unseen IPs rate LOW.** An address GreyNoise has not observed is treated as `unknown`. It rates LOW even with a zero AbuseIPDB score.
- **Free tier limits.** AbuseIPDB documents 1,000 checks per day on its standard tier. GreyNoise documents up to 50 lookups per week for free accounts with a business email. Confirm current limits on the provider sites before relying on them.

## Next steps

1. Read keys from environment variables instead of editing the source file.
2. Surface GreyNoise errors in the report.
3. Validate input with Python's `ipaddress` module.
4. Remove the duplicate `malicious` check in the HIGH rule.
5. Add a batch mode that reads a file of IPs and respects rate limits.
6. Add unit tests for `calculate_risk_rating`.

## Sources

- [AbuseIPDB API documentation](https://docs.abuseipdb.com/)
- [GreyNoise Community API documentation](https://docs.greynoise.io/docs/using-the-greynoise-community-api)
- [NIST SP 800-53 Rev. 5 (NIST CSRC)](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
