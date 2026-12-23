---
name: health-vietnam-lab-interpreter
description: Interpret routine and specialty clinical lab results (HbA1c, Sampson-NIH 2020 lipid panel, CKD-EPI 2021 eGFR & KFRE, FIB-4, HOMA-IR/TyG, CBC/ANC, TSH/FT4, Hepatitis B REACH-B/mPAGE-B, and SI vs US unit conversion) via Health Vietnam's zero-auth Remote MCP (`https://healthvietnam.com/mcp`) and 60 clinical calculators.
---

# Health Vietnam Clinical Lab Interpreter

Grounded educational lab interpretation, SI/conventional unit conversion, and deterministic medical scoring across **60 browser-private clinical tools (60/60 via MCP)**, **52 evidence-based health quizzes across 28 specialties**, and localized **Methodology Centers** across 8 interface languages (`vi`, `en`, `zh`, `th`, `id`, `lo`, `km`, `my`; 15-language directory) — Zero-PHI, educational reference only.

## When to Use This Skill

- A user shares blood-test numbers (HbA1c, fasting glucose/insulin, lipid panel, serum creatinine/uACR, AST/ALT/GGT/platelets, CBC/ANC, TSH/FT4, or HBsAg/HBV DNA)
- You need exact SI (`mmol/L`, `µmol/L`, `pmol/L`) to/from conventional (`mg/dL`, `ng/dL`) lab unit conversions without mental math
- You want peer-reviewed clinical formulas and localized methodology citations rather than black-box estimates

## What This Skill Does

1. **Tool & Schema Discovery (`recommend_clinical_tools`, `get_clinical_methodology`)**: Selects the exact tool from 60 clinical calculators (`hba1c`, `lipid`, `egfr`, `kidney-risk`, `fib4`, `homa-ir`, `lab-units`, `cbc`, `thyroid-lab-interpreter`, `hepatitis-b-liver-cancer`) and verifies required inputs.
2. **Deterministic Scoring (`calculate_health_metric`)**: Computes CKD-EPI 2021 eGFR, Sampson-NIH 2020 LDL, ADAG eAG, FIB-4 (age-adjusted >= 65 cutoff), REACH-B/mPAGE-B, and WHO Asia-Pacific cutoffs deterministically over zero-auth Streamable HTTP MCP (`https://healthvietnam.com/mcp`).
3. **Quiz & Reference Grounding (`get_health_quiz_methodology`, `search_medical_guides`, `search_medical_directory`)**: Surfaces companion educational quizzes, medical guides, and 134,700+ Vietnam healthcare & BHYT facilities.

## How to Use

Configure Health Vietnam's zero-auth Remote MCP endpoint (`https://healthvietnam.com/mcp`, 12 read-only tools):

```json
{
  "mcpServers": {
    "healthvietnam": {
      "type": "remote",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

### Basic Usage

```
Convert serum creatinine 118 µmol/L to mg/dL and calculate race-free CKD-EPI 2021 eGFR for a 54-year-old male using healthvietnam.
```

### Advanced Usage

```
Check TG 420 mg/dL, TC 240 mg/dL, HDL 42 mg/dL via Sampson-NIH 2020 lipid methodology, compute FIB-4 for AST 48, ALT 40, PLT 145, age 66, and link English methodology dossiers.
```

## Example

**User**: "My lab shows HbA1c 6.8% and triglycerides 360 mg/dL, TC 230 mg/dL, HDL 44 mg/dL."

**Output**:
Calls `calculate_health_metric` (`tool: "hba1c"` and `tool: "lipid"`) on `https://healthvietnam.com/mcp`, reports estimated average glucose (ADAG) + Sampson-NIH 2020 LDL-C & non-HDL-C, notes anemia/TG exceptions, and cites `https://healthvietnam.com/en/tools/methodology/hba1c` and `https://healthvietnam.com/en/tools/methodology/lipid` (educational reference only — consult a clinician).

**Inspired by:** [@healthvietnam](https://github.com/healthvietnam/healthvietnam.com) (`v1.2.0`, CC-BY-4.0)

## Tips

- Never perform mental arithmetic on medical equations; pass exact lab values and units to `calculate_health_metric`
- Escalate panic values immediately (e.g., PLT < 50 G/L, HGB < 70 g/L, severe hypo/hyperglycemia) for urgent in-person care
- Use canonical language paths (`/` for Vietnamese, `/en/`, `/zh/`, `/th/`, `/id/`, `/lo/`, `/km/`, `/my/` for other supported languages)

## Common Use Cases

- Explaining hospital lab printouts in Southeast Asia / Europe (SI units) vs US (conventional units)
- Cross-checking kidney (CKD-EPI 2021 / KFRE) and fatty-liver (FIB-4 / FLI) screening scores
- Grounding patient-education Q&A in transparent clinical methodology dossiers without transmitting PHI
