# Caveman2Cosmos: Assets/Python/Utilities/TextUtil.py – Exhaustive Technical & In‑Game Impact Analysis

Repository: caveman2cosmos/Caveman2Cosmos  
Commit: ab2022fee24c7f5e89e4d07d85076a682a69d413  
Blob SHA: 58ebcd9bdaa64d0b07f55b54de2de0aca9a73e5d  
File Path: Assets/Python/Utilities/TextUtil.py  

---

## 1. Purpose and Role in the Mod

`TextUtil.py` is a small Python 2 utility module that centralizes string handling operations required by the Civilization IV (Civ4) engine and UI within the Caveman2Cosmos (C2C) mod. It addresses:

1. Encoding and transcoding between Python `str` (byte strings) and `unicode` (wide strings) under Python 2.
2. Sanitizing strings to comply with limitations of the Civ4 executable (which is known to have partial or legacy encoding expectations, often Latin-1).
3. Reducing or normalizing accented or extended characters to ASCII fallbacks in situations where the game enforces ASCII (e.g., some UI widgets, file names, profile data).
4. Converting floating-point values to display-friendly text with trimmed trailing zeros.
5. Dynamically truncating text to fit within a pixel width constraint using the game interface API (via `CyInterface.determineWidth`).
6. (Commented-out) Potential functionality to strip markup-like literals (`<font=...>`, `<color=...>`, etc.) if re-enabled.

In practice, this module helps keep UI text safe, compact, and displayable without causing crashes, layout overflows, or unreadable glyph issues—especially in internationalization contexts where extended characters might appear but are not fully supported everywhere in the vanilla Civ4 rendering pipeline.

---

## 2. Imports and External Dependencies

### 2.1 Import Line
```python
from CvPythonExtensions import *
```

This is a wildcard import from the Civilization IV Python extension module (a compiled DLL-backed interface exposed to Python). Typical classes and functions in `CvPythonExtensions` include but are not limited to:
- `CyInterface` (used directly in this file)
- `CyGlobalContext` (not used here)
- `CyGame`, `CyPlayer`, `CyCity`, etc. (not used here)
- Constants (e.g., YieldTypes, CommerceTypes—none used here)

Only one specific symbol is instantiated here:  
```python
CyIF = CyInterface()
```
This object gives access to UI-related methods. The only method from it used in this module is:
- `determineWidth(text: str) -> int` – returns the pixel width of a rendered text string (including font tags).

No other imported symbols are referenced, though many are now in this module’s namespace due to the wildcard (`*`).

---

## 3. Global Objects

### 3.1 `CyIF`
```python
CyIF = CyInterface()
```
A single global instance used to measure text width inside `evalTextWidth`. This means:
- The module assumes the Civ4 engine is initialized when this file is loaded.
- If imported too early during game startup (rare), it could theoretically fail; in practice Civ4 mod load order ensures availability.

---

## 4. Detailed Function-by-Function Breakdown

Line numbers refer to the retrieved file.

### 4.1 `convertToUnicode(s)` (Lines 9–13)

```python
def convertToUnicode(s):
    if isinstance(s, str):
        return s.decode("iso8859")
    return s
```

#### Purpose:
Converts a Python 2 byte string (`str`, assumed encoded as ISO-8859-1 / Latin-1) to a `unicode` object. If input is already `unicode` or not a string type (e.g., `None`, numbers), it returns the value unchanged.

#### Observations:
- The comment above (line 9) states: “decode it using utf-8,” but the actual code uses `"iso8859"`. This is a **documentation mismatch** and could confuse future maintenance.  
- `"iso8859"` is shorthand for "ISO-8859-1" (Latin-1). This is consistent with later comment in `convertToStr`.
- No error handling: if `s` contains bytes outside Latin-1, decode would raise an exception. However, Latin-1 covers the full 0–255 range, so decoding arbitrary single-byte data generally succeeds (it maps bytes directly).

#### In-Game Impact:
Used before inserting text into UI widgets that expect Unicode. Example usage (from `CvOptionsScreen.py`, see Section 6) ensures that user profile path or names containing extended characters render correctly.

