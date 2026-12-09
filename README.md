> [!NOTE]
> **Legacy source repository.** The maintained report now lives in the consolidated [LetsDefend portfolio — AWS CloudWatch](https://github.com/sudoroot-ux/LetsDefend/tree/main/labs/cloud-security/aws-cloudwatch). Original files and Git history are retained here for provenance.

# AWS CloudWatch

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/cloud-security/aws-cloudwatch). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Web log investigation. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_AWS_CloudWatch_Writeup.pdf)

## Executive summary

The earliest visible XSS-like payload is on line 876 at 2023-10-03 20:58:54 UTC, from 217.131.121.78. The name parameter is the strongest candidate; 61 matching lines include benign traffic.

## Scope and evidence

- Evidence source: Apache-style CSV access logs represented in terminal screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Inspect file metadata; filter endpoint requests; inspect encoded payloads and timestamp order; distinguish candidate matches from confirmed malicious requests.

## Defensive interpretation

Correlate request IDs, response codes and application logs; do not equate an XSS probe with successful browser execution.

## Limitations and confidence

Original CSV unavailable; hash is screenshot-reported, not independently verified. First visible event is not necessarily the start of the attack.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
