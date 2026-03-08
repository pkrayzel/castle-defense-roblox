# Castle Defense Strategy - Development Build Plan

**Purpose:** Step-by-step guide to build the game using Cursor/AI  
**Timeline:** 8 weeks to full MVP  
**Approach:** Build → Test with kids → Iterate

---

## 🎯 PHASE 1: CORE FOUNDATION (Week 1-2)

**Goal:** Get the basic loop working - gather resources, wait for wave, survive/fail

### Week 1 Tasks

#### Task 1.1: Project Setup (2 hours)

**Roblox Studio Steps:**
1. Create new Baseplate project
2. Save as "CastleDefenseStrategy"
3. Create folder structure:
   ```
   ServerScriptService/
   ├── GameManager
   ├── ResourceSystem
   ├── VillagerSystem
   └── WaveSystem
   
   ReplicatedStorage/
   ├── RemoteEvents
   ├── SharedConfig
   └── SharedModules
   
   StarterGui/
   └── GameUI
   ```

**No AI needed - just organization**

---

#### Task 1.2: Basic Map & Castle (3 hours)

**In Roblox Studio:**
1. Create terrain (flat grass area, 200x200 studs)
2. Add basic castle model:
   - Use parts to build simple castle (or download from toolbox)
   - Name it "PlayerCastle"
   - Add spawn point inside
3. Place resource nodes:
   - 8 brown parts = Trees (tag "Wood")
   - 6 gray parts = Rocks (tag "Stone")
   - 4 yellow parts = Farms (tag "Food")
   - Scatter them around map

**Cursor Prompt for Basic Map Script:**
```
Create a Roblox script that:
1. Ensures all resource nodes are properly tagged using CollectionService
2. Trees tagged "Wood", Rocks tagged "Stone", Farms tagged "Food"
3. Print count of each resource type to confirm setup
4. Place in ServerScriptService

This is for map validation.
```

---

#### Task 1.3: Resource System (4 hours)

**Cursor Prompt - Resource Manager:**
```
Create a Roblox ModuleScript called "ResourceManager" that:

1. Manages three resource types: Wood, Stone, Food
2. Each player starts with: 50 wood, 50 stone, 50 food
3. Max capacity: 100 each (upgradeable later)
4. Stores resources in player.leaderstats folder
5. Has functions:
   - AddResource(player, resourceType, amount)
   - RemoveResource(player, resourceType, amount) -> returns true if successful
   - GetResource(player, resourceType) -> returns current amount
   - CanAfford(player, costs) -> costs is {Wood=10, Stone=5, Food=0}
6. Fire RemoteEvent when resources change (for UI update)

Place in ReplicatedStorage/SharedModules.
Include comments and error handling.
```

**Cursor Prompt - Resource UI:**
```
Create a Roblox ScreenGui that displays resources for the player:

1. Top-left corner of screen
2. Shows three resources with icons/emojis:
   - 🪵 Wood: 50/100
   - 🪨 Stone: 50/100
   - 🌾 Food: 50/100
3. Updates in real-time when resources change
4. Listens to RemoteEvent from ResourceManager
5. Clean, readable design (white text, dark background)
6. Mobile-friendly (large enough to read)

Place in StarterGui/GameUI/ResourceDisplay.
Use TextLabel for each resource.
```

---

#### Task 1.4: Villager Spawning (5 hours)

**Cursor Prompt - Villager Spawner:**
```
Create a Roblox ServerScript called "VillagerManager" that:

1. Lets players spawn villagers near their castle
2. Each villager costs 10 food
3. Villager types: Lumberjack, Miner, Farmer (start with just generic "Villager" for now)
4. Max 15 villagers per player
5. Villagers are simple R15 humanoids with name tags
6. Spawns at castle location + random offset (3-5 studs away)
7. Stores villager count in player data
8. When villager spawned:
   - Deduct food cost using ResourceManager
   - Create humanoid NPC
   - Parent to Workspace
   - Add to player's villager list

Functions needed:
- SpawnVillager(player, villagerType)
- GetVillagerCount(player)
- RemoveVillager(player, villager)

Use RemoteEvent for client to request spawn.
Place in ServerScriptService.
```

**Cursor Prompt - Villager UI:**
```
Create a Roblox ScreenGui for spawning villagers:

1. Left side of screen
2. Shows button: "Hire Villager - 10 🌾"
3. Shows current count: "Villagers: 5/15"
4. When clicked:
   - Fire RemoteEvent to server
   - Server spawns villager if can afford
5. Button disabled if at max or can't afford
6. Visual feedback when spawned (flash green)

Place in StarterGui/GameUI/VillagerUI.
Connect to VillagerManager RemoteEvent.
```

---

#### Task 1.5: Resource Gathering Behavior (6 hours)

