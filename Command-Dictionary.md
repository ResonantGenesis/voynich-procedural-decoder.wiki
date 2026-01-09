# Procedural Command Dictionary

Based on computational analysis of the EVA text, we have mapped the following tokens to geometric instructions.

## Prefixes (Operators)

| Prefix | EVA | Frequency | Proposed Function | Logic |
| :--- | :--- | :--- | :--- | :--- |
| **4** | `q` | High | **Rotate / Step** | Always appears at start of tokens. Drives the cursor forward (Theta + 15°). |
| **8** | `d` | High | **Origin / Anchor** | Often appears as `8am`. Functions as a terminator or resets the cursor to (0,0). |
| **2** | `s` | Medium | **Layer / Sector** | Often appears in dense blocks, possibly denoting a specific ring or layer. |

## Suffixes (Variables)

| Suffix | EVA | Target | Proposed Function | Logic |
| :--- | :--- | :--- | :--- | :--- |
| **89** | `89` | **Outer Ring** | **Radius = 89** | Tokens ending in 89 plot perfectly to the outer edge of the spiral. |
| **9** | `9` | **Inner Ring** | **Radius = 30** | Tokens ending in 9 plot to the inner cluster. |
| **8** | `8` | **Mid Ring** | **Radius = 60** | Appears less frequently, maps to the middle band. |

## Common Routines

* **`4ofcc89`**: The most common "Function Call." Translates to: `[ROTATE] [ORIGIN F] [WEAVE CC] [RADIUS 89]`.
* **`8am`**: The most common "Terminator." Likely means `END STEP` or `RETURN`.