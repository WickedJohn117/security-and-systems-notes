# Linux Fundamentals — Data Manipulation (`pwn.college`)

**Track:** Sprint 01 (`01-linux-fundamentals/`)  
**Focus:** Base conversions, character translation/deletion (`tr`), stream slicing (`head`), and shell pipeline discipline.

---

## 1. Hexadecimal to Decimal & Flag Format (`0x3D` -> `61`)

* **Hexadecimal (Base 16)** uses 16 symbols: `0-9` and `A-F` (`A=10`, `B=11`, `C=12`, `D=13`, `E=14`, `F=15`).
* Positional values are powers of `16` from right to left (`16^0`, `16^1`, ...).
* For `0x3D`:
  * `0x` is a base-16 prefix indicator, not a digit.
  * Left digit `3` in the `16^1` place: `3 * 16 = 48`.
  * Right digit `D` (`13`) in the `16^0` place: `13 * 1 = 13`.
  * Total decimal value: `48 + 13 = 61`.
* **Flag format:** Wrap the answer in `picoCTF{...}` (e.g., `picoCTF{61}`), avoiding extra dots (`pico.ctf{...}`), stray spaces, or wrong brackets.

---

## 2. Character Translation with `tr`

`tr` translates or deletes characters read from **standard input (`stdin`)** and writes results to **standard output (`stdout`)**.

* **Swap case across the alphabet using ranges:**
  ```bash
  /challenge/run | tr 'A-Za-z' 'a-zA-Z'
  ```
*  **How ranges work:**

  * 'A-Za-z' matches uppercase A-Z followed by lowercase a-z.

  * 'a-zA-Z' maps each matched character positionally to the corresponding character in the second set.

  * Unmatched characters (digits, punctuation, braces, spaces) pass through unchanged.

* **Numeric ranges:**
```bash
/challenge/run | tr -d '0-9'
/challenge/run | tr '0-9' 'x'
```
---

## 3. Deleting Characters & Handling Symbols Safely

* **Delete specific characters with -d:**
```bash
/challenge/run | tr -d '^%'
```
* **(Always quote character sets in single quotes ('...'):**

  * Prevents the shell from interpreting special characters like $, *, ?, !, or & before tr receives them.

* **Avoid arbitrary symbol ranges:**

  * Letters (A-Z, a-z) and digits (0-9) form clean consecutive blocks in ASCII, whereas symbols are scattered across ASCII code points. List target symbols explicitly rather than guessing ranges like ^-*, and avoid deleting characters required by the flag wrapper (such as { or }).

---

## 4. Slicing Verbose Output with head

* Verbose output occurs when a command prints many lines or extra detail, pushing earlier lines off-screen or cluttering downstream steps.

* head outputs the first 10 lines by default, or an exact line count with -n:

```bash
/challenge/pwn | head -n 7 | /challenge/college
```

* Piping directly avoids manual copy/paste errors and keeps workflows repeatable.

---

## 5. Practical Takeaways & Security Relevance

* Precision over guesswork: Small mismatches—wrong flag syntax, unquoted symbols, or swapped sets—break pipelines or submissions immediately.

* Pipeline composition: Combining small, single-purpose filters (tr, head) keeps terminal work fast and readable.

* SOC / Triage connection: Filtering noise, normalizing text/case, and slicing high-volume output mirror early log and output triage in Linux environments.