**Cursor Prompt - Gathering AI:**
```
Create a Roblox ServerScript called "GatheringAI" that:

1. Makes villagers walk to nearest resource node and gather
2. For each villager NPC:
   - Find nearest resource node tagged "Wood" (or Stone/Food based on type)
   - Use PathfindingService to walk there
   - When reached node (within 5 studs):
     * Play gathering animation (or simple wait)
     * Every 1 second, add 1 resource to player's inventory
     * Show particle effect (sparkles from node to villager)
   - If node depleted or destroyed, find next nearest node
   - Loop forever

3. Resource nodes:
   - Can be gathered by multiple villagers
   - Infinite resources (nodes don't deplete in MVP)

4. When villager dies/removed:
   - Stop gathering
   - Clean up behaviors

Place in ServerScriptService.
Use RunService.Heartbeat or while loops.
Include comments on pathfinding setup.
```

**Cursor Prompt - Visual Feedback:**
```
Create a Roblox script that adds visual effects to gathering:

1. When villager is gathering from node:
   - Create ParticleEmitter at node
   - Particles move toward villager (Beam or particles)
   - Color matches resource type:
     * Wood = brown/orange
     * Stone = gray
     * Food = yellow/green
2. When resource added to player:
   - Brief "+1 🪵" text above villager
   - Small sparkle effect
3. Effects clean up when gathering stops

Can be LocalScript in StarterCharacterScripts or ServerScript.
Keep performance in mind (limit particle count).
```

---

#### Task 1.6: Wave Timer & Enemy Spawn (6 hours)

**Cursor Prompt - Wave Manager:**
```
Create a Roblox ServerScript called "WaveManager" that:

1. Manages wave timing and enemy spawning
2. Wave 1 starts 5 minutes (300 seconds) after game begins
3. Shows countdown timer to players
4. When timer reaches 0:
   - Spawn Wave 1 enemies
   - Stop resource gathering during wave
   - Wait for all enemies to die or castle destroyed
   - Show 30-second break
   - Start timer for Wave 2 (5 minutes)

Wave configuration:
- Wave 1: Spawn 10 "Goblin" NPCs
- Spawn at random edge of map (4 edges)
- Enemies are simple R15 humanoids, colored red
- 20 HP each
- Walk toward nearest player castle

Functions:
- StartWaveTimer()
- SpawnWave(waveNumber)
- GetRandomSpawnPoint() -> position at map edge
- OnWaveComplete()
- OnWaveFailed()

Use RemoteEvent to sync timer with clients.
Place in ServerScriptService.
```

**Cursor Prompt - Wave Timer UI:**
```
Create a Roblox ScreenGui that shows wave countdown:

1. Top-center of screen
2. Large text: "Next Wave in: 4:35"
3. When wave active: "⚔️ WAVE 1 - DEFEND!"
4. Color changes:
   - Green when > 60 seconds
   - Yellow when 30-60 seconds
   - Red when < 30 seconds
5. Receives updates from server via RemoteEvent
6. Smooth countdown (updates every second)

Place in StarterGui/GameUI/WaveTimer.
```

---

#### Task 1.7: Basic Enemy AI (5 hours)

**Cursor Prompt - Enemy AI:**
```
Create a Roblox ServerScript called "EnemyAI" that:

1. Controls enemy NPC behavior
2. Each enemy (Goblin):
   - Spawns at map edge
   - Finds nearest player castle
   - Uses PathfindingService to walk there
   - Attacks castle when in range (5 studs)
   - Deals 5 damage per hit (every 1 second)
   - 20 HP, dies when health reaches 0
   - Drops on death (remove from game)

3. If castle destroyed:
   - All enemies stop
   - Wave fails

4. If all enemies dead:
   - Wave succeeds
   - Award bonus resources

Enemy model:
- Simple R15 humanoid
- Red color
- Name: "Goblin"
- WalkSpeed: 20

Place in ServerScriptService.
Include pathfinding error handling.
```

---

#### Task 1.8: Win/Loss Conditions (3 hours)

**Cursor Prompt - Game State Manager:**
```
Create a Roblox ModuleScript called "GameStateManager" that:

1. Tracks game state for each player:
   - Current wave number
   - Castle HP (starts at 100)
   - Waves survived
   - Waves failed
   - Total resources collected

2. Win condition (wave complete):
   - All enemies dead
   - Castle still standing
   - Award bonus: +50 wood, +50 stone, +50 food
   - Increment wave number
   - Start next wave timer

3. Loss condition (wave failed):
   - Castle destroyed (HP reaches 0)
   - Show game over screen
   - Keep 50% of resources
   - Option to restart

4. Castle damage:
   - When enemy attacks castle, reduce HP
   - Update castle HP UI
   - Visual feedback (shake, red flash)

Functions:
- OnWaveComplete(player)
- OnWaveFailed(player)
- DamageCastle(player, amount)
- ResetPlayer(player)

Place in ReplicatedStorage.
```

**Cursor Prompt - Game Over UI:**
```
Create a Roblox ScreenGui that shows when game over:

1. Full-screen overlay (semi-transparent dark)
2. Large text: "CASTLE DESTROYED"
3. Shows stats:
   - "Waves Survived: 3"
   - "Resources Collected: 450"
   - "Enemies Defeated: 28"
4. Button: "Try Again" (resets game)
5. Fade-in animation when shown

Place in StarterGui/GameUI/GameOverScreen.
Initially hidden (Visible = false).
```

---

