# Castle Defense Strategy - Game Design Document

**Working Title:** Castle Defense Strategy (or "Kingdom Clash Lite")  
**Genre:** Simplified RTS / Tower Defense / Collection Game  
**Inspiration:** Brainrot Royale + Age of Empires (simplified)  
**Target Audience:** 10-12 year olds, families  
**Session Length:** 5-15 minutes per round  
**Platform:** Roblox

---

## 🎯 Core Game Vision

**One Sentence Pitch:**  
"Build your castle, manage villagers, collect resources, and survive waves of enemy attacks every 5 minutes in this fast-paced strategy game."

**What Makes It Fun:**
- ✅ Quick decisions matter (5-minute attack cycles)
- ✅ Collection mechanics (villagers, soldiers, resources)
- ✅ Progression (upgrade castle, units, defenses)
- ✅ Social competition (leaderboards, shared world)
- ✅ Simple but strategic (easy to learn, hard to master)
- ✅ Satisfying defense moments (repel attacks)

**What Makes It Different:**
- Faster than traditional RTS (5-min cycles vs. 30+ min matches)
- Simpler than Age of Empires (3 resources, 5 unit types max)
- More strategic than idle games (active decision-making)
- Collection mechanics appeal to Roblox audience
- Can play solo or with friends in same world

---

## 🎮 Core Game Loop

### The 5-Minute Cycle

```
┌─────────────────────────────────────────┐
│  PHASE 1: PREPARATION (5 minutes)       │
│  ├─ Collect resources (wood, stone, food)│
│  ├─ Spawn/manage villagers              │
│  ├─ Build/upgrade defenses              │
│  ├─ Train soldiers                       │
│  └─ Upgrade castle level                │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  PHASE 2: ATTACK WAVE (30-60 seconds)   │
│  ├─ Enemy spawns from edges             │
│  ├─ Soldiers auto-defend castle         │
│  ├─ Player can deploy special abilities │
│  └─ Survive = rewards, fail = damage    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│  PHASE 3: RESULTS (30 seconds)          │
│  ├─ Bonus resources if survived         │
│  ├─ Castle takes damage if failed       │
│  ├─ Level up notification               │
│  └─ Next wave preview                   │
└─────────────────────────────────────────┘
                    ↓
              (REPEAT - Wave 2, 3, 4...)
```

### Long-term Progression Loop

```
Play rounds → Earn resources → Upgrade buildings/units
    ↓
Better buildings → Survive harder waves → Unlock new features
    ↓
Castle levels → Prestige/Rebirth → Permanent bonuses
    ↓
Leaderboard ranking → Special cosmetics → Social sharing
```

---

## 🏗️ Game Systems Breakdown

### 1. RESOURCE SYSTEM (Simple!)

**Three Resources:**

**🪵 Wood**
- Gathered by: Lumberjack villagers at trees
- Used for: Basic buildings, traps, archer towers
- Collection rate: 1 wood/second per lumberjack
- Visual: Brown/orange particles

**🪨 Stone**
- Gathered by: Miner villagers at rocks
- Used for: Walls, castle upgrades, barracks
- Collection rate: 0.5 stone/second per miner (slower = more valuable)
- Visual: Gray/blue particles

**🌾 Food**
- Gathered by: Farmer villagers at farms
- Used for: Training soldiers, spawning villagers
- Collection rate: 2 food/second per farmer (fastest)
- Visual: Green/yellow particles

**Resource Caps:**
- Start: 100 max each
- Castle Level 1: 100 max
- Castle Level 2: 250 max
- Castle Level 3: 500 max
- Castle Level 4: 1000 max
- Castle Level 5: 2500 max

**Resource Visibility:**
- Top-left UI shows: Wood 🪵 45/100 | Stone 🪨 12/100 | Food 🌾 78/100

---

### 2. VILLAGER SYSTEM

**Villager Types:**

**👷 Lumberjack**
- Cost: 10 food
- Gathers: Wood
- Speed: Normal
- Max: 5 per player initially (increases with castle level)

**⛏️ Miner**
- Cost: 10 food
- Gathers: Stone
- Speed: Slow
- Max: 5 per player initially

