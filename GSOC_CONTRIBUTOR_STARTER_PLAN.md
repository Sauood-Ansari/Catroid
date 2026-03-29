# GSoC Catroid Contributor Starter Plan (Beginner-Friendly)

This guide is for a first-time contributor who wants to build a strong GSoC application by making small, well-scoped contributions in Catroid first.

## 1) What I inspected in this repository

- Project purpose and contribution expectations in `README.md` (TDD, Clean Code, PR review process, JIRA usage). 
- Build setup (`build.gradle`, `settings.gradle`, `catroid/build.gradle`) to understand module layout and Android/Kotlin/Java versions.
- Code quality setup (`catroid/gradle/code_quality_tasks.gradle`, `catroid/config/detekt.yml`) to learn linting/static-analysis expectations.
- Source/test volume and folder structure (`catroid/src/main`, `catroid/src/test`, `catroid/src/androidTest`) to estimate beginner-friendly scope.

## 2) Reality check: What Catroid maintainers clearly expect

From repository docs and configs, your PRs should show:

1. **Test-Driven Development mindset** (add/adjust tests with code changes).
2. **Clean Code discipline** (small diffs, readable naming, low complexity).
3. **Static analysis respect** (Checkstyle/PMD/Detekt are configured and expected).
4. **Issue-driven work** (pick a ticket from their tracker and link it in PR).

## 3) Local setup (copy-paste steps)

> Do these once. If one step fails, stop there and fix before moving on.

1. Install tools:
   - Git
   - Android Studio (latest stable)
   - JDK 17 (recommended for modern Android Gradle plugin workflows)
2. Fork Catroid on GitHub.
3. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/Catroid.git
   cd Catroid
   ```
4. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/Catrobat/Catroid.git
   git fetch upstream
   ```
5. Create your working branch:
   ```bash
   git checkout -b gsoc/<short-topic-name>
   ```
6. Verify Gradle wrapper works:
   ```bash
   ./gradlew -v
   ```
7. Quick quality checks (safe starter checks):
   ```bash
   ./gradlew :catroid:checkstyle :catroid:pmd :catroid:detekt
   ```

## 4) Basic PR ideas (good first merged contributions)

## PR-B1: Add one focused unit test around formula/utility behavior

### Why it helps your proposal
- Shows you can follow Catroid's “start with tests” expectation.
- Low risk, high reviewability.

### Suggested area
- `catroid/src/test/...` with a tiny production-side improvement in `catroid/src/main/...` only if needed.

### Step-by-step
1. Pick one existing utility or formula behavior with weak coverage.
2. Reproduce expected behavior in a failing test first.
3. Run test and confirm it fails.
4. Implement minimal code change.
5. Run test and confirm it passes.
6. Run static checks for touched files.
7. Commit with message like:
   - `test: add coverage for <feature/utility> edge case`

---

## PR-B2: Resolve a small TODO/FIXME with test coverage

### Why it helps your proposal
- Demonstrates initiative in codebase cleanup without big architecture risk.

### Candidate examples from current source
- `ProjectData.java` TODO on nameable interface refactor.
- `WebViewActivity.java` temporary compatibility code comments.
- Stage/cast TODO comments where behavior is unclear and can be clarified with tests/comments.

### Step-by-step
1. Choose **one** TODO only (avoid broad refactors first).
2. Confirm current behavior via existing tests or quick manual run.
3. Add/adjust test to define intended behavior.
4. Implement smallest safe fix.
5. Include a short inline comment if historical context still matters.
6. Run checks and open PR with before/after explanation.

---

## PR-B3: Improve developer docs for first-time setup and checks

### Why it helps your proposal
- Maintainers value contributors who reduce onboarding friction.
- Excellent if your coding confidence is still growing.

### Step-by-step
1. Reproduce setup from scratch on your machine.
2. Note exact pain points (SDK path, emulator setup, missing command clarity).
3. Update README or contributor docs with concise fixes.
4. Verify all listed commands work.
5. Open PR titled like:
   - `docs: clarify first contribution setup and local quality checks`

## 5) Medium PR ideas (strong for GSoC credibility)

## PR-M1: Refactor a high-complexity Kotlin/Java class section + tests

### Why it helps your proposal
- Shows clean-code refactoring ability under existing behavior constraints.

### Where to find opportunities
- Classes flagged by Detekt complexity rules (long methods, nested block depth).

### Step-by-step
1. Select one class/method that is too long or deeply nested.
2. Write characterization tests (protect existing behavior).
3. Extract helper methods with clear names.
4. Keep logic identical; avoid feature changes.
5. Run tests + static analysis and document complexity reduction in PR.

