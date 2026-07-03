# IaC Security Linter

## Problem
Terraform and CloudFormation drift into insecure defaults unless teams lint them before deployment.

## Approach
The linter scans infrastructure-as-code text for broad permissions, open ingress, and exposed secrets.

## Architecture
```mermaid
flowchart LR
    A[Demo data] --> B[Parser]
    B --> C[Heuristics and scoring]
    C --> D[HTML and JSON report]
    D --> E[Audit artifacts]
```

## How to Run
1. Create a virtual environment if desired.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run `python app.py --html`.
4. Open the generated `output/iac-security-linter-report.html` file.

## MITRE ATT&CK Mapping
T1583.006 (Cloud Service), T1098 (Account Manipulation)

## Results
The demo report catches wildcard IAM actions, public security groups, and hard-coded secrets.

## Next Steps
Add repo-wide scanning and emit checkov/tfsec-compatible suppressions.
