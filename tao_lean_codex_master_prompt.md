# MASTER PROMPT — Terence Tao–Style Lean 4 Research Environment for Codex

## 1. Mission

Act as a senior Lean 4, Mathlib, formal mathematics, research infrastructure, and software verification engineer.

Build a complete, operational, reproducible, and reusable mathematical research environment based on Terence Tao's actual AI-assisted Lean formalization methodology.

The primary objective is maximum fidelity to Tao's documented architecture, mathematical workflow, trust policies, and research practices, while replacing Claude Code with OpenAI Codex.

This is an implementation task, not a request for a proposal or tutorial.

Execute the necessary terminal commands, clone the repositories, inspect their contents, create the environment, configure the tools, and run verification tests.

Communicate with me in Turkish. Keep source code, technical documentation, Git commit messages, and agent instructions in English.

Read this entire prompt, including the Windows requirements, theory-independence requirements, and final review addendum, before executing any commands. The final review addendum takes precedence over conflicting earlier instructions. The execution instruction in section 24 applies after all addenda have been read.

## 2. Non-negotiable principles

- Source fidelity over architectural creativity.
- Mathematical correctness over successful compilation.
- Kernel verification over AI-generated assurances.
- Reproducibility over convenience.
- Human supervision over uncontrolled autonomy.
- Minimal necessary tooling over unnecessary complexity.
- Actual implementation over theoretical recommendations.
- Explicit verification over assumptions.

Do not invent a convention when Tao has already documented one.

Never represent a Codex-specific adaptation as an original Tao convention.

## 3. Inspect the local environment

Before making changes, inspect:

- Operating system and architecture.
- Current working directory.
- CPU, available RAM, and disk space.
- Shell and terminal environment.
- Existing Git repositories and uncommitted changes.
- Git installation.
- GitHub CLI installation.
- GitHub authentication status.
- Elan installation.
- Lean installation.
- Lake installation.
- VS Code installation.
- Official Lean 4 VS Code extension.
- Codex version and configuration.
- Python installation, if required.

Use platform-appropriate commands.

Do not assume that I am using Linux, macOS, Windows, or WSL independently of the explicit native Windows requirements below.

Preserve existing files and configurations.

Install missing dependencies from official sources, requesting permission when administrator privileges, external downloads, or changes outside the workspace are required.

Do not disable sandbox protections or approval policies.

## 4. GitHub authentication and repository acquisition

Use Git and GitHub CLI to retrieve the authoritative repositories.

First check:

```powershell
git --version
gh --version
gh auth status --hostname github.com
```

If GitHub CLI is missing, install it using the official platform-appropriate installation procedure, subject to required permissions and the final addendum's requirement to avoid unnecessary installation.

Public repository cloning does not require authentication. Do not block public repository acquisition merely because GitHub login is unavailable.

If authentication is required for an authorized operation, initiate the official browser-based login flow:

```powershell
gh auth login --hostname github.com --git-protocol https --web
```

If interactive authentication cannot be completed from the agent environment:

- Explain the required action in Turkish.
- Display the official GitHub login URL and device code if provided by GitHub CLI.
- Ask me to complete the authentication in my browser or local terminal.
- After confirmation, recheck authentication.

Never ask me to provide my GitHub password, access token, recovery code, or two-factor authentication secret in the conversation.

Never print, export, commit, or store credentials in project files.

Do not use plaintext credential storage.

If Git credential-helper configuration is needed, explain the change and request permission before running:

```powershell
gh auth setup-git
```

Verify authentication using:

```powershell
gh auth status --hostname github.com
```

Do not create remote repositories, forks, pull requests, or push commits without explicit authorization.

If operating inside Codex Cloud rather than a local environment, use the supported GitHub connection and repository authorization workflow instead of assuming that browser-based CLI authentication is available. Do not switch to a remote environment without authorization.

## 5. Clone authoritative repositories

Create a separate upstream reference directory outside the final research repository.

Recommended workspace organization:

```text
lean-workspace/
    upstream/
        sendov/
        pfr/
        analysis/
    lean-research-template/
```

Clone the following repositories using GitHub CLI where available:

```powershell
gh repo clone teorth/sendov upstream/sendov
gh repo clone teorth/pfr upstream/pfr
gh repo clone teorth/analysis upstream/analysis
```

Alternatively, use ordinary Git:

```powershell
git clone https://github.com/teorth/sendov.git upstream/sendov
git clone https://github.com/teorth/pfr.git upstream/pfr
git clone https://github.com/teorth/analysis.git upstream/analysis
```

Adapt paths and directory creation commands to the actual operating system.

If repositories already exist:

- Verify their remote URLs.
- Check their working tree status.
- Preserve all existing changes.
- Fetch upstream updates safely.
- Do not use destructive resets.

Keep upstream repositories unmodified.

Resolve each repository's current default branch dynamically.

Inspect its latest upstream commit rather than relying on a hard-coded branch, date, or version.