### Week 1 Testing Checklist

After implementing all Week 1 tasks, test:

- [ ] Can spawn in game
- [ ] Resources display correctly (50/50/50 at start)
- [ ] Can hire villager (costs 10 food)
- [ ] Villager walks to resource node
- [ ] Resources increase over time (1/sec)
- [ ] Resource UI updates
- [ ] Wave timer shows and counts down
- [ ] After 5 min, enemies spawn
- [ ] Enemies walk toward castle
- [ ] Enemies attack castle
- [ ] Castle takes damage
- [ ] If all enemies die, wave complete
- [ ] Get bonus resources
- [ ] If castle destroyed, game over screen

**If all above work → Week 1 SUCCESS!** 🎉

---

### Week 2 Tasks (Polish & Testing)

#### Task 2.1: Balance & Polish (4 hours)

**Adjustments to make:**
1. Tune gathering rates (too fast/slow?)
2. Adjust wave timer (5 min too long for testing? Make 2 min for now)
3. Enemy HP/damage balance
4. Resource costs
5. Starting resources

**Cursor Prompt - Config File:**
```
Create a Roblox ModuleScript called "GameConfig" that stores all game balance values:

1. Resource settings:
   - StartingWood = 50
   - StartingStone = 50
   - StartingFood = 50
   - MaxResourceCap = 100
   - GatherRatePerSecond = 1

2. Villager settings:
   - VillagerCost = 10 (food)
   - MaxVillagers = 15
   - VillagerWalkSpeed = 16

3. Wave settings:
   - WaveInterval = 120 (seconds) -- 2 min for testing
   - Wave1EnemyCount = 10
   - Wave1EnemyHP = 20
   - Wave1EnemyDamage = 5
   - WaveReward = {Wood=50, Stone=50, Food=50}

4. Castle settings:
   - StartingCastleHP = 100
   - CastleDamageFlashDuration = 0.5

Make all scripts reference this config.
Easy to tweak values in one place.
```

---

#### Task 2.2: Sound Effects (3 hours)

**Cursor Prompt - Sound Manager:**
```
Create a Roblox script that adds sound effects:

1. Resource gathered: Light "ping" sound
2. Villager spawned: "pop" sound
3. Wave starting: Dramatic horn/alarm
4. Enemy hit: Sword clash sound
5. Castle damaged: Impact/crash sound
6. Wave complete: Victory fanfare
7. Game over: Sad trombone or defeat sound

Use Roblox audio library (free sounds):
- Search for "ping", "pop", "horn", etc.
- Insert sounds into ReplicatedStorage/Sounds
- Play locally on client when events occur

Create ModuleScript to manage sound playback.
Functions: PlaySound(soundName, volume)
```

---

#### Task 2.3: Better Visuals (4 hours)

**Improvements:**
1. Better castle model (download from toolbox or build)
2. Better villager models (colored by type later)
3. Better enemy models (goblins)
4. Resource nodes look like trees/rocks/farms
5. Add skybox for atmosphere

**No specific prompt - use Roblox toolbox and building skills**

---

#### Task 2.4: Tutorial System (5 hours)

**Cursor Prompt - Tutorial Manager:**
```
Create a Roblox tutorial system for first-time players:

1. Detect if player is new (check DataStore)
2. Show step-by-step prompts:
   - Step 1: "Welcome! This is your castle. Protect it!"
   - Step 2: "Hire a villager to gather resources" (highlight button)
   - Step 3: "Watch as they collect wood/stone/food"
   - Step 4: "In 2 minutes, enemies will attack!"
   - Step 5: "We'll help you survive the first wave"

3. Tutorial prompts:
   - Appear as on-screen popups
   - Arrow pointing to relevant UI
   - "Next" button to continue
   - Can skip tutorial

4. After tutorial complete:
   - Set flag in DataStore
   - Don't show again

Place in ServerScriptService/TutorialManager.
Use RemoteEvents to show UI prompts on client.
```

---

#### Task 2.5: Playtesting with Kids (4 hours)

**Test Plan:**
1. Let each kid play for 15 minutes
2. Observe without helping (see what confuses them)
3. Ask questions:
   - "What was fun?"
   - "What was confusing?"
   - "What would you add?"
   - "Was it too easy/hard?"

**Document feedback in a notes file**

---

#### Task 2.6: Iteration Based on Feedback (6 hours)

Based on kid feedback, implement changes.

Common issues to watch for:
- Tutorial too long/short?
- Villagers too slow?
- Waves too hard/easy?
- UI confusing?
- Controls awkward?

**Use Cursor to make adjustments:**
```
Based on playtesting feedback, I need to:
[Describe specific change]

Update the [specific script/UI] to:
[Describe desired behavior]
```

---

### Week 2 Testing Checklist

After Week 2:

- [ ] Game feels balanced
- [ ] Sounds enhance experience
- [ ] Visuals are appealing
- [ ] Tutorial guides new players
- [ ] Kids understand how to play
- [ ] Kids want to play again!
- [ ] No major bugs

**If kids had fun and want to keep playing → PHASE 1 COMPLETE!** 🚀

---

