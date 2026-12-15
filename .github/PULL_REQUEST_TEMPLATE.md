<!--
Thank you for contributing to Crypto Firewall.
Keep this PR focused on one problem or one coherent definitions update.
Complete every applicable section with real information. Mark inapplicable
sections N/A; explain checks that were not run. Remove instructional examples.
Do not claim that a check passed without evidence. Do not publish secrets,
restricted intelligence, personal data, live malware or non-public vulnerabilities.
-->

## 🚨 Contributor checklist

Read the [Contribution Guidelines](https://github.com/chartingshow/crypto-firewall/blob/master/CONTRIBUTING.md), [Technical Contribution Guidelines](https://github.com/chartingshow/crypto-firewall/blob/master/CLAUDE.md), [Code of Conduct](https://github.com/chartingshow/crypto-firewall/blob/master/CODE_OF_CONDUCT.md) and [Security Policy](https://github.com/chartingshow/crypto-firewall/blob/master/SECURITY.md) before submitting.

- [ ] My compare branch (right side) is a separate topic, feature or bugfix branch, not `master`.
- [ ] My branch is based on an up-to-date `master`, unless an alternative base has been agreed with a maintainer.
- [ ] My pull request targets `master` (base branch, left side).
- [ ] I have searched open and closed issues and pull requests for duplicate or related work.
- [ ] I have reviewed the complete diff and confirmed that it addresses one problem or one coherent update, without unrelated changes.
- [ ] My commit messages follow the project's conventions and the commit history is coherent.
- [ ] I have recorded applicable formatting, syntax, functional and regression check results, including any checks not run.
- [ ] I have updated relevant tests and documentation where applicable and considered release compatibility.
- [ ] I have removed sensitive information and confirmed that contributed material may be redistributed.

## 📝 Description

<!-- Explain the problem, what changed, why the change is needed and the operational benefit. For a definitions update, explain the scope and rationale. Avoid unrelated cleanup or bulk formatting changes. -->

## 🔗 Related issues

<!-- Use Closes #123, Fixes #123 or Resolves #123 only when the PR fully resolves the issue and targets the default branch. Use Refs #123 or Related to #123 for partial work. If there is no related issue, state None and explain if useful. -->

## 🏷️ Type of change

<!-- Select all applicable options. These checkboxes do not automatically assign labels. -->

- [ ] Bug fix
- [ ] Enhancement / new feature
- [ ] Threat intelligence / definitions update
- [ ] False positive correction
- [ ] False negative correction
- [ ] Security improvement
- [ ] Performance optimisation
- [ ] Documentation update
- [ ] Code refactoring / maintenance
- [ ] Dependency update
- [ ] GitHub Actions / CI/CD update
- [ ] Breaking change
- [ ] Other

## 📦 Affected editions, datasets and components

<!-- Select affected components only. Identify the actual files, modules, datasets, generators or workflows below. -->

- [ ] Lite Version
- [ ] Full Version
- [ ] Mega Version
- [ ] Beta Version
- [ ] Hosts — Domains Only
- [ ] Hosts — Domains and IPs
- [ ] Crypto Annoyances
- [ ] Individual filter module
- [ ] Standalone blocklist / threat intelligence dataset
- [ ] OFAC sanctions dataset
- [ ] Scripts, tools or automation
- [ ] Documentation or repository configuration
- [ ] Other / not applicable

**Affected source files, modules and generated outputs:**

<!-- Identify the source of truth and affected downstream outputs. If generated files are involved, identify the generator or approved update process. -->

## 🛑 Threat intelligence and definitions changes

<!-- Complete for indicator, blocklist, classification, filtering or detection rule changes. Otherwise mark this section N/A and remove unused rows/checks. Counts should be measured where possible; label estimates and do not invent figures. -->

| Change type | Count (if known) | Dataset / module |
| --- | --- | --- |
| Added | | |
| Removed | | |
| Modified / reclassified | | |
| Deduplicated / normalised | | |

**Sources, provenance and evidence:**

<!-- Provide verifiable public references or authorised evidence, source attribution, source revision/retrieval date, observation dates, confidence and redistribution terms where applicable. Map evidence to individual indicators or related groups. Distinguish observed facts from suspicion. For sanctions, cite authoritative sources; for blockchain indicators, identify the network. Defang suspicious URLs and domains in the PR discussion. Never fabricate indicators, campaigns, enrichment or attribution. Clearly label documentation-only examples and keep them out of production feeds. -->

**Classification, collateral impact and coverage:**

<!-- Explain the justification for each addition, removal or reclassification. Consider shared infrastructure, legitimate services, overly broad rules, expired/reassigned indicators and lost protection. For upstream false positives, explain how the correction will persist after regeneration or feed refresh. -->

- [ ] Threat indicators are sourced, validated, reproducible and operationally useful; unsupported indicators are excluded.
- [ ] False-positive risks have been assessed, including legitimate resources and shared infrastructure.
- [ ] False-negative risks have been assessed, including existing protections that could be lost.
- [ ] Indicator formats, duplicates, conflicting entries and classification have been checked.
- [ ] Source attribution and licensing / redistribution permissions have been checked.

## 🧪 Testing and validation

<!-- Report real commands, results, tool versions, logs or CI run links. Use Pass, Fail, Not run or N/A. Explain any failed or unavailable checks and their impact. A green workflow alone is not evidence that each required check ran or passed. Do not assume that every check listed here is implemented in GitHub Actions. For documentation-only changes, mark irrelevant technical checks N/A. -->

| Test / check | Result (Pass / Fail / Not run / N/A) | Details / evidence |
| --- | --- | --- |
| Formatting / linting (e.g. Prettier where applicable) | | |
| Unit / functional / regression tests | | |
| Indicator format and integrity validation | | |
| Target-platform rule / feed syntax validation | | |
| Build / generation / reproducibility checks | | |
| False-positive regression (legitimate resource remains usable) | | |
| False-negative regression (known threat remains detected) | | |
| Applicable GitHub Actions / CI checks | | |

**Platform-specific validation:**

<!-- Record relevant platforms and versions; use N/A for unaffected formats. These are validation expectations, not claims that corresponding automation exists.
- IP / network feeds: validate IPv4, IPv6, CIDR and ASN formats as applicable; exclude private, loopback and multicast IP ranges from production feeds unless an explicitly approved use requires them.
- Domain feeds: validate domains, internationalised names/punycode and normalisation; exclude placeholder domains from production threat data.
- Snort / Suricata: validate rule syntax, content matches and SID uniqueness within the relevant rule set; preserve deterministic ordering.
- DNS / RPZ: validate DNS records and zone formatting with the relevant parser or platform.
- Adblock: validate syntax and behaviour for Adblock Plus, uBlock Origin and other affected filtering engines.
- Other outputs: check compatibility with affected SIEM, firewall, DNS and web-server tooling (e.g. Splunk, BIND, Dnsmasq, Apache, Nginx, IIS, HAProxy, Lighttpd or Caddy).
-->

**Generated files and reproducibility:**

<!-- If applicable, identify the generator/update command and inputs. Confirm that outputs parse correctly, ordering and formatting are deterministic for the same inputs, and the diff contains only intended changes. Do not manually edit generated files unless explicitly instructed; document any approved exception. Preserve applicable auto-generated notices. -->

**Failed, unavailable or deferred checks:**

<!-- State what could not be verified, why, what risks remain and what must happen before merge. Use None only if all applicable checks were actually completed successfully. -->

## ⚙️ Compatibility, performance and breaking changes

<!-- Describe affected environments and backward compatibility, migration and rollback requirements, and performance/resource impact. Distinguish measurements from estimates. Consider feed size, duplicate rules, rule expansion, generation efficiency and stable ordering. Mark N/A where appropriate. -->

**Compatibility / breaking changes / migration:**

**Performance / resource impact:**

**Rollback or recovery plan (where applicable):**

## 🔒 Security, privacy and supply chain

<!-- Describe security/privacy implications, including new dependencies, external downloads, permissions, token handling and workflow trust boundaries. For workflow changes, explain triggers, write permissions, untrusted PR handling and any automatic commits. Pin third-party actions to reviewed full commit SHAs where applicable. Treat upstream content as untrusted data and verify source/integrity before use. Never publish credentials, seed phrases, private keys or non-public vulnerability details. Follow SECURITY.md and use a verified private channel for vulnerabilities; do not disclose them in a public PR. -->

## 🤖 AI-assisted contributions

<!-- State whether AI tools were used to generate or materially modify code, rules, indicators or documentation. If yes, identify the scope of assistance and how a human verified the output. If no, state Not used. Do not include private prompts or confidential inputs. -->

**AI assistance and human verification:**

<!-- AI-assisted submissions must follow CLAUDE.md: search existing open and closed issues/PRs, validate real indicators and target syntax, verify affected generated outputs and show the human contributor the complete diff before submission. AI output is not independent evidence. Do not open an AI-assisted PR if required applicable verification cannot be performed. -->

## 📸 Screenshots and supporting evidence

<!-- Add sanitised screenshots, public references, relevant CI links, safe examples, benchmark results or other supporting material if applicable. Otherwise mark N/A. -->

## ✅ Reviewer checklist

<!-- For maintainers/reviewers. Contributors may leave these unchecked. These are review prompts, not enforced merge gates. Review applicable items; record exceptions and outstanding concerns. -->

- [ ] Branch selection, scope, related issues and the complete diff have been reviewed.
- [ ] Sources, threat classifications, licensing and redistribution permissions have been independently assessed where applicable.
- [ ] Relevant syntax, generated outputs, deterministic generation and platform compatibility have been validated where applicable.
- [ ] False-positive and false-negative risks, performance and any breaking changes have been assessed where applicable.
- [ ] Applicable CI and manual checks have been reviewed, including failures, skipped checks and missing validation.
- [ ] AI-assisted changes have adequate human verification where applicable; no fabricated or unverified intelligence is included.
- [ ] Security, privacy, dependencies, documentation and rollback considerations have been reviewed where applicable.
- [ ] All merge-blocking concerns have been resolved before approval or merge into `master`.

💚 Thank you for helping improve Crypto Firewall!