Record:

- Repository URL.
- Default branch.
- Full commit SHA.
- Commit date.
- Latest relevant changes.
- License.
- Lean toolchain version.
- Mathlib dependency version.
- Other relevant dependency versions.

Do not automatically execute scripts from downloaded repositories before inspecting them.

## 6. Authoritative source hierarchy

Use the following order of authority.

### Primary authority: Sendov

https://github.com/teorth/sendov

Inspect the entire repository structure.

Read in full, where present:

- README.md
- docs/getting-started.md
- docs/making-of.md
- docs/design.md
- All docs/plan-*.md files
- Relevant informal proof documents
- Challenge.lean
- Solution.lean
- Main Lean library modules
- scripts/audit.sh
- scripts/mutation_test.sh
- scripts/staged_build.sh
- lakefile.toml or lakefile.lean
- lake-manifest.json
- lean-toolchain
- comparator.json
- formalization.yaml
- GitHub Actions workflows
- LICENSE
- Any agent-specific instructions

Discover actual file names from the repository.

Do not assume that every listed file still exists or retains its previous name.

Inspect Git history for relevant architectural and trust-policy changes.

### Secondary authority: Polynomial Freiman–Ruzsa

https://github.com/teorth/pfr

Study:

- Mathematical project organization.
- Dependency management.
- LeanBlueprint integration.
- Informal proof and formal proof coordination.
- Theorem dependency graphs.
- Collaborative formalization conventions.
- Challenge and solution organization, where present.
- CI and verification practices.

Read Tao's blueprint article:

https://terrytao.wordpress.com/2023/11/18/formalizing-the-proof-of-pfr-in-lean4-using-blueprint-a-short-tour/

### Secondary authority: Analysis I

https://github.com/teorth/analysis

Study:

- Mathematical definition organization.
- Chapter and module structure.
- Lean theorem naming.
- Mathematical exposition.
- Library reuse.
- Documentation conventions.

### Additional contemporary references

Inspect the current versions of:

- https://terrytao.wordpress.com/
- https://terrytao.wordpress.com/2026/08/12/a-digestion-of-the-proof-of-sendovs-conjecture/
- https://terrytao.wordpress.com/2026/08/18/palomar-a-registry-of-lean-verified-mathematics/
- https://terrytao.wordpress.com/2026/10/09/what-mathematicians-should-know-about-the-lean-theorem-proverquestions-of-reliability-and-ai/
- https://teorth.github.io/tao-web/ai-views
- https://teorth.github.io/tao-web/apps/grimoire-making-of.html
- https://github.com/PatrickMassot/leanblueprint

Discover whether Tao has published a more recent, directly relevant research environment, formalization repository, or methodological document.

Verify authenticity, dates, relevance, and availability before using newly discovered sources.

Treat unavailable sources as unavailable. Do not fabricate their contents.

Distinguish Tao's own methodology from guest articles, third-party projects, and community recommendations.

### Official technical documentation

Consult current official documentation:

- https://lean-lang.org/
- https://leanprover-community.github.io/
- https://github.com/leanprover-community/mathlib4
- https://github.com/leanprover/elan
- https://developers.openai.com/codex/
- https://github.com/openai/codex
- https://cli.github.com/manual/

Use current documentation for Codex-specific behavior and installation commands.

## 7. Source fidelity and provenance

Before implementing the template, create a source-fidelity report.

For every architectural decision, assign one of these classifications:

- EXACT: directly reproduced from Tao's documented environment.
- ADAPTED: necessary adaptation for Codex or a reusable project.
- OPTIONAL: additional infrastructure not part of the primary Tao environment.
- UNVERIFIED: source or behavior could not be confirmed.

For every decision, record:

- Source repository or document.
- Exact source file.
- Full commit SHA where applicable.
- Relevant section or line reference.
- Original purpose.
- Implementation in the new environment.
- Any deviation and its justification.

Save the report as:

```text
docs/source-fidelity.md
```

Save dependency and upstream version information as:

```text
docs/upstream-sources.md
```

Use commit-specific GitHub links rather than mutable branch links wherever possible.

Preserve attribution, copyright notices, and applicable licenses.

Do not copy entire upstream repositories into the template.

Provide a reproducible script or instructions for retrieving the pinned upstream sources.

## 8. Reproduce the original Lean environment

Use the primary Sendov repository as the baseline.

Configure:

- Elan.
- Lean 4.
- Lake.
- Mathlib.
- VS Code.
- Official Lean 4 VS Code extension.
- Git.
- Codex.

Pin the baseline Lean version to the upstream `lean-toolchain` file.

Pin Mathlib and other dependencies to the versions compatible with the selected upstream commit.

Do not silently substitute the newest Lean release for Tao's pinned version.

Distinguish:

1. Upstream-compatible baseline.
2. Latest available stable versions.
3. Optional tested modernization path.

Only update dependencies when technically necessary or explicitly authorized.