#### Edge Cases:
- Passing `None` returns `None` (likely tolerated).
- Already-unicode strings remain unchanged—idempotent for unicode types.
- Misleading comment could prompt someone to “fix” it incorrectly and break German / accented characters.

---

### 4.2 `convertToStr(txt)` (Lines 15–27)

```python
def convertToStr(txt):
    if isinstance(txt, unicode):
        i = 0
        length = len(txt)
        while i < length:
            ordinal = ord(txt[i])
            if ordinal > 255:
                txt = txt[:i] + '?' + txt[i+1:]
            i += 1
        # Toffer - "iso8859" = "latin-1". Tried UTF-8 here, caused problem for german characters like "ß".
        return txt.encode("iso8859")
    return txt
```

#### Purpose:
Converts a `unicode` object to a byte string encodable in ISO-8859-1. Any characters outside the Latin-1 range (`codepoint > 255`) are replaced with `'?'`.

#### Mechanics:
1. Iterates char-by-char (O(n)), replacing extended characters not encodable in Latin-1.
2. Encodes using `"iso8859"` (Latin-1).
3. If input is already a `str` (byte string), returns it unchanged (no validation).

#### Design Motivation:
The Civ4 executable and some APIs historically balk at multibyte UTF-8 sequences or wide characters in some contexts (menus, filenames, internal logs). Constraining to Latin-1 reduces risk of rendering glitches or crashes.

#### Potential Issues:
- This two-step “sanitize then encode” is redundant; Python’s `encode('latin-1', 'replace')` would achieve similar in one call.
- It does not consider normalization (e.g., combining diacritics).
- It uses string slicing repeatedly (inefficient for large strings).
- Replacing >255 but allowing 128–255 range means characters like `ß`, `ö`, `ç` are preserved—intended.

#### In-Game Impact:
Guarantees safe passage of text into subsystems requiring 8-bit encodings (e.g., certain UI overlays, logs, engine callbacks).

---

### 4.3 `convertToAscii(txt)` (Lines 29–52)

```python
def convertToAscii(txt):
    txt = convertToStr(txt)
    accent = [
        ('à', 'a'), ('ä', 'a'), ('â', 'a'),
        ('é', 'e'), ('è', 'e'), ('ê', 'e'),
        ('ù', 'u'), ('û', 'u'), ('ü', 'u'),
        ('ô', 'o'), ('õ', 'o'), ('ö', 'o'),
        ('ç', 'c'), ('î', 'i'), ('ï', 'i'),
        ('ß', 'ss')
    ]
    while accent:
        a, b = accent.pop()
        txt = txt.replace(a, b)
    i = 0
    length = len(txt)
    while i < length:
        ordinal = ord(txt[i])
        if ordinal > 128:
            txt = txt[:i] + '?' + txt[i+1:]
        i += 1
    return txt
```

#### Purpose:
Produces a strictly (mostly) ASCII representation of text for contexts where the Civ4 executable enforces ASCII (the comment references this constraint). It:
1. Converts to Latin-1-safe bytes via `convertToStr`.
2. Replaces a predefined set of accented characters with ASCII approximations.
3. Replaces any remaining characters with ordinal > 128 by `'?'`.

#### Behavior Details:
- The `accent` list is processed in reverse order due to `pop()` (LIFO). The first replacement applied is for `('ß','ss')`, then `('ï','i')`, etc. Order does not create conflicts here (no overlapping targets).
- Only the listed accented characters are normalized; others (like `á`, `ô` is present, but e.g. `ñ` is missing) become `'?'` later.
- The threshold `>128` (not `>=128`) means character with ordinal 128 (if present) is retained. In Latin-1, 128 is a control character; this is probably an oversight.

#### Improvement Opportunities:
- Could use Unicode normalization (`unicodedata.normalize`) if staying in Python 2.
- Could expand mapping table.
- Replace loop slicing with list builder or `bytearray` for performance.

#### In-Game Impact:
Ensures safe rendering in tooltips, panel titles, or external file outputs that might choke on extended characters. Prevents UI misalignment caused by non-renderable glyph placeholders generated by the engine itself.

---

### 4.4 `floatToString(fFloat, iMaxDecimal=2)` (Lines 59–78)

