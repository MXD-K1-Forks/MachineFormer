

# Machine Mayhem: A Mechanical Platformer

Create an immersive 2D platformer game with a **steampunk/industrial machines** theme. The game features 20 levels, upgradeable weapons, diverse machine-themed monsters, and a stunning mechanical start screen. Built as an HTML5 Canvas app optimized for both desktop and mobile.

## App Type: HTML5 Canvas App

This is a graphics-heavy 2D platformer game requiring sprite rendering, physics, collision detection, particle effects, and smooth animation loops — perfect for HTML5 Canvas with a custom game engine.

## Visual Theme & Styling

- **Color palette**: Deep iron grays (#2a2a2e), burnished copper (#b87333), brass gold (#d4a843), steam white (#e8e0d4), riveted steel blue (#4a6670), warning red (#c13030), toxic green (#4aba6a)
- **Background art**: Layered parallax scrolling with industrial factories, smokestacks belching steam, massive gears turning in the background, chains, pipes, and conveyor belts
- **UI styling**: All menus and HUD elements styled as riveted metal plates with bolted edges, pressure gauges for health, steam vents as visual effects, gear-tooth borders
- **Font style**: Industrial stencil-style font (use a web-safe fallback), monospace for stats
- **Particle effects**: Steam puffs, sparks from grinding metal, oil drips, electrical arcs, smoke trails

## Start Screen / Main Menu

### Mechanical Title Screen
- **Animated title**: "MACHINE MAYHEM" assembled letter-by-letter by mechanical arms, with gears interlocking behind the text, pistons pumping, and steam bursting on completion
- **Background**: A massive machine factory scene with animated gears of various sizes rotating, conveyor belts moving, pistons firing rhythmically, sparks flying from welding points
- **Ambient particles**: Floating steam, ash, tiny gear fragments drifting across screen
- **Menu buttons** styled as large industrial levers or pressure plates that depress/animate on hover/tap:
  - ⚙️ **START GAME** — Begins at level 1 or continues from last checkpoint (localStorage)
  - 🔧 **CONTROLS** — Opens control configuration panel
  - 📊 **UPGRADES** — Opens the upgrade workshop (between-level progression)
  - 🏆 **LEVEL SELECT** — Grid of 20 levels, locked/unlocked states shown as powered-on/off machines
  - 🔊 **SETTINGS** — Sound toggle, screen shake toggle, quality settings

### Controls Configuration Panel
- Styled as a blueprint/schematic on a metal drafting table
- **Keyboard controls**: Rebindable keys for Move Left, Move Right, Jump, Shoot, Special Ability, Interact — each shown as a key-shaped button that listens for new input when clicked
- **Mobile controls**: Toggle between different virtual joystick/button layouts:
  - Layout A: Left-side joystick + right-side action buttons
  - Layout B: Left/Right arrows on left + Jump/Shoot on right
  - Layout C: Tilt controls for movement + tap zones for actions
- Visual preview of the selected layout on a phone silhouette
- **Sensitivity sliders** for joystick dead zone and button size (mobile)
- **Reset to Defaults** button

## Core Gameplay

### Player Character
- A small **mechanic robot** (sprite ~32x48px) with animated idle, run, jump, fall, shoot, and hurt states
- Smooth acceleration/deceleration movement (not instant stop)
- Variable-height jump (hold jump for higher, tap for short hop)
- Wall-slide and wall-jump mechanics on metal surfaces
- Coyote time (brief window to jump after leaving a ledge)
- **Health system**: Displayed as a pressure gauge (0-100 PSI) in top-left HUD
- **Energy system**: Powers special weapons, displayed as a glowing energy bar with lightning bolt icon

### HUD (Heads-Up Display)
- **Top-left**: Health pressure gauge + energy bar
- **Top-right**: Gear/scrap counter (currency), current level indicator
- **Bottom-center (mobile only)**: Virtual controls overlay (semi-transparent)
- **Top-center**: Current weapon icon with ammo count
- **Mini-map** (optional toggle): Small radar showing nearby enemies and pickups

### Physics & Movement
- Gravity, momentum, moving platforms (conveyor belts that push player)
- Hazards: Crushers, spinning saw blades, steam vents that launch player upward, electrified floors, oil slicks (reduced friction), magnetic fields
- Destructible terrain: Rusted metal walls that break after being shot

## Weapons System (6 Weapons)

Each weapon is machine/industrial themed and upgradeable:

1. **Rivet Gun** (starter) — Rapid-fire small projectiles, low damage, fast rate
2. **Steam Cannon** — Charged shot that releases a burst of pressurized steam, knockback effect
3. **Arc Welder** — Short-range continuous beam of electricity, chains to nearby enemies
4. **Gear Launcher** — Throws spinning gears that bounce off walls, medium damage
5. **Oil Bomb** — Lob arcing grenades that create slippery oil puddles + fire damage over time
6. **Magnet Railgun** — Slow, powerful piercing shot that goes through multiple enemies, long cooldown

Weapons are found in levels or purchased in the upgrade shop. Player can carry 2 at a time and swap with a button.

## Upgrade Workshop

Accessible between levels, styled as a grimy mechanical workshop with workbenches:

- **Weapon Upgrades** (3 tiers each): Damage+, Fire Rate+, Special Effect (e.g., Rivet Gun gets explosive rivets at tier 3)
- **Armor Upgrades**: Increase max health (bigger pressure gauge), reduce knockback
- **Mobility Upgrades**: Double jump (jet boots), dash ability (steam burst), magnet boots (walk on certain ceilings)
- **Utility Upgrades**: Auto-repair (slow health regen), scrap magnet (pickups attracted from further away), energy efficiency (less energy consumption)
- **Currency**: Gears/Scrap collected from defeating enemies and found in levels
- Each upgrade shown as a schematic blueprint that fills in with color as purchased

## Monsters / Enemies (12+ Types)

All machine-themed, divided by movement type:

### 🚶 Ground Walkers
1. **Scrap Crawler** — Small spider-like bot, walks back and forth, low HP, basic contact damage
2. **Piston Smasher** — Bulky robot that charges and slams the ground, creates shockwave, medium HP
3. **Drill Mole** — Burrows underground (disappears), pops up under player, surprise attack
4. **Shield Automaton** — Carries a metal shield, must be attacked from behind or with explosives

### 🦅 Flyers
5. **Propeller Drone** — Hovers and shoots small bolts downward, erratic movement, low HP
6. **Zeppelin Bomber** — Slow-moving blimp that drops oil bombs, high HP, appears in later levels
7. **Spark Wasp** — Tiny, fast, flies in swarms of 3-5, electric contact damage, very low HP each
8. **Mag-Hawk** — Magnetic bird-bot that swoops toward player and retreats, medium HP

### 🌊 Aquatic / Divers
9. **Torpedo Fish** — Mechanical fish in water/oil sections, launches forward when player is in range
10. **Depth Charger** — Submarine bot that drops mines in water areas, surfaces periodically to be vulnerable
11. **Oil Kraken** — Tentacles emerge from oil pools, grab and pull player down, must shoot tentacles

### 🏰 Bosses (Every 5th level)
12. **Level 5 Boss — The Furnace King**: Giant boiler-bot that spews fire, has vent weak points that open periodically
13. **Level 10 Boss — The Clockwork Colossus**: Enormous gear-covered giant, attacks with swinging clock hands, must climb its body to reach the weak core
14. **Level 15 Boss — The Hydra Crane**: Three-headed construction crane boss, each head has different attack (magnet grab, wrecking ball, welding torch)
15. **Level 20 Final Boss — The Core Engine**: The sentient central machine of the factory, multiple phases — first stationary with turrets, then mobile with all previous boss mechanics combined

## Level Design (20 Levels, 4 Worlds of 5)

### World 1: The Factory Floor (Levels 1-5)
- **Aesthetic**: Conveyor belts, assembly lines, crate-filled warehouses
- **Mechanics introduced**: Basic movement, shooting, conveyor belt platforms, simple enemies
- **Color tones**: Gray steel, yellow warning stripes, dim fluorescent lighting
- Levels get progressively more complex with multi-tiered factory layouts

### World 2: The Steam Works (Levels 6-10)
- **Aesthetic**: Pipe mazes, boiler rooms, steam geysers, brass and copper everywhere
- **Mechanics introduced**: Steam vent launchers (vertical boost pads), visibility-obscuring steam clouds, timed pipe valves that block/open paths
- **Color tones**: Warm copper, brass gold, white steam, orange furnace glow
- Water/oil sections introduced

### World 3: The Electric Grid (Levels 11-15)
- **Aesthetic**: Tesla coils, power lines, circuit-board-patterned floors, neon-lit dark areas
- **Mechanics introduced**: Electromagnetic platforms (toggle on/off with switches), darkness sections with limited visibility (sparks illuminate briefly), conveyor reversals
- **Color tones**: Dark blue/black with electric cyan, purple arcs, neon green indicators

### World 4: The Core (Levels 16-20)
- **Aesthetic**: The heart of the machine — molten metal rivers, massive gears as platforms, the sentient machine's inner workings
- **Mechanics introduced**: Rotating gear platforms, gravity shifts in certain sections, all previous mechanics combined at higher difficulty
- **Color tones**: Deep red/orange from molten metal, dark iron, glowing core energy (white/yellow)

### Level Structure
- Each level: ~60-120 seconds to complete on a good run
- Checkpoints every ~30 seconds of gameplay (styled as power stations the robot plugs into)
- Each level has 3 collectible **Golden Gears** hidden in hard-to-reach places (for completionists)
- Star rating: ⭐ Complete, ⭐⭐ All Golden Gears, ⭐⭐⭐ Under par time
- Level select screen shows a factory blueprint with levels as interconnected machine nodes

## Mobile Optimization

- **Touch controls**: Semi-transparent virtual joystick/D-pad on left, action buttons on right (Jump = large, Shoot = medium, Special = small, Swap Weapon = small)
- **Responsive canvas**: Scales to fill screen while maintaining aspect ratio (target 16:9, works on 4:3 and taller)
- **Performance**: Object pooling for bullets and particles, off-screen culling, simplified particle effects on low-end devices
- **Touch-friendly menus**: All buttons minimum 44x44px tap targets, swipe gestures for menu navigation
- Auto-detect mobile vs desktop and show appropriate control scheme
- Pause button always accessible in top-right corner

## Asset Generation

Use **Retrodiffusion API** to generate pixel art assets and place them conceptually:
- Player character spritesheet (idle, run, jump, shoot, hurt animations)
- Enemy spritesheets for each monster type
- Tileset for each world theme (platforms, walls, backgrounds)
- Weapon icons and projectile sprites
- UI elements (buttons, gauges, frames)
- Boss sprites (larger scale)
- Background parallax layers for each world
- Pickup items (gears, health, energy, weapon crates)

## Audio & Feedback

- Screen shake on explosions and big hits (toggleable in settings)
- Flash white on enemy damage, flash red on player damage
- Particle bursts on enemy defeat (gears and sparks fly out)
- Smooth camera follow with slight look-ahead in movement direction
- Death animation: Robot falls apart into pieces, reassembles at checkpoint

## Data Persistence (localStorage)

- Save current level progress, unlocked levels, star ratings
- Save upgrade purchases and currency
- Save control configuration preferences
- Save settings (sound, screen shake, quality)
- Auto-save at every checkpoint

## Footer

Small, unobtrusive footer on menu screens only:
<a href="/remix">Remix on Berrry</a> styled as a small riveted metal plaque in the bottom corner.