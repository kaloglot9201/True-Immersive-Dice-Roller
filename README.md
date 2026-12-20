# True Immersive Dice Roller

A lightweight, experimental dice roller script for **AI Dungeon** designed for pure narrative immersion.

Instead of cluttering your visible adventure log with system text, **True Immersive Dice Roller** strips roll commands from your input, binds the results to a normalized hash of your action, and injects them silently into the AI context.

---

## Key Features

* **Zero Story Clutter:** !roll commands are removed from the visible story text while the full roll breakdown is shown privately in state.message.
* **Retry-Safe Hash Cache:** Results are stored in a 10-entry FIFO cache (MAX_CACHE = 10) keyed to a normalized 32-bit FNV-1a hash of your line. Pressing **Retry** or slightly editing your action preserves the exact same roll result.
* **Flexible Dice Syntax:** Supports standard dice, chained arithmetic modifiers, keep-highest (k), drop-highest (d), and multiple inline rolls per turn.

---

## How to Use

Include !roll followed by a dice formula anywhere inside an action or dialogue line containing narrative text (note: turns with only !roll and no story text will not be cached or sent to the AI):

| Command Example | Description |
| :--- | :--- |
| !roll 1d20 | Standard single die roll |
| !roll 2d6+4 | Roll with positive modifier |
| !roll 1d20+5-2 | Roll with chained modifiers |
| !roll 2d20k1 | Keep highest 1 (Advantage) |
| !roll 4d6k3 | Keep highest 3 |
| !roll 2d20d1 | Drop highest 1 (Disadvantage) |
| !roll 4d6d3 | Drop highest 3 |
| !clearrolls | Wipes the stored roll cache and clears the roll history log |

* **Multiple Rolls:** You can trigger several !roll commands on the same line or across multiple lines in a single turn.
* **Limits:** 1 to 100 dice per roll, 1 to 1000 sides per die.

---

## Recommended AI Instructions / Author Note

To ensure the AI respects the injected roll results without generating fake rolls of its own, add the following line to your **AI Instructions** or **Author Note**:

    When an action includes (system: ... | Result: X), treat it as an authoritative dice roll outcome that determines the success or failure of that action, and never generate (system: ...) tags yourself.

**Note on Model Behavior:** Depending on the model (particularly DeepSeek), aggressive wording around dice tags in AI Instructions may occasionally cause the AI to mimic the (system: ...) format in its output.

---

## How It Works Under the Hood

1. **Input Phase (processInputDice):**
   * Checks for !clearrolls and wipes state.diceCache, state.diceOrder, and state.diceLog.
   * Parses and evaluates all valid !roll tokens on each line, formatting them as (system: formula [kept] mods | Result: total).
   * Strips the commands from the player text, normalizes the remaining line (removing > You / > You say prefixes, punctuation, and normalizing I/you/my/your pronouns), and hashes it via hash32.
   * Saves the result in state.diceCache (up to 10 entries) and updates state.message with the recent roll log.
2. **Context Phase (injectContextDice):**
   * Splits the outgoing context into lines, hashes each normalized line, and appends the matching (system: ... | Result: X) tag to the end of the line exclusively inside the prompt sent to the LLM.

---

## Known Limitations

* **Empty Roll Turns:** Submitting !roll 1d20 with no accompanying narrative text produces an empty normalized string; the result displays in state.message for the player, but is not cached or injected into Context.
* **Duplicate Phrase Collisions:** Submitting two identical normalized lines with different rolls within the 10-entry cache window overwrites the older roll under the same hash.