## 🎯 PHASE 2: MILITARY & DEFENSE (Week 3-4)

**Goal:** Add soldier training, combat, and defensive buildings

### Week 3 Tasks

#### Task 3.1: Barracks Building (4 hours)

**Cursor Prompt - Barracks System:**
```
Create a Roblox building system for the Barracks:

1. Barracks is a placeable building:
   - Cost: 50 wood, 30 stone
   - Dimensions: 10x8x6 studs
   - Model: Simple building (or toolbox model)
   - HP: 100

2. Placement system:
   - Click "Build Barracks" button
   - Ghost preview appears (semi-transparent)
   - Move mouse to position
   - Click to place (if can afford + valid location)
   - Deduct resources
   - 5-second build time (progress bar)

3. Valid placement rules:
   - At least 10 studs from castle
   - Not overlapping other buildings
   - Within player's build zone (50 studs from castle)
   - On flat ground

4. Once built:
   - Becomes solid
   - Player can click it to open soldier training UI

Place in ServerScriptService/BuildingSystem.
Use RemoteEvents for client-server communication.
```

**Cursor Prompt - Building Placement UI:**
```
Create a Roblox ScreenGui for building placement:

1. Right side of screen
2. "BUILDINGS" section
3. Button: "🏠 Barracks - 50🪵 30🪨"
4. When clicked:
   - Enter placement mode
   - Show ghost preview at mouse position
   - Display "Click to place" or "Invalid location" message
5. ESC key cancels placement

Place in StarterGui/GameUI/BuildingMenu.
```

---

#### Task 3.2: Soldier Training (5 hours)

**Cursor Prompt - Soldier Training System:**
```
Create a Roblox system for training soldiers at Barracks:

1. Two soldier types initially:
   - Swordsman: 15 food, 5 wood, 10sec train time
   - Archer: 10 food, 10 wood, 15sec train time

2. When player clicks Barracks:
   - Show training UI
   - Buttons for each soldier type
   - Shows cost and training time
   - Queue system (train multiple soldiers)

3. Training process:
   - Deduct resources
   - Show progress bar for train time
   - When complete, spawn soldier near Barracks
   - Soldier appears in world

4. Soldier stats:
   - Swordsman: 50 HP, 10 damage, melee, medium speed
   - Archer: 30 HP, 8 damage, ranged (20 studs), slow speed

5. Soldiers:
   - Belong to player
   - Idle near Barracks when not fighting
   - Auto-defend castle when enemies appear

Max soldiers: 5 per player initially
Store in player data

Place in ServerScriptService/SoldierSystem.
```

**Cursor Prompt - Training UI:**
```
Create a Roblox ScreenGui that opens when clicking Barracks:

1. Center of screen (popup)
2. Title: "🏰 BARRACKS"
3. Shows two soldier options:
   - [Train Swordsman] 15🌾 5🪵 (10s)
   - [Train Archer] 10🌾 10🪵 (15s)
4. Shows queue: "Training: Swordsman (5s remaining)"
5. Shows current soldiers: "⚔️ Army: 3/5"
6. Close button (X)

Place in StarterGui/GameUI/BarracksUI.
```

---

#### Task 3.3: Combat System (6 hours)

**Cursor Prompt - Combat AI:**
```
Create a Roblox combat system for soldiers:

1. Soldier behavior:
   - When no enemies: Idle near Barracks
   - When enemies appear: Move to defend castle
   - Target nearest enemy
   - Attack when in range (melee or ranged)

2. Melee combat (Swordsman):
   - Must be within 5 studs of enemy
   - Swing animation (or wait 1 second)
   - Deal 10 damage to enemy
   - Repeat every 1 second

3. Ranged combat (Archer):
   - Can attack from 20 studs away
   - Shoot projectile (Part or Beam)
   - Deal 8 damage to enemy
   - Repeat every 1.5 seconds

4. Soldier HP:
   - Can take damage from enemies
   - Die when HP reaches 0
   - Removed from game
   - Decrement player's soldier count

5. Combat visuals:
   - Damage numbers above enemies
   - Hit effects (flash red)
   - Death effect (fade out)

Use RunService or while loops for combat logic.
Place in ServerScriptService/CombatSystem.
```

**Cursor Prompt - Enemy Combat AI Update:**
```
Update the EnemyAI script to include combat with soldiers:

1. Enemies should:
   - Prioritize attacking soldiers over castle
   - If soldier in range (5 studs): Attack soldier
   - If no soldiers nearby: Continue to castle

2. Enemy attack:
   - Deal 5 damage to soldier
   - Attack every 1 second
   - Simple hit animation

3. If soldier dies:
   - Find next target (soldier or castle)

This creates soldier vs enemy battles.
```

---

#### Task 3.4: Defensive Buildings (6 hours)

**Cursor Prompt - Wall Building:**
```
Create a wall building system:

1. Two wall types:
   - Wooden Wall: 10 wood, 50 HP
   - Stone Wall: 15 wood + 10 stone, 150 HP (unlock later)

2. Wall placement:
   - Smaller than Barracks (2x4x3 studs)
   - Can place in segments
   - Max 20 wall segments
   - Blocks enemy pathfinding (obstacles)

3. Wall behavior:
   - Enemies must attack walls to pass
   - Walls take damage, can be destroyed
   - Wall HP shown when clicked

Similar placement system to Barracks.
Add to BuildingSystem script.
```