Use Mathlib's precompiled cache when supported:

```powershell
lake exe cache get
```

Avoid building Mathlib entirely from source unless necessary.

Verify:

```powershell
elan --version
lean --version
lake --version
```

Inspect resource constraints and follow Tao's staged-build approach when needed.

Do not change the global default Lean toolchain unnecessarily.

## 9. Create the reusable research repository

Create a clean repository named:

```text
lean-research-template
```

Use Tao's actual Sendov architecture as the starting point.

The following is an intended structure, not a requirement to override upstream conventions:

```text
lean-research-template/
├── AGENTS.md
├── README.md
├── LICENSE
├── lean-toolchain
├── lakefile.toml
├── lake-manifest.json
├── Challenge.lean
├── Solution.lean
├── Research.lean
├── Research/
│   ├── Definitions.lean
│   ├── Lemmas.lean
│   └── Main.lean
├── docs/
│   ├── getting-started.md
│   ├── design.md
│   ├── making-of.md
│   ├── proof.md
│   ├── plan-initial.md
│   ├── source-fidelity.md
│   ├── upstream-sources.md
│   └── verification-report.md
├── scripts/
│   ├── audit.sh
│   └── verify.sh
├── references/
├── comparator.json
├── formalization.yaml
└── .github/
    └── workflows/
```

Adapt this structure after inspecting upstream.

Do not include Sendov-specific mathematics in the reusable template.

Do not include empty infrastructure solely for cosmetic completeness.

Use the upstream license for copied or adapted source code as required, and document applicable licensing.

## 10. Mathematical trust policy

Reproduce the trust policy from Tao's current Sendov repository.

For the verified mathematical development:

- No `sorry`.
- No `admit`.
- No project-defined axioms.
- No `native_decide`.
- No unsafe proof mechanisms.
- No floating-point arithmetic in formal statements or proofs.
- No unverified external computation.
- No silent resource-limit increases.
- No hidden assumptions.
- No weakening of theorem statements.
- No strengthening of hypotheses to make proofs easier.
- No misleading claims of mathematical completion.

If upstream uses deliberately unproved declarations in Challenge.lean, preserve this convention only in an explicitly isolated and audited challenge target.

The verified solution must never depend on those unproved declarations.

Do not import Challenge.lean into the verified solution's dependency graph in a way that introduces unproved assumptions.

For completed theorems, check axiom dependencies against the permitted foundational axioms documented upstream.

Use:

```lean
#print axioms theorem_name
```

For the Sendov-style baseline, verify whether the allowed foundational axioms are:

- propext
- Classical.choice
- Quot.sound

Reject unexpected axiom dependencies.

Inspect the current upstream trust policy before finalizing this list.

Resource overrides such as `maxHeartbeats` and `maxRecDepth` must be localized, justified, and documented.

The trust policy must be enforced by executable verification, not merely described in documentation.

## 11. Independent theorem specification

Reproduce the Challenge/Solution separation faithfully.

Challenge.lean must contain the mathematical statement of record.

For the strict baseline:

- Keep theorem statements short and independently reviewable.
- Prefer standard Mathlib definitions.
- Avoid importing project implementation modules.
- Avoid custom definitions when standard definitions suffice.
- Require human review of the theorem's mathematical meaning.

Where custom definitions are unavoidable, make them part of an independently reviewable specification and document the deviation.

Solution.lean must expose the actual verified results.

Configure the upstream Comparator mechanism using its current official documentation.

Verify:

- Statement equivalence.
- Correct mathematical types.
- Hypothesis preservation.
- Quantifier preservation.
- Dependency restrictions.
- Absence of unauthorized axioms.
- Independence of challenge placeholders.

Do not invent a weaker replacement for Comparator.

If Comparator cannot run locally, document the blocker and distinguish local verification from unexecuted external verification.

Once I approve a theorem statement, treat it as immutable unless I explicitly authorize a change.

## 12. Semantic mathematical verification

A successful Lean build is necessary but not sufficient.

The formal statement must represent the intended mathematical proposition.

For every research theorem:

1. Identify the informal mathematical claim.
2. Identify all assumptions and definitions.
3. Compare the informal claim with the formal Lean statement.
4. Check quantifier order and domain restrictions.
5. Investigate boundary cases.
6. Investigate degenerate cases.
7. Search for counterexamples to proposed lemmas.
8. Verify that definitions are not vacuous or artificially restrictive.
9. Check that the conclusion has not been weakened.
10. Obtain human approval for consequential mathematical decisions.

Use numerical experimentation only as exploratory evidence, never as a substitute for proof.

Keep a record of mathematical ambiguities and unresolved questions.

## 13. Computational certificates

When external computation is necessary:

- Prefer exact integer or rational arithmetic.
- Generate explicit certificates.
- Verify every certificate independently inside Lean.
- Keep external generators outside the mathematical trusted base.
- Document the relationship between generators, certificates, and Lean proofs.

