# Making-Player-to-collect-the-ammo


##  Aim
To implement a gameplay feature where the player collects ammo pickups in the game world. Upon collecting ammo, the player's ammo count increases, enabling more bullet spawns (shots).

---

## Procedure

### 1. Setup Player Character

- Open your `PlayerCharacter` Blueprint.s
- Add a new **Integer** variable named `AmmoCount`.
- Set an initial default value (e.g., `AmmoCount = 10`).
- Ensure you have a shooting mechanism in place that uses `AmmoCount` to determine if a bullet can be fired.

### 2. Create Ammo Pickup Blueprint

- Go to the Content Browser → Right-click → **Blueprint Class** → Select **Actor** → Name it `BP_AmmoPickup`.
- Add components:
  - **Static Mesh**: Representing the ammo (e.g., a bullet or crate).
  - **Sphere Collision**: To detect overlap with the player.
- In the Event Graph of `BP_AmmoPickup`:
  - Use `OnComponentBeginOverlap` on the Sphere Collision.
  - Cast to `PlayerCharacter`.
  - Increase the player’s `AmmoCount` (e.g., `AmmoCount += 5`).
  - Optionally, play a pickup sound or effect.
  - Destroy the ammo pickup actor.

### 3. Update Shooting Logic (Optional)

- In your player’s shooting logic:
  - Before spawning a bullet, check `if AmmoCount > 0`.
  - If true:
    - Spawn bullet.
    - Decrease `AmmoCount` by 1.

### 4. Place Ammo in the World

- Drag instances of `BP_AmmoPickup` into your level from the Content Browser.
- Adjust position, mesh, and pickup range as needed.

---

## Output


<img width="1260" height="548" alt="image" src="https://github.com/user-attachments/assets/4c39ae7a-f262-4bed-a5f5-df1ce917d63c" />

<img width="1204" height="737" alt="image" src="https://github.com/user-attachments/assets/3585e8f6-55e8-4987-8600-0596024b864b" />

<img width="1248" height="615" alt="image" src="https://github.com/user-attachments/assets/7a4030e0-28e4-47b5-9282-bcf457934ef4" />

<img width="1010" height="662" alt="image" src="https://github.com/user-attachments/assets/6c8834ed-9a98-4c8f-b3b1-8b738a08503c" />


##  Result

- The player starts with a limited number of bullets.
- When the player overlaps with an ammo pickup:
  - The ammo is collected.
  - The player's `AmmoCount` increases.
- The player can now fire additional bullets based on the updated ammo count.