```python
def floatToString(fFloat, iMaxDecimal=2):
    if not fFloat: return ""
    i = iMaxDecimal
    szRaw = str(fFloat)
    index = szRaw.find(".")
    if index == -1:
        return szRaw
    if index + i > len(szRaw)-1:
        i = len(szRaw) - 1 - index
    while True:
        if not i:
            return szRaw[:index]
        elif szRaw[index + i] != "0":
            iRange = index + i + 1
            break
        i -= 1
    szString = ""
    for index in xrange(iRange):
        szString += szRaw[index]
    return szString
```

#### Purpose:
Formats a float into a string with up to `iMaxDecimal` places, trimming trailing zeros and discarding the decimal part entirely if all zeros. Unlike Python's `format` specifiers, it manually manipulates the raw string.

#### Algorithm Walkthrough:
1. `if not fFloat: return ""` – Returns empty string for `0.0`, `0`, `None`, or `False`. This is likely unintended for legitimate numeric zero (loss of information).
2. Converts float to its default string form (Python 2 float formatting, e.g., `1.230000` or `3.5`).
3. Locates decimal point; if absent, returns whole number text.
4. Adjusts `i` if requested precision exceeds available digits.
5. Walks backward (by decrementing `i`) to find the last non-zero digit in the decimal portion.
6. Builds the truncated substring manually (character-by-character concatenation—inefficient).
7. Returns truncated form:
   - Example: `floatToString(1.2000,2)` → `"1.2"`
   - Example: `floatToString(1.0001,2)` → `"1"` (since second decimal digit is '0' and first is '0', but logic retains none when all zeros).
   - Example: `floatToString(0.0)` → `""` (arguably a bug).

#### Issues / Edge Cases:
- Zero suppression may break UI expectations where `0` should display.
- Scientific notation (`1e-06`) would behave unexpectedly (no decimal '.' found — returns `"1e-06"` raw).
- Performance: concatenation in a loop is O(n^2) in worst-case; could use slicing directly.
- Rounding is not performed; truncation only. `1.299` with `iMaxDecimal=2` → `"1.29"` if existing string already prints `1.299` – Python’s default float string gives up to 12 digits; could produce longer-than-intended preciseness if binary float artifacts appear.

#### In-Game Impact:
Used likely for UI display of yields, probabilities, growth rates, etc., where trailing zeros are aesthetically trimmed. The silent suppression of 0-values could hide informative data fields.

---

### 4.5 `evalTextWidth(iMax, uFont, szTxt)` (Lines 80–113)

```python
def evalTextWidth(iMax, uFont, szTxt):
    iWidth = CyIF.determineWidth(uFont + szTxt)
    if iWidth > iMax:
        iChange = iCrop = len(szTxt)/2
        iChange = iCrop/2
        iMaxCrop = 0
        bLast = False
        while True:
            iWidth = CyIF.determineWidth(uFont + szTxt[:iCrop])
            if iWidth > iMax:
                iCrop -= iChange
            else:
                if iCrop > iMaxCrop:
                    iMaxCrop = iCrop
                iCrop += iChange
            if iChange:
                if iChange == 3:
                    iChange = 2
                elif iChange == 1:
                    if bLast:
                        iChange = 0
                    bLast = True
                else:
                    iChange /= 2
            else:
                return uFont + szTxt[:iMaxCrop] + "."
    return uFont + szTxt
```

#### Purpose:
Ensures a text string (with font tag) fits within `iMax` pixel width. If not, truncates and appends a period (`"."`) as a truncation marker (note: not an ellipsis).

#### Parameters:
- `iMax` (int): Maximum allowed pixel width.
- `uFont` (string): A font tag prefix (e.g., `<font=2>` or some internal token Civ4 interprets).
- `szTxt` (string): The text content to fit.

#### Internal Process:
1. Measures full width using `CyIF.determineWidth`.
2. If already within limit → returns original.
3. If too wide:
   - Initializes `iCrop = len(szTxt)/2` (integer division in Python 2).
   - Sets `iChange = iCrop/2`.
   - Implements a custom binary-ish search, adjusting `iCrop` upward or downward depending on measured width.
   - Tracks `iMaxCrop` = largest valid (fitting) prefix length found so far.
   - Adjusts `iChange`:
     - Halves it (`iChange /= 2`) unless it reaches small thresholds (special handling for 3 → 2, then 1 transitions).
     - Uses `bLast` flag to ensure loop termination after stabilization.