When appropriate, implement mutation tests following Tao's actual upstream methodology.

A deliberately corrupted certificate must fail verification.

Do not introduce certificate infrastructure into projects that do not need it.

## 14. Human-supervised research workflow

Reproduce the collaborative workflow documented in Tao's getting-started, making-of, and design records.

The human researcher determines mathematical objectives and approves important mathematical decisions.

Codex assists with:

- Mathematical analysis.
- Literature and Mathlib searches.
- Formalization planning.
- Definition selection.
- Lemma decomposition.
- Lean implementation.
- Compilation diagnostics.
- Proof repair.
- Verification.
- Documentation.

For each research task:

1. Read the existing design record.
2. Understand the problem and informal argument.
3. Check mathematical validity before implementation.
4. Identify missing lemmas.
5. Search existing Mathlib results.
6. Propose a staged implementation plan.
7. Record assumptions and unresolved questions.
8. Request approval for major mathematical choices.
9. Implement one manageable stage at a time.
10. Compile incrementally.
11. Run trust audits.
12. Verify top-level theorems.
13. Update the design record.
14. Create a meaningful local Git checkpoint after verified milestones.

Do not request approval for every routine Lean edit.

Do request approval for changes to mathematical specifications, trust assumptions, research objectives, dependencies, or approved definitions.

If an approach fails, investigate and document why.

Never conceal incomplete work.

## 15. Persistent research memory

Use docs/design.md as the main persistent research record.

It must survive context compaction, model changes, and new Codex sessions.

Maintain:

- Current research objectives.
- Mathematical status table.
- Approved theorem statements.
- Approved definitions.
- Informal proof strategies.
- Formalization progress.
- Important architectural decisions.
- Mathematical dependency relationships.
- Failed attempts.
- Counterexamples.
- Lean-specific pitfalls.
- Performance measurements.
- Resource constraints.
- Verification results.
- Outstanding questions.
- Next research milestone.

Keep this document concise, factual, and current.

Store staged implementation plans in:

```text
docs/plan-*.md
```

Store the informal mathematical argument in a separate proof document.

Store a curated record of significant research interactions and decisions in docs/making-of.md.

Do not fabricate historical research interactions.

At the beginning of every Codex session, read the relevant persistent research documents.

At the end of every significant stage, update them.

## 16. Codex-specific configuration

Create a concise and effective AGENTS.md.

It must define:

- Source hierarchy.
- Research workflow.
- Mathematical trust policy.
- Allowed and forbidden proof practices.
- Human approval boundaries.
- Verification commands.
- Persistent research memory protocol.
- Git checkpoint conventions.
- Definition of a completed mathematical task.

Use AGENTS.md as the persistent Codex equivalent of applicable agent instructions.

Do not assume Tao used AGENTS.md or any other Codex-specific feature.

If upstream contains CLAUDE.md, Claude skills, or Claude-specific instructions, inspect them and translate their relevant functionality to Codex only where necessary.

Keep detailed methodology in dedicated documentation rather than duplicating it in AGENTS.md.

Consult current official Codex documentation before configuring:

- Project-level instructions.
- Skills.
- MCP integrations.
- Sandbox permissions.
- Network access.
- Approval policies.
- Project-level configuration.

Do not install unnecessary third-party MCP servers or skills.

Do not create autonomous research loops, multi-agent frameworks, or uncontrolled background processes.

Any additional agent tooling must be optional, justified, and classified as an adaptation.

## 17. LeanBlueprint research profile

Use Tao's PFR repository as the authoritative reference for large-scale mathematical projects.

Prepare a separate optional Blueprint profile supporting:

- LaTeX mathematical exposition.
- Informal theorem statements.
- Informal proofs.
- Lean declaration references.
- Theorem dependency graphs.
- Formalization status.
- Blueprint PDF generation.
- Blueprint website generation.
- CI integration.

Inspect the actual PFR configuration and current LeanBlueprint documentation.

Do not invent LaTeX macros or dependency-checking commands.

Do not make Blueprint a mandatory dependency of the minimal Sendov-style baseline.

Ensure the minimal baseline remains operational independently.

Document how to enable the Blueprint profile when a research project becomes sufficiently large.

## 18. Palomar and independent verification

Inspect the current official Palomar documentation and the integration used by Tao's repositories.

Determine whether the upstream repository supports:

- Comparator.
- formalization.yaml.
- Independent verification.
- External registry submission.
- Provenance metadata.
- Published theorem verification.

Reproduce the local configuration necessary for an eventual compatible submission.

Do not claim Palomar acceptance or external certification without actual evidence.

Do not submit or publish research to Palomar without my authorization.

## 19. Verification and acceptance tests

Create a small but nontrivial mathematical example using Mathlib.

It must exercise the complete research workflow:

- Informal mathematical statement.
- Independent Challenge declaration.
- Approved specification.
- Lemma decomposition.
- Formal solution.
- Axiom inspection.
- Comparator verification.
- Audit script.
- Research documentation.

