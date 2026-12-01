---
name: "bazzbasic-code"
description: "BazzBasic BASIC interpreter language reference. Use when writing, debugging, or explaining BazzBasic code (.bas files). Triggers on BazzBasic syntax, $ and # variable suffixes, SDL2 graphics in BASIC, SCREEN/DRAWSHAPE/LOADIMAGE commands, DEF FN functions, BazzBasic file I/O, sound commands, or any question about BazzBasic features. Always use this skill before writing any BazzBasic code. For changing the interpreter or IDE source code use bazzbasic-interpreter-dev or bazzbasic-ide-dev."
---

# BazzBasic Language Reference
**Version:** 1.8 | **Author:** Kristian Virtanen (EkBass) | **Platform:** Windows x64 only (SDL2 via P/Invoke — no Linux, macOS, browser or Android)  
**Homepage:** https://ekbass.github.io/BazzBasic/  
**Manual:** https://ekbass.github.io/BazzBasic/manual/#/  
**Examples:** https://github.com/EkBass/BazzBasic/tree/main/Examples  
**Rosetta Code:** https://rosettacode.org/wiki/Category:BazzBasic  
**BazzBasic-SKILL:** https://huggingface.co/datasets/EkBass/BazzBasic-SKILL  
**BazzBasic Beginner's Guide:** https://github.com/EkBass/BazzBasic-Beginners-Guide/releases  

BazzBasic is a BASIC meant for beginners and for small, fun experiments (simple games, quizzes, bouncing balls). It is not a high-performance game engine — keep generated code simple and readable rather than clever.

## Reference files

This file holds the core language. Read the matching file in `references/` **before** writing code in its area:

| File | Read when the program… |
|---|---|
| `references/graphics-sound.md` | opens a window (`SCREEN`), draws, loads images/shapes, renders window text, plays sound |
| `references/mouse-gamepad.md` | uses the mouse or a game controller |
| `references/file-io.md` | reads, writes, lists or deletes files; uses `.env` / key=value files |
| `references/json-xml.md` | builds or parses JSON or XML, loads/saves `.json`/`.xml`, reads RSS/Atom |
| `references/network.md` | makes HTTP calls, calls an AI/LLM API, runs a local HTTP server |
| `references/program-system.md` | shows dates/times, measures time, reads command-line arguments, uses `INCLUDE` or `.bb` libraries |
| `references/ide.md` | (not for code) the user asks about the BazzBasic IDE |

If a file is not available to you, say so and stay with what this file documents — do not guess.

---

## ⚠️ Critical Rules — Read First

| Rule | Detail |
|------|--------|
| Variables end with `$` | `name$`, `score$`, `x$` — the suffix does NOT mean string type |
| Constants end with `#` | `MAX#`, `PI#`, `TITLE#` — `#` only means immutable |
| Built-in constants cannot be redefined | `LET PI# = 3.14` is an error (`Cannot redefine constant 'PI#'`) — use your own name: `LET MY_PI# = 3.14` |
| Arrays declared with `DIM`, end with `$` | `DIM items$`. A non-`$` name (`DIM MAX#`) is an error. `DIM` ends at `:`, so `DIM a$ : a$(0) = 1` works |
| First use of variable requires `LET` | `LET x$ = 0` — after that `x$ = x$ + 1` |
| FOR and INPUT auto-declare, no LET needed | `FOR i$ = 1 TO 10` |
| Case-insensitive | Keywords, variables, constants, labels and array names. For text values see the next row |
| Case rules differ for text | `=` `<>` `<` `>` `<=` `>=` ignore case: `"abc" = "ABC"` → `1`. Array string keys are case-sensitive (`arr$("name")` and `arr$("NAME")` are different elements), and so is `INSTR` by default. JSON object keys are too, in both directions: `ASJSON`/`SAVEJSON` write them verbatim, `ASARRAY`/`LOADJSON` read them verbatim. Exact (case-sensitive) compare: `IF SAME(pass$, input$) THEN`. Before 1.7 (no `SAME`): `LEN(a$) = LEN(b$) AND INSTR(a$ + "~", b$ + "~") = 1` — the `+ "~"` makes two empty strings match |
| Functions defined **before** they are called | Put at top or INCLUDE — forward references don't resolve |
| Function name ends with `$`, called with `FN` | `FN MyFunc$(a$, b$)` |
| Parameters end with `$`; pass exactly as many arguments as defined | `DEF FN F$(a$, B#)` is an error (`#` = constant). `FN Add$(1)` for `Add$(a$, b$)` stops with `FN ADD$: expected 2 arguments, got 1` |
| Function return value **must** be used | `PRINT FN f$()` or `LET v$ = FN f$()` |
| `DEF FN` scope is fully isolated | Only global `#` constants are visible. No `$` variables, no global arrays. Arrays cannot be passed as parameters — see *Passing Arrays to Functions* |
| `+` does both add and concatenate | If either side is a string, the other is auto-converted: `"Score: " + 5` → `"Score: 5"`, no `STR()` needed |
| Division always returns float | `10 / 3` → `3.333...` |
| Division by zero returns `0` silently | Same for `/`, `/=`, `%` and `MOD(a, 0)`. Guard with `IF b$ = 0 THEN ...` if correctness matters |
| No `\` or `^` operator | Both are an error before the program runs (`Unexpected character '\'`). Integer division: `INT(a / b)`, `FLOOR(a / b)` or `CINT(a / b)`; power: `POW(a, b)` |
| Errors halt the program | No `TRY`/`CATCH` or `ON ERROR` — line-numbered message printed. Exception: a failed `HTTPGET`/`HTTPPOST` returns `""` and sets `HTTPERROR` (see *Network*) |
| No line-continuation char | Leave an operator at line end or open a `(` — see *Line Continuation* |
| No line numbers | Never supported. Use `[labels]` |
| `:` separates statements on one line | `FOR i$ = 1 TO 3 : PRINT i$ : NEXT`. A `:` inside a label like `[sub:init]` is part of the label name, not a separator |
| `NOT` binds tighter than comparisons | `NOT a$ = b$` means `(NOT a$) = b$`. Parenthesize: `IF NOT (a$ = b$) THEN`, or use `<>` |
| Comments: `'` or `REM` | `' comment` anywhere on a line; `REM` as a statement, also after `:` (`PRINT x$ : REM note`) |