**🌾 Farmer**
- Cost: 10 food
- Gathers: Food (yes, food makes food - it's farming!)
- Speed: Fast
- Max: 5 per player initially

**Villager Mechanics:**
- Click on villager type → Spawns at castle
- Auto-walks to nearest resource node
- Begins gathering (visual particles)
- Stores in player's inventory
- If resource node depleted → walks to next one
- Can be reassigned by clicking them

**Villager Management UI:**
```
┌─────────────────────────────┐
│ VILLAGERS (8/15)            │
├─────────────────────────────┤
│ 👷 Lumberjacks: 3           │
│ ⛏️ Miners: 2                │
│ 🌾 Farmers: 3               │
├─────────────────────────────┤
│ [Hire Lumberjack] 10 🌾     │
│ [Hire Miner] 10 🌾          │
│ [Hire Farmer] 10 🌾         │
└─────────────────────────────┘
```

---

### 3. CASTLE SYSTEM (Your Base)

**Castle = Your Main Building**

Starting state:
- Level 1 Castle (small, wooden)
- 100 HP
- Spawns villagers
- Stores resources

**Castle Levels:**

**Level 1: Wooden Castle**
- HP: 100
- Max villagers: 15
- Max soldiers: 5
- Unlocks: Basic walls, archer towers

**Level 2: Stone Castle**
- Cost: 100 wood, 50 stone
- HP: 250
- Max villagers: 20
- Max soldiers: 10
- Unlocks: Barracks, stone walls

**Level 3: Fortified Castle**
- Cost: 250 wood, 150 stone
- HP: 500
- Max villagers: 25
- Max soldiers: 15
- Unlocks: Catapult towers, moat

**Level 4: Grand Castle**
- Cost: 500 wood, 300 stone
- HP: 1000
- Max villagers: 30
- Max soldiers: 20
- Unlocks: Hero units, magic towers

**Level 5: Kingdom Castle**
- Cost: 1000 wood, 600 stone
- HP: 2000
- Max villagers: 40
- Max soldiers: 30
- Unlocks: Dragon tower, prestige options

**Castle Damage:**
- If enemies reach castle → Damage dealt
- Castle destroyed → Lose round but keep 50% resources
- Repair cost: Resources based on damage %

---

### 4. MILITARY SYSTEM

**Soldier Types:**

**⚔️ Swordsman**
- Cost: 15 food, 5 wood
- HP: 50
- Damage: 10/hit
- Speed: Medium
- Range: Melee
- Training time: 10 seconds
- Best for: Frontline defense

**🏹 Archer**
- Cost: 10 food, 10 wood
- HP: 30
- Damage: 8/hit
- Speed: Slow
- Range: Long
- Training time: 15 seconds
- Best for: Ranged support

**🛡️ Knight (Unlocked Level 3+)**
- Cost: 25 food, 15 stone
- HP: 100
- Damage: 15/hit
- Speed: Slow
- Range: Melee
- Training time: 20 seconds
- Best for: Tank/heavy defense

**🧙 Mage (Unlocked Level 4+)**
- Cost: 30 food, 20 stone
- HP: 40
- Damage: 20/hit (area effect)
- Speed: Very slow
- Range: Medium
- Training time: 30 seconds
- Best for: Crowd control

**🐉 Dragon Rider (Unlocked Level 5+)**
- Cost: 50 food, 40 stone, 20 wood
- HP: 150
- Damage: 30/hit (area + fire)
- Speed: Fast (flies)
- Range: Long
- Training time: 60 seconds
- Best for: Devastating attacks

**Military Mechanics:**
- Train at Barracks building
- Auto-defend castle when enemies attack
- Formation: Swordsmen front, archers back
- Player can't directly control (auto-battle)
- Soldiers stay permanently until killed
- Can train more between waves

---

### 5. BUILDING SYSTEM

**Defensive Buildings:**

**🧱 Wooden Wall**
- Cost: 10 wood
- HP: 50
- Effect: Blocks enemy path
- Max: 20 segments

**🧱 Stone Wall**
- Cost: 15 wood, 10 stone
- HP: 150
- Effect: Strong barrier
- Max: 20 segments

**🏹 Archer Tower**
- Cost: 25 wood, 15 stone
- HP: 100
- Effect: Auto-shoots nearby enemies (range 30 studs)
- Damage: 5/second
- Max: 5 towers

**🎯 Catapult Tower (Level 3+)**
- Cost: 40 wood, 30 stone
- HP: 150
- Effect: Area damage splash (range 40 studs)
- Damage: 15/hit every 3 seconds
- Max: 3 towers

**💧 Moat (Level 3+)**
- Cost: 50 stone
- HP: N/A
- Effect: Slows enemies by 50%
- Length: Surrounds castle
- Max: 1 complete ring

**Economic Buildings:**

**🏠 Barracks**
- Cost: 50 wood, 30 stone
- Effect: Train soldiers 20% faster
- Max: 2 barracks

**🌾 Farm Expansion**
- Cost: 30 wood
- Effect: +2 food/second passive income
- Max: 5 farms

**⛏️ Mine**
- Cost: 40 wood, 20 stone
- Effect: +1 stone/second passive income
- Max: 3 mines

**Building Placement:**
- Click building type → Ghost preview appears
- Move mouse to position
- Click to place (costs resources)
- Buildings take 5 seconds to construct
- Can't place on resource nodes or too close to castle

---

### 6. ENEMY WAVE SYSTEM

**Wave Timing:**
- Wave 1: After 5 minutes of game start
- Wave 2: 5 minutes after Wave 1 ends
- Wave 3: 5 minutes after Wave 2 ends
- Continues until player fails 3 times

**Enemy Types:**

**Wave 1-2: Goblins**
- HP: 20
- Damage: 5
- Speed: Fast
- Count: 10 goblins

**Wave 3-4: Orcs**
- HP: 40
- Damage: 10
- Speed: Medium
- Count: 8 orcs + 5 goblins

**Wave 5-6: Trolls**
- HP: 80
- Damage: 15
- Speed: Slow
- Count: 5 trolls + 8 orcs

**Wave 7-8: Dark Knights**
- HP: 100
- Damage: 20
- Speed: Medium
- Count: 6 knights + 5 trolls

**Wave 9-10: Dragon Boss**
- HP: 500
- Damage: 30 (area)
- Speed: Flying (fast)
- Count: 1 dragon + support units

**Wave Mechanics:**
- Enemies spawn at map edges (random sides)
- Path toward castle using shortest route
- Attack obstacles (walls, towers) in path
- Reach castle → Damage castle directly
- Kill all enemies → Wave complete!

**Wave Rewards:**
```
Survival bonus:
- Wave 1: +50 of each resource
- Wave 2: +75 of each resource
- Wave 3: +100 of each resource
- Wave 4+: +150 of each resource
- Wave 10: +500 of each resource + special cosmetic
```

**Failed Wave:**
- Castle takes damage based on remaining enemies
- Keep all current resources
- Can continue but castle weakened
- 3 failed defenses → Castle destroyed → Round ends

---

### 7. PROGRESSION SYSTEM

**Short-term Progression (Per Session):**
- Waves 1-3: Learn basics, build economy
- Waves 4-6: Build serious defenses
- Waves 7-9: Optimize strategy
- Wave 10+: Endurance challenge

**Long-term Progression (Account):**

**Castle Levels (Permanent):**
- Each castle level stays after session
- Unlocks new buildings/units
- Increases caps

**Prestige System (Level 5 Castle):**
- Prestige = Reset castle to Level 1
- Gain "Kingdom Star" ⭐
- Each star gives +5% resource gathering speed (permanent)
- Unlock special cosmetics at 3, 5, 10 stars
- Max: 20 stars

**Achievements:**
- "First Defense" - Survive Wave 1
- "Castle Builder" - Place 10 buildings
- "Army Commander" - Train 20 soldiers
- "Wave Master" - Survive Wave 10
- "Efficiency Expert" - Win with 15+ villagers
- Each achievement → Bonus resources or cosmetic

**Leaderboard Rankings:**
1. Highest Wave Survived
2. Most Resources Collected
3. Most Enemies Defeated
4. Fastest Wave 10 Clear
5. Prestige Stars

---

### 8. SOCIAL FEATURES

**Shared World:**
- Multiple players in same server
- Each has own castle area (plot)
- Can see others' castles/defenses
- Can't interfere with each other's gameplay

**Trading System (Future):**
- Trade resources with other players
- Exchange rate based on supply/demand
- Trade window GUI

**Alliance/Clan System (Future):**
- Form clans with friends
- Clan buffs (+10% all gathering)
- Clan leaderboard
- Clan wars (PvP mode)

**Social UI:**
```
┌─────────────────────────────┐
│ LEADERBOARD                 │
├─────────────────────────────┤
│ 1. Player1 - Wave 15 ⭐⭐    │
│ 2. Player2 - Wave 12 ⭐⭐⭐   │
│ 3. YOU - Wave 8 ⭐          │
│ 4. Player4 - Wave 7         │
│ 5. Player5 - Wave 6         │
└─────────────────────────────┘
```

---

### 9. MONETIZATION STRATEGY

**Game Passes (25-100 Robux):**

**Resource Boost (50 Robux):**
- +25% gathering speed forever
- Visual: Golden glow on villagers

**Auto-Gather (75 Robux):**
- Earn 50% resources even when offline
- Up to 1 hour stored

**Quick Build (50 Robux):**
- Buildings construct instantly
- Soldiers train 50% faster

**Castle Skin Pack (100 Robux):**
- 5 unique castle appearances
- Purely cosmetic

**VIP Status (100 Robux):**
- All above benefits
- Special VIP crown icon
- Access to VIP server

**Developer Products (Consumables):**

**Resource Pack - Small (25 Robux):**
- +100 of each resource immediately

**Resource Pack - Large (75 Robux):**
- +500 of each resource immediately

**Wave Skip Token (50 Robux):**
- Skip next wave, get rewards
- Max 1 per session

**Anti-Pay-to-Win Design:**
- All content accessible to free players
- Paid benefits = convenience, not power
- Leaderboards separate free/paid if needed
- Cosmetics are main premium incentive

**Expected Revenue Model:**
- 5% players buy game passes (~$2-5 each)
- 10% players buy resource packs occasionally
- Target: $50-200/month for small game
- Scale with player count

---

## 🎨 Visual Style & Aesthetic

**Art Direction:**
- Low-poly, colorful Roblox style
- Clear visual language (colors = resources)
- Readable even on mobile
- Animations simple but satisfying

**Color Palette:**
- Wood: Brown/orange (#8B4513)
- Stone: Gray/blue (#708090)
- Food: Yellow/green (#FFD700)
- Player castle: Blue team color
- Enemy units: Red team color
- UI: Clean white/light blue

**Visual Effects:**
- Resource collection: Particle streams
- Building construction: Progress bar + sparkles
- Combat: Simple hit effects, no gore
- Wave start: Warning flash + sound
- Victory: Confetti + celebration sound

**UI Design:**
- Top bar: Resources, wave timer
- Left side: Building menu
- Right side: Military menu
- Bottom center: Quick stats (villagers, soldiers)
- Minimal, mobile-friendly

---

## 🗺️ Map Design

**Layout:**

```
┌─────────────────────────────────────┐
│  🌲  🌲    [TREES]       🌲  🌲     │
│                                     │
│  🪨  🪨   [ROCKS]        🪨  🪨     │
│                                     │
│         [PLAYER CASTLE]             │
│            🏰 (Center)              │
│                                     │
│  🌾  🌾   [FARMS]        🌾  🌾     │
│                                     │
│  [Other Player Castles visible]    │
│  🏰         🏰          🏰          │
└─────────────────────────────────────┘

Enemy spawn points: All 4 edges
Player build zone: 50x50 stud area around castle
Resource nodes: Scattered, respawn every 60 seconds
```

**Map Size:**
- Small: 200x200 studs (1-4 players)
- Medium: 300x300 studs (5-8 players)
- Large: 400x400 studs (9-12 players)

**Resource Node Placement:**
- 8-10 tree clusters
- 6-8 rock clusters  
- 4-6 farm plots
- Distributed evenly
- Respawn when depleted

---

## 📱 Platform Considerations

**PC:**
- Mouse for building placement
- Keyboard shortcuts (Q/W/E for villagers)
- Full UI visible
- Best experience

**Mobile:**
- Touch controls for building
- Simplified UI (larger buttons)
- Auto-camera positioning
- Slightly slower gathering to compensate

**Xbox/Console:**
- Controller support
- Radial menus for building
- Auto-targeting for placement
- Tested for accessibility

**Cross-platform:**
- All versions play together
- Balance adjusted per platform
- Mobile gets +10% gathering speed

---

## 🏗️ MVP DEVELOPMENT PLAN

### Phase 1: Core Foundation (Week 1-2)

**Goals:**
- Playable basic loop
- Resource gathering works
- Castle exists
- Simple wave system

**Features to Build:**
1. ✅ Map with player spawn
2. ✅ Castle (basic model, Level 1)
3. ✅ 3 resource types (wood, stone, food)
4. ✅ Resource nodes (trees, rocks, farms)
5. ✅ Villager spawning (1 type: generic gatherer)
6. ✅ Resource collection mechanic
7. ✅ Resource UI display
8. ✅ Basic enemy spawn (1 type: goblin)
9. ✅ Wave timer (5 minutes)
10. ✅ Win/loss conditions

**Success Criteria:**
- Can spawn villagers
- Villagers gather resources
- Resources show in UI
- Wave spawns after 5 min
- Can defeat/lose to wave

**Playtime:** ~5 minutes per round

---

### Phase 2: Military & Defense (Week 3-4)

**Goals:**
- Build and command army
- Multiple building types
- Better combat

**Features to Build:**
1. ✅ Barracks building
2. ✅ Train soldiers (swordsman, archer)
3. ✅ Soldier AI (auto-defend)
4. ✅ Combat system (soldiers vs enemies)
5. ✅ Building placement system
6. ✅ Walls (wooden)
7. ✅ Archer towers
8. ✅ Multiple enemy types (goblins, orcs)
9. ✅ Wave difficulty scaling
10. ✅ Castle damage system

**Success Criteria:**
- Can train 2 soldier types
- Soldiers auto-attack enemies
- Can build 3 building types
- Waves get progressively harder
- Castle can be damaged/destroyed

**Playtime:** ~10 minutes per round

---

### Phase 3: Progression & Polish (Week 5-6)

**Goals:**
- Castle upgrades
- Persistent progression
- Better visuals

**Features to Build:**
1. ✅ Castle upgrade system (Levels 1-3)
2. ✅ DataStore (save player progress)
3. ✅ Achievement system (basic)
4. ✅ Leaderboard (wave survived)
5. ✅ Visual effects (particles, sounds)
6. ✅ UI polish (better icons, animations)
7. ✅ Tutorial system (first-time players)
8. ✅ Wave rewards system
9. ✅ More villager types (specialized)
10. ✅ Balance pass

**Success Criteria:**
- Progress saves between sessions
- Castle can reach Level 3
- Leaderboard displays correctly
- Game looks polished
- Tutorial guides new players

**Playtime:** ~15 minutes per round

---

### Phase 4: Advanced Features (Week 7-8)

**Goals:**
- Full feature set
- Social features
- Ready for launch

**Features to Build:**
1. ✅ Castle Levels 4-5
2. ✅ Advanced units (knight, mage, dragon)
3. ✅ Advanced buildings (catapult, moat)
4. ✅ Prestige system
5. ✅ Trading system (basic)
6. ✅ Shared world (multi-player plots)
7. ✅ Game passes (monetization)
8. ✅ Boss waves (Wave 10+)
9. ✅ Sound design pass
10. ✅ Performance optimization

**Success Criteria:**
- Can reach Wave 10+
- All 5 unit types available
- Multiplayer works smoothly
- Monetization implemented
- Game runs 60 FPS

**Playtime:** 20+ minutes per round

---

## 🎯 POST-LAUNCH ROADMAP

### Month 1-2: Core Improvements
- Bug fixes based on feedback
- Balance adjustments
- Quality of life updates
- New cosmetics

### Month 3-4: Content Updates
- New enemy types (4-5 more)
- New buildings (2-3 more)
- Seasonal events
- Limited-time rewards

### Month 5-6: Major Features
- Clan/Alliance system
- PvP mode (optional)
- Custom maps
- Map editor

### Month 7+: Expansion
- New game modes
- Campaign/story mode
- Special boss events
- Community features

---

## 📊 Success Metrics

**Player Retention:**
- Day 1: 60%+ return
- Day 7: 30%+ return
- Day 30: 15%+ return

**Engagement:**
- Avg session: 10-15 minutes
- Sessions per day: 2-3
- Wave 5+ completion: 40%
- Wave 10+ completion: 10%

**Monetization:**
- Conversion: 5% of players
- ARPPU: $3-5
- Total revenue: $50-200/month initially

**Social:**
- 30% players have friends in game
- Trading: 20+ trades per day
- Clan participation: 15% of players

---

## 🚀 IMMEDIATE NEXT STEPS

### This Week:
1. ✅ Finalize game design (this document!)
2. ✅ Create asset list (what models/sounds needed)
3. ✅ Set up project structure in Roblox
4. ✅ Build basic map terrain
5. ✅ Create castle model (simple)

### Next Week:
1. Implement resource system
2. Create villager behavior
3. Build gathering mechanics
4. Test basic loop with kids
5. Iterate based on feedback

### Week 3:
1. Add enemy spawning
2. Implement wave timer
3. Create combat system
4. Build first complete round
5. Playtest with family

---

## 💡 DESIGN NOTES

### What Makes This Work:

**Simple but Strategic:**
- 3 resources (not 5+)
- 5 unit types (not 15+)
- Clear upgrade paths
- Intuitive building

**Fast-Paced:**
- 5-minute cycles keep it exciting
- No waiting around
- Always something to do
- Quick dopamine hits

**Progression Hooks:**
- Castle levels (long-term)
- Wave completion (short-term)
- Leaderboards (competitive)
- Prestige (mastery)

**Family-Friendly:**
- Non-violent (fantasy combat)
- Cooperative (can help friends)
- Educational (resource management)
- Achievable (not too hard)

### Similar Successful Games:

**Brainrot Royale:**
- Fast rounds ✅
- Collection mechanics ✅
- Viral appeal ✅

**Tower Defense Simulator:**
- Wave-based ✅
- Upgrade systems ✅
- Social play ✅

**Blox Fruits:**
- Long-term progression ✅
- Prestige system ✅
- Leaderboards ✅

**Our Unique Angle:**
- Villager management (AoE element)
- 5-minute cycles (faster than others)
- Simple enough for kids
- Strategic depth for parents

---

## ❓ POTENTIAL CHALLENGES & SOLUTIONS

**Challenge 1: Too Complex for Kids**
- Solution: Excellent tutorial
- Auto-suggestions ("Need more wood!")
- Simplified UI mode
- Kid-friendly tooltips

**Challenge 2: Balance Issues**
- Solution: Regular playtesting
- Data-driven balance adjustments
- Community feedback
- Iterative updates

**Challenge 3: Performance**
- Solution: Optimize early
- Limit max units on screen
- LOD for distant objects
- Mobile-first approach

**Challenge 4: Retention**
- Solution: Daily rewards
- Events/seasons
- New content monthly
- Social features

**Challenge 5: Monetization**
- Solution: Fair pricing
- No pay-to-win
- Cosmetics focus
- Regular sales

---

## 📝 GLOSSARY

**Castle:** Main building, player's base
**Villager:** Resource gatherer NPC
**Soldier:** Combat unit
**Wave:** Enemy attack phase
**Prestige:** Reset for permanent bonuses
**Node:** Resource source (tree, rock, farm)
**Stud:** Roblox distance unit (~0.28 meters)
**GUI:** Graphical User Interface
**NPC:** Non-player character
**LOD:** Level of Detail (graphics optimization)

---

**Document Version:** 1.0  
**Created:** March 8, 2026  
**Status:** Ready for Development

**Next Steps:**
1. Review with family (get kids' input!)
2. Create asset list
3. Start Phase 1 development
4. Test early and often

Let's build this! 🏰⚔️
