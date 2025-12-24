# Napoleonic Wars: Perspectives
## Game Design Document

**Working Title:** Napoleonic Wars: Perspectives
**Genre:** Historical First-Person Shooter / Real-Time Tactics Hybrid
**Engine:** Godot 4.x
**Target Audience:** Ages 12+, history enthusiasts, players seeking depth without mature content
**Inspiration:** Battlefield 1 War Stories, Total War series, Brothers in Arms

---

## 1. Vision Statement

An immersive single-player experience that puts players in the boots of soldiers and the shoes of generals during the Napoleonic Wars (1803-1815). Through three national campaigns—British, French, and Russian—players experience history from multiple perspectives, understanding both the terror of the front line and the weight of command.

**Core Philosophy:**
- Historical authenticity over Hollywood spectacle
- Educational value woven into engaging gameplay
- Violence conveyed through tension and consequence, not gore
- Multiple scales of play creating a complete picture of Napoleonic warfare

---

## 2. Target Audience

### Primary: "Nerdy 12-Year-Olds"
- Intellectually curious players who want depth
- History enthusiasts or potential history enthusiasts
- Players whose parents restrict M-rated games
- Seeking something smarter than typical shooters

### Secondary
- Adult history buffs
- Parents looking for educational games with substance
- Total War / strategy game fans wanting ground-level immersion

### Content Rating Target: ESRB T (Teen) or E10+
- No blood/gore
- Violence depicted through falling soldiers, retreating units
- Emphasis on survival, objectives, and historical drama
- Death handled with gravity, not spectacle

---

## 3. Campaign Structure

### Three National Arcs

Each campaign tells a complete story from that nation's perspective, featuring 4-5 missions that alternate between Soldier, Officer, and General perspectives.

---

### CAMPAIGN 1: THE BRITISH - "The Long Road" (Peninsular War, 1808-1814)

**Theme:** Resilience, adaptation, and Wellington's methodical genius

| Mission | Perspective | Battle/Setting | Focus |
|---------|-------------|----------------|-------|
| 1. "First Blood" | Soldier (Private) | Vimeiro, 1808 | Introduction to line infantry combat |
| 2. "Hold the Line" | Officer (Lieutenant) | Talavera, 1809 | Small unit tactics, managing your men |
| 3. "The Fortress" | Soldier | Siege of Badajoz, 1812 | Assault mechanics, urban combat |
| 4. "The Ridge" | General | Salamanca, 1812 | First strategic battle, defeating Marmont |
| 5. "Into France" | Mixed | Vitoria, 1813 | Culmination, full perspective switching |

**Historical Hooks:**
- Portuguese and Spanish allies
- Guerrilla warfare context
- Logistics and supply (the "lines of Torres Vedras")
- Rifle-armed skirmishers vs. line infantry

---

### CAMPAIGN 2: THE FRENCH - "The Eagle's Flight" (1805-1812)

**Theme:** Glory, hubris, and the human cost of empire

| Mission | Perspective | Battle/Setting | Focus |
|---------|-------------|----------------|-------|
| 1. "The Sun of Austerlitz" | Soldier (Grenadier) | Austerlitz, 1805 | Peak of French power |
| 2. "Old Guard" | Officer (Captain) | Friedland, 1807 | Elite unit pride |
| 3. "Spanish Ulcer" | Soldier | Peninsular skirmish | The guerrilla nightmare |
| 4. "The Emperor's Will" | General | Wagram, 1809 | Grinding Austrian resistance |
| 5. "The Road to Moscow" | Mixed | Borodino → Retreat, 1812 | Triumph to disaster |

**Historical Hooks:**
- Napoleon's command style and presence
- The Grande Armée's multinational composition
- Conscription and veteran dynamics
- The psychological shift from conquest to survival

---

### CAMPAIGN 3: THE RUSSIAN - "Mother Russia" (1812)

**Theme:** Sacrifice, strategic depth, and national survival

