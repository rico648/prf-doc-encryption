# Supplementary Material

**Paper:** *Beyond Login: Applying Passkeys and WebAuthn PRF to Passwordless
Document Encryption*

This package supports the manuscript with material condensed for the page
limit. It is anonymized for double-blind review. Each item notes how it relates to the paper.

---

## 1. Study protocol and instruments — how the study was run
**[`study-protocol.pdf`](study-protocol.pdf)**

The full study materials: screening questionnaire (demographics, the ATI and
Privacy-Concern scales), the task scenario and the complete task instructions for
both conditions (password-based and passwordless), the **System Usability Scale**
and **Van der Laan acceptance scale** instruments with their scoring procedures, and
the 10 post-session semi-structured interview questions. (The informed-consent and
scheduling pages are omitted, as they carry identifying contact information.)

## 2. Per-participant data — verify the Results
**[`data/participant-data.pdf`](data/participant-data.pdf)**

The complete scored dataset for all 21 participants (presentation order; ATI and PC
scores; SUS and Van der Laan Usefulness/Satisfaction scores for both conditions, with
per-participant deltas). The means/SDs in the bottom rows reproduce the values in the
paper (e.g., SUS 73.3 vs. 72.0), so reviewers can independently check the reported
statistics and effect sizes.

## 3. Results figures
**[`figures/results/`](figures/results/)**

| File | What it shows |
|---|---|
| `sus-violin.pdf` | SUS score distributions for both systems (also shown in the paper). |
| `vdl-violin.pdf` | Van der Laan Usefulness and Satisfaction distributions. |
| `ati-sus-scatter.pdf` | ATI vs. SUS scatterplots (the $\rho=.578$, $p=.006$ relationship). |
| `sus-benchmark-scale.pdf` | SUS interpretation / acceptability benchmark scale. |

## 4. System architecture — the full design behind §3
**[`figures/architecture/`](figures/architecture/)** — the four progressive models
(offline, cloud/server, request-access, share-link) plus the FIDO2, WebAuthn-PRF, and
credential-creation diagrams. The paper shows only the evaluated cloud/server model.

## 5. Interface walkthrough — the passwordless system
**[`figures/interface/`](figures/interface/)** — the full guided workflow participants
used (upload, identity/passkey, recipients, share, decrypt, settings, technical info).
The paper shows one representative screenshot.

## 6. Comparison system — the password-based baseline
**[`figures/comparison-system/`](figures/comparison-system/)** — the Adobe Acrobat
online "password protect a PDF" interface used as the password-based condition.

## 7. Implementation — reproducibility
The prototype's complete source code is provided as a separate companion archive with
this submission.
