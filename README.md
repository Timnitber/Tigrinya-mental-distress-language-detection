# Tigrinya Mental & Emotional Distress Language Detection

A modular Python workflow for screening Tigrinya text (in Ge'ez script and Latin transliteration) to support community mental health volunteers with distress triage, privacy de-identification, and localized resource routing.

## How it works

```mermaid
flowchart TB
    score_distress["<i>Atomic protocol</i><br/><b>Score distress</b><br/>Scores Tigrinya text for distress signals"]:::atomic
    filter_high_risk["<i>Atomic protocol</i><br/><b>Filter high risk</b><br/>Keeps posts meeting or exceeding the risk threshold"]:::atomic
    explain_distress["<i>Disposable component</i><br/><b>Explain distress</b><br/>Generates concise explanations for volunteers"]:::disposable
    lookup_resources["<i>Disposable component</i><br/><b>Lookup resources</b><br/>Attaches localized crisis and diaspora support resources"]:::disposable
    deidentify_text["<i>Atomic protocol</i><br/><b>Deidentify text</b><br/>Masks email addresses, handles and phone numbers"]:::atomic
    export_audit_log["<i>Disposable component</i><br/><b>Export audit log</b><br/>Renders a standalone HTML audit report"]:::disposable
    audit_report[/"HTML audit report"/]:::data
    volunteers(["Community volunteers"]):::person

    score_distress -- "distress scores (list[float])" --> filter_high_risk
    filter_high_risk -- "flagged posts (list[dict])" --> explain_distress
    explain_distress -- "explained posts (list[dict])" --> lookup_resources
    lookup_resources -- "posts with resources (list[dict])" --> deidentify_text
    deidentify_text -- "deidentified posts (list[dict])" --> export_audit_log
    export_audit_log -- "audit report (HTML)" --> audit_report
    audit_report -- "audit report (HTML)" --> volunteers

    classDef atomic fill:#1F3A5F,stroke:#1F3A5F,color:#FFFFFF
    classDef disposable fill:#DCE9F5,stroke:#5B9BD5,color:#1F3A5F
    classDef untyped fill:#FFFFFF,stroke:#6B7280,color:#1F2937
    classDef data fill:#F3F4F6,stroke:#6B7280,color:#1F2937
    classDef person fill:#FFFFFF,stroke:#1F3A5F,color:#1F3A5F
    classDef decision fill:#FFFFFF,stroke:#1F3A5F,color:#1F3A5F
    classDef stop fill:#FDECEC,stroke:#B42318,color:#7A271A
```

## Running Unit Tests
```bash
python3 -m unittest discover -s tests -v