**Cursor Prompt - Archer Tower:**
```
Create an Archer Tower building:

1. Archer Tower:
   - Cost: 25 wood, 15 stone
   - HP: 100
   - Range: 30 studs
   - Damage: 5/second
   - Auto-attacks nearest enemy

2. Tower behavior:
   - Scans for enemies every 0.5 seconds
   - Finds closest enemy in range
   - Shoots projectile (Beam or Part)
   - Deals damage on hit

3. Visual:
   - Tall tower model (10 studs high)
   - Projectile trail effect
   - Muzzle flash when shooting

4. Max towers: 5 per player

Add to BuildingSystem and CombatSystem.
```

---

### Week 3 Testing Checklist

- [ ] Can build Barracks
- [ ] Can train soldiers (2 types)
- [ ] Soldiers appear near Barracks
- [ ] Soldiers attack enemies automatically
- [ ] Soldiers deal damage to enemies
- [ ] Soldiers can die
- [ ] Can build walls
- [ ] Walls block enemy paths
- [ ] Can build archer towers
- [ ] Towers shoot enemies
- [ ] Buildings can be destroyed

---

### Week 4 Tasks (Multiple Enemy Types & Wave Scaling)

#### Task 4.1: Multiple Enemy Types (4 hours)

**Cursor Prompt - Enemy Variety:**
```
Expand enemy types in the WaveManager:

Wave 1-2: 10 Goblins
- HP: 20, Damage: 5, Speed: Fast (WalkSpeed 20)

Wave 3-4: 8 Orcs + 5 Goblins
- Orc: HP: 40, Damage: 10, Speed: Medium (16)

Wave 5-6: 5 Trolls + 8 Orcs
- Troll: HP: 80, Damage: 15, Speed: Slow (12)

Update WaveManager to spawn different enemy types.
Different colors/sizes for each enemy type.
Use same EnemyAI, just different stats.
```

---

#### Task 4.2: Wave Difficulty Scaling (3 hours)

**Cursor Prompt - Dynamic Wave Scaling:**
```
Update WaveManager to scale difficulty:

1. Each wave increases:
   - Enemy count: +2 per wave
   - Enemy HP: +10% per wave
   - Enemy damage: +5% per wave

2. Wave rewards also scale:
   - Wave 1: +50 resources
   - Wave 2: +75 resources
   - Wave 3+: +100 resources

3. Show wave difficulty on UI:
   - "⚔️ WAVE 3 - HARD"
   - Color-coded (green/yellow/red)

This makes later waves progressively harder.
```

---

#### Task 4.3: Castle Damage Visuals (3 hours)

**Cursor Prompt - Castle Damage Effects:**
```
Add visual feedback when castle takes damage:

1. When hit:
   - Flash castle red for 0.5 seconds
   - Camera shake (slight)
   - Impact sound
   - Damage number above castle

2. HP bar above castle:
   - Green when > 70%
   - Yellow when 30-70%
   - Red when < 30%
   - Updates in real-time

3. When castle destroyed:
   - Explosion effect
   - Debris particles
   - Dramatic camera zoom
   - Screen shake

Place in client-side scripts for visuals.
```

---

#### Task 4.4: Balance Pass (4 hours)

**Playtesting & Tuning:**
1. Test with kids again
2. Adjust soldier/enemy stats
3. Tune building costs
4. Wave difficulty curve
5. Resource gathering rates

**Create balance spreadsheet:**
```
Wave | Enemies | Total HP | Player Strategy Needed
1    | 10 Gob  | 200      | 2-3 soldiers
2    | 10 Gob  | 200      | 4-5 soldiers
3    | 13 mix  | 520      | 6-8 soldiers + 1 tower
4    | 15 mix  | 700      | 10+ soldiers + walls
```

---

#### Task 4.5: Game Feel Polish (5 hours)

**Cursor Prompt - Juice & Polish:**
```
Add game feel improvements:

1. Screen shake on:
   - Castle damaged
   - Soldier killed
   - Enemy killed (slight)

2. Particle effects:
   - Soldier spawn (sparkles)
   - Building complete (confetti)
   - Enemy death (poof)
   - Resource gathered (already have)

3. UI animations:
   - Buttons pulse when affordable
   - Resource flash when increased
   - Wave timer pulse last 10 seconds

4. Sound variety:
   - Different hit sounds for different units
   - Ambient background music (quiet)
   - Victory music on wave complete

Make the game feel satisfying!
```

---

### Week 4 Testing Checklist

- [ ] Multiple enemy types spawn
- [ ] Waves get progressively harder
- [ ] Later waves feel challenging but fair
- [ ] Castle damage is clear and dramatic
- [ ] Game feels polished and satisfying
- [ ] Kids enjoy the combat
- [ ] Combat is balanced

**If combat is fun and challenging → PHASE 2 COMPLETE!** 💥

---

