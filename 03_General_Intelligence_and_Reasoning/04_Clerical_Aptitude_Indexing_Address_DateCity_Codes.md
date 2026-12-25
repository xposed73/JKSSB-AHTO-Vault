# 04. Clerical Aptitude — Indexing, Address Matching, Date/City Matching & Centre Codes

*(Syllabus 3.ii — Super Easy, Zero-Math Guaranteed Marks!)*

These topics look intimidating on the syllabus, yet they are **the fastest 4–6 free marks** in the entire JKSSB paper once you know what to scan for!

## 1. Address Matching
You are given a **reference address** and 4 options (A, B, C, D). **Three** options have **one tiny typo** (missing comma, swapped digits, wrong PIN digit, extra letter, `Rd` vs `St`, spelling mismatch). **One** option is an **exact character-by-character match**.

### Speed Scanning Trick (Never Read Whole Words Blindly!)
Compare in **4 fast passes** from **HARDEST-TO-SPOT** first:
1. **PIN Code & House/Plot No.** (digits swap like `190001` vs `190010` or `45-B` vs `45-D`).
2. **Punctuation & Spacing** (`,` vs `.`, missing hyphen, double space).
3. **Abbreviations & Capitals** (`Rd.` vs `Rd`, `Srinagar` vs `srinagar`, `Sector` vs `Sec`).
4. **Spelling Traps** (`Mohalla` vs `Mohala`, `Akhnoor` vs `Akhnor`, `Gandhinagar` vs `Gandhi Nagar`).

**Example:**
- Ref: `H.No. 14-B, Muthi, Akhnoor Rd., Jammu-181205`
  - A) `H.No. 14-B, Muthi, Akhnoor Rd, Jammu-181205` *(missing `.` after Rd)*
  - B) `H.No. 14-B, Muthi, Akhnoor Rd., Jammu-181250` *(PIN digits swapped!)*
  - C) `H.No. 14-B, Muthi, Akhnoor Rd., Jammu-181205` (**EXACT MATCH ✓**)
  - D) `H.No. 14-B, Muthl, Akhnoor Rd., Jammu-181205` *(`l` instead of `i`!)*

## 2. Date & City Matching
Given a target `(Date, City)` pair, pick the **exact duplicate** or group identical pairs.
- Watch out for: **Date format flips** (`08/10/2026` vs `10/08/2026`), **month typos** (`Sep` vs `Sept`, `Jul` vs `Jun`, `May` vs `Mar`), **year digit swaps** (`2025` vs `2052`), and **city spelling tweaks** (`Baramulla` vs `Baramula`, `Udhampur` vs `Udhampore`).

## 3. Indexing (Alphabetical / Filing Order)
Arrange names/titles/organizations strictly in **dictionary (alphabetical) order**:
1. Compare letter-by-letter left to right.
2. Ignore punctuation (`-`, `'`) if treating as single string (unless instructed otherwise).
3. A **shorter prefix** ALWAYS comes before a longer word (`Hand` < `Handicraft` < `Handloom`).
4. **Personal names:** Usually surname-first if instructed; otherwise follow exact string given (e.g., `Kumar, A.` before `Kumar, R.`).
5. **Example:** Arrange: (1) `Pashmina` (2) `Paper` (3) `Pahalgam` (4) `Panchayat`
   - `Pa` (same) → `h` (3) < `n` (4) < `p` (2) < `s` (1) → **3, 4, 2, 1**.

## 4. Classification of Centre Codes / Roll Numbers
Given a list of coded strings (e.g. `JK-19-A402`, `JK-18-B401`, `JK-19-A405`), you must classify them by **region code, center letter, even/odd, or rule-based bucket** — OR find the **odd roll number** violating a format rule!

### Common Formats to Check
- **Prefix / Suffix match:** `12` = Jammu, `19` = Srinagar, etc.
- **Digit sum / Parity / Range:** Roll nos. `4000–4499` → Centre A; `4500–4999` → Centre B.
- **Character template:** e.g. `LL-DD-LDD` (2 Letters, 2 Digits, 1 Letter, 2 Digits) — spot `JK-1A-B42` (violates digit position!).

## 5. Small & Capital Letters (Pattern & Coding)
- Mixed-case series/rules like `aBc, dEf, gHi, ?` → **jKl**!
- Case alternation: **Vowel = UPPER, Consonant = lower** (or vice versa): e.g., `JAMMU` → `jAmmU`.
- Count uppercase vs lowercase letters in classification questions (*3 have 2 capitals, 1 has 3 capitals*).
- Always verify case carefully on answer options — examiners love `aBc` vs `abc`!
