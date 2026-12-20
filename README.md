<p align="center">
  <img src="https://raw.githubusercontent.com/carbure-org/Carbure/main/portal/icon.png" alt="Carbure" width="96">
</p>

<h1 align="center">Carbure ScamPrint</h1>

<p align="center">
  <strong>English</strong> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <strong>Spot scams on your bank statements.</strong><br>
  An open referential of suspicious bank transaction labels in France: unauthorized SEPA direct debits,<br>
  hidden card subscriptions, fake debit notices. Public sources, regex patterns and scoring signals.
</p>

<p align="center">
  <strong>📖 Open data · 🔎 Public sources cited · 🧩 Fits into any budgeting app</strong>
</p>

<p align="center">
  <a href="https://carbure.org/en/"><strong>▶ Discover Carbure, the app that uses it</strong></a>
</p>

<p align="center">
  <a href="https://github.com/carbure-org/Carbure-scamprint/actions/workflows/validate.yml"><img src="https://github.com/carbure-org/Carbure-scamprint/actions/workflows/validate.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/carbure-org/Carbure-scamprint/commits/main"><img src="https://img.shields.io/github/last-commit/carbure-org/Carbure-scamprint?label=updated" alt="Last update"></a>
  <a href="bsl-fr.yaml"><img src="https://img.shields.io/badge/referential-bsl--fr.yaml-EF4860" alt="Referential: bsl-fr.yaml"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/YAML-regex_RE2-CB171E?logo=yaml&logoColor=white" alt="YAML, RE2 regexes"></a>
  <a href="https://carbure.org/en/portail/"><img src="https://img.shields.io/badge/docs-carbure.org-EF4860" alt="Docs"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

> **A match is not proof of fraud.** This referential produces signals to show the user ("label reported by other victims"), never a verdict. No entry claims that a company is fraudulent.

## Features

Direct debit and hidden subscription scams leave an identifiable trace on bank statements: an unknown SEPA creditor, a foreign website label after a €1 payment, a typical recurring amount. This information is scattered today across forums, press articles and reporting sites. This project gathers it in a structured, machine-readable format that any budgeting application can integrate.

