# SOC Automation & Agentic SecOps

## Project 2 — PurpleLoop: Autonomous, Verification-Driven Detection Engineering ★ (my top pick)

**Overview.** A closed-loop system that emulates ATT&CK techniques in a lab, inspects the actual telemetry produced, uses an LLM to synthesize Sigma detections constrained to fields that truly exist, validates them against attack + benign corpora, automatically repairs failures, mutates attack parameters to test brittleness, and finally selects an optimal rule set that maximizes ATT&CK coverage under a false-positive budget.

**Problem & objectives.** Detection engineering is manual, slow, and brittle: rules reference nonexistent fields, fire on admin noise, and break when attackers change flags. Objectives:

- **(O1)** generate deployable detections automatically from telemetry;
- **(O2)** maximize technique coverage subject to an FP budget;
- **(O3)** measure and improve robustness to attack variation;
- **(O4)** beat/approach human community rules at lower FP cost;
- **(O5)** run entirely on commodity hardware.

**AI/ML integration.**

- **(a)** Telemetry-aware constrained generation: build a "telemetry capability profile" (which EventIDs/fields/values are actually observed) and inject it into the prompt + enforce YAML schema with a grammar;
- **(b)** RAG over SigmaHQ rule corpus + Sysmon schema + ATT&CK detection notes;
- **(c)** execution-feedback repair loop (parse errors, zero-hit errors, FP violations fed back as structured critique — a reflexion-style loop with grounded signals, not self-opinion);
- **(d)** coverage optimization: treat rule selection as budgeted maximum-coverage (submodular greedy) with FP costs — a genuine algorithmic contribution;
- **(e)** optional learned ranker predicting rule quality from static features.

**Features & automation.** One-command "emulate → collect → generate → validate → harden → report"; detection-as-code Git repo with CI; ATT&CK coverage heatmap (before/after); FP dashboard on benign baseline; mutation-based robustness score; auto-generated detection documentation and test cases; export to Splunk/Elastic/Wazuh via pySigma backends.

**Stack.** Python; Invoke-AtomicRedTeam / Caldera; Sysmon; Hayabusa/Chainsaw/Zircolite for Sigma-on-EVTX execution; pySigma; DuckDB + Parquet; Ollama (Qwen2.5-Coder / Qwen3-4B); Outlines or llama.cpp GBNF grammars; pytest + GitHub Actions; Streamlit dashboard.

### Pipeline

```
Technique selector (ATT&CK gap-aware)
 → Emulation runner (Atomic/Caldera, snapshot-revert, parameter mutations)
 → Telemetry collector (EVTX/auditd → Parquet) + label store (technique, run-id, timestamps)
 → Telemetry profiler (observed fields/values) ──┐
 → RAG retriever (SigmaHQ + schema + ATT&CK) ────┤
 → LLM rule synthesizer (grammar-constrained) ←─┘
 → Validator: syntax → execution on attack windows (recall) → execution on benign corpus (FP)
 → Repair loop (structured error feedback, ≤N iterations)
 → Mutation hardener (rename LOLBins, encode commands, alt flags → re-test → generalize rule)
 → Rule-set optimizer (max coverage s.t. FP ≤ ε, rules ≤ k)
 → Report + coverage heatmap + CI artifacts
```

**Datasets.** Atomic Red Team + Caldera (ground truth from their run reports); EVTX-ATTACK-SAMPLES; EVTX-to-MITRE-Attack; Security-Datasets (OTRF); SigmaHQ rules (human baseline); Splunk BOTS subsets for extra realism; your own benign corpus — realistically scripted user/admin/dev activity in the VM (this is the scarce resource and a publishable artifact in itself).

**Runs on your PC?** Yes, comfortably. LLM 3 GB + Windows victim VM 5 GB + Linux adversary VM 2 GB + Python/DuckDB 3 GB + host 4 GB ≈ 17 GB. No SIEM required. Expect ~1–4 min per technique including emulation; a 60-technique campaign runs overnight.

**Difficulty.** Intermediate→Advanced (Windows telemetry plumbing is fiddly; the ML is light).

**Novelty & publishability.** Very strong and current. "LLM writes a Sigma rule" is a blog post; telemetry-constrained synthesis + execution-verified repair + robustness mutation + budgeted coverage optimization, evaluated against human rules with a documented FP baseline is a paper. Clean ground truth (you control the attacks) removes the labeling problem that cripples most security-ML theses. Target: ACSAC/RAID/DIMVA/CODASPY (ambitious), CAMLIS/AISec workshops (realistic), Computers & Security or ACM DTRAP (journal).

**Outcomes & next steps.** Open-source tool + labeled EVTX attack/benign dataset + coverage/FP/robustness results + cost-quality curve across 1B→8B models. Future: cloud/EDR telemetry, Linux/macOS, cross-tool generalization (ART→Caldera→manual), auto-tuning of thresholds, add Project 1 as the triage layer → complete product.

---

## PurpleLoop — A Telemetry-Aware, Self-Verifying Detection Engineering Agent with Coverage Optimization

*(Full thesis title: "Telemetry-Constrained LLM Synthesis of Verified Detection Rules: Closed-Loop Purple-Team Automation for ATT&CK Coverage under False-Positive Budgets")*

### Why this one, specifically for you

1. **Ground truth is free and exact.** You generate the attacks, so you know technique, timestamp, host, and process. No label noise, no restricted datasets, no waiting for a real SOC — this is the #1 reason security-ML theses fail, and it's eliminated.
2. **Your hardware is genuinely sufficient.** No model training required; a 3–4B quantized coder model plus DuckDB and one Windows VM. Nothing here needs a GPU.
3. **The research contribution is crisp and defensible:** telemetry-constrained generation + execution-verified repair + robustness mutation + budgeted coverage optimization. Each is independently ablatable — that's four experiments and four thesis results chapters.
4. **A real baseline exists:** human-written SigmaHQ rules. "Can an automated local system approach human detection coverage at lower false-positive cost?" is a question reviewers and employers instantly understand.
5. **It's a product.** Detection-as-code with coverage guarantees is a real gap for MSSPs and mid-size SOC teams. You can ship an open-core CLI + GitHub Action.
6. **It composes.** Add P1 (triage) and P4 (CTI→detection) later and you have a full local SOC platform — a natural master's/PhD continuation.

### The four research questions (write these down first)

- **RQ1 (Deployability):** What fraction of LLM-generated detections are syntactically valid, semantically correct, and executable on the available telemetry — and how much does telemetry-constrained generation improve this over naive prompting?
- **RQ2 (Effectiveness):** What technique coverage and false-positive rate does the closed-loop system achieve versus (a) naive LLM, (b) LLM+RAG, (c) human SigmaHQ rules?
- **RQ3 (Robustness):** How brittle are generated rules under attack-parameter mutation and tool substitution, and does the hardening loop measurably improve robustness?
- **RQ4 (Efficiency & optimization):** What is the coverage/FP/cost Pareto frontier across model sizes (1B→8B) on CPU, and how much does budgeted rule selection improve coverage-per-rule and FP cost?