## 🎯 PHASE 3: PROGRESSION & POLISH (Week 5-6)

**Goal:** Castle upgrades, save data, achievements, leaderboards

### Week 5 Tasks

#### Task 5.1: Castle Upgrade System (6 hours)

**Cursor Prompt - Castle Levels:**
```
Create a castle upgrade system:

Castle Level 1 (starting):
- HP: 100
- Max villagers: 15
- Max soldiers: 5
- Unlocks: Barracks, walls, archer towers

Castle Level 2 Upgrade:
- Cost: 100 wood, 50 stone
- HP: 250
- Max villagers: 20
- Max soldiers: 10
- Unlocks: Stone walls, more towers

Castle Level 3 Upgrade:
- Cost: 250 wood, 150 stone
- HP: 500
- Max villagers: 25
- Max soldiers: 15
- Unlocks: Catapult towers (future), moat (future)

Castle upgrade:
- Takes 30 seconds to complete
- Progress bar shown
- Castle appearance changes (bigger/better model)
- Announces to all players

Functions:
- UpgradeCastle(player)
- GetCastleLevel(player)
- IsUpgradeAvailable(player)

Store castle level in DataStore (persist between sessions).
```

**Cursor Prompt - Upgrade UI:**
```
Create UI for castle upgrades:

1. Button on castle when clicked:
   - "⬆️ UPGRADE CASTLE"
   - Shows cost: "100🪵 50🪨"
   - Shows benefits: "+150 HP, +5 villagers, +5 soldiers"
   - Progress bar during upgrade
   - Disabled if can't afford

2. Shows current level:
   - "🏰 Castle Level 2"
   - Benefits listed

Place in click detector on castle.
```

---

#### Task 5.2: Data Persistence (6 hours)

**Cursor Prompt - DataStore System:**
```
Create a DataStore system to save player progress:

Save data:
1. Castle level
2. Total resources collected (all-time)
3. Highest wave survived
4. Total enemies defeated
5. Achievements unlocked
6. Prestige stars (future)

Functions:
- LoadPlayerData(player)
- SavePlayerData(player)
- ResetPlayerData(player) -- for testing

Save triggers:
- When player leaves game
- Every 5 minutes (auto-save)
- When castle upgraded
- When wave completed

Load trigger:
- When player joins game

Use DataStore2 best practices:
- Error handling
- Default values if new player
- Throttle saves to avoid rate limits

Place in ServerScriptService/DataManager.
```

**Test DataStore:**
```
After implementing, test:
1. Play game, upgrade castle, quit
2. Rejoin → Castle still upgraded? ✅
3. Collect resources, quit
4. Rejoin → Resources saved? ✅
```

---

#### Task 5.3: Achievement System (5 hours)

**Cursor Prompt - Achievements:**
```
Create an achievement system with these achievements:

Basic Achievements:
1. "First Steps" - Spawn first villager
2. "Builder" - Place first building
3. "Commander" - Train first soldier
4. "Survivor" - Survive Wave 1
5. "Defender" - Survive Wave 3
6. "Hero" - Survive Wave 5
7. "Legend" - Survive Wave 10
8. "Resource Master" - Collect 1000 total resources
9. "Army General" - Train 20+ soldiers (lifetime)
10. "Castle Lord" - Upgrade castle to Level 3

Reward: 
- +50 of each resource per achievement
- Badge icon next to name
- Announcement in chat

Achievement UI:
- Menu button "🏆 Achievements"
- Shows grid of achievements
- Locked/unlocked status
- Progress bars (e.g., "5/10 waves survived")

Store in DataStore.
```

---

#### Task 5.4: Leaderboards (4 hours)

**Cursor Prompt - Leaderboard System:**
```
Create leaderboards using OrderedDataStore:

Three leaderboards:
1. Highest Wave Survived
2. Total Resources Collected
3. Total Enemies Defeated

Leaderboard features:
- Shows top 10 players
- Updates every 60 seconds
- Player's rank shown even if not in top 10
- Displayed in GUI (right side of screen)

UI:
┌────────────────────────┐
│ 🏆 LEADERBOARDS        │
├────────────────────────┤
│ Highest Wave:          │
│ 1. Player1 - Wave 15   │
│ 2. Player2 - Wave 12   │
│ 3. YOU - Wave 8        │
│ ...                    │
└────────────────────────┘

Place in ServerScriptService/LeaderboardManager.
```

---

#### Task 5.5: Visual & Sound Polish (5 hours)

**Improvements:**
1. Better models:
   - Higher quality castle
   - Better villager models (different per type)
   - Better enemy models
   - Better building models

2. Better sounds:
   - Background music (ambient loop)
   - More varied combat sounds
   - UI interaction sounds
   - Victory/defeat music

3. Lighting:
   - Nice skybox
   - Proper lighting (not too bright/dark)
   - Day/night cycle? (optional)

4. UI polish:
   - Consistent style
   - Icons for everything
   - Smooth animations
   - Tooltips on hover

**No specific prompt - use Roblox toolbox and creative skills**

---

### Week 5 Testing Checklist