4. When `iChange` reaches 0, returns truncated string + `"."`.

#### Observations:
- The algorithm is a non-standard binary search with some ad hoc dampening steps for small values (3 → 2).
- Does not account for the width of the appended `"."` when finalizing; this can (slightly) overflow `iMax`.
- If `szTxt` is very short, edge behavior is still safe (just returns original).
- Complexity roughly O(log n * W) where W is cost of width measurement, but due to extra steps it can be slightly more.

#### In-Game Impact:
Prevents UI widget overflow (e.g., option labels, city screen entries, diplomacy headers). Ensures readability and layout stability. The use of a single period rather than an ellipsis may slightly reduce clarity that the text was truncated.

#### Potential Enhancements:
- Replace with a true binary search.
- Pre-calculate period width and ensure final string including period fits.
- Provide an ellipsis if enough space exists (`"..."`).
- Cache width results for repeated truncations of similar prefixes (not currently done).

---

### 4.6 (Commented-Out) `stripLiterals` (Lines 115–126)

```python
'''
def stripLiterals(txt, literal):
    # The literal argument can be: "font", "color", "link", etc. Caps lock does matter.
    start = "<%s=" % literal
    txt = txt.replace("</%s>" % literal, "")
    i1 = txt.find(start)
    if i1 > -1:
        while i1 > -1:
            i2 = txt.find(">", i1)
            txt = txt[:i1] + txt[i2+1:]
            i1 = txt.find(start)
    return txt
'''
```

#### Intended Purpose:
Remove markup-like tagged segments for a given literal (e.g., `<font=2>...</font>`, `<color=...>...</color>`), while keeping inner text.

#### Behavior (if enabled):
- Removes closing tags: `</literal>`
- Iteratively finds opening tags starting with `<literal=` and strips entire tag element.
- Does NOT remove the content between opening and closing tags (unlike a full markup stripper). It targets only the tags themselves.

#### Reason Possibly Disabled:
- Not needed currently.
- Risk of unintended stripping if tags appear in user content.
- Might have been superseded by other formatting utilities.

#### In-Game Relevance:
If re-enabled, could clean text blobs before measuring or exporting (e.g., for logging or searching), but currently non-functional.

---

## 5. Game Engine Interactions

### 5.1 Encoding Constraints
Civ4 (originally 2005–2007 tech) has partial Unicode handling. Many UI surfaces accept Latin-1. Using `iso8859` ensures consistent single-byte mapping, avoiding multi-byte issues in Python 2's `utf-8` encoding when the game engine reads raw buffers.

### 5.2 Text Measurement
`CyInterface.determineWidth` calls into the engine's font manager to compute pixel width. Prepending `uFont` string (likely something like `<font=2>`) instructs the engine to use a particular font size. The width measurement includes formatting markup.

### 5.3 UI Reliability
Failing to constrain width or encoding could result in:
- Overlapping UI elements.
- Crashes or assertion failures (rare but possible).
- Garbled displays in non-English languages.

---

## 6. Verified External Usage (Based on Retrieved Search Result)

A code search (limited result window) reveals usage of `convertToUnicode` in:  
File: `Assets/Python/Screens/CvOptionsScreen.py` (lines shown in tool result)  
Example snippet (abridged):

```python
szEditBoxDesc = ""
if (UserProfile.getMusicPath() != ""):
    szEditBoxDesc = TextUtil.convertToUnicode(UserProfile.getMusicPath())
self.getTabControl().setText("CustomMusicEditBox", szEditBoxDesc)

self.getTabControl().setText("ProfileNameEditBox", TextUtil.convertToUnicode(UserProfile.getProfileName()))
```

#### Interpretation:
- Raw user-profile or path strings (likely byte strings) are normalized to `unicode` before insertion into UI edit boxes (preventing malformed text with extended characters).
- This confirms the module’s role in bridging user/system data and GUI presentation.

#### Limitation Notice:
The search result set returned is incomplete due to inherent result capping in the retrieval mechanism. There are likely additional usages (e.g., in diplomacy screens, advisor panels, logging utilities) not visible here.