| Mission | Perspective | Battle/Setting | Focus |
|---------|-------------|----------------|-------|
| 1. "Retreat" | Soldier (Infantryman) | Smolensk, 1812 | Fighting withdrawal |
| 2. "Scorched Earth" | Officer | Burning villages | The terrible cost of strategy |
| 3. "The Redoubt" | Soldier | Borodino (Raevsky Redoubt) | Desperate defense |
| 4. "Kutuzov's Gambit" | General | Borodino strategic | Losing the battle, winning the war |
| 5. "Winter's Children" | Mixed | Berezina pursuit | Hunting the Grande Armée |

**Historical Hooks:**
- Fabian strategy and strategic retreat
- Cossack harassment tactics
- The decision to burn Moscow
- General Winter as ally

---

## 4. Core Gameplay Systems

### 4.1 Soldier Mode (First-Person)

**Movement & Stance:**
- Walk, run, crouch, prone
- Formation alignment (stay in line for morale/accuracy bonuses)
- Fatigue system affecting accuracy and reload speed

**Combat - Musket:**
- Reload cycle: ~15-20 seconds (historical)
  1. Bite cartridge
  2. Pour powder
  3. Ram ball
  4. Prime pan
  5. Present and fire
- Accuracy: Effective range ~50-75 meters, smooth-bore spread
- Bayonet: Primary melee, charge attacks
- Can be interrupted by incoming fire (fumble mechanic)

**Combat - Other Weapons:**
- Rifle (British): Slower reload, much better accuracy, skirmisher role
- Cavalry saber: If mounted missions included
- Officer's sword and pistol

**Morale System:**
- Personal morale bar affected by:
  - Casualties nearby
  - Officer presence (positive)
  - Holding formation (positive)
  - Taking fire without returning (negative)
  - Victory/objective completion (positive)
- Low morale: Shaky aim, slower actions
- Break: Forced retreat (not player death)

**Health & Damage:**
- No health regeneration
- Single serious wound = mission end (carried off field)
- Near misses cause suppression (screen effects, accuracy penalty)
- Focus on "not getting hit" rather than tanking damage

---

### 4.2 Officer Mode (Third-Person / Close Third)

**Unit Command:**
- Direct squad of 8-12 soldiers
- Orders: Form line, form column, advance, halt, fire, charge, take cover
- Positioning relative to the enemy

**Leadership Mechanics:**
- Presence: Staying near troops boosts their morale
- Rally: Actively recover broken soldiers
- Example setting: Standing in front during a charge

**Personal Combat:**
- Sword and pistol
- Leading charges
- Dueling enemy officers

**Information:**
- Receive orders from above (objectives)
- Report observations (smoke signals, runners)
- Limited battlefield awareness (fog of war)

---

### 4.3 General Mode (Top-Down Real-Time Tactics)

**Scale:**
- Brigades/Divisions as units (500-5000 men represented)
- Historical battlefield maps
- Real-time with pause option

**Commands:**
- Movement orders (march, quick march, charge)
- Formation changes (line, column, square)
- Facing and positioning
- Commit reserves
- Artillery targeting

**Information & Fog of War:**
- Only see what scouts/units report
- Delayed information (courier travel time)
- Smoke obscuring parts of battlefield

**Victory Conditions:**
- Objective-based (take positions, hold ground, break enemy morale)
- Army morale as aggregate of unit morale
- Historical outcome not guaranteed—player can change history

**Transition Mechanic:**
- "Join the Fight" - zoom into critical moments as soldier/officer
- Seamless or loading screen TBD based on technical constraints

---

## 5. Historical Authenticity Systems

### 5.1 Uniform & Equipment Accuracy

- British: Red coats, shakos, Brown Bess muskets, Baker rifles (95th)
- French: Blue coats (white for some units), shakos/bearskins, Charleville muskets
- Russian: Green coats, various headgear, mix of musket types