- [ ] Castle can be upgraded (Level 1 → 2 → 3)
- [ ] Progress saves when leaving game
- [ ] Progress loads when rejoining
- [ ] Achievements unlock correctly
- [ ] Achievement rewards granted
- [ ] Leaderboards update
- [ ] Leaderboards show correct rankings
- [ ] Game looks polished
- [ ] Game sounds good

---

### Week 6 Tasks (Tutorial & New Player Experience)

#### Task 6.1: Improved Tutorial (4 hours)

**Cursor Prompt - Better Tutorial:**
```
Create an improved tutorial system:

Tutorial steps:
1. "Welcome to Castle Defense! Your goal: Survive enemy waves."
2. "This is your castle. If it's destroyed, you lose!"
3. [Highlight villager button] "Hire villagers to gather resources."
4. "Villagers collect Wood 🪵, Stone 🪨, and Food 🌾."
5. [Highlight barracks] "Build a Barracks to train soldiers."
6. [After building] "Train some soldiers to defend your castle!"
7. "Enemies attack every few minutes. Prepare!"
8. [First wave] "Here they come! Your soldiers will defend automatically."
9. [After wave] "Great job! Use resources to upgrade and prepare."
10. "Good luck, commander!"

Features:
- Skippable (button in corner)
- Highlights UI elements
- Arrows pointing to important things
- Progresses on player actions (not just clicks)
- Only shows once per player

Place in ServerScriptService/TutorialSystem.
```

---

#### Task 6.2: Helpful Hints System (3 hours)

**Cursor Prompt - Hint System:**
```
Create a hint system that helps players:

Hints appear as small bubbles/tooltips:

Context-aware hints:
- If resources full: "💡 Upgrade your castle to increase resource cap!"
- If no soldiers and wave coming: "⚠️ Wave in 30s! Train soldiers!"
- If low on food: "💡 Hire more farmers to gather food faster!"
- If castle damaged: "⚠️ Your castle is damaged! Be careful!"
- If many resources, no buildings: "💡 Build defenses before the next wave!"

Hint triggers:
- Check conditions every 30 seconds
- Show hint for 5 seconds
- Don't spam (1 hint at a time)
- Different hints for different situations

Place in client-side script (LocalScript).
```

---

#### Task 6.3: Onboarding Improvements (3 hours)

**Changes:**
1. Starting resources: 50 → 100 (easier start)
2. First wave: 5 minutes → 3 minutes (faster action)
3. Tutorial gives bonus resources at end
4. Simpler UI labels (clearer text)
5. Bigger buttons on mobile

**Cursor Prompt - Onboarding Config:**
```
Update GameConfig for better new player experience:

New player bonuses:
- StartingResources: 100 each (not 50)
- FirstWaveTimer: 180 seconds (3 min, not 5)
- TutorialReward: +100 of each resource
- FirstWaveEnemies: 8 (not 10)
- FirstWaveEnemyHP: 15 (not 20)

After tutorial complete, resume normal difficulty.

This makes first few minutes easier.
```

---

#### Task 6.4: Balance Final Pass (4 hours)

**Comprehensive testing:**
1. Play through waves 1-5 yourself
2. Have kids play through waves 1-5
3. Watch for frustration points
4. Note what's too easy/hard

**Adjust:**
- Gathering rates
- Building costs
- Soldier costs
- Enemy stats
- Wave rewards

**Create balance doc:**
```
Wave 1: 8 enemies, 120 HP total
- Strategy: 2-3 swordsmen
- Expected time: 30 seconds
- Survival rate: 90%

Wave 2: 10 enemies, 200 HP total
- Strategy: 4-5 soldiers
- Expected time: 45 seconds
- Survival rate: 80%

etc.
```

---

#### Task 6.5: Performance Optimization (5 hours)

**Cursor Prompt - Performance Checks:**
```
Optimize the game for better performance:

1. Villager AI:
   - Reduce pathfinding calls (every 2 sec, not every frame)
   - Use .Stepped instead of .Heartbeat
   - Limit max villagers per player

2. Combat:
   - Pool projectiles (reuse Parts)
   - Limit particle effects (max 20 active)
   - Remove corpses after 10 seconds

3. Buildings:
   - Use LOD (lower detail at distance)
   - Limit max buildings per player
   - Combine mesh parts where possible

4. Networking:
   - Batch RemoteEvent calls
   - Don't sync every villager position
   - Use ReplicatedStorage smartly

Target: 60 FPS on mid-range devices
Test on mobile!
```

---

### Week 6 Testing Checklist

- [ ] New players understand game quickly
- [ ] Tutorial is helpful not annoying
- [ ] Hints guide players effectively
- [ ] Game is balanced (not too hard/easy)
- [ ] Game runs smoothly (60 FPS)
- [ ] Mobile experience is good
- [ ] No major bugs or crashes

**If new players can succeed and have fun → PHASE 3 COMPLETE!** 🎓

---

## 🎯 PHASE 4: ADVANCED FEATURES (Week 7-8)

This is optional - you have a complete game after Phase 3!

### Week 7-8 Tasks (Quick Summary)

