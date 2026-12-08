# Najd Digital Bank: training labs

Lab files for a cybersecurity training course. **Najd Digital Bank is fictional.** Every name, number, token, address and domain here is synthetic. The `.example` domains cannot be reached, and the IP addresses come from ranges reserved for documentation.

To download everything: **Code > Download ZIP**. To copy one file: open it and press **Raw**.

## Day 1: you are the attacker (`day1/`)

| Lab | File | Open it in |
|---|---|---|
| Lab 3: break the Instant Transfer API | `day1/lab3-instant-transfer-api.yaml` | https://editor.swagger.io |
| Lab 3: the two tokens | `day1/lab3-tokens.txt` | https://jwt.io |
| Lab 4: rank the paths | `day1/lab4-risk-register.csv` | Excel or Google Sheets |
| Lab 5: build your own risk tool with AI | `day1/lab5-starter-prompt.txt` | ChatGPT (Canvas) or Claude (Artifacts) |

## Day 2: you are the SOC (`day2/`)

Over the weekend, somebody ran the attack. It is Sunday 08:00 and it is your shift. Start with `day2/lab0-situation-brief.txt`.

| Lab | Files | Open them in |
|---|---|---|
| Briefing | `lab0-situation-brief.txt` | Any text editor |
| Lab 1: work the alert queue | `lab1-alert-queue.csv`, `lab1-triage-sheet.txt` | Excel or Google Sheets |
| Lab 2: hunt in the logs, build the timeline | `lab2-signin-logs.csv`, `lab2-proxy-logs.csv`, `lab2-api-gateway-logs.csv`, `lab2-payments-audit.csv`, `lab2-timeline-worksheet.txt` | Excel or Google Sheets, with Filter on. Techniques: https://attack.mitre.org |
| Lab 3: write a detection rule with AI | `lab3-starter-prompt.txt`, `lab3-test-logs.csv` | ChatGPT or Claude, then https://uncoder.io |
| Lab 4: tabletop incident response drill | `lab4-tabletop-roles.txt`, `lab4-containment-options.csv`, `lab4-decision-log.txt` | Read your role. No tools needed |
| Lab 5: report to the CISO and the regulator | `lab5-report-template.txt`, `lab5-notification-checklist.txt` | Any text editor, ChatGPT or Claude |

## Day 3: you are the architecture team (`day3/`)

The board approved a rebuild called Najd 2.0. Five reviews, each one on your own first, then argued out as a group. Start with `day3/lab0-brief.txt`.

| Lab | Files | Open them in |
|---|---|---|
| Lab 1: place the bank, then the zone court | `lab1-components.txt` | Any text editor |
| Lab 2: firewall rules, then the change board | `lab2-firewall-rules.csv`, `lab2-change-requests.txt` | Excel or Google Sheets |
| Lab 3: DNS forensics, then the salary-day war room | `lab3-zone-file.txt`, `lab3-dns-query-log.csv`, `lab3-firewall-dns.csv`, `lab3-war-room.txt`, `lab3-edge-options.csv` | Excel or Google Sheets, any text editor |
| Lab 4: grill the cloud posture | `lab4-cloud-posture.csv`, `lab4-vendor-pitch.txt`, `lab4-grill-roles.txt` | Excel or Google Sheets |
| Lab 5: the architecture review board | `lab5-review-sheet.txt`, `lab5-najd-2.0-architecture.png` | Any image viewer |

## Day 5: you prove it (`day5/`)

The regulator wants answers about the breach, the auditors have arrived and the board meets this afternoon. Five reviews, each one on your own first, then argued out as a group. Start with `day5/lab0-brief.txt`.

| Lab | Files | Open them in |
|---|---|---|
| Briefing | `lab0-brief.txt` | Any text editor |
| Lab 1: SAMA self-assessment, then the maturity court | `lab1-sama-self-assessment.csv`, `lab1-maturity-court.txt` | Excel or Google Sheets |
| Lab 2: classify the leak, then the regulator call | `lab2-leaked-data.csv`, `lab2-classify-and-notify.txt`, `lab2-regulator-call-roles.txt` | Excel or Google Sheets, any text editor |
| Lab 3: shrink the card scope, then the SWIFT check | `lab3-card-data-flow.csv`, `lab3-scope-options.csv`, `lab3-scope-and-swift.txt` | Excel or Google Sheets |
| Lab 4: accept or reject the evidence, then the mock audit | `lab4-evidence-items.csv`, `lab4-mock-audit.txt` | Excel or Google Sheets |
| Lab 5: the board meeting | `lab5-initiatives.csv`, `lab5-board-slide-template.txt` | Excel or Google Sheets, any text editor |

## One rule

These files are synthetic, so you may paste them into an AI tool. Never do that with real bank data, real logs or real customer information.
