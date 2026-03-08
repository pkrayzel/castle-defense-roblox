# Roblox Game Development Project - Context Summary

**Date:** March 8, 2026  
**Developer:** Pavel (pkrayzel)  
**Experience:** 20 years software engineering, no game development  
**Recent Success:** Built trenujcestinu.online with AI assistance  
**Goal:** Create a fun Roblox game for kids, potentially monetizable

---

## Family & Target Audience

**Children:**
- 12-year-old daughter
- 10-year-old son

**Games They Enjoy:**
- Minecraft
- Brawlstars (on Roblox)
- Among Us
- Gartic Phone (drawing game)
- Fortnite
- Age of Empires (played with dad)
- Various Roblox games (Probostars, survival games)

**Key Interests:**
- Social/multiplayer games
- Collection mechanics
- Creative + competitive mix
- Strategy games

---

## Project Parameters

**Time Commitment:** ~20 hours/week (flexible, weekend-focused)

**Monetization Priority:** 5/10
- Want to cover hosting costs
- Not primary goal, but would be nice
- More focused on fun with kids than profit

**Development Approach:** 
- AI-assisted development (using Cursor + Claude)
- Rapid prototyping
- Iterate based on kids' feedback

---

## Research Findings - What Makes Roblox Games Successful (2026)

### Viral Game Patterns

1. **Collection + Progression = Success**
   - Adopt Me: 40B+ visits - emotional attachment to collectible pets
   - Pet Simulator 99: Deep progression + trading economy
   - Core loop: play → earn → acquire → trade → repeat

2. **Trading Economy is Massive**
   - Kids showcase rare collections
   - Creates ongoing engagement beyond gameplay
   - Generates natural YouTube/TikTok content

3. **Short Sessions + Regular Updates**
   - 15-minute session culture
   - Weekly events with limited items
   - Keeps players returning

4. **Social Mechanics Win**
   - Strong social themes + collection themes = top performers
   - Cooperative goals, group activities
   - Player-to-player interaction

### Monetization Sweet Spots

- Game Passes: 25-100 Robux range performs best for smaller games
- Premium benefits for speed/convenience (NOT pay-to-win)
- Seasonal/limited items
- Auto-collect features, cosmetics
- VIP areas/benefits

### Popular Game Types (2026)

**Top Games:**
- Brookhaven RP: 69B visits (social sandbox)
- Blox Fruits: 52.95B visits (anime-inspired RPG)
- Adopt Me: 40B visits (pet collection/trading)
- Grow a Garden: 21.19B visits (NEW 2026 - cozy farming)
- Tower of Hell: Skill-based obstacle courses

**Trending Mechanics:**
- Pet/creature collection with evolution
- Idle/AFK-friendly progression
- Trading systems
- Rebirth mechanics (reset for bonuses)
- Seasonal events with rare items

---

## Game Concept Ideas (Discussed)

### Option 1: "Kingdom Clash" ⭐⭐⭐⭐⭐ (RECOMMENDED)
**Concept:** Age of Empires meets Roblox collection mechanics

**Core Loop:**
- Start with small kingdom
- Collect and hatch "hero eggs" (warriors, mages, builders)
- Deploy heroes to gather resources, defend, attack
- Trade heroes with other players
- Form alliances for massive kingdom battles

**Why It Could Go Viral:**
- Strategy element (family loves AoE)
- Collection mechanics (emotional attachment)
- Trading economy built-in
- Social (alliances, cooperative raids)
- Unique angle: Few strategy-collection hybrids on Roblox
- Scalable: Start simple, add complexity

**Monetization:**
- Speed boosts for building/training
- Special hero egg types
- Kingdom customization
- Premium "auto-collect" features

**MVP Scope:**
- Single small map
- 3 resource types (wood, stone, food)
- 5 basic hero types
- Simple combat system
- Basic trading
- ~2-3 months at 20h/week

### Option 2: "Trophy Hunters" ⭐⭐⭐⭐
**Concept:** Brawlstars collection meets party game mechanics

**Core Loop:**
- Quick 5-minute mini-game rounds
- Win = earn trophies/currency
- Use currency to buy "champion eggs"
- Each champion unlocks new abilities
- Leaderboards + tournaments

**Mini-games:**
- Drawing challenges (Gartic Phone style)
- Quick strategy puzzles
- Team objectives
- Building challenges

### Option 3: "Garden Wars" ⭐⭐⭐⭐
**Concept:** Grow a Garden meets competitive elements

**Core Loop:**
- Grow magical plants → produce "essence"
- Use essence to hatch creature eggs
- Creatures help garden grow faster
- Creatures compete in friendly battles
- Trading system
- Seasonal events with rare seeds

---

## Roblox Platform Overview

### How Roblox Works

**Platform Type:**
- Game creation + distribution platform
- 70M+ daily users across PC/Mac/Mobile/Xbox/VR
- Instant publishing (no builds, no deployment)
- Built-in monetization (Robux economy)