Detailed reference materials to be compiled.

### 5.2 Tactical Doctrine

- Line infantry fights in lines (3 ranks deep)
- Column for movement and shock
- Square against cavalry
- Skirmishers screen the main force
- Artillery as "King of Battle"

### 5.3 Historical Codex

In-game encyclopedia unlocked through play:
- Battles
- Units
- Personalities (Wellington, Napoleon, Kutuzov, Ney, etc.)
- Weapons and equipment
- Daily life of soldiers
- Primary source excerpts

---

## 6. Art Direction

### Visual Style
- Grounded realism, not stylized
- Period-accurate uniforms and equipment
- Atmospheric: Smoke, dust, weather
- Muted palette punctuated by uniform colors

### Audio
- Period instruments for soundtrack (fife, drum, strings)
- Realistic musket/cannon sounds
- Ambient battlefield (shouts, horses, distant fire)
- Minimal UI sounds—immersion focus

### UI Philosophy
- Minimal HUD in soldier mode (immersion)
- Clear tactical UI in general mode
- Period-appropriate aesthetic (parchment, ink, wax seals)

---

## 7. Age-Appropriate Violence Guidelines

### Do:
- Show soldiers falling, clutching wounds, being carried off
- Convey the chaos and fear of battle
- Show the weight of casualties (empty ranks, somber moments)
- Include field hospitals as non-graphic recovery areas

### Don't:
- Graphic blood or dismemberment
- Execution or torture scenes
- Gratuitous death animations
- Gore as spectacle

### Narrative Approach:
- Deaths have meaning—named characters with stories
- Post-battle reflection scenes
- Letters home, family mentions
- Cost of war shown through loss, not shock

---

## 8. Technical Considerations

### Godot 4.x Features to Leverage
- GDScript for core gameplay
- 3D rendering for all modes
- Navigation mesh for AI movement
- Terrain system for battlefields

### Key Technical Challenges
1. **Large-scale battles** - LOD systems, instancing for distant troops
2. **Formation AI** - Units maintaining cohesion
3. **Fog/smoke rendering** - Atmospheric authenticity
4. **Perspective transitions** - Soldier ↔ General mode
5. **Morale simulation** - Army-wide emergent behavior

### Prototype Priority
1. Soldier mode musket combat feel
2. Basic formation AI (8-man squad holding line)
3. General mode unit movement on test map
4. Morale system prototype

---

## 9. Development Phases

### Phase 1: Foundation (Prototype)
- [ ] Basic first-person movement and musket firing
- [ ] Single squad AI (form line, fire on command)
- [ ] Placeholder battlefield (flat terrain, simple cover)
- [ ] Core reload mechanic

### Phase 2: Soldier Experience
- [ ] Complete soldier combat (musket, bayonet)
- [ ] Morale system
- [ ] One complete soldier mission (Vimeiro or Austerlitz)
- [ ] Basic officer commands

### Phase 3: General Mode
- [ ] Top-down camera and controls
- [ ] Brigade-level units
- [ ] Order system
- [ ] One complete battle (Salamanca scale)

### Phase 4: Integration
- [ ] Perspective switching
- [ ] Full British campaign
- [ ] Codex system
- [ ] Polish and playtesting

### Phase 5: Expansion
- [ ] French campaign
- [ ] Russian campaign
- [ ] Additional polish
- [ ] Release preparation

---

## 10. Open Questions

1. **Cavalry gameplay** - Mounted combat as separate mode or scripted?
2. **Naval battles** - Include Trafalgar or keep land-focused?
3. **Multiplayer potential** - Future expansion or single-player only?
4. **Voice acting** - Full VO or text with partial VO?
5. **Platform targets** - PC only or console considerations?

---

## Appendices

- See RESOURCES.md for historical references
- See TECHNICAL_NOTES.md for Godot-specific documentation
- See ART_REFERENCES.md for visual reference collection
