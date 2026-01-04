# PickUpExp

# Unity Scripts Collection and Unity inspector setup — EXP Collectables + Simple Top-Down Movement 

## 1) Project overview (what this Unity project is)
This project provides a basic setup for a simple (often top-down) character controller and “EXP orb” style collectables:
- **Player moves in 2D** using Horizontal/Vertical input axes.
- **EXP collectable orbs** wait briefly, then **home toward the player** when the player is within an attraction range.
- When the player touches an orb, the orb is **destroyed** (and can optionally award EXP via a stats script).

This is a common foundation for arcade/top-down action games (e.g., vampire-survivor-like pickups) or simple prototypes.

---

## 2) Script descriptions 

### ExpCollectable.cs
Controls an EXP orb / pickup behavior.

**What it does**
- Finds the player at runtime using `GameObject.FindGameObjectWithTag("Player")`.
- Uses a **short delay (~1 second)** before the orb can start homing (`timer` / `moveToPlayer`).
- After the delay:
  - Sets the orb’s `Rigidbody2D.gravityScale` to `0`
  - Checks the distance to the player.
- If the player is within `attractionRange`, the orb moves toward the player by setting `rb.linearVelocity = direction * speed`.
- If the player is out of range, the orb stops (`rb.linearVelocity = Vector2.zero`).
- When the player enters its trigger collider, it destroys itself.
  - There’s a commented-out line where you’d add EXP to a player stats component:
    `other.GetComponent<PlayerStats>().currentExp += expValue;`

**Key Inspector values**
- `speed`: how fast the orb homes.
- `attractionRange`: how close the player must be before the orb moves.
- `expValue`: how much EXP this orb gives (useful per prefab type).

---

### `SimplePlayerMovement.cs`
Moves a player object directly using input axes.

**What it does**
- Reads:
  - `Input.GetAxis("Horizontal")`
  - `Input.GetAxis("Vertical")`
- Moves the player every frame using:
  `transform.Translate(horizontal * Time.deltaTime, vertical * Time.deltaTime, 0);

---

## 3) How to set up the project in the Unity Inspector

### A) Player setup (SimplePlayerMovement)
1. Create / select your Player GameObject
2. Add:
   - `SimplePlayerMovement.cs`
3. Tag the player:
   - Set the Player GameObject tag to **Player**
   - (Required for `ExpCollectable` to find the player)
4. (Recommended for pickup triggers) Add:
   - **Collider2D** (e.g., CircleCollider2D)
     - **Not** set as trigger (see notes below)

---

### B) EXP Orb / Collectable prefab setup (ExpCollectable)
1. Create a new GameObject (e.g., `ExpOrb`)
2. Add components:
   - `ExpCollectable.cs`
   - **Rigidbody2D**
     - `Body Type`: Dynamic (common for pickups)
     - `Gravity Scale`: Script sets it to 0 after homing starts
   - **Collider2D** (CircleCollider2D is typical)
     - Set **Is Trigger = true** (recommended)
3. Ensure the orb is on a layer that can interact with the player collider (default is fine).

#### Inspector fields to set on `ExpCollectable`
- `speed` (e.g., 5)
- `attractionRange` (e.g., 5)
- `expValue` (e.g., 1 per orb, higher for rarer orbs)

**Do NOT manually assign `player` or `rb`**
- This script auto-finds the player by tag and auto-grabs its own Rigidbody2D in `Start()`.

---

### C) Trigger / collision rules (important)
The orb uses `OnTriggerEnter2D`, which requires:
- The orb’s collider set to **Is Trigger = true**
- And **at least one** of the two interacting objects must have a **Rigidbody2D**.

Recommended setup:
- Orb: Rigidbody2D + Trigger Collider2D 
- Player: Collider2D (optional Rigidbody2D)

If your player has no Rigidbody2D, it can still work because the orb has one.
If it’s not triggering, check:
- Player tag is **Player**
- Orb collider is **Is Trigger**
- Both objects are on layers that can collide (Project Settings → Physics2D)


---

## Files included
- `ExpCollectable.cs` — EXP orb homes toward player within range, destroys on pickup
- `SimplePlayerMovement.cs` — basic 2D movement using Horizontal/Vertical axes