---

## PR-M2: Strengthen Android instrumentation test in `src/androidTest`

### Why it helps your proposal
- Demonstrates you can work with real app flows and not only pure unit tests.

### Step-by-step
1. Choose one user flow that has flaky/missing coverage.
2. Add stable test data fixture in `catroid/src/androidTest/assets` if needed.
3. Implement deterministic test steps and assertions.
4. Run on emulator/device at least twice for stability.
5. Include flakiness-risk mitigation notes in PR.

---

## PR-M3: Quality tooling improvement (checkstyle/pmd/detekt ergonomics)

### Why it helps your proposal
- Improves contributor experience project-wide.

### Step-by-step
1. Pick one practical pain point (report readability, path handling, false positives).
2. Propose minimal config/task adjustment.
3. Validate generated reports before/after.
4. Ensure no drop in rule strictness unless justified.
5. Open PR with measurable impact and migration notes.

## 6) How to choose which PR to do first

Use this priority order:

1. **B1 (test-only or test-first tiny fix)**
2. **B2 (single TODO resolution)**
3. **M1 (small refactor with behavior lock tests)**
4. **M2 or M3** depending on your comfort with Android testing vs Gradle/tooling

## 7) PR execution checklist (for every PR)

1. Sync with upstream:
   ```bash
   git fetch upstream
   git rebase upstream/develop || git rebase upstream/main
   ```
2. Create dedicated branch:
   ```bash
   git checkout -b fix/<ticket-or-topic>
   ```
3. Implement in tiny commits.
4. Run checks:
   ```bash
   ./gradlew :catroid:testDebugUnitTest
   ./gradlew :catroid:checkstyle :catroid:pmd :catroid:detekt
   ```
5. If UI/instrumentation touched, run relevant Android tests.
6. Clean commit history (interactive rebase if needed).
7. Push and open PR with:
   - problem statement
   - linked issue/ticket
   - what changed
   - tests run
   - screenshots/videos only if UI changed

## 8) GSoC proposal template aligned to Catroid culture

Use this structure in your final application.

### A. Title
“Improving Catroid reliability and contributor productivity through test-first quality enhancements”

### B. Motivation (short)
- Why Catroid matters for mobile visual programming learners.
- Why you want to contribute long term.

### C. Community understanding
- Mention you studied their TDD + Clean Code expectations.
- Mention issue tracker and PR review workflow.

### D. Problem statement
- Select 1–2 concrete pain points from merged/prepared PR experience.

### E. Proposed work packages
- **WP1 (Weeks 1–3):** Baseline tests + small reliability fixes.
- **WP2 (Weeks 4–7):** Medium refactor(s) reducing complexity while preserving behavior.
- **WP3 (Weeks 8–10):** Instrumentation/tooling improvements and documentation.
- **WP4 (Weeks 11–12):** Buffer, bug fixes, release hardening.

For each WP include:
- Deliverables
- Acceptance criteria
- Risks + mitigation

### F. Timeline format (example)
- Community bonding: environment setup, architecture walkthrough, finalize milestones.
- Coding phase 1: beginner PRs + first medium PR.
- Coding phase 2: remaining medium PRs + polish.
- Final: documentation, handover, open follow-up tickets.

### G. Prior contributions section
List your merged Catroid PRs in this format:
- PR link
- 2-line summary
- tests/checks run
- reviewer feedback incorporated

### H. Communication plan
- Weekly updates (what done / blockers / next)
- Early draft PRs for fast feedback
- Time-zone overlap details

### I. Contingency plan
- If blocked on architecture-heavy tasks, switch to pre-approved fallback issues.
- Keep at least 15–20% schedule buffer.

## 9) A very simple 30-day pre-GSoC plan

- **Week 1:** Setup + 1 docs/test PR.
- **Week 2:** 1 basic code PR (tiny fix with tests).
- **Week 3:** 1 medium refactor PR (small scope).
- **Week 4:** 1 instrumentation/tooling PR + proposal draft review.

If you do this, your proposal becomes evidence-based instead of hypothetical.

## 10) Beginner mistakes to avoid

1. Huge “mega PR” touching many features.
2. Code changes without tests.
3. Ignoring static analysis warnings.
4. Unclear PR description with no reproduction steps.
5. Long silence after reviewer comments.

---

If you want, your next step can be: pick **one** PR idea from section 4, and I can turn it into an exact “day-by-day + command-by-command” execution plan tailored to your OS (Windows/macOS/Linux).
