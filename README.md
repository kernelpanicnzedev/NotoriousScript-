# 🎤 Notorious Script

> *"And if you don't know, now you know."* — B.I.G.

**Notorious Script** is a Python-based transpiler for `.big` files — a slang-driven programming language inspired by the storytelling flow of Biggie Smalls. Write code that reads like a Brooklyn narrative, and let the transpiler handle the rest.

---

## What is Notorious Script?

Notorious Script is an **interpreted transpiler** — it reads your `.big` source files, swaps the slang keywords for valid Python, and executes the result instantly. No machine code. No compiler nightmares. Just vibes and logic.

The language is built on a simple philosophy: the soul of a language is its *aesthetic*. You shouldn't have to fight memory management when you're trying to make `bet` the perfect keyword for a function confirmation.

---

## Installation

```bash
# Clone the repo
git clone https://github.com/yourname/notorious-script.git
cd notorious-script

# Or install via pip (coming soon)
pip install notorious-script
```

**Requirements:** Python 3.x

---

## Usage (CLI)

Notorious Script ships as a CLI tool. Run any `.big` file like this:

```bash
biggie run yourscript.big
```

**Debug mode:**
```bash
biggie run yourscript.big --sky   # High-performance mode (Sky is the Limit)
```

If something goes wrong, the compiler won't just say "Runtime Error." It'll tell you:

```
B.I.G. Error: 'I don't think they heard me.' -> <details>
```

Use the `Who Shot Ya?` debug command to find exactly which line took the hit.

---

## The Biggie Lexicon

Notorious Script maps plain English slang to standard programming logic:

| Standard Logic | Notorious Script Keyword | Why It Fits |
|---|---|---|
| Variable declaration | `it was all a dream x =` | The classic opener |
| Print / Log | `kick in the door` | Output that makes an entrance |
| If statement | `is it all good?` | A smooth conditional check |
| Else | `you're dead wrong` | The perfect rebuttal |
| Loop | `mo money mo problems` | Because loops just keep adding up |
| True | `it's all good` | Biggie's verbal cue |
| False | `uowa` | Biggie's verbal cue |
| Import / Library | `spread love` | Bringing in outside help, Brooklyn way |
| Entry point / Main | `DJ SPIN DAT SHIT {` | Where the beat drops |
| Exit / End | `and if you don't know, now you know.` | The most iconic closing line in rap history |

---

## Syntax & Example

Here's a complete `.big` script that checks whether your bankroll is enough to cop a Coogi sweater:

```
// coogi_check.big
it was all a dream bankroll = 5000.

DJ SPIN DAT SHIT {
    kick in the door "Checking the funds..."

    is it all good? bankroll >= 1200 {
        kick in the door "Birthdays was the worst days, now we sip champagne when we thirsty."
    } you're dead wrong {
        kick in the door "I'm rhymes-broke."
    }

    and if you don't know, now you know.
}
```

### Script Lifecycle

Every `.big` file follows this structure:

1. **Declare your vibes** — set up global variables before the main block
2. **`DJ SPIN DAT SHIT {`** — this is your entry point; where execution begins
3. **Write your logic** — conditionals, loops, output
4. **`and if you don't know, now you know.`** — closes the program cleanly

---

## How It Works (Under the Hood)

The transpiler (`biggie.py`) uses Python's `re` module to perform greedy regex matching — replacing multi-word slang phrases with valid Python before executing them via `exec()`.

```python
import sys
import re

def run_notorious(filename):
    with open(filename, 'r') as f:
        code = f.read()

    lexicon = {
        r"it was all a dream": " ",                           # Variable init
        r"kick in the door": "print",
        r"is it all good\?": "if",
        r"you're dead wrong": "else:",
        r"it's all good": "True",
        r"uowa": "False",
        r"DJ SPIN DAT SHIT \{": "def main():",
        r"and if you don't know, now you know\.": "if __name__ == '__main__': main()",
        r"mo money mo problems": "while",
    }

    for slang, logic in lexicon.items():
        code = re.sub(slang, logic, code)

    try:
        exec(code)
    except Exception as e:
        print(f"B.I.G. Error: 'I don't think they heard me.' -> {e}")

if __name__ == "__main__":
    if len(sys.argv) > 2 and sys.argv[1] == "run":
        run_notorious(sys.argv[2])
    else:
        print("Usage: biggie run <filename>.big")
```

> **Important:** Multi-word keywords are matched using **greedy matching** — the lexer always checks for the longest possible string first, so `Peace out` is matched before `Peace`, and `mo money mo problems` is matched before `mo`.

---

## Wildcard Features (Planned)

| Feature | Keyword | Description |
|---|---|---|
| Force exit on error | `MIC DROP` | Ends the program immediately with an error code |
| Import libraries | `on stack math` | Brings in external Python libraries |
| Run logging | `receipts` | Generates a `receipts.txt` log of every execution |
| Debug | `Who Shot Ya?` | Traces exactly which line errored out |
| Performance flag | `--sky` | Runs in high-performance mode (Sky is the Limit) |

---

## File Extension

Notorious Script source files use the `.big` extension.

```
myscript.big
coogi_check.big
daily_grind.big
```

---

## Why a Transpiler (and Not a Compiler)?

Building a fully compiled language means dealing with memory allocation, CPU architecture, and binary linking before you write a single keyword. A transpiler lets you focus 100% on the language's personality — the slang, the flow, the aesthetic.

Think of it like putting a custom body kit on a reliable Honda. It looks and feels exactly how you want, but the engine already works.

---

## Roadmap

- [ ] Full CLI with `biggie run`, `biggie check`, `biggie debug`
- [ ] `Who Shot Ya?` debugger
- [ ] `on stack` import support
- [ ] `receipts.txt` execution logging
- [ ] `MIC DROP` force-exit handler
- [ ] Web editor (type `.big` on the left, see output on the right)
- [ ] `pip install notorious-script` package release

---

## Contributing

Pull requests welcome. If you've got a slang keyword that slaps harder than what's here, open an issue and make the case. The lexicon is always evolving.

---

## License

MIT — and if you don't know, now you know.