---

## 🚫 Common AI Mistakes (avoid these)

These are the patterns LLMs most often produce when extrapolating from QBASIC, FreeBASIC, or VB. None of them are valid BazzBasic.

```basic
' ❌ WRONG                                ' ✓ CORRECT
LET x = 5                                 LET x$ = 5
LET MAX = 10                              LET MAX# = 10
score$ = 0          ' first use           LET score$ = 0
DEF FN doStuff(a, b)                      DEF FN DoStuff$(a$, b$)
FN MyFunc$(5)       ' return ignored      LET v$ = FN MyFunc$(5)
LET handle$ = LOADIMAGE("x.png")          LET HANDLE# = LOADIMAGE("x.png")
CLS                 ' in graphics mode    LINE (0,0)-(W,H), 0, BF
PRINT "x:", x$      ' in graphics mode    DRAWSTRING "x:" + x$, 10, 10, WHITE#
FSTRING("Hi {{name$}}") ' Python-style    FSTRING("Hi {{-name$-}}")     ' triple-char markers
ISSET(arr$(0))   ' expecting error        ' returns 0 silently — ISSET only sees scalars
LET x$ = a$ + _ ' VBA continuation        LET x$ = a$ +     ' just leave the operator
LET x$ = a$ + \ ' Python continuation     LET x$ = a$ +     ' or open a paren
IF NOT a$ = b$ THEN    ' QBASIC habit     IF NOT (a$ = b$) THEN
IF done$ THEN BREAK    ' C/Python habit   IF done$ THEN EXIT WHILE    ' or EXIT FOR
IF done$ THEN GOTO [after] ' out of loop  IF done$ THEN EXIT FOR      ' GOTO leaks loop state
```

---

## When Generating BazzBasic Code

- Prefer `FSTRING` over long `+` concatenation chains for multi-variable strings
- Place `DEF FN` definitions at the top of the file or via `INCLUDE`
- Store every `LOADIMAGE` / `LOADSOUND` / `LOADSHAPE` handle as a `#` constant. They return string handles that never change while the program runs — images/shapes (also each `LOADSHEET` cell) `"SHAPE1"`, `"SHAPE2"…, sounds a GUID-style string like `"57212810-1166-4bcf-8ccd-bdfc6607046f"`. Treat them as opaque IDs, not numbers. For many handles, an array is fine: `sprites$("player") = LOADIMAGE(...)`
- Declare all variables and constants in `[inits]`, not inside loops — this avoids repeated existence checks
- Precompute colors in `[inits]`, never `RGB()` inside a game loop — e.g. `LET SKY_BLUE# = RGB(135, 206, 235)`; the built-in color constants (`WHITE#`, `RED#`, … since 1.8) need no LET
- In graphics mode: clear with `LINE (0,0)-(W,H), 0, BF` (much faster than `CLS`), draw text with `DRAWSTRING` (`PRINT` flickers), and wrap each frame in `SCREENLOCK ON` / `SCREENLOCK OFF`
- If a feature isn't documented in this guide, say so rather than inventing one — BazzBasic does not silently inherit QBASIC, FreeBASIC, or VB conventions

---

## Minimal Valid Program

```basic
[inits]                     ' [name] is a plain jump label, not a keyword
    LET name$ = "World"

[main]
    PRINT "Hello, " + name$
END

' subroutines go after END
[sub:drawScreen]
    ' draw
RETURN
```

Programs flow top to bottom. `[inits]` and `[main]` are organizational labels, not required syntax. `END` halts execution; place it at the end of the main flow so control doesn't fall through into subroutines.

---

## Line Continuation

The lexer figures out continuation automatically using two rules. Never emit `_`, `\`, `&` or any other continuation marker.

**Rule 1 — operator at end of line.** If a line ends in a token that cannot legally end an expression, the next line continues it:

```basic
LET total$ = price$ * count$ -
             discount$

IF score$ >= 0 AND
   score$ <= 100 THEN
    PRINT "Valid"
END IF

LET counter$ +=
    step$
```

Tokens that trigger this: `+ - * / % = <> < <= > >= AND OR += -= *= /= ,`

> `%` is a real binary modulo operator and triggers continuation. `MOD(a, b)` is a function, so it does not (a `)` at line end never continues).

**Rule 2 — open paren.** Anything inside an unmatched `(` keeps reading until the matching `)`:

```basic
LET dist$ = DISTANCE(
    x1$, y1$,
    x2$, y2$
)
```

---

## Variables & Constants

Variables are dynamically typed, like in JavaScript.

```basic
LET a$                          ' Declare without value
LET b$, c$ = "foo", d$ = 10, e$	' Multiple in same line

LET MAX_LIVES# = 3              ' Constant (immutable)
LET TITLE# = "My Game"          ' String constant
```

**Compound assignment** (variables only — **not** allowed with `#` constants):

```basic
LET x$ = 1
x$ += 5 ' +=. -=, *= & /= allowed
LET s$ = "Hello"
s$ += " World"  ' concatenation
```

**Scope:** All main-code variables share one scope — `IF`, `FOR`, and `WHILE` do NOT create a new scope.

**Comparison:** `"123" = 123` is TRUE (cross-type), but keep types consistent for speed.

### Built-in Constants
- **Boolean:** `TRUE` & `ON` (`1`), `FALSE` & `OFF` (`0`) — plain numbers. `IF x$ = 1` and `IF x$ = TRUE` are identical.
- **Math:** `PI#`, `HPI#` (π/2 = 90°), `QPI#` (π/4 = 45°), `TAU#` (2π = 360°), `EULER#` (e)
- **Astronomy:** `AU#` = 149597870700 — astronomical unit in metres (exact, IAU 2012)
- **Physics:** `PHI#` = 1.618033988749895 (golden ratio), `GRAV#` = 6.6743E-11 (gravitational constant, m^3 kg^-1 s^-2), `GRAV_E#` = 9.80665 (standard gravity on Earth, m/s^2) — since 1.8
- **Colors:** `BLACK#` `WHITE#` `RED#` `GREEN#` `BLUE#` `YELLOW#` `CYAN#` `MAGENTA#` `GRAY#` `ORANGE#` `TRANSPARENT#` — 32-bit ARGB (e.g. `RED#` = 0xFFFF0000), since 1.8; use as the color parameter of drawing commands (`PSET`, `LINE`, `CIRCLE`, `PAINT`, ...). `COLOR` takes a palette index 0–15 only
- **System:** `PRG_ROOT#` (program base directory path, ends with a separator)
- **Version:** `BBVER#` (current BazzBasic version as a string, e.g. `"1.7"`), `BBBUILD#` (interpreter build time as a string `"dd-mm-yyyy hh:mm:ss"`, e.g. `"06-11-2026 20:47:16"`; an `-exe` program reports the build time of the interpreter it was made with, since 1.7)
- **Keyboard:** `KEY_ESC#`, `KEY_ENTER#`, `KEY_SPACE#`, `KEY_UP#`, `KEY_DOWN#`, `KEY_LEFT#`, `KEY_RIGHT#`, `KEY_F1#`…`KEY_F12#`, `KEY_A#`…`KEY_Z#`, `KEY_0#`…`KEY_9#`, `KEY_NUMPAD0#`…`KEY_NUMPAD9#`, `KEY_NUMPAD_PLUS#`, `_MINUS#`, `_MUL#`, `_DIV#`, `_DOT#`, `KEY_LSHIFT#`, `KEY_LCTRL#`, `KEY_RSHIFT#`, `KEY_RCTRL#`, `KEY_LALT#`, `KEY_RALT#`, `KEY_LWIN#`/`KEY_RWIN#`, `KEY_TAB#`, `KEY_BACKSPACE#`, `KEY_INSERT#`, `KEY_DELETE#`, `KEY_HOME#`, `KEY_END#`, `KEY_PGUP#`, `KEY_PGDN#`, punctuation (layout-dependent) `KEY_COMMA#` `KEY_DOT#` `KEY_MINUS#` `KEY_EQUALS#` `KEY_SLASH#` `KEY_BACKSLASH#` `KEY_SEP#` (`;`) `KEY_GRAVE#` `KEY_LBRACKET#` `KEY_RBRACKET#` — see *Keyboard Input*
- **Gamepad:** `PAD_*#` button and axis constants, see `references/mouse-gamepad.md`

---

## Arrays

Arrays are fully dynamic and support numeric, string, or mixed indexing.