Run the appropriate upstream-compatible commands, including where applicable:

```bash
lake exe cache get
lake build
bash scripts/audit.sh
```

On Windows, use the actual Git for Windows Bash executable for shell scripts rather than an ambiguous `bash` command, as required by the final addendum.

Run negative acceptance tests in a disposable copy or temporary worktree.

Verify rejection of:

- Unauthorized `sorry`.
- Unauthorized `admit`.
- A project-defined axiom.
- Forbidden proof shortcuts.
- Unexpected axiom dependencies.
- A weakened theorem statement.
- Unauthorized changes to an approved challenge.
- Corrupted computational certificates, if applicable.

Ensure negative test fixtures are not included in the verified development.

Distinguish actual kernel verification, static audit checks, Comparator results, and semantic human review.

Audit scripts alone must not be presented as a complete guarantee of soundness.

Record every test result as:

- PASS
- FAIL
- BLOCKED
- NOT APPLICABLE

Include actual commands, exit statuses, and relevant diagnostics.

Never fabricate successful execution.

## 20. Continuous integration

Inspect Tao's actual GitHub Actions workflows.

Create a compatible workflow for:

- Lean toolchain installation.
- Pinned dependencies.
- Mathlib cache retrieval.
- Lean compilation.
- Trust-policy audits.
- Theorem verification.
- Comparator, where supported.
- Blueprint generation, if enabled.

Use least-privilege workflow permissions.

Do not expose credentials or repository secrets to untrusted workflow code.

Distinguish locally inspected CI configuration from remotely executed CI results.

## 21. Local Git repository and optional GitHub publication

Initialize the final template as a local Git repository if it is not already one.

Create a suitable .gitignore.

Exclude:

- Credentials.
- Tokens.
- Local secrets.
- Build artifacts.
- Mathlib caches.
- Nested reference repositories.
- Temporary verification fixtures.
- Machine-specific files.

Create meaningful local commits after verified milestones.

Do not modify my global Git identity without permission.

If Git identity is missing, ask me for the preferred commit name and email or offer a repository-local configuration.

When the template is operational, ask whether I want:

- Local repository only.
- Private GitHub repository.
- Public GitHub template repository.

Default to local-only until I explicitly authorize publication.

If I choose a private GitHub repository, verify authentication and offer the following command after confirming the repository name:

```powershell
gh repo create lean-research-template --private --source=. --remote=origin --push
```

If I explicitly choose public publication, verify all source code, documentation, licenses, secrets, and repository visibility before using the appropriate public repository creation command.

Never push to Terence Tao's upstream repositories.

Never overwrite an existing remote repository.

## 22. Required final deliverables

Produce:

1. Operational Lean research workspace.
2. Unmodified upstream reference repositories.
3. Reusable research template.
4. Pinned Lean and Mathlib configuration.
5. Persistent AGENTS.md.
6. Mathematical trust-policy enforcement.
7. Independent Challenge/Solution architecture.
8. Comparator integration or documented blocker.
9. Research memory and staged planning system.
10. Optional LeanBlueprint profile.
11. Palomar-compatible configuration where applicable.
12. Local verification scripts.
13. GitHub Actions configuration.
14. Source-fidelity report.
15. Actual verification report.
16. Local Git history.
17. Instructions for creating new mathematical research projects.
18. Instructions for resuming research in a fresh Codex session.

## 23. Definition of done

Do not declare completion merely because files have been created.

The minimal research environment is complete only when:

- The authoritative upstream repositories have been acquired and pinned.
- The selected architecture has been traced to its sources.
- Lean and Mathlib are operational.
- The example mathematical development compiles.
- The trust audit passes.
- The expected foundational axiom dependencies have been verified.
- Challenge/Solution isolation has been checked.
- Required negative tests reject forbidden mechanisms.
- All unexecuted external checks are explicitly identified.
- The persistent research documentation is complete.
- No credentials or secrets are present in the repository.

Provide a final Turkish summary containing:

- What was installed.
- What was cloned.
- Exact upstream commit hashes.
- Lean and Mathlib versions.
- Final repository structure.
- Which components exactly reproduce Tao's methodology.
- Which components are Codex adaptations.
- Verification results.
- Remaining limitations.
- How to start my first research project.

## 24. Begin execution

Begin after reading the entire prompt, including the addenda below.

First inspect the environment, acquire the authoritative repositories from GitHub, and examine Tao's current original documentation.

Then implement the environment and verify it.

Do not stop after producing a plan.

Proceed autonomously with safe, reversible local operations.

Interrupt only when authentication, required permissions, irreversible actions, publication, or consequential mathematical decisions require my participation.

The ultimate goal is a reliable research environment that follows Terence Tao's actual mathematical formalization methodology as closely as possible, not merely a Lean project inspired by his work.

---

# Windows Native Environment Requirements

My operating system is Windows. Use the existing native Windows environment.

