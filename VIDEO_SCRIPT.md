# Video Presentation Script: S&AI Open-Source Project Walkthrough
**Target Duration:** ~13 – 14 Minutes (Strictly Under 15 Minutes)  
**Presenter:** Anshul Gawande  
**Enrollment Number:** E26B07F0737  
**Batch / Lab:** Hopper / Compiler  
**GitHub Account:** `anshulgawande7-dev`  
**Assigned Repository:** `S-AI-Projects/powershell`  

---

## 🎬 Pre-Recording Checklist & Setup
1. **Camera / Screen Setup:**
   - Make sure your webcam is positioned so your face is clearly visible at the start (a small picture-in-picture webcam in the corner for the rest is recommended).
   - Use your own live voice (no AI voices or pre-recorded TTS).
2. **Browser Preparation (Tabs open in order):**
   - **Tab 0:** [S&AI PR Status Dashboard](https://sai-pr-status.vercel.app) (showing Anshul Gawande, 10/10 All Submitted).
   - **Tab 1:** [PR #71 Files Changed](https://github.com/S-AI-Projects/powershell/pull/71/files) (Task R09-T001)
   - **Tab 2:** [PR #72 Files Changed](https://github.com/S-AI-Projects/powershell/pull/72/files) (Task R09-T002)
   - **Tab 3:** [PR #73 Files Changed](https://github.com/S-AI-Projects/powershell/pull/73/files) (Task R09-T003)
   - **Tab 4:** [PR #74 Files Changed](https://github.com/S-AI-Projects/powershell/pull/74/files) (Task R09-T004)
   - **Tab 5:** [PR #75 Files Changed](https://github.com/S-AI-Projects/powershell/pull/75/files) (Task R09-T005)
   - **Tab 6:** [PR #76 Files Changed](https://github.com/S-AI-Projects/powershell/pull/76/files) (Task R09-T006)
   - **Tab 7:** [PR #77 Files Changed](https://github.com/S-AI-Projects/powershell/pull/77/files) (Task R09-T007)
   - **Tab 8:** [PR #78 Files Changed](https://github.com/S-AI-Projects/powershell/pull/78/files) (Task R09-T008)
   - **Tab 9:** [PR #79 Files Changed](https://github.com/S-AI-Projects/powershell/pull/79/files) (Task R09-T009)
   - **Tab 10:** [PR #80 Files Changed](https://github.com/S-AI-Projects/powershell/pull/80/files) (Task R09-T010)
3. Ensure your GitHub handle (`anshulgawande7-dev`) is clearly visible at the top-right corner of your browser.

---

## ⏱️ Video Timeline Breakdown
- **0:00 – 0:25 (25s):** Opening & Student Identification
- **0:25 – 1:40 (75s):** Task 1 · R09-T001 (Ledger)
- **1:40 – 2:55 (75s):** Task 2 · R09-T002 (Bob)
- **2:55 – 4:10 (75s):** Task 3 · R09-T003 (Hamming)
- **4:10 – 5:25 (75s):** Task 4 · R09-T004 (Reverse-String)
- **5:25 – 6:40 (75s):** Task 5 · R09-T005 (Rectangles)
- **6:40 – 7:55 (75s):** Task 6 · R09-T006 (Flower-Field)
- **7:55 – 9:10 (75s):** Task 7 · R09-T007 (Perfect-Numbers)
- **9:10 – 10:25 (75s):** Task 8 · R09-T008 (Largest-Series-Product)
- **10:25 – 11:40 (75s):** Task 9 · R09-T009 (Grains)
- **11:40 – 12:55 (75s):** Task 10 · R09-T010 (Square-Root)
- **12:55 – 13:30 (35s):** Conclusion & Status Verification

---

# 🎙️ Spoken Script

### 🟢 [0:00 – 0:25] Opening
**[On Camera: Face clearly visible, screen showing the GitHub organization repository or Dashboard]**  
> "Hello everyone and respected instructors! My name is **Anshul Gawande**, enrollment number **E26B07F0737**, from batch **Hopper**, lab batch **Compiler**.  
> In this video, I will walk you through all ten of my assigned project tasks for the S&AI Open-Source Project on the **S-AI-Projects/powershell** repository, submitted from my authenticated GitHub profile, **anshulgawande7-dev**. Let's go through Tasks 1 to 10 in order."

---

### 🟢 [0:25 – 1:40] Task 1: R09-T001 (Ledger)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T001.** In the `ledger` exercise, canonical test tracking in `tests.toml` had an exclusion for test case `502c4106-0371-4e7c-a7d8-9ce33f16ccb1` without any clear documentation. To a contributor or maintainer, it wasn't clear whether this exclusion was due to a PowerShell language bug or an upstream change."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #71 Files Changed]**  
> "*(Points at `tests.toml` diff)* Here in Pull Request #71, I investigated the canonical data and found that the original case had a defect in upstream problem-specifications: it was titled 'multiple entries on same date', but had two different dates (`2015-01-02` and `2015-01-01`). Upstream fixed this by creating case `9c70709f-cbbd-4b3b-b367-81d7c6101de4` with matching dates.  
> *(Points at `docs/maintenance/ledger.md`)* I documented this exact rationale in `tests.toml` under the `comment` key, and created `docs/maintenance/ledger.md` providing a complete mapping table for all 12 canonical cases.  
> *(Points at `work/R09-T001/check.py`)* To verify this, I built an automated check that executes Pester in an isolated temporary copy. All 12 test cases pass against the reference solution while keeping the learner stub untouched."

---

### 🟢 [1:40 – 2:55] Task 2: R09-T002 (Bob)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T002.** In the `bob` exercise, we needed to verify and document the test generation route from `tests.toml` to `BobResponse.tests.ps1`. In the PowerShell track, there are no Jinja2 templates, so maintainers lacked documentation on how canonical cases map to Pester tests and whether test generation was reproducible."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #72 Files Changed]**  
> "*(Points at `docs/maintenance/bob.md`)* In Pull Request #72, I authored `docs/maintenance/bob.md`, documenting the exact synchronization command using `configlet sync --tests -e bob`, detailing the input files, and creating a case-to-output mapping focusing on the anchor cases: the `Describe 'Test Get-BobResponse'` block, `asking a question`, and `shouting`.  
> *(Points at `tools/course_checks/r09-t002.py`)* I then implemented a reusable checker in `tools/course_checks/r09-t002.py`. It generates tests across two independent temporary copies to guarantee deterministic output without case dropping.  
> It also runs Pester in isolation, confirming all 26 test cases pass against the example solution."

---

### 🟢 [2:55 – 4:10] Task 3: R09-T003 (Hamming)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T003.** For the `hamming` exercise, the task was to perform a mutation-driven regression analysis. When learners implement Hamming distance, they often make mistaken comparison assumptions, and we needed to identify the exact minimal test case that catches such an error and provide pedagogical hints."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #73 Files Changed]**  
> "*(Points at `docs/maintenance/hamming.md`)* In Pull Request #73, I created a deliberate mutant of `HammingDifference.example.ps1` by inverting the mismatch check—changing `-ne` to `-eq`. This simulates counting identical nucleotides instead of differences.  
> Running the test suite showed that the mutant is immediately rejected by the test `single letter identical strands` for input `'A'` and `'A'`, which expected 0 but received 1.  
> *(Points at `exercises/practice/hamming/.docs/hints.md`)* I added `hints.md` explaining this trap and giving learners a minimal diagnostic input without spoiling the full solution. The automated check `work/R09-T003/check.py` verifies the reference passes all 9 tests and that the mutant fails as intended."

---

### 🟢 [4:10 – 5:25] Task 4: R09-T004 (Reverse-String)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T004.** In `reverse-string`, the reference implementation worked, but it had ambiguous variable names and lacked explanation of an essential invariant: why simply reversing characters breaks on multi-byte Unicode and wide characters."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #74 Files Changed]**  
> "*(Points at `ReverseString.example.ps1` diff)* In Pull Request #74, I scoped a refactoring of `ReverseString.example.ps1`. I renamed `$textElements` to `$elementEnumerator` and `$graphemes` to `$reversedGraphemes` so their roles are immediately obvious.  
> More importantly, I added a clear invariant comment explaining that we must enumerate .NET `StringInfo` text elements rather than raw `char` arrays to preserve grapheme clusters and wide characters.  
> *(Points at `work/R09-T004/check.py`)* I verified this change using `work/R09-T004/check.py`. It confirms that all enabled tests pass and specifically verifies that wide characters like `'子猫'` correctly reverse to `'猫子'`."

---

### 🟢 [5:25 – 6:40] Task 5: R09-T005 (Rectangles)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T005.** In the `rectangles` exercise, the reference implementation counts ASCII rectangles, but its computational complexity and scaling behavior were completely undocumented. Maintainers had no empirical baseline for how the algorithm behaves as diagrams grow."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #75 Files Changed]**  
> "*(Points at `Rectangles.example.ps1` diff)* In Pull Request #75, I analyzed the algorithm into two phases: edge extraction taking $\mathcal{O}(R \cdot C \cdot (R + C))$ and rectangle pairing taking $\mathcal{O}(E_H^2)$, giving an overall upper bound of $\mathcal{O}(R^2 \cdot C^4)$. I added this complexity breakdown directly as a comment in the example file.  
> *(Points at `docs/maintenance/rectangles.md`)* In `docs/maintenance/rectangles.md`, I established an empirical benchmark measuring median execution over 5 runs across small (2x2: 0.20 ms), medium (5x5: 0.41 ms), and large (8x13: 2.50 ms) inputs, isolating algorithm work from PowerShell startup time.  
> The automated check `work/R09-T005/check.py` asserts all 14 tests pass and records these benchmark metrics."

---

### 🟢 [6:40 – 7:55] Task 6: R09-T006 (Flower-Field)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T006.** In `flower-field` (similar to Minesweeper), learners were only exposed to one way of solving the board. The exercise lacked guidance on how different algorithmic representations affect performance on sparse versus dense boards."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #76 Files Changed]**  
> "*(Points at `hints.md`)* In Pull Request #76, I created `exercises/practice/flower-field/.docs/hints.md` presenting an approach comparison: Approach 1, the reference 'Gathering' method which scans 8 neighbors for every blank space; and Approach 2, a 'Scattering' method using an auxiliary 2D integer accumulator grid that only updates neighbors when encountering a flower.  
> I provided trade-off analysis and a step-by-step worked example for the input `@(' * * ')`.  
> *(Points at `work/R09-T006/check.py` and `alternative.ps1`)* In `work/R09-T006/`, I implemented the complete alternative scatter-grid script, and `check.py` proves that both approaches pass all 15 test cases identically."

---

### 🟢 [7:55 – 9:10] Task 7: R09-T007 (Perfect-Numbers)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T007.** In `perfect-numbers`, learners frequently stumble upon a subtle PowerShell pitfall with the range operator `..`. When trying to generate divisors for the boundary case $N=1$, PowerShell generates a descending range, causing unexpected errors."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #77 Files Changed]**  
> "*(Points at `hints.md`)* In Pull Request #77, I wrote `exercises/practice/perfect-numbers/.docs/hints.md` explaining this exact pitfall. In PowerShell, `1..($n - 1)` for $n=1$ evaluates to `1..0`, which produces an array `[1, 0]`. Checking `1 % 0` immediately triggers a `DivideByZeroException`.  
> I included Micro-Example 1 showing this pitfall producing `'1,0'`, and Micro-Example 2 showing the safe approach used in the reference: a `for ($i = 1; $i -lt $Number; $i++)` loop where `$i -lt 1` is immediately false, keeping sum at 0 and returning `'deficient'`.  
> *(Points at `work/R09-T007/check.py`)* My check script programmatically asserts both micro-example outputs and validates that all 14 tests pass."

---

### 🟢 [9:10 – 10:25] Task 8: R09-T008 (Largest-Series-Product)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T008.** In `largest-series-product`, exercise maintenance depends on `.meta/config.json`. If declared file paths are incorrect or attempt path traversal outside the exercise root, tooling and CI fail. We needed a robust validator and clear file mapping."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #78 Files Changed]**  
> "*(Points at `docs/maintenance/largest-series-product.md`)* In Pull Request #78, I created `docs/maintenance/largest-series-product.md`, detailing the exact file-role map (`files.solution`, `files.test`, `files.example`) and explaining how the track test runner discovers files.  
> *(Points at `tools/course_checks/r09-t008.py`)* I implemented `tools/course_checks/r09-t008.py`, which validates the real configuration, prevents parent traversal (`..`), and deliberately tests 3 synthetic invalid fixtures: missing example, missing test, and path traversal, proving all three are rejected.  
> Finally, `work/R09-T008/check.py` verifies all 13 tests pass in an isolated temporary environment."

---

### 🟢 [10:25 – 11:40] Task 9: R09-T009 (Grains)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T009.** For `grains`, maintainers needed a focused test runner that can test the reference implementation in an isolated temporary copy without modifying or solving the learner's starter stub in the repository working tree."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #79 Files Changed]**  
> "*(Points at `tools/course_checks/r09-t009.py`)* In Pull Request #79, I built an isolated runner in `tools/course_checks/r09-t009.py`. It computes the SHA-256 hash of `Grains.ps1` before and after execution to mathematically prove learner stub immutability.  
> It validates three execution modes:  
> 1. Mode A: Genuine reference passes all 11 tests.  
> 2. Mode B: A deliberately failing reference correctly propagates failure.  
> 3. Mode C: An empty test selection correctly triggers zero-test detection.  
> *(Points at `docs/maintenance/grains.md`)* I documented the architecture and commands in `docs/maintenance/grains.md`, and `work/R09-T009/check.py` confirms clean temporary cleanup and hash preservation."

---

### 🟢 [11:40 – 12:55] Task 10: R09-T010 (Square-Root)
**[Part 1: Explain the task (~20s)]**  
> "**Task ID: R09-T010.** In `square-root`, learners often overcomplicate their solutions by trying to handle floating-point outputs or negative inputs. The repository lacked guidance separating specified requirements from inputs that fall outside the exercise contract."

**[Part 2: Show your change (~55s) · Switch to Tab: PR #80 Files Changed]**  
> "*(Points at `exercises/practice/square-root/.docs/hints.md`)* In Pull Request #80, I added `hints.md` featuring a clear Decision Table. It specifies that inputs are guaranteed to be natural numbers with whole integer square roots (`root of 1` $\rightarrow$ 1, `root of 4` $\rightarrow$ 2, up to 65025 $\rightarrow$ 255), and explicitly notes that non-perfect squares or negative values are unspecified by the contract, so no extra error throwing is needed.  
> I also provided a walkthrough of the binary digit-by-digit shift algorithm used in the reference.  
> *(Points at `work/R09-T010/check.py`)* `work/R09-T010/check.py` asserts all 6 test cases pass and validates the contract boundaries."

---

### 🟢 [12:55 – 13:30] Conclusion & Dashboard Check
**[On Camera & Screen: Switch to Tab 0: `https://sai-pr-status.vercel.app` showing your row]**  
> "To conclude, all 10 tasks have been:  
> 1. Developed on unique branches matching `student/e26b07f0737/<Task ID>`.  
> 2. Verified with automated Pester test harnesses.  
> 3. Submitted as 10 independent Pull Requests (PRs #71 to #80) against `S-AI-Projects/powershell:main` using the mandatory PR format.  
> 4. Commented and linked directly on every issue.  
> As you can see here on the live **S&AI PR Status Dashboard** at `sai-pr-status.vercel.app`, my status is **All submitted (10 of 10)**.  
> Thank you so much for your time and guidance throughout this project!"