```basic
DIM scores$                         ' Declare (required before use)
DIM a$, b$, c$                      ' Multiple
scores$(0) = 95                     ' Numeric indices are 0-based
scores$("name") = "Alice"           ' String keys: associative, insertion-ordered
PRINT HASKEY(scores$("NAME"))       ' 0 - string keys are case-sensitive; use UCASE(key$) to normalize
matrix$(0, 1) = "A2"                ' Multi-dimensional

DIM sounds$
    sounds$("guns", "shotgun_shoot") = "shoot_shotgun.wav"
    sounds$("guns", "ak47_shoot")    = "shoot_ak47.wav"
    sounds$("food", "ham_eat")       = "eat_ham.wav"

PRINT LEN(sounds$())        ' 3 - total elements across all groups
PRINT ROWCOUNT(sounds$())   ' 2 - "guns" & "food"

DIM car$
    car$("manufacturer") = "Ford"
    car$("engine")       = "1.6 Eco"

FOR i$ = 0 TO LEN(car$()) - 1        ' No FOREACH — LEN + ARRKEY is the idiom
    LET key$ = ARRKEY(car$(), i$)
    PRINT key$; " = "; car$(key$)
NEXT i$
```

| Function/Command | Description |
|-----------------|-------------|
| `LEN(arr$())` | Total element count across all dimensions |
| `ROWCOUNT(arr$())` | Count of first-dimension rows — use this for FOR loops over multi-dim arrays |
| `ARRKEY(arr$(), i)` | Key at 0-based index `i`, in insertion order. Errors on out-of-range index |
| `HASKEY(arr$(key))`, `HASKEY(m$(0, "name"))` | 1 if exists, 0 if not (several indexes since 1.8) — **always check before reading possibly uninitialized elements** |
| `DELKEY arr$(key)` | Remove one element (missing key: no-op; no key or undeclared array: error since 1.8) |
| `DELARRAY arr$` | Remove entire array (can re-DIM after) |
| `JOIN dest$, src1$, src2$` | Merge two arrays; matching `src2$` keys overwrite `src1$` at the same level. Use an empty `src1$` to copy an array |

> Re-DIM of an existing global array is a no-op (contents kept) — only `DELARRAY` removes it. Inside `DEF FN`, `DIM` always creates a fresh local array.

> Every element write needs a key: `arr$() = v` (also `+=` etc.) is an error since 1.8. `arr$("")` is a normal key.
> `arr$(1)` alone as a statement is an error since 1.8 - did you forget '= value'? (reads like `LEN(a$())` are expressions, unaffected)

> `DIM arr$ = value` stores the value at `arr$(0)` — NOT as a scalar. If a scalar is what you want, use `LET`.

> `DIM arr$(10)` is accepted but the size is ignored — it declares the same empty dynamic array as `DIM arr$`; nothing inside the parentheses is read. Write plain `DIM arr$`. Size and value cannot be combined: `DIM arr$(10) = 5` is an error.

---

## Control Flow

```basic
' Block IF
IF score$ >= 90 THEN
    PRINT "A"
ELSEIF score$ >= 80 THEN
    PRINT "B"
ELSE
    PRINT "F"
END IF                      ' ENDIF also works

' One-line IF
IF lives$ = 0 THEN GOTO [game_over]
IF key$ = KEY_ESC# THEN GOTO [menu] ELSE GOTO [play]

' FOR (auto-declares variable)
FOR i$ = 1 TO 10 STEP 2 : PRINT i$ : NEXT
FOR i$ = 10 TO 1 STEP -1 : PRINT i$ : NEXT

' End value of counter Comparison. Wont pass ending point like in MS-BASIC style dialects
FOR i$ = 1 TO 10 : NEXT : PRINT i$ ' 10
FOR i$ = 1 TO 10 STEP 4 : NEXT : PRINT i$ ' 9

' EXIT FOR — leave innermost FOR, continue after its NEXT (loop var keeps its value)
' Prefer EXIT over GOTO out of a loop: GOTO leaves loop state behind and leaks memory
FOR i$ = 1 TO 100
    IF i$ * i$ > 50 THEN EXIT FOR
NEXT
PRINT "First square over 50: "; i$   ' 8

' WHILE
WHILE x$ < 100
    x$ = x$ * 2
WEND

' EXIT WHILE — leave innermost WHILE (nested same-kind loops: use a flag)
LET key$
WHILE 1
    key$ = INKEY
    IF key$ = KEY_ESC# THEN EXIT WHILE
    ' Game logic here
WEND
PRINT "Goodbye"

' Labels, GOTO, GOSUB
[start]
    GOSUB [sub:init]
    GOTO [start]            ' Avoid jumping into the middle of IF/WHILE blocks

[sub:init]
    LET x$ = 0
RETURN

' Dynamic jump (variable must contain "[label]" with brackets)
LET target$ = "[menu]"
GOTO target$

SLEEP 2000                  ' Pause for milliseconds
END                         ' Terminate program
```

Labels may contain almost any printable character. Whitespace is trimmed; everything between `[` and `]` is the label name.

---

## I/O