---

## 7. Edge Cases, Risks, and Technical Debt

| Area | Issue | Impact | Suggested Improvement |
|------|-------|--------|-----------------------|
| Encoding Comment | Mismatch: says UTF-8; uses ISO-8859 | Confusion | Update comment or parameter |
| `convertToStr` inefficiency | Manual loop + slicing | Performance overhead for large strings | Use `txt.encode('latin-1','replace')` |
| `convertToAscii` limited mapping | Only a handful of accents | Loses fidelity | Expand mapping / use normalization |
| Float formatting | `0` → `""` | Data loss / ambiguous UI | Explicitly test `if fFloat is None:` instead |
| Width truncation | Doesn't account for added period width | Possible off-by-few-pixels overflow | Measure period width; adjust cutoff |
| Binary search imitation | Custom ad hoc logic | Harder to maintain | Replace with canonical binary search |
| Wildcard import | Namespace pollution | Readability & risk of shadowing | Import only needed names |
| Commented function | Dead code retained | Clutter | Remove or re-enable with tests |

---

## 8. Potential In-Game Symptoms If Removed or Broken

| Function | Symptom if Broken |
|----------|-------------------|
| `convertToUnicode` | Garbled extended characters in UI fields; possible failure when game expects Unicode |
| `convertToStr` | Crashes or mis-encoded text in logs/file I/O or ASCII-only UI layers |
| `convertToAscii` | Rendering anomalies where engine insists on ASCII; risk of undefined glyph boxes |
| `floatToString` | Inconsistent numeric formatting; trailing zeros clutter; zero values may appear where mod authors intentionally suppressed them |
| `evalTextWidth` | Overflow text overlapping UI elements, broken layout, clipped text without indication |

---

## 9. Suggested Refactored Equivalents (Conceptual Only)

(Not modifying live code—just conceptual guidance.)

```python
def convert_to_unicode(s):
    if isinstance(s, str):
        # Explicit Latin-1 decode (documented)
        return s.decode('latin-1')
    return s

def convert_to_str(u):
    if isinstance(u, unicode):
        return u.encode('latin-1', 'replace')
    return u

_ASCII_MAP = {
    u'à':'a', u'ä':'a', u'â':'a',
    u'é':'e', u'è':'e', u'ê':'e',
    u'ù':'u', u'û':'u', u'ü':'u',
    u'ô':'o', u'õ':'o', u'ö':'o',
    u'ç':'c', u'î':'i', u'ï':'i',
    u'ß':'ss'
}

def to_ascii(txt):
    u = convert_to_unicode(txt)
    out = []
    for ch in u:
        if ch in _ASCII_MAP:
            out.append(_ASCII_MAP[ch])
        elif ord(ch) < 128:
            out.append(ch)
        else:
            out.append('?')
    return ''.join(out).encode('ascii')
```

(For documentation clarity and performance.)

---

## 10. Interoperability Considerations

- Python 2 vs Python 3: Current code is Python 2-specific (`unicode`, `xrange`). A future migration would require:
  - Replacing `unicode` with `str`.
  - Replacing `str` (byte) assumptions with `bytes`.
  - Removing manual encoding checks in favor of robust utilities.
- Civ4 engine constraints make full Unicode adoption non-trivial; thus the pragmatic Latin-1 approach remains justified.

---

## 11. Completeness Disclaimer

All direct observations above are based strictly on:
- The exact file contents at commit `ab2022fee24c7f5e89e4d07d85076a682a69d413`.
- A limited code search result showing usage in `CvOptionsScreen.py`.

There may be additional usages, patterns, or dependencies elsewhere in the repository not surfaced in the retrieved results. The analysis does not omit any details present in the supplied file content.

---

## 12. Full Source (For Reference Integrity)

(Exact file content with line numbers already documented earlier; reproduced here without numbers for continuity.)