1. **Castle Levels 4-5** (5 hours)
   - Add remaining castle levels
   - Unlock advanced units (knight, mage)
   - Better visuals for high-level castles

2. **Advanced Units** (6 hours)
   - Knight: Tank unit
   - Mage: Area damage
   - Special abilities

3. **Advanced Buildings** (6 hours)
   - Catapult tower
   - Moat
   - Defensive upgrades

4. **Prestige System** (5 hours)
   - Reset to Level 1 for permanent bonuses
   - "Kingdom Stars" ⭐
   - Prestige cosmetics

5. **Boss Waves** (4 hours)
   - Wave 10: Dragon boss
   - Special mechanics
   - Huge rewards

6. **Game Passes & Monetization** (6 hours)
   - Resource boost (+25% gather)
   - Auto-gather (offline income)
   - Quick build
   - Castle skins
   - VIP status

7. **Social Features** (8 hours)
   - Shared world (multiple player plots)
   - Trading system (basic)
   - Clan/alliance framework

8. **Final Polish** (8 hours)
   - Bug fixes
   - Balance tweaks
   - Visual polish
   - Sound design pass
   - Marketing materials (thumbnail, description)

---

## 📊 TESTING MILESTONES

### After Phase 1:
- [ ] 3 playtesters (kids) can complete tutorial
- [ ] All can survive Wave 1
- [ ] Want to play again

### After Phase 2:
- [ ] Can survive to Wave 3+
- [ ] Combat feels fun
- [ ] Strategic decisions matter

### After Phase 3:
- [ ] Progress saves/loads correctly
- [ ] Achievements motivate play
- [ ] Leaderboards drive competition
- [ ] Game feels polished

### After Phase 4:
- [ ] Advanced features work
- [ ] Monetization functional
- [ ] Ready for public release

---

## 🚀 LAUNCH CHECKLIST

Before publishing game:

**Technical:**
- [ ] No console errors
- [ ] No memory leaks
- [ ] Runs 60 FPS on mobile
- [ ] DataStore working
- [ ] All RemoteEvents secure

**Content:**
- [ ] All features working
- [ ] Balanced and tested
- [ ] Tutorial complete
- [ ] Help/info available

**Marketing:**
- [ ] Good thumbnail (compelling image)
- [ ] Clear description
- [ ] Tags appropriate
- [ ] Game discoverable

**Monetization:**
- [ ] Game passes tested
- [ ] Prices reasonable
- [ ] No pay-to-win
- [ ] Purchase flows work

**Community:**
- [ ] Discord/social links
- [ ] Feedback form
- [ ] Bug report system
- [ ] Update plans

---

## 💡 TIPS FOR USING CURSOR EFFECTIVELY

### Best Practices:

1. **One feature at a time**
   - Don't ask for entire game in one prompt
   - Build incrementally
   - Test each piece

2. **Be specific**
   - "Create a villager spawn system" ✅
   - "Make the game work" ❌

3. **Provide context**
   - Mention related scripts
   - Explain how it fits in game
   - Reference GameConfig values

4. **Iterate**
   - First version won't be perfect
   - Ask for improvements
   - "Make this more efficient"

5. **Request comments**
   - "Include detailed comments"
   - "Explain the pathfinding logic"
   - Helps you understand

6. **Test immediately**
   - Copy to Roblox Studio
   - Test the feature
   - Come back with errors

7. **Save prompts**
   - Keep a doc of good prompts
   - Reuse for similar features
   - Refine over time

### When Cursor Gives Errors:

**Copy exact error to Cursor:**
```
This code gave an error:
[paste error message]

The code is:
[paste code]

Please fix it.
```

**Ask for explanation:**
```
Why did this error occur?
What does this error mean?
How can I prevent it in the future?
```

---

## 📋 RESOURCE CHECKLIST

### Assets Needed:

**Models:**
- [ ] Castle (5 levels)
- [ ] Villagers (3 types)
- [ ] Soldiers (5 types)
- [ ] Enemies (5 types)
- [ ] Buildings (6 types)
- [ ] Resource nodes (trees, rocks, farms)

**Sounds:**
- [ ] Resource gather (ping)
- [ ] Villager spawn (pop)
- [ ] Building place (click)
- [ ] Soldier train (fanfare)
- [ ] Combat sounds (5 variations)
- [ ] Wave start (alarm)
- [ ] Victory (fanfare)
- [ ] Defeat (sad sound)
- [ ] Background music (ambient)

**UI:**
- [ ] Resource icons
- [ ] Building icons
- [ ] Soldier icons
- [ ] Achievement badges
- [ ] Button graphics

---

## 🎯 SUCCESS CRITERIA

### Week 2:
- Kids can play and understand game
- Basic loop is fun
- Want to play more

### Week 4:
- Combat is engaging
- Strategic decisions matter
- Multiple viable strategies

### Week 6:
- Progression feels rewarding
- Game is polished
- New players succeed

### Week 8:
- Full feature set complete
- Monetization working
- Ready to launch

---

**Good luck building!** 🏰⚔️

Remember: Build → Test → Iterate → Repeat

**Get feedback from your kids every step of the way - they're your best playtesters!**