**Architecture:**
- Client-server automatically handled by Roblox
- Server-side scripts: Authoritative, secure
- Client scripts: UI, local effects
- Automatic object replication

**Workspace Model:**
Everything is an object in a hierarchy:
```
Workspace (3D world)
├── Terrain
├── Parts
├── Models
└── Scripts

ServerScriptService (server code)
StarterPlayer (player setup)
StarterGui (UI)
```

**Development Tool:**
- Roblox Studio (free, Windows/Mac only)
- Visual editor + code editor combined
- Live testing (F5 to play instantly)
- Millions of free assets in Creator Store

**Language:**
- Luau (Roblox's optimized fork of Lua)
- Event-driven programming
- Similar to Python syntax but uses `end` instead of indentation
- Dynamic typing

**Publishing:**
- One button → live to millions
- No compilation, no builds
- Automatic cross-platform deployment

**Monetization Flow:**
```
Player buys Robux (real money)
→ Spends in game (passes/items)
→ Developer earns Robux
→ Exchange Robux for USD via DevEx
```
Exchange rate: ~$0.0035 per Robux

---

## Learning Resources Identified

### Official Documentation
- Main hub: https://create.roblox.com/docs
- Tutorials: https://create.roblox.com/docs/tutorials
- API reference: https://create.roblox.com/docs/reference/engine

### YouTube Channels (2026 Updated)
- **AlvinBlox** - Structured tutorials, beginner-friendly
- **PrizeCP Roblox** - 2026 series, current best practices

### Courses
- **Udemy:** "Complete 2026 ROBLOX Studio Introduction" (Free, 2 hours)
- **GameDev Academy:** Comprehensive written tutorials
- **Zenva Academy:** Roblox Game Development Mini-Degree (Paid)

### Community
- Roblox Developer Forum: https://devforum.roblox.com/
- Discord: Multiple active developer servers
- Reddit: Various Roblox development subreddits

### Weekend Learning Plan (Recommended)
**Day 1 (Saturday - 5 hours):**
- Download Roblox Studio
- Watch AlvinBlox intro
- Follow "Create Your First Experience" tutorial
- Build simple obby
- Publish it

**Day 2 (Sunday - 3 hours):**
- Learn basic Lua scripting
- Build coin collection system
- Add simple shop
- Kid playtest

---

## AI-Assisted Development Strategy

### Workflow with Cursor

**Setup:**
1. Roblox Studio for visual building + testing
2. Cursor for all scripting
3. Copy scripts between Cursor ↔ Roblox Studio
4. Test → iterate → repeat

**Process Loop:**
1. Design in Roblox Studio (5 min) - place objects, terrain
2. Describe to Cursor (2 min) - what script should do
3. AI generates code (30 sec)
4. Copy to Roblox Studio (1 min) - paste into ServerScriptService
5. Test (2 min) - press F5, try feature
6. Iterate with AI (2 min) - fix errors, improve

**Effective Cursor Prompting Template:**
```
Create a Roblox [script/GUI/system] that:
1. [Specific behavior]
2. [Specific behavior]
3. [Edge case handling]

Requirements:
- Use [specific Roblox services]
- Should be server-side/client-side
- Handle errors gracefully
```

**Good Example Prompts:**

For game logic:
```
Create a Roblox ServerScript that:
1. Creates a "resource node" system where parts tagged "Resource" can be collected
2. When player touches resource, award them coins
3. Store coin value in player.leaderstats.Coins
4. Make resource respawn after 30 seconds
5. Add particle effect when collected

Use: ReplicatedStorage for shared data, CollectionService for tagged parts
```

For UI:
```
Create a Roblox ScreenGui with:
1. Shop button in bottom center
2. When clicked, show shop frame with 3 egg options
3. Each egg shows cost, rarity, image
4. Handle purchase through RemoteEvent
5. Show "Not enough coins!" if can't afford
6. Make it mobile-friendly

Style: Modern, clean, use TweenService for animations
```

---

## Actual Setup & Initial Attempts

### Software Installed
✅ Roblox Studio downloaded  
✅ Cursor available

### First Game Session

**World Building:**
- Created Baseplate template
- Added colored parts (platforms)
- Added decorative objects: car, castle, house
- Named one part "WinPart" (later "CoolPart")

**Script Attempts:**

1. **First Script - Win Detection:**
   - Goal: Detect when player touches "WinPart", show message, teleport
   - Problem: SetCore notification error
   - Error: "SetCore is not a valid member of PlayerGui"
   - Status: Script detects touches correctly, but notification fails

2. **Second Script - Chat Message:**
   - Goal: Use chat instead of notifications
   - Problem: Chat API permission error
   - Error: "The current thread cannot call 'Chat' (lacking capability Plugin)"
   - Status: Script detects touches, but can't send messages

**Output Window Discovery:**
- Initially couldn't find Output window
- Located at: View tab → Output checkbox
- Critical for debugging

---

## Current Technical Issues

### Problems Encountered

1. **Notification Systems Don't Work in Studio:**
   - SetCore notifications fail in server scripts
   - Chat API requires special permissions
   - Both approaches generated errors

2. **AI-Generated Code Limitations:**
   - Cursor generates syntactically correct code
   - But uses APIs that don't work in certain contexts
   - Server scripts can't directly interact with player GUI/chat

### Error Log Patterns
```
SetCore is not a valid member of PlayerGui
The current thread cannot call 'Chat' (lacking capability Plugin)
```

Both errors indicate the same root issue: Server scripts can't directly manipulate player UI/chat.

---

## Next Steps & Recommendations

### Immediate Solution (Recommended)

**Switch to Visual Feedback Instead of Messages:**

Options for immediate success:
1. **Rainbow Flashing Part** - Part changes colors when touched (VERY obvious)
2. **Launch Pad** - Player shoots into sky when touched
3. **Speed Zone** - Player runs super fast
4. **Coin Collector** - Visual counter on screen
5. **Random Teleporter** - Player teleports to random location

**Why Visual Feedback Works Better:**
- No notification API issues
- Instantly obvious when working
- More fun for kids
- No debugging needed

### Short-term Goals (This Weekend)

1. Get ONE simple mechanic working perfectly (e.g., Launch Pad)
2. Let kids playtest
3. Get their feedback
4. Add 2-3 more simple mechanics based on feedback

### Medium-term Goals (Next 2-4 Weeks)

1. Build Kingdom Clash MVP:
   - Small map with resource nodes
   - Basic collection system
   - Simple hero spawning
   - Coin economy
   - Basic shop

2. Implement core loop:
   - Collect resources → Buy eggs → Hatch heroes → Deploy heroes

3. Add progression:
   - Leaderboard
   - Data persistence
   - Trading basics

### Long-term Goals (2-3 Months)

1. Full Kingdom Clash features:
   - Multiple maps/zones
   - Hero abilities and upgrades
   - Alliance system
   - Combat mechanics
   - Trading marketplace

2. Monetization:
   - Game passes (speed boosts, auto-collect)
   - Premium eggs
   - Cosmetic customization
   - VIP benefits

3. Marketing:
   - Good thumbnail/icon
   - Optimized description
   - Initial player acquisition
   - YouTube/TikTok presence

---

## Key Learnings So Far

### What Works
✅ AI can generate Roblox scripts effectively  
✅ Visual building in Roblox Studio is intuitive  
✅ Script detection logic works perfectly  
✅ Output window is essential for debugging  
✅ Cursor + Roblox workflow is viable  

### What's Challenging
❌ Notification/messaging APIs are complex  
❌ Server vs Client script context matters  
❌ AI sometimes uses wrong APIs for context  
❌ Need to understand Roblox's security model  
❌ Documentation research needed for edge cases  

### Development Philosophy
- **Start visual** - Use effects you can SEE working
- **Iterate with kids** - Their feedback is gold
- **Simple first** - MVP over perfection
- **Learn by doing** - Build, break, fix, repeat
- **Use AI smartly** - Review code, understand it, iterate

---

## Resources to Reference

### Roblox-Specific
- Creator Hub: https://create.roblox.com/docs
- Developer Forum: https://devforum.roblox.com/
- Monetization Guide: https://create.roblox.com/docs/production/monetization

### AI Prompting for Roblox
- Always specify ServerScript vs LocalScript
- Request error handling in prompts
- Ask for comments/explanations
- Include context about game objects
- Specify Roblox services to use

### Quick Reference
```lua
-- Basic Roblox Script Structure
local Players = game:GetService("Players")

-- Touch detection
part.Touched:Connect(function(hit)
    local character = hit.Parent
    local player = Players:GetPlayerFromCharacter(character)
    if player then
        -- Do something
    end
end)

-- Teleport player
humanoidRootPart.CFrame = CFrame.new(0, 5, 0)

-- Change properties
part.BrickColor = BrickColor.new("Bright red")
part.Size = Vector3.new(10, 1, 10)
```

---

## Contact & Project Info

**Developer:** Pavel  
**Location:** Třinec, Moravskoslezský, CZ  
**Tools:** Cursor, Roblox Studio, Claude AI  
**Project Status:** Initial setup phase  
**Next Session:** Weekend prototyping with kids

---

## Questions to Explore

1. How to properly implement UI notifications from server scripts?
2. What's the best way to handle player data persistence?
3. How to optimize for mobile devices?
4. What are current Roblox API best practices for 2026?
5. How to structure code for scalability?
6. What security considerations for trading systems?
7. How to handle multiplayer synchronization?
8. Best practices for monetization without pay-to-win?

---

*Document created: March 8, 2026*  
*Last updated: Session 1 - Initial setup and troubleshooting*