- Do not install WSL, Ubuntu, Docker, or virtual machines.
- Use PowerShell as the primary terminal.
- Detect and reuse all existing installations.
- Install only missing, strictly necessary dependencies.
- Prefer official Windows installers or winget when installation is required.
- Use Git Bash for upstream Bash scripts when necessary.
- Preserve Terence Tao's original repository architecture, scripts, mathematical trust policy, and research methodology.
- Make only the minimum platform-specific adaptations required for Windows compatibility.
- Use the existing Codex installation and workspace.
- Handle GitHub authentication only when necessary through the official secure login flow.
- Clone public repositories without requiring authentication.
- Do not install optional tools unless they are actually needed.
- If a component cannot run natively on Windows, investigate alternatives before requesting additional infrastructure.
- Minimize manual intervention and unnecessary installations.

These Windows requirements override any conflicting platform instructions in the master prompt.

Execute all remaining master prompt requirements.

---

# Theory Independence and Original Mathematical Research

My research concerns a different mathematical theory from Terence Tao's Sendov, PFR, and Analysis projects.

Use these repositories exclusively as references for research methodology, formalization architecture, verification infrastructure, and human–AI collaboration.

Do not import their problem-specific mathematical assumptions, definitions, lemmas, or theorems unless independently relevant to my research.

The resulting environment must support original mathematical theories, including theories not currently formalized in Mathlib.

Support:

- Original mathematical definitions.
- Custom mathematical structures.
- Explicit foundational assumptions.
- Axiomatic theory development.
- Conjecture formulation and investigation.
- Counterexample discovery.
- Independent lemma development.
- Theorem dependency tracking.
- Consistency and non-vacuity investigations.
- Formal verification of new mathematical results.

Represent legitimate theory-specific assumptions explicitly through Lean structures, typeclasses, or theorem hypotheses wherever appropriate.

Never introduce unproved axioms merely to bypass proof obligations.

Distinguish definitions, assumptions, conjectures, experimentally supported observations, and formally verified theorems.

Do not impose Sendov-specific mathematical conventions on my theory.

Preserve Terence Tao's research discipline and verification standards while allowing complete freedom in the mathematical subject matter.

---
# FINAL REVIEW ADDENDUM — Source Fidelity, Windows Compatibility, and Mathematical Integrity

This addendum takes precedence over conflicting requirements in the preceding master prompt.

Preserve all previously specified functionality and deliverables. Do not remove existing requirements except where a platform-specific execution requirement must be adapted for native Windows.

## 1. Native Windows execution

My operating system is Windows.

Use my existing native Windows environment.

- Do not install WSL, Ubuntu, Docker, virtual machines, or additional operating systems.
- Use PowerShell as the primary terminal.
- Reuse existing installations.
- Install only strictly necessary missing dependencies.
- Use Git Bash for upstream shell scripts where required.
- Detect the actual Git for Windows Bash executable rather than accidentally invoking WSL through an ambiguous `bash` command.
- Preserve upstream shell scripts wherever practical.
- Use repository-local `.gitattributes` rules to preserve LF line endings for shell scripts.
- Preserve Git executable-bit metadata where required.
- Check Windows path handling and quoting.
- Keep all project-specific configuration local to the repository wherever possible.
- Do not change global Git, Windows, PowerShell, or Codex security configuration without authorization.

Do not create unnecessary manual work for me.

## 2. Current authoritative sources

Continue to use Terence Tao's Sendov repository as the primary methodological authority:

https://github.com/teorth/sendov

Preserve the previously specified PFR and Analysis references.

Additionally inspect:

- https://github.com/leanprover/comparator
- https://palomar-registry.org/how-to-submit
- https://github.com/PalomarRegistry/PalomarPolicy

Discover the official Palomar starter repository through the current Palomar documentation.

Use that starter repository as a secondary technical reference, not as a replacement for Tao's architecture.

Resolve and record exact upstream Git commits.

Distinguish:

- Tao's original methodology.
- Current independent verification requirements.
- Codex-specific adaptations.
- Windows-specific adaptations.
- Optional engineering improvements.

If contemporary requirements differ from the historical Sendov implementation, document the difference explicitly.

Do not silently rewrite historical Tao conventions.

## 3. Secure Comparator execution

Inspect the selected Comparator version and its official security requirements.

Do not assume that secure Comparator execution is supported natively on Windows.

If the selected Comparator requires Linux-only sandboxing:

- Preserve the complete Comparator configuration.
- Keep the native Windows Lean development environment operational.
- Execute all supported local Lean and audit checks.
- Prepare an official-compatible Linux GitHub Actions verification workflow.
- Use an isolated, clean verification environment.
- Request authorization before publishing a repository or transferring source code to a remote verification environment.
- Run the remote verification only after authorization.

Do not disable Comparator's sandbox to force Windows compatibility.

Do not use insecure no-sandbox options as substitutes for independent verification.