```python
from CvPythonExtensions import *

CyIF = CyInterface()

############
# Encoding #
############
# if the string is non unicode, convert it to unicode by decoding it using utf-8
def convertToUnicode(s):
    if isinstance(s, str):
        return s.decode("iso8859")
    return s

# if the string is unicode, convert it to str by encoding it using utf-8
def convertToStr(txt):
    if isinstance(txt, unicode):
        i = 0
        length = len(txt)
        while i < length:
            ordinal = ord(txt[i])
            if ordinal > 255:
                txt = txt[:i] + '?' + txt[i+1:]
            i += 1
         # Toffer - "iso8859" = "latin-1". Tried UTF-8 here, caused problem for german characters like "ß".
        return txt.encode("iso8859")
    return txt

# Used to reduce text to ascii, exe enforce ascii in some cases.
def convertToAscii(txt):
    txt = convertToStr(txt)
    # convert to ascii equivalent where possible.
    accent = [
        ('à', 'a'), ('ä', 'a'), ('â', 'a'),
        ('é', 'e'), ('è', 'e'), ('ê', 'e'),
        ('ù', 'u'), ('û', 'u'), ('ü', 'u'),
        ('ô', 'o'), ('õ', 'o'), ('ö', 'o'),
        ('ç', 'c'), ('î', 'i'), ('ï', 'i'),
        ('ß', 'ss')
    ]
    while accent:
        a, b = accent.pop()
        txt = txt.replace(a, b)
    # get rid of any "above ascii ordinals" that may be left here.
    i = 0
    length = len(txt)
    while i < length:
        ordinal = ord(txt[i])
        if ordinal > 128:
            txt = txt[:i] + '?' + txt[i+1:]
        i += 1
    return txt


###########
# Utility #
###########

def floatToString(fFloat, iMaxDecimal=2):
    if not fFloat: return ""
    i = iMaxDecimal
    szRaw = str(fFloat)
    index = szRaw.find(".")
    if index == -1:
        return szRaw
    if index + i > len(szRaw)-1:
        i = len(szRaw) - 1 - index
    while True:
        if not i:
            return szRaw[:index]
        elif szRaw[index + i] != "0":
            iRange = index + i + 1
            break
        i -= 1
    szString = ""
    for index in xrange(iRange):
        szString += szRaw[index]
    return szString

def evalTextWidth(iMax, uFont, szTxt):
    #print "evalTextWidth: " + szTxt
    iWidth = CyIF.determineWidth(uFont + szTxt)
    #print ("iMax", iMax)
    #print ("iWidth", iWidth)
    if iWidth > iMax:
        iChange = iCrop = len(szTxt)/2
        iChange = iCrop/2
        iMaxCrop = 0
        bLast = False
        while True:
            #print ("iCrop", iCrop)
            #print szTxt[:iCrop]
            iWidth = CyIF.determineWidth(uFont + szTxt[:iCrop])
            #print ("iWidth", iWidth)
            #print ("iChange", iChange)
            if iWidth > iMax:
                iCrop -= iChange
            else:
                if iCrop > iMaxCrop:
                    iMaxCrop = iCrop
                iCrop += iChange
            if iChange:
                if iChange == 3:
                    iChange = 2
                elif iChange == 1:
                    if bLast:
                        iChange = 0
                    bLast = True # I'm not sure if the extra step is necessary...
                else:
                    iChange /= 2
            else:
                return uFont + szTxt[:iMaxCrop] + "."
    return uFont + szTxt

'''
def stripLiterals(txt, literal):
    # The literal argument can be: "font", "color", "link", etc. Caps lock does matter.
    start = "<%s=" % literal
    txt = txt.replace("</%s>" % literal, "")
    i1 = txt.find(start)
    if i1 > -1:
        while i1 > -1:
            i2 = txt.find(">", i1)
            txt = txt[:i1] + txt[i2+1:]
            i1 = txt.find(start)
    return txt
'''
```

---

## 13. Summary

`TextUtil.py` is a foundational low-level text handling helper for Caveman2Cosmos. It mitigates encoding pitfalls, ensures UI fit constraints, and applies reductive transformations necessary for compatibility with the Civ4 game engine. While small, it underpins reliable display and formatting of player-facing strings across multiple screens (as evidenced by at least one external usage). Some technical debt (comment mismatches, performance inefficiencies, potential logic quirks) could be addressed for modernization or Python 3 migration planning—but within the Civ4 modding ecosystem constraints, its current approach is practical and functional.