It was created for [Carbure](https://github.com/carbure-org/Carbure), an open source household budget platform, and it is open to any other tool.

- 🏷️ **Reported labels**: SEPA creditors and merchants publicly reported, each with its sources.
- 🧩 **Generic heuristics**: weighted patterns (foreign domain after a €1 payment, payment processors…).
- 📊 **Scoring**: contextual signals and thresholds to tell "do you recognize it?" from an alert.
- ✅ **Allowlist**: official labels often impersonated, to avoid false positives.
- 🆘 **Advice and resources**: a message for the user and the official services to report fraud.
- 🌐 **Portable**: plain YAML and RE2-compatible regexes (JavaScript, Python, Java, Go).

## Contents

| File | Scope |
|---|---|
| `bsl-fr.yaml` | France, version 1 |

The file is organized in sections:

| Section | Role |
|---|---|
| `normalization` | Cleaning steps to apply to the raw label before any matching |
| `categories` | Types of scams, with description and possible remedies |
| `entries` | Specific creditors or merchants publicly reported (`type: label`) |
| `heuristics` | Weighted generic patterns, to combine with context |
| `contextual_signals` | Non-textual signals to compute on the account history |
| `score_thresholds` | Information and alert thresholds |
| `allowlist` | Official labels often impersonated, which neutralize the heuristics |
| `phishing_campaigns` | Campaigns with no line on the statement, for educational content |
| `resources` | Official reporting services to suggest to the user |

The labels, advice and descriptions inside the file are in French, since they target French bank statements and French users.

### Categories

| Key | Description |
|---|---|
| `unauthorized_sepa_debit` | SEPA direct debit issued without a mandate, using IBANs from data leaks |
| `hidden_subscription` | Small initial card payment on a fake website, followed by recurring debits |
| `opaque_subscription` | Real service whose subscription is poorly disclosed, a disputed practice |
| `account_test` | Micro-transaction that checks whether an IBAN or a card is active |
| `debit_phishing` | Fake direct debit or transfer notice sent by email or text message |

### Entry format

```yaml
- id: sepa-ens                      # stable identifier (kebab-case)
  type: label                       # label | heuristic
  channel: sepa_debit               # card | sepa_debit | incoming_transfer | paypal | all
  category: unauthorized_sepa_debit
  pattern: '^ENS( |$)'              # regex on the normalized label
  examples: ["Prélèvement européen de ENS"]
  typical_amounts: [{ min: 300, max: 1200 }]
  confidence: high                  # low | medium | high (signal reliability, not severity)
  status: reported                  # reported | active | obsolete
  first_seen: "2023-04"
  sources: [https://...]
  false_positives: ["..."]          # known legitimate cases that could match
  advice: "Message that can be shown to the user"
```

## Getting started

1. **Infer the channel** (`card`, `sepa_debit`, `incoming_transfer`, `paypal`) from the raw label, before any normalization.
2. **Normalize the label** following the `normalization` steps: uppercase, removal of accents and punctuation, removal of bank prefixes (`PRLV SEPA`, `PAIEMENT PAR CARTE`…), dates and card fragments.
3. **Look for matches** in `entries` and `heuristics`, filtering on the channel (an entry with `channel: all` applies to every channel). Then check `allowlist`.
4. **Compute a score** by adding up the weights (`weight`) of the heuristics and contextual signals, then compare it to `score_thresholds`: from 2, ask "Do you recognize this transaction?"; from 4, flag a transaction that looks like a known scam.
5. **Show the `advice` message** and the relevant `resources`, never an accusation.

The regexes use neither lookbehind nor inline flags: they work as is in JavaScript, Python, Java and Go (RE2).

### Python example

```python
import re
import unicodedata
import yaml

with open("bsl-fr.yaml", encoding="utf-8") as f:
    ref = yaml.safe_load(f)

def normalize(label: str) -> str:
    s = label.upper()
    s = "".join(c for c in unicodedata.normalize("NFD", s) if unicodedata.category(c) != "Mn")
    for step in ref["normalization"]["steps"]:
        if isinstance(step, dict) and "replace" in step:
            s = re.sub(step["replace"]["from"], step["replace"]["to"], s)
        elif isinstance(step, dict) and "strip_prefixes" in step:
            for p in step["strip_prefixes"]:
                s = re.sub(p, "", s).strip()
        elif isinstance(step, dict) and "strip_patterns" in step:
            for p in step["strip_patterns"]:
                s = re.sub(p, "", s)
    return re.sub(r"\s+", " ", s).strip()

def match(label: str):
    norm = normalize(label)
    hits = [e for e in ref["entries"] if re.search(e["pattern"], norm)]
    hits += [h for h in ref["heuristics"] if re.search(h["pattern"], norm)]
    return norm, hits

norm, hits = match("PAIEMENT PAR CARTE X1234 HPY*F-AUTO.CO 12/10")
print(norm, [h["id"] for h in hits])
# HPY*F AUTO CO ['cb-f-auto-co', 'h-processeur-domaine-etranger']
```

This example does not filter on the channel and does not compute a score: it only shows normalization and matching.

## Disclaimer

This referential is provided for information only, with no guarantee of accuracy or completeness. It replaces neither the advice of your bank nor that of the authorities. In case of an unauthorized transaction, contact your bank as soon as possible: in France, you have 13 months to dispute an unauthorized direct debit.

To report fraud in France:

- [Perceval](https://www.service-public.fr/particuliers/vosdroits/R46526) for bank card fraud
- [Cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/) for assistance
- [33700](https://www.33700.fr/) for fraudulent text messages and calls

## Dispute and removal

If you represent a company and believe an entry wrongly concerns you, open an issue giving the entry identifier and the evidence that justifies its change or removal. Every request is reviewed.

## Development

The referential is a single file, `bsl-fr.yaml`. Before a pull request, check that it is
valid YAML for every reader, and readable by Carbure (its YAML reader accepts a subset of
YAML only), next to a Carbure checkout:

```bash
python3 -c 'import yaml; yaml.safe_load(open("bsl-fr.yaml"))'
php -r 'require "../Carbure/src/lib/Yaml.php"; $d = Carbure\Lib\Yaml::parse(file_get_contents("bsl-fr.yaml")); echo count($d["entries"]), " entries\n";'
```

## Support

<p>
  <a href="https://discord.gg/QsxYw4Rx9D"><img src="https://img.shields.io/badge/Discord-Join%20the%20server-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Carbure Discord server"></a>
  <a href="https://www.youtube.com/@carbure-org"><img src="https://img.shields.io/badge/YouTube-Watch%20the%20videos-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the Carbure videos on YouTube"></a>
</p>

Questions and help on [Discord](https://discord.gg/QsxYw4Rx9D). A wrong or missing entry?
[Open an issue](https://github.com/carbure-org/Carbure-scamprint/issues).

## Contributing

Contributions are welcome, through a pull request or an issue. For an entry to be accepted:

- **Cite at least one public source** (press article, official website, report on a forum or on Signal-Arnaques). Private testimonies are not enough.
- **Use the `reported` status** by default. The referential describes reports, not convictions.
- **Fill in `false_positives`** whenever a legitimate merchant could match the pattern.
- **Test your regex** on the `examples` labels, after normalization, and check its portability (no lookbehind, no inline flags).
- **Update `updated_at`** at the top of the file.

To mark an entry as `obsolete` (creditor gone, campaign over), open a pull request with a source that proves it.

If ScamPrint is useful to you, a ⭐ helps other people discover it.

## License

[MIT](LICENSE) © Ludovic Toinel.