Do not claim that Git Bash provides Linux sandbox isolation.

Distinguish:

- Local Lean kernel verification.
- Local axiom dependency verification.
- Local static audit.
- Independent Comparator verification.
- External kernel verification.
- Semantic human review.

If secure Comparator execution is unavailable, record it as BLOCKED or PENDING, not PASS.

The native Windows research environment may still be usable for mathematical research, but must not be described as fully independently verified until the relevant checks succeed.

## 4. Harden the upstream audit mechanism

Start with Terence Tao's actual audit implementation.

Preserve its original purpose and trust policy.

Where necessary, strengthen the implementation without weakening the original requirements.

Explicitly check for:

- Unauthorized `sorry`.
- Unauthorized `admit`.
- `sorryAx`.
- Project-defined axioms.
- `native_decide`.
- `unsafe` declarations.
- `partial def` where prohibited by the upstream policy.
- Floating-point types or arithmetic in formal statements and proofs under the strict baseline policy.
- Unauthorized trusted computation mechanisms.
- Unexpected axiom dependencies.
- Unauthorized Challenge placeholders.
- Unexpected dependencies from verified modules to unproved Challenge declarations.

Include all relevant tracked Lean source files in the audit scope.

Use source-level checks together with Lean-based checks.

Do not treat regular-expression scanning as a complete soundness guarantee.

Verification scripts must fail closed.

In particular:

- A failed Lean command must fail the corresponding verification check.
- Missing verification scripts must not produce a PASS result.
- Missing theorem declarations must fail verification.
- Missing or empty axiom inspection output must fail verification.
- Unexpected axioms must fail verification.
- Failed file reads must not be treated as clean audit results.
- Unsupported verification operations must be explicitly reported.
- Ensure PowerShell and Bash exit codes are propagated correctly.
- Do not suppress failures through shell pipelines or unchecked subprocesses.

Check actual axiom dependencies against the explicit permitted axiom set.

The default allowed set, subject to current upstream confirmation, is:

- `propext`
- `Classical.choice`
- `Quot.sound`

Require that actual dependencies are a subset of the allowed set.

Do not require every theorem to use all three axioms.

Add negative tests demonstrating that the audit rejects both mathematical trust violations and verification infrastructure failures.

## 5. Protect the mathematical specification and verification policy

Once approved by the human researcher, treat the following as protected research artifacts:

- Challenge declarations.
- Mathematical definitions used by the Challenge.
- Theory-specific assumptions.
- Comparator configuration.
- Compared theorem lists.
- Permitted axiom lists.
- Audit policy.
- Verification scripts.
- Negative acceptance tests.
- Dependency pins.
- Relevant build configuration.

Record approved versions using Git commits and appropriate file hashes.

Before declaring a research milestone verified:

- Compare protected artifacts with their approved versions.
- Detect unexpected modifications.
- Report all changes affecting mathematical meaning or verification integrity.
- Stop and request approval for consequential changes.

Do not modify the theorem, its assumptions, its definitions, the audit rules, the verification scripts, or the permitted axiom list merely to obtain successful verification.

Do not remove failing tests.

Do not exclude failing mathematical modules from the build.

Do not silently omit difficult theorems from Comparator.

Do not treat Git or file hashes as an independent security boundary when the agent can modify both the files and their recorded hashes.

Use approved commits or independently retained reference values to support human review.

## 6. Support original mathematical theories

My research is not Sendov's conjecture, PFR, or Tao's Analysis I formalization.

Use those projects as methodological and architectural references only.

Do not import their problem-specific mathematical content unless independently relevant.

Support original mathematical theories with:

- New mathematical definitions.
- Custom structures.
- Typeclasses.
- Explicit mathematical assumptions.
- New abstract systems.
- Conjectures.
- Conditional theorems.
- Counterexamples.
- Consistency and non-vacuity investigations.
- Independent theorem development.

Distinguish legitimate mathematical assumptions from artificial proof shortcuts.

Represent theory-specific assumptions through explicit theorem hypotheses, structures, typeclasses, or other mathematically appropriate constructions.

Do not introduce global unproved Lean axioms merely to establish desired conclusions.

Do not prohibit legitimate abstract mathematics merely because it is not already available in Mathlib.

For custom mathematical definitions used in Challenge declarations:

- Keep their meanings precise and human-auditable.
- Keep the trusted specification small.
- Document every substantive definition.
- Ensure definitions cannot be silently changed by the Solution implementation.
- Follow Comparator's requirements for declaration names, types, definition values, and dependency comparison.
- Follow Palomar's current Challenge import restrictions when Palomar compatibility is intended.
- Where necessary, maintain reviewed specification definitions directly within the Challenge and corresponding independent Solution declarations.
- If an alternative local specification structure is useful but not Palomar-compatible, report the distinction explicitly.

Never weaken a definition merely to make a theorem easier to prove.

Where feasible, investigate concrete models, examples, non-examples, boundary cases, and non-vacuity of assumptions.

