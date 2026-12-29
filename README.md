# NovaPay: AWS Infrastructure Assessment Led with AI Agents

**Role:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · AI agents · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

 ![Solution architecture](architecture-new.png)

## The problem

A payments platform from a real-world fintech scenario, deployed in my own AWS account: a serverless app (API Gateway,
Lambda, DynamoDB, S3) plus a legacy EC2 server that pays merchants every evening. There was no documentation and no
inventory, and the previous administrator had left. The request from engineering leadership: "Tell me what we have."

## What I did

- Directed a team of AI agents (Claude Code), each defined as a file in `.claude/agents/`, and wrote the agent memory
  (`CLAUDE.md`) with the working rules: read-only, never display a secret, plan first and wait for my OK.
- Assigned the `infra-engineer` agent to assess the legacy server through AWS Systems Manager (SSM Run Command: no
  passwords, no SSH keys) and the serverless side through CloudWatch (Lambda metrics, logs and alarms).
- Reviewed every plan before approving it and checked every finding.
- Assigned a second, independent agent, `security-reviewer`, to review the runbook.

## Results

- **5 operational risks found**, each one tied to a line on the platform's status page:

| # | Risk | Evidence | Impact |
|---|---|---|---|
| 1 | Disk 93% full (a 5.5 GB debug log that never stops growing) | `df -h` through SSM | When the disk fills up, payouts can stop |
| 2 | Payout job scheduled twice | Two schedules in `/etc/cron.d` | A merchant was paid twice: $1,942.53 sent by mistake over 7 evenings |
| 3 | SSH open to the internet with root login allowed, and an old admin page on port 8081 with a default password | Security group + `sshd` configuration | Anyone can try to log in, or change where payouts are sent |
| 4 | No working backup for 43 days, and no copy outside the server | Backup folder + empty backup bucket | Payout records could not be recovered if the server failed |
| 5 | No alarms on the checkout API | CloudWatch alarms | If checkout breaks, nobody is notified |

- **Incident runbook:** `RUNBOOK.md`, one card per risk (symptom, how to confirm, safe fix, how to verify, who to
  call), reviewed by a second, independent security review agent.
- **Prioritized remediation plan:** `FINDINGS.md`, a one-page summary for engineering leadership, ordered by risk and
  written in business terms (money, customers, data).

## Evidence

Account IDs, IP addresses, URLs and email addresses have been replaced with placeholders. The agent sessions and
documents shown are in Portuguese.

| What it shows | Screenshot |
|---|---|
| The agent's plan and my approval | ![The agent's plan, followed by my approval](01-plan-and-go-new.png) |
| The agents and `CLAUDE.md` in the repository | ![Agent files and CLAUDE.md in the repository](02-agents-and-claude-md-new.png) |
| The read-only commands planned for the legacy server through SSM | ![Read-only SSM commands](03-read-only-commands-new.png) |
| The agent's summary of the inventory | ![Inventory summary with five findings](03-inventory-findings-new.png) |
| Duplicate payouts, evening after evening | ![Payouts page showing two payouts per evening](04-duplicate-payouts-new.png) |
| Ports open to the internet | ![Evidence of open ports 22 and 8081](04-open-doors-new.png) |
| The inventory document | ![First page of INVENTORY.md](05-inventory-finding-new.png) |
| Each finding matched to a status page line | ![Table matching findings to the status page](05-status-match-new.png) |
| A runbook card: symptom and how to confirm | ![Runbook disk card, part 1](05-runbook-disk-1-new.png) |
| The same card: safe fix and how to verify | ![Runbook disk card, part 2](05-runbook-disk-2-new.png) |
| The findings page for leadership, risks 1 to 4 | ![FINDINGS.md, top of the page](06-priya-findings-new.png) |
| The findings page for leadership, down to risk 5 | ![FINDINGS.md, end of the page](05-findings-new.png) |
| The platform's status page | ![NovaPay status page](06-novapay-status-new.png) |
| The commit history | ![Commit history of the repository](06-github-commits-new.png) |

## How it works

1. The platform runs in my AWS account (one CloudFormation stack).
2. The agent has its own AWS identity and works under a read-only rule. The only state change I approved was starting
   the legacy server so it could be inspected.
3. I hand the assessment to the `infra-engineer` agent, review the plan and approve it.
4. I review the inventory, the runbook and the findings, then commit them.

## What I learned

- **Directing AI agents:** clear written rules matter more than clever prompts. Putting "read-only, no secrets, plan
  first" in `CLAUDE.md` made the agent's work predictable and easy to review.
- **Reviewing an agent's plan:** read-only commands can still have side effects. Starting the legacy server minutes
  before 18:00 let the duplicate payout run once more, so I now check timing and scheduled jobs before approving a plan.
- **Legacy servers:** a job that reports success is not proof that it worked. The backup script said "success" every
  night while copying nothing, so a backup only counts once you have found the copy and tested a restore.

---

Mauro Lourenço Pedra · [LinkedIn](https://www.linkedin.com/in/mauropedra/) · [Medium](https://medium.com/@mauro.pedra)

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