| Command | Description |
|---------|-------------|
| `PRINT expr; expr` | `;` = no space, `,` = tab, can be mixed |
| `PRINT "text";` | Trailing `;` suppresses newline |
| `INPUT "prompt", var$` | Splits on whitespace/comma; quoted strings are single values |
| `INPUT "prompt", a$, b$` | Multiple values |
| `LINE INPUT "prompt", var$` | Read entire line with spaces |
| `CLS` | Clear screen (console) |
| `LOCATE row, col` | Move cursor (1-based) |
| `CURPOS("row")` / `CURPOS("col")` | Read cursor row or col (1-based, matches LOCATE) |
| `CURPOS()` | Read cursor as `"row,col"` string |
| `COLOR fg, bg` | Text colors, palette 0–15 only (`RGB()` does not work here) |
| `GETCONSOLE(row, col, type)` | Read console cell. type: 0=char (ASCII), 1=fg color, 2=bg color |
| `SHELL("cmd")` | Run shell command, returns output |
| `SHELL("cmd", ms)` | With timeout in ms (default 5000) |

**Escape sequences in strings:** `\"` `\n` `\t` `\\` `""`

**SHELL + SQLite.** The `sqlite3` CLI is the recommended way to add a database — see the *SQLite Database* page in the manual. When wrapping SQL in SHELL:
- Always append `2>&1`, or SQL errors disappear silently.
- Wrap the SQL with `\"`: `SHELL("sqlite3 db.sqlite \"SELECT * FROM users\" 2>&1")`.
- In paths use `/` or `\\` — never a single `\`.

### Keyboard Input
| Function | Returns | Notes |
|----------|---------|-------|
| `INKEY` | Key value or 0 | Non-blocking; simple polling (Esc to quit, "press a key"), not game controls |
| `KEYDOWN(key#)` | TRUE/FALSE | Held-key detection, graphics mode only; use this for controls |
| `WAITKEY(key#, ...)` | Key value | Blocks until key pressed; `WAITKEY()` = any key |

- **Layout-safe keys:** letters, digits, arrows, Space/Enter/Esc, F-keys, numpad and modifiers are the same on every layout — use these for controls. Main-keyboard punctuation (`+ - = , . /`) depends on the layout: never bind controls to `ASC("+")` or `ASC("-")`; use letters or `KEY_NUMPAD_PLUS#` / `KEY_NUMPAD_MINUS#`.
- Letters always return uppercase codes (`"a"` and `"A"` → `KEY_A#`), in both graphics and console mode.
- `KEYDOWN` follows the key *label* on the current layout, same as `INKEY`. If no key types a punctuation character without modifiers (e.g. `=` on a Finnish keyboard), `KEYDOWN` of that constant is always FALSE.
- Numpad Enter = `KEY_ENTER#`.
- `INKEY` consumes the key: read it once per loop pass (`LET k$ = INKEY`) and compare the variable. A second `INKEY` in the same pass returns 0.
- **Controls in graphics loops: use `KEYDOWN`, not `INKEY`.** In graphics mode `INKEY` keeps only the last key pressed since the previous call, so an earlier press can be replaced by a later one and lost (more likely in a slow frame). One action per press: `now$ = KEYDOWN(KEY_SPACE#)`, `IF now$ AND NOT was$ THEN ...`, `was$ = now$`. To wait for a key, use `WAITKEY`.
- Console mode: `INKEY`/`WAITKEY` return the typed character (except letters and special keys); numpad returns the typed digit, not `KEY_NUMPAD*#`.
- No real console (redirected stdin/stdout): console `INKEY`/`WAITKEY`/`SLEEP`/`CLS`/`CURPOS` stop with a line-numbered `Error at line N: ...` and exit code 1; piped `INPUT`/`LINE INPUT` still works.

### Mouse & Gamepad

> **Read `references/mouse-gamepad.md` before writing code that uses the mouse or a game controller.**

- Mouse (graphics mode only): `MOUSEX`, `MOUSEY`, `MOUSELEFT`, `MOUSERIGHT`, `MOUSEMIDDLE`, `MOUSEHIDE`, `MOUSESHOW`, `MOUSEWHEEL` (since 1.8).
- Gamepad (console and graphics): `GAMEPADS()`, `PADBUTTON(pad, PAD_A#)`, `PADAXIS(pad, PAD_LX#)`, `PADNAME(pad)`, `PADRUMBLE pad, strength, ms`. Pads are 0-based; a missing pad gives no input, never an error.

---

## User-Defined Functions

```basic
DEF FN Add$(a$, b$)
    RETURN a$ + b$
END DEF

PRINT FN Add$(5, 1)		' ✓ return value used
LET v$ = FN Add$(15, 1)	' ✓
FN Add$(5, 1, 10)		' ✗ ERROR — return value unused
```

- Scope is isolated (see *Critical Rules*). Touching a global array gives: `Global array G$ is not visible inside DEF FN - pass it as a parameter with ASJSON() and rebuild it with ASARRAY()`
- `DIM` inside a function creates a **fresh, empty, local** array on every call and every recursion level:
```basic
  DEF FN Count$(x$)
      DIM t$
      t$(x$) = 1
      RETURN LEN(t$())
  END DEF
  PRINT FN Count$(1)  ' 1
  PRINT FN Count$(2)  ' 1 (not 2)
```
- Parameters are passed **by value**
- Labels inside functions are local — GOTO/GOSUB cannot jump outside
- Recursion uses the real call stack, so thousands of levels can overflow it. GOSUB/RETURN uses a separate heap-based stack with no such limit.

---

## String Functions

| Function | Description |
|----------|-------------|
| `ASC(s$)` | ASCII code of first char |
| `ASC(s$, pos)` | ASCII code of char at 1-based `pos`; out of range (`pos < 1` or `pos > LEN(s$)`) → `0`. Prefer over `ASC(MID(s$, pos, 1))` in loops (no temp substring, ~35 % faster) |
| `CHR(n)` | Character from ASCII code |
| `INSTR(s$, search$)` | Position (1-based), 0=not found; case-sensitive. Start form `INSTR(start, s$, search$)`: `start` < 1 or > `LEN(s$)` → `0` |
| `INSTR(s$, search$, mode)` | mode: 0=case-insensitive, 1=case-sensitive |
| `INVERT(s$)` | Reverse string |
| `LCASE(s$)` / `UCASE(s$)` | Lower / upper case |
| `LEFT(s$, n)` / `RIGHT(s$, n)` | First/last n chars; `n <= 0` → `""`, `n >= LEN(s$)` → whole string |
| `LEN(s$)` | String length |
| `LTRIM(s$)` / `RTRIM(s$)` / `TRIM(s$)` | Strip whitespace |
| `MID(s$, start)` | Substring from start (1-based); `start` < 1 or > `LEN(s$)` → `""` |
| `MID(s$, start, len)` | Substring with length; `len` < 0 → runtime error (`MID: length must be 0 or more, got -1`); `len` past the end clamps to the tail |
| `REPEAT(s$, n)` | Repeat n times; `n <= 0` or empty string → `""`; result > 2147483647 chars → runtime error (`REPEAT: result too large (N characters)`) |
| `REPLACE(s$, a$, b$)` | Replace a$ with b$ in s$ |
| `SAME(a$, b$)` | 1 if identical, case-sensitive (`SAME("A", "a")` → `0`); numbers compare as text (`SAME("1.0", 1)` → `0`) — use `=` for numbers. Since 1.7 |
| `SPLIT(arr$, s$, sep$)` | Split into array (keys `0`..`count-1`), returns count. Array is emptied first. `arr$()` also accepted |
| `SRAND(n)` | Random alphanumeric string of length n (decimals dropped). `n = 0` → `""`; a negative n is a runtime error (`SRAND: length must be 0 or more, got -1`) |
| `STR(n)` | Number to string |
| `VAL(s$)` | String to number |
| `SHA256(s$)` | SHA256 hash (64-char hex) |
| `BASE64ENCODE(s$)` / `BASE64DECODE(s$)` | Base64 encode/decode |

---

## FSTRING — String Interpolation

`FSTRING(template$)` substitutes `{{-name-}}` placeholders with the value of variables, constants, or array elements.

```basic
LET name$ = "Krisu"
LET LEVEL# = 5
PRINT FSTRING("Hello {{-name$-}}, level {{-LEVEL#-}}")
' Output: Hello Krisu, level 5
```

The triple-character markers `{{-` and `-}}` are deliberately unusual. There is no escape syntax — literal `{{-...-}}` is always parsed as a placeholder.

| Form | Resolves to |
|------|-------------|
| `{{-var$-}}` | Variable `var$` |
| `{{-CONST#-}}` | Constant `CONST#` (built-ins like `{{-PI#-}}` work too) |
| `{{-arr$(0)-}}` | Element at numeric index `0` |
| `{{-arr$(i$)-}}` | Element at index from variable `i$` |
| `{{-arr$(KEY#)-}}` | Element at index from constant `KEY#` |
| `{{-arr$(name)-}}` | Element at literal string key `"name"` (no quotes inside FSTRING) |
| `{{-arr$(0, i$)-}}` | Multidimensional, mixed literal and variable indices |

**Index resolution** — for each comma-separated index, FSTRING checks:
1. Ends with `$` or `#` → variable / constant lookup. Halts if undefined.
2. Parses as a number → numeric index. `arr$(01)` and `arr$(1.0)` both resolve to key `1`.
3. Otherwise → literal string key.

So `{{-name-}}` (no suffix) is a literal array key, **not** variable `name$`. Always include the suffix.

**Notes:** Whitespace inside placeholders is trimmed. Numbers auto-stringify. FSTRING returns a value and must be used — a bare `FSTRING(...)` statement is an error. Undefined names, missing `-}}`, empty `{{--}}`, malformed or uninitialized array access all halt with a line-numbered message.

**Not supported:** arithmetic, function calls, nested lookups, or quoted literals inside placeholders. Pre-compute into a variable:

```basic
' ❌ WRONG
PRINT FSTRING("Total: {{-a$ + 5-}}")
PRINT FSTRING("Name: {{-UCASE(name$)-}}")
PRINT FSTRING("{{-arr$(arr2$(0))-}}")

' ✓ RIGHT
LET total$ = a$ + 5
LET upper$ = UCASE(name$)
LET k$     = arr2$(0)
PRINT FSTRING("Total: {{-total$-}}, Name: {{-upper$-}}, Item: {{-arr$(k$)-}}")
```

**Full example:**

```basic
DIM player$
    player$("name")  = "Krisu"
    player$("class") = "Bass"
    player$("level") = 99

DIM grid$
    grid$(1, 0) = "."
    grid$(1, 1) = "X"

LET row$ = 1

PRINT FSTRING("{{-player$(name)-}} the {{-player$(class)-}}, lvl {{-player$(level)-}}")
PRINT FSTRING("Row {{-row$-}}: [{{-grid$(row$, 0)-}}{{-grid$(row$, 1)-}}]")
END
' Output:
' Krisu the Bass, lvl 99
' Row 1: [.X]
```

---

## Math Functions

| Function | Description |
|----------|-------------|
| `ABS(n)` | Absolute value |
| `ATAN(n)` | Arc tangent |
| `ATAN2(y, x)` | Angle in radians from the positive x-axis to point (x, y) |
| `BETWEEN(n, min, max)` | TRUE if min ≤ n ≤ max |
| `INBETWEEN(n, min, max)` | TRUE if min < n < max (strict) |
| `CEIL(n)` / `FLOOR(n)` | Round up / down |
| `CINT(n)` | Round to nearest integer |
| `CLAMP(n, min, max)` | Constrain n to [min, max] |
| `COS(n)` / `SIN(n)` / `TAN(n)` | Trig (radians) |
| `DEG(rad)` / `RAD(deg)` | Radians ↔ degrees |
| `DISTANCE(x1,y1, x2,y2)` | 2D Euclidean distance |
| `DISTANCE(x1,y1,z1, x2,y2,z2)` | 3D Euclidean distance |
| `EXP(n)` | e^n |
| `INT(n)` | Truncate toward zero |
| `LERP(start, end, t)` | Linear interpolation (t: 0.0–1.0) |
| `LOG(n)` | Natural logarithm |
| `MAX(a, b)` / `MIN(a, b)` | Larger / smaller of two |
| `MOD(a, b)` / `a % b` | Remainder (function and operator forms are equivalent). `b = 0` → `0` |
| `POW(base, exp)` | Power |
| `RND(n)` | Random integer 0 to n-1 (n > 0) |
| `RND(0)` | Random float 0.0–1.0 |
| `ROUND(n)` | Nearest integer, half away from zero (`0.5→1`, `-0.5→-1`) — NOT banker's rounding |
| `SGN(n)` | Sign: -1, 0, or 1 |
| `SQR(n)` | Square root |

### Fast Trigonometry

About 20× faster than `SIN(RAD(x))`, 1-degree precision, ~5.6 KB memory. Use for raycasting, sprite rotation, particle systems — anything calling trig hundreds of times per frame.

```basic
FastTrig(TRUE)                      ' Enable lookup tables (must call first)
LET x$ = FastCos(45)                ' Degrees, auto-normalized 0–359
LET y$ = FastSin(90)
LET r$ = FastRad(180)               ' Deg→rad (no FastTrig needed)
FastTrig(FALSE)                     ' Free memory
```

---

## ISSET

`ISSET(name)` returns `1` if the named variable (`$`) or constant (`#`) is declared, `0` otherwise. The argument is **not evaluated**, so `ISSET(undef$)` safely returns `0`.

- **Scalars only.** `ISSET(arr$)` and `ISSET(arr$(0))` always return `0`, never an error.
- **Bare name only.** Expressions, string literals, numbers or an empty argument (`ISSET(a$ + b$)`, `ISSET("a$")`, `ISSET(42)`, `ISSET()`) error with "invalid parameter".
- **Suffix is part of the name:** `a$` and `A#` are different names.
- **`LET name$` without a value still counts as set.** ISSET reports declaration, not "has a meaningful value".

```basic
IF ISSET(playerName$) = FALSE THEN
    LET playerName$ = "Anonymous"
END IF
```

---

## Graphics & Sound

> **Read `references/graphics-sound.md` before writing any code that uses `SCREEN`, drawing, images, shapes, window text or sound.**

- `SCREEN 12` (640x480) or `SCREEN 0, w, h, "title"` opens the SDL2 window. Without `SCREEN` the program is a console program.
- In graphics mode: clear with `LINE (0,0)-(W,H), 0, BF`, draw text with `DRAWSTRING`, wrap each frame in `SCREENLOCK ON` / `SCREENLOCK OFF`.
- `LOADIMAGE` / `LOADSHAPE` / `LOADSOUND` return handles: store them in `#` constants.

---

## File I/O

> **Read `references/file-io.md` before writing code that works with files** (key=value parsing, `FILELIST`, paths).

- `FILEREAD`, `FILEWRITE`, `FILEAPPEND`, `FILEEXISTS`, `FILEDELETE`, `FILELIST`.
- Paths: use `/` or `\\`, never a single `\`. Relative paths start from the program folder (`PRG_ROOT#`).

---

## Network

> **Read `references/network.md` before writing any code that uses HTTP, an AI/LLM API or a local server.** It has the full rules, a tested AI API call pattern (OpenAI, Anthropic, Gemini, Mistral, Grok, local models) and a server loop.

- Client: `HTTPGET(url$ [, headers$ [, timeout_s]])`, `HTTPPOST(url$, body$ [, headers$ [, timeout_s]])`. Headers are an array: `headers$("Content-Type") = "application/json"`.
- A failed request does **not** stop the program: it returns `""` and `HTTPERROR` (no `$`) holds the reason. Check `HTTPERROR` before `ASARRAY`.
- Server: `STARTLISTEN port [, timeout_ms [, host$]]`, `GETREQUEST()`, `SENDRESPONSE text$`, `STOPLISTEN`. Answer every `GETREQUEST` with `SENDRESPONSE`.

---

## Arrays & JSON

> **Read `references/json-xml.md` for anything beyond this:** `LOADJSON`/`SAVEJSON`, JSON arrays vs objects, `true`/`false`/`null`, and XML (`ASXML`, `LOADXML`, feeds).

```basic
DIM data$
LET n$ = ASARRAY(data$, json$)          ' JSON string -> array, nested keys: data$("player,name"), data$("skills,0")
LET json$ = ASJSON(data$)               ' array -> JSON string
```

- `ASARRAY` adds to the array, it does not clear it: start clean with `DELARRAY data$` + `DIM data$`.
- `ASARRAY` on `""` (or on text that is not JSON/XML) stops the program.
- Keys are case-sensitive.

### Passing Arrays to Functions

Arrays are not visible inside DEF FN. Pass `ASJSON(arr$)` and rebuild with `ASARRAY` — the function gets a copy.

```basic
DEF FN Describe$(json$)
    DIM p$
    LET n$ = ASARRAY(p$, json$)
    RETURN p$("name") + " from " + p$("address,city")
END DEF

PRINT FN Describe$(ASJSON(player$))
```

---

## Date & Time, Arguments, Libraries

> **Read `references/program-system.md` for `TIME()` formats, delta-time loops, `ARGCOUNT`/`ARGS()`, and `INCLUDE` / `.bb` libraries.**

- `TIME()` / `TIME("dd.MM.yyyy")` give the date and time as text; `TICKS` = milliseconds since program start.
- **Graphics loops: no `SLEEP 16`.** VSync already paces the loop at `SCREENLOCK OFF`; use `TICKS` for timers and frame-rate-independent movement. `SLEEP ms` is for deliberate pauses and for console `INKEY` polling loops (`SLEEP 10`).
- `INCLUDE "file.bas"` inserts source, `INCLUDE "Lib.bb"` loads a compiled library (functions prefixed `LIB_name$`). No extension fallback.

---

## Program Structure

```basic
' ---- 1. FUNCTIONS (or INCLUDE) ----
DEF FN Clamp$(v$, lo$, hi$)
    IF v$ < lo$ THEN RETURN lo$
    IF v$ > hi$ THEN RETURN hi$
    RETURN v$
END DEF

' ---- 2. INIT — declare ALL constants & variables here ----
[inits]
    LET SCREEN_W# = 640
    LET SCREEN_H# = 480
    LET MAX_SPEED# = 5
    LET PLAYER_COLOR# = RGB(0, 255, 0)

    SCREEN 0, SCREEN_W#, SCREEN_H#, "My Game"

    LET x$ = 320
    LET y$ = 240
    LET running$ = TRUE

' ---- 3. MAIN LOOP ----
[main]
    WHILE running$
        IF INKEY = KEY_ESC# THEN running$ = FALSE
        GOSUB [sub:update]
        GOSUB [sub:draw]            ' SCREENLOCK OFF + VSync paces the loop to the monitor refresh rate
    WEND
    SOUNDSTOPALL
END

' ---- 4. SUBROUTINES (or INCLUDE) ----
[sub:update]
    IF KEYDOWN(KEY_LEFT#)  THEN x$ = x$ - MAX_SPEED#
    IF KEYDOWN(KEY_RIGHT#) THEN x$ = x$ + MAX_SPEED#
RETURN

[sub:draw]
    SCREENLOCK ON
        LINE (0,0)-(SCREEN_W#, SCREEN_H#), 0, BF
        CIRCLE (x$, y$), 10, PLAYER_COLOR#, 1
    SCREENLOCK OFF
RETURN
```

**Naming conventions:** variables `camelCase$`, constants `UPPER_SNAKE_CASE#`, functions `PascalCase$`, labels `[gameLoop]` for jump targets and `[sub:name]` for subroutines.

---

## IDE

> Not needed for writing code. **Read `references/ide.md` when the user asks about the editor** (menus, shortcuts, running or compiling, settings, "interpreter not found").

- `BazzBasic-IDE.exe` (editor) and `BazzBasic.exe` (interpreter) are separate programs; keep them in the same folder. F5 runs the program, Run menu also compiles to `.exe` / `.bb`.