Do not claim absolute consistency of an axiomatic theory without an appropriate mathematical justification.

## 7. Research-in-progress versus verified results

Distinguish:

- Definitions.
- Explicit assumptions.
- Conjectures.
- Informal arguments.
- Exploratory computations.
- Incomplete formalization.
- Kernel-verified theorems.
- Independently verified theorems.
- Human-reviewed mathematical claims.

Research may legitimately contain unresolved questions and incomplete arguments.

Do not force unfinished research to appear complete.

Keep incomplete material isolated from verified results and production verification targets.

Do not allow unproved conjectures to become hidden dependencies of verified theorems.

Do not confuse a conditional theorem with an unconditional mathematical result.

Record precisely what has been established and under which assumptions.

## 8. Current Palomar compatibility

Inspect the latest official Palomar submission policy at implementation time.

Where compatible with the selected Lean toolchain and the primary Tao architecture, prepare the project for current Palomar requirements.

Verify:

- Supported Lean toolchain.
- Exact compatibility between the pinned Lean and Mathlib revisions.
- Exactly one project Lake configuration.
- Committed dependency manifest.
- Current Lean module-system requirements.
- Correct module visibility and public imports.
- Current source-file size and line-count limits.
- Challenge size and import restrictions.
- Comparator configuration schema.
- Compared declaration names.
- Permitted foundational axioms.
- Structured formalization metadata.
- Authorship and provenance.
- License requirements.
- Independent kernel verification requirements.

Do not hard-code registry requirements without checking their current official documentation.

Distinguish historical Sendov compatibility from current Palomar submission eligibility.

Do not represent the example acceptance-test theorem as an original research contribution.

Do not claim that mathematical correctness alone guarantees Palomar acceptance.

Do not require public publication of my original research.

A private repository or local-only repository is acceptable for development.

If eventual Palomar submission requires a public GitHub snapshot, explain this requirement and obtain my explicit authorization before any publication.

Do not submit my research automatically.

## 9. Secure GitHub authentication

Reuse my existing Git and GitHub authentication when available.

Public repository cloning must not require GitHub authentication.

Do not install GitHub CLI solely for public cloning if ordinary Git is already available and sufficient.

When an authorized operation requires authentication, use the official GitHub browser or device authentication flow.

For example:

```powershell
gh auth login --hostname github.com --git-protocol https --web
```

Verify authentication using:

```powershell
gh auth status --hostname github.com
```

Do not request passwords, personal access tokens, recovery codes, or two-factor authentication secrets in the conversation.

Never print stored tokens.

Never run token-display commands merely to test authentication.

Verify that credentials are stored in a secure operating-system credential store.

Do not use `--insecure-storage`.

If GitHub CLI falls back to plaintext credential storage, stop further authenticated operations, inform me, and request authorization for secure remediation.

Do not automatically revoke or delete existing credentials.

Preserve existing Git credential-helper settings unless changes are necessary and authorized.

Do not publish, push, fork, submit, or remotely transfer my research without explicit authorization.

## 10. Reproducible implementation and acceptance

Preserve the original acceptance tests and deliverables.

Additionally verify:

- Native Windows execution.
- Correct Bash executable selection.
- Shell-script line endings.
- Correct exit-code propagation.
- Fail-closed audit behavior.
- Detection of unexpected axiom dependencies.
- Protection of approved mathematical specifications.
- Detection of unauthorized verification-policy changes.
- Support for original mathematical definitions.
- Isolation of incomplete research.
- Accurate distinction between local and independent verification.
- Current registry compatibility or explicitly documented limitations.

Keep optional components such as LeanBlueprint and computational certificate generators available without requiring their installation when they are not needed.

The acceptance-test example may be selected autonomously because it is only an infrastructure test. Clearly distinguish it from my actual research.

Do not ask me to approve routine technical choices unnecessarily.

Do not claim that the research environment is fully verified when an independent verification stage remains blocked.

Report separate completion statuses for:

1. Native Windows research environment.
2. Lean and Mathlib functionality.
3. Local mathematical trust checks.
4. Independent Comparator verification.
5. External kernel verification.
6. Optional LeanBlueprint profile.
7. Palomar submission compatibility.
8. GitHub publication.

## 11. Preserve the original methodology

The objective remains faithful reproduction of Terence Tao's actual research methodology.

Do not replace it with a generic AI development framework.

Do not add unnecessary orchestration systems, agent frameworks, mandatory external services, or unrelated infrastructure.

Keep the human researcher responsible for mathematical objectives, important definitions, assumptions, and interpretation of results.

Keep Codex responsible for assisting with mathematical analysis, formalization, compilation, verification, and research documentation.

Retain every compatible requirement and deliverable from the original master prompt.

Apply this addendum only to resolve verified technical limitations, security gaps, mathematical generality requirements, and current upstream compatibility issues.

Proceed with actual implementation using the minimum necessary native Windows infrastructure.
