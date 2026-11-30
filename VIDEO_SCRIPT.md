# Video Presentation Script: S&AI Open-Source Project Walkthrough
**Target Duration:** ~12 – 14 Minutes (Strictly Under 15 Minutes)  
**Presenter:** Anshul Gawande  
**Enrollment Number:** E26B07F0737  
**Batch / Lab:** Hopper / Compiler  
**GitHub Account:** `anshulgawande7-dev`  
**Assigned Repository:** `S-AI-Projects/powershell`  

---

## 🎬 Quick Setup Checklist Before Recording
1. **Camera & Voice:**
   - Keep your webcam on so your face is clearly visible at the start (a small corner webcam box throughout the recording is ideal).
   - Speak in your own normal, live voice.
2. **Browser Tabs (Open in this exact order):**
   - **Tab 0:** [S&AI PR Status Dashboard](https://sai-pr-status.vercel.app) (shows Anshul Gawande, 10 of 10 All Submitted)
   - **Tab 1:** [PR #71 Files Changed](https://github.com/S-AI-Projects/powershell/pull/71/files) (Task R09-T001 · Ledger)
   - **Tab 2:** [PR #72 Files Changed](https://github.com/S-AI-Projects/powershell/pull/72/files) (Task R09-T002 · Bob)
   - **Tab 3:** [PR #73 Files Changed](https://github.com/S-AI-Projects/powershell/pull/73/files) (Task R09-T003 · Hamming)
   - **Tab 4:** [PR #74 Files Changed](https://github.com/S-AI-Projects/powershell/pull/74/files) (Task R09-T004 · Reverse-String)
   - **Tab 5:** [PR #75 Files Changed](https://github.com/S-AI-Projects/powershell/pull/75/files) (Task R09-T005 · Rectangles)
   - **Tab 6:** [PR #76 Files Changed](https://github.com/S-AI-Projects/powershell/pull/76/files) (Task R09-T006 · Flower-Field)
   - **Tab 7:** [PR #77 Files Changed](https://github.com/S-AI-Projects/powershell/pull/77/files) (Task R09-T007 · Perfect-Numbers)
   - **Tab 8:** [PR #78 Files Changed](https://github.com/S-AI-Projects/powershell/pull/78/files) (Task R09-T008 · Largest-Series-Product)
   - **Tab 9:** [PR #79 Files Changed](https://github.com/S-AI-Projects/powershell/pull/79/files) (Task R09-T009 · Grains)
   - **Tab 10:** [PR #80 Files Changed](https://github.com/S-AI-Projects/powershell/pull/80/files) (Task R09-T010 · Square-Root)
3. **Make sure your GitHub username (`anshulgawande7-dev`) is logged in and clearly visible at the top-right of your screen.**

---

## ⏱️ Video Time Plan (Total ~13 Minutes)
- **0:00 – 0:25 (25s):** Intro & Student Details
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
- **12:55 – 13:30 (35s):** Closing & Dashboard Check

---

# 🎙️ Spoken Script (Easy Everyday English)

### 🟢 [0:00 – 0:25] Opening
**[On Camera: Show your face clearly, screen showing the GitHub repo or Dashboard]**  
> "Hello everyone and respected evaluators!  
> My name is **Anshul Gawande**, enrollment number **E26B07F0737**, from batch **Hopper**, lab batch **Compiler**.  
> In this video, I will walk you through all ten of my assigned project tasks for the S&AI Open-Source Project on the **S-AI-Projects/powershell** repository.  
> Everything was submitted from my GitHub account, **anshulgawande7-dev**. Let's go through Tasks 1 to 10 in order."

---

### 🟢 [0:25 – 1:40] Task 1: R09-T001 (Ledger)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T001.** In the `ledger` exercise, one test case in the test configuration file `tests.toml` was excluded, but there was no explanation or comment saying why.  
> This matters because future contributors wouldn't know if this test was skipped because of a bug in PowerShell, or if the test itself was flawed."

**[Part 2: Show your change (~55s) · Switch to Tab 1: PR #71 Files Changed]**  
> "*(Point to `tests.toml` on screen)*  
> In Pull Request #71, I investigated the original test case and found the root cause. The test had a mistake in the official specification: its title said 'multiple entries on same date', but the test data actually used two different dates! Upstream later fixed this by creating a new test case with matching dates.  
> I added a clear comment in `tests.toml` explaining this reason.  
> *(Point to `docs/maintenance/ledger.md`)*  
> I also created a maintenance guide with a complete table mapping all 12 test cases.  
> *(Point to `work/R09-T001/check.py`)*  
> Finally, I wrote an automated check script. It runs Pester in a clean temporary folder. All 12 test cases pass against the example solution, and the student starter file remains completely untouched."

---

### 🟢 [1:40 – 2:55] Task 2: R09-T002 (Bob)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T002.** For the `bob` exercise, we needed to verify and document how tests in `BobResponse.tests.ps1` are created from the test list in `tests.toml`.  
> In the PowerShell track, we don't have automatic generator templates like some other languages. Without clear documentation and checks, maintainers don't know how to sync new tests or check if test generation is reliable."

**[Part 2: Show your change (~55s) · Switch to Tab 2: PR #72 Files Changed]**  
> "*(Point to `docs/maintenance/bob.md` on screen)*  
> In Pull Request #72, I wrote `docs/maintenance/bob.md`. It explains the exact sync command using `configlet sync --tests -e bob`, lists all the input files, and shows how key test cases—like asking a question or shouting—map directly into Pester test blocks.  
> *(Point to `tools/course_checks/r09-t002.py`)*  
> I also created an automated check script. It tests the sync process across two separate temporary folders to prove that the output is completely consistent every time and no tests are dropped.  
> It then runs Pester, and all 26 test cases pass against the example solution."

---

### 🟢 [2:55 – 4:10] Task 3: R09-T003 (Hamming)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T003.** In the `hamming` exercise, students often make a common mistake: checking if letters are equal instead of checking if they are different.  
> We needed to find the smallest test case that catches this mistake, and write helpful hints so students can debug their own code without giving away the full answer."

**[Part 2: Show your change (~55s) · Switch to Tab 3: PR #73 Files Changed]**  
> "*(Point to `docs/maintenance/hamming.md` on screen)*  
> In Pull Request #73, I tested this by intentionally putting a bug into the example code: changing `-ne` to `-eq`. When running the test suite, the test named 'single letter identical strands' with input 'A' and 'A' caught the bug immediately: it expected 0 differences, but got 1.  
> *(Point to `exercises/practice/hamming/.docs/hints.md`)*  
> I added a `hints.md` file that explains this exact mistake and suggests testing with 'A' versus 'A'.  
> *(Point to `work/R09-T003/check.py`)*  
> My check script verifies that the correct solution passes all 9 tests, and that the buggy code fails on that exact test case."

---

### 🟢 [4:10 – 5:25] Task 4: R09-T004 (Reverse-String)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T004.** In `reverse-string`, the example code worked, but variable names were confusing.  
> More importantly, it didn't explain an important rule: why simply reversing characters in an array breaks on special multi-byte and wide characters."

**[Part 2: Show your change (~55s) · Switch to Tab 4: PR #74 Files Changed]**  
> "*(Point to `ReverseString.example.ps1` on screen)*  
> In Pull Request #74, I improved the example code. I renamed `$textElements` to `$elementEnumerator`, and `$graphemes` to `$reversedGraphemes`, so the variable names are clear and easy to understand.  
> I also added clear comments explaining why we must use .NET's `StringInfo` helper instead of a simple character array, so characters from other languages or emojis are not broken apart when reversed.  
> *(Point to `work/R09-T004/check.py`)*  
> My check script runs all tests and specifically verifies that wide characters like `'子猫'` are correctly reversed to `'猫子'`."

---

### 🟢 [5:25 – 6:40] Task 5: R09-T005 (Rectangles)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T005.** In the `rectangles` exercise, the reference code counts ASCII rectangles made of plus, minus, and vertical bar characters.  
> But there was no explanation of how fast or slow the code runs on large inputs, and maintainers had no real timing measurements."

**[Part 2: Show your change (~55s) · Switch to Tab 5: PR #75 Files Changed]**  
> "*(Point to `Rectangles.example.ps1` on screen)*  
> In Pull Request #75, I analyzed the code into two simple steps: finding all horizontal edges, and then pairing them up to form rectangles. I added a clear Big-O time and memory complexity explanation directly inside the code comments.  
> *(Point to `docs/maintenance/rectangles.md`)*  
> In the maintenance documentation, I recorded real benchmark timings across small, medium, and large grids, showing that the algorithm runs in just a few milliseconds even on larger boards.  
> *(Point to `work/R09-T005/check.py`)*  
> The check script verifies that all 14 tests pass and records these performance numbers."

---

### 🟢 [6:40 – 7:55] Task 6: R09-T006 (Flower-Field)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T006.** In `flower-field`, which is like Minesweeper, students were only shown one way to solve the board.  
> The exercise lacked guidance on other ways to solve it, and how different approaches perform on boards with few flowers versus many flowers."

**[Part 2: Show your change (~55s) · Switch to Tab 6: PR #76 Files Changed]**  
> "*(Point to `hints.md` on screen)*  
> In Pull Request #76, I wrote `hints.md` comparing two practical approaches:  
> Approach 1 is the 'Gathering' method, which looks at all 8 neighbor cells around each empty spot.  
> Approach 2 is the 'Scattering' method, which uses a number grid and adds 1 to neighbor cells whenever it sees a flower.  
> I included a simple step-by-step example showing how the scattering method works.  
> *(Point to `work/R09-T006/` and `alternative.ps1`)*  
> I also wrote the full working alternative code in `alternative.ps1`, and my check script verifies that both methods pass all 15 tests identically."

---

### 🟢 [7:55 – 9:10] Task 7: R09-T007 (Perfect-Numbers)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T007.** In `perfect-numbers`, students often fall into a tricky PowerShell trap when using the range operator `..`.  
> When checking the number 1, writing `1..($n - 1)` becomes `1..0`. In PowerShell, this doesn't stay empty—it counts backwards and produces `1` and `0`! Dividing by 0 then crashes the script."

**[Part 2: Show your change (~55s) · Switch to Tab 7: PR #77 Files Changed]**  
> "*(Point to `hints.md` on screen)*  
> In Pull Request #77, I wrote `hints.md` explaining this trap with two small examples:  
> Example 1 shows the bad range `1..0` producing `[1, 0]`.  
> Example 2 shows the safe way using a standard `for` loop starting at 1 while `$i -lt $Number`. When $N = 1$, the loop doesn't run even once, keeping the sum at 0, which correctly classifies 1 as 'deficient'.  
> *(Point to `work/R09-T007/check.py`)*  
> My check script verifies that both examples output exactly what is expected, and confirms all 14 tests pass."

---

### 🟢 [9:10 – 10:25] Task 8: R09-T008 (Largest-Series-Product)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T008.** In `largest-series-product`, the exercise configuration is stored in `.meta/config.json`.  
> If file paths are mistyped or try to point outside the exercise folder, automated test runners fail. We needed a validator to make sure these file paths are correct and safe."

**[Part 2: Show your change (~55s) · Switch to Tab 8: PR #78 Files Changed]**  
> "*(Point to `docs/maintenance/largest-series-product.md` on screen)*  
> In Pull Request #78, I documented the file layout and how test runners discover files.  
> *(Point to `tools/course_checks/r09-t008.py`)*  
> I wrote a validator script in `tools/course_checks/r09-t008.py`. It checks the real configuration file and blocks any illegal path jumps like `..`.  
> To prove the checker works, I tested three broken test cases: a missing example file, a missing test file, and an illegal path jump. The checker caught and rejected all three.  
> *(Point to `work/R09-T008/check.py`)*  
> Finally, my test script verifies all 13 tests pass in a clean temporary environment."

---

### 🟢 [10:25 – 11:40] Task 9: R09-T009 (Grains)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T009.** For `grains`, maintainers needed a test runner that tests the example solution in an isolated temporary folder, without touching or solving the student's starter file in the main folder."

**[Part 2: Show your change (~55s) · Switch to Tab 9: PR #79 Files Changed]**  
> "*(Point to `tools/course_checks/r09-t009.py` on screen)*  
> In Pull Request #79, I created an isolated test runner. To prove that the student starter file `Grains.ps1` is never modified, the script takes a cryptographic SHA-256 hash before and after running tests, and verifies that the file was not changed at all.  
> It checks three modes:  
> 1. Mode A: The working example passes all 11 tests.  
> 2. Mode B: A broken example correctly reports a failure.  
> 3. Mode C: If no tests are selected, it raises a clear warning.  
> *(Point to `docs/maintenance/grains.md`)*  
> I documented this in `docs/maintenance/grains.md`, and `work/R09-T009/check.py` verifies all modes and hash checks pass."

---

### 🟢 [11:40 – 12:55] Task 10: R09-T010 (Square-Root)
**[Part 1: Explain the problem in simple words (~20s)]**  
> "**Task ID: R09-T010.** In `square-root`, students often write extra complicated code to handle negative numbers or decimals, which are never actually tested.  
> The exercise lacked clear guidance showing what inputs are expected and what can be safely ignored."

**[Part 2: Show your change (~55s) · Switch to Tab 10: PR #80 Files Changed]**  
> "*(Point to `hints.md` on screen)*  
> In Pull Request #80, I added `hints.md` with a simple Decision Table. It clarifies that test inputs are always whole numbers with exact square roots (like 1 is 1, 4 is 2, up to 65025 is 255), so students do not need extra error-checking code for decimals or negative numbers.  
> I also explained the simple bit-shift method used in the example solution so students can understand how it calculates the square root without using built-in math libraries.  
> *(Point to `work/R09-T010/check.py`)*  
> My check script confirms that all 6 tests pass and verifies all input limits."

---

### 🟢 [12:55 – 13:30] Closing & Status Verification
**[On Camera & Screen: Switch to Tab 0: S&AI PR Status Dashboard]**  
> "To summarize:  
> All 10 tasks have been:  
> 1. Developed on dedicated branches with proper naming conventions.  
> 2. Tested and verified with automated test suites.  
> 3. Submitted as 10 separate Pull Requests—PR #71 through PR #80—against the main repository.  
> 4. Commented and linked directly on every issue.  
>  
> As you can see here on the live **S&AI PR Status Dashboard** at `sai-pr-status.vercel.app`, my row for **Anshul Gawande** shows **All submitted (10 of 10)**.  
> Thank you so much for your time and guidance!"

---

## 💡 Quick Tips for Recording
1. **Don't rush:** You have plenty of time (around 1 minute 15 seconds per task, totaling ~13 minutes). Speak clearly and calmly.
2. **Move your mouse pointer:** As you speak, circle or point your mouse at the file names and changed lines on the screen so the evaluator can clearly follow what you are describing.
3. **Keep the 11 tabs ready:** Having Tab 0 through Tab 10 open in your browser before starting will make switching tabs seamless and fast.
