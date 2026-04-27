# Chronicles of Tibia — Documento de Proyecto

> **Para Claude en Cowork:** Lee este documento completo antes de tocar cualquier archivo.
> Contiene el historial de decisiones, el estado actual del código y los próximos pasos priorizados.

---

## 1. QUÉ ES ESTE PROYECTO

RPG top-down tile-based inspirado en el Tibia clásico (2001-2005). Single HTML file, canvas 2D puro, sin dependencias externas. El objetivo es replicar el aesthetic y feel del Tibia original con mecánicas modernas y pulidas.

**Archivo principal:** `tibia-rpg-v3.html`
**Plataforma objetivo:** PC Desktop (Chrome/Firefox)
**Estado actual:** Versión 3 — jugable y pulida, con sistemas completos

---

## 2. ESTRUCTURA DE ARCHIVOS

```
tibia-rpg/
  ├── tibia-rpg-v3.html       ← juego completo (todo inline: HTML + CSS + JS)
  ├── PROYECTO.md             ← este archivo
  └── assets/
      ├── sprites/            ← aquí van los PNG de sprites cuando los haya
      │   ├── player/
      │   ├── monsters/
      │   ├── tiles/
      │   └── ui/
      └── audio/              ← aquí van los archivos de audio cuando los haya
```

---

## 3. HISTORIAL DE VERSIONES

### v1 — Prototipo base
- Mapa generado proceduralmente (cellular automata)
- 4 zonas, 8 tipos de monstruos + 4 bosses
- Sistema de combate por adyacencia (caminar encima = atacar)
- 4 skills con cooldown (Q/W/E/R) — **bug:** W conflicto con WASD
- Sistema de niveles con EXP escalada
- UI: barras HP/MP/EXP, minimap, log de combate, hotbar
- Loot de gold y boss keys

### v2 — Pulido completo (todos los problemas del diagnóstico resueltos)
- **Input remap:** skills movidos a 1/2/3/4, WASD completamente libre
- **Game feel:** screenshake calibrado por intensidad, border flash rojo/verde, flash 200ms en monstruos
- **Mapa garantizado:** BFS de conectividad — exit siempre alcanzable
- **Balanceo matemático:** Demon Lord atk 30 (era 40), +def por nivel, Heal CD 5s (era 8s)
- **Merchant tile** (💰) en cada zona con shop contextual por zona
- **Equipment drops** de bosses — auto-equip con stats permanentes
- **Zone summary screen** — kills/gold/XP antes de cada transición
- **Boss HP bar** dedicada en canvas, cambia color en Phase 2
- **Phase 2 visual** — screenshake + flash rojo pantalla + log en canvas
- **Proyectil visual** del Necromancer
- **Seed de mapa** visible en sidebar para reproducir bugs
- **Pantalla de título** y pantalla de victoria

### v3 — Sistema de pociones rediseñado (versión actual)
- **Pociones se guardan** en inventario al comprar (no se consumen al instante)
- **Clic derecho** sobre slot de inventario = usar poción
- **Tooltip** al hacer hover: nombre, efecto, "Right-click to use"
- Distinción entre consumibles (pociones) y permanentes (amuletos)
- Consumibles se stackean, contador decrece al usar, se eliminan al llegar a 0
- Items de equipo (drops de boss) se auto-equipan al recoger del suelo

---

## 4. ARQUITECTURA DEL CÓDIGO

El archivo `tibia-rpg-v3.html` está organizado en secciones comentadas:

```
// === CONSTANTS             → TW, TH, VW, VH, CW, CH
// === ZONE DEFINITIONS      → array ZONES[4] con config por zona
// === SHOP ITEMS            → objeto SHOP_ITEMS con consumable:true/false
// === MONSTER TEMPLATES     → objeto MTMPL con stats de cada monstruo
// === EQUIPMENT DROPS       → drops por tipo de boss
// === SKILLS                → array SKILLS[4] con lógica de cada skill
// === GAME STATE            → objeto G con todo el estado de partida
// === MAP GENERATION        → genMap(), seededRng(), isReachable() BFS
// === MONSTER SPAWN         → spawnMonsters(), mkMonster()
// === PLAYER                → mkPlayer()
// === INIT ZONE             → initZone(idx, keepPlayer)
// === RENDERER              → render(), drawTile(), drawMonster(), drawPlayer(), drawLoot()
// === GAME LOOP             → loop(ts) con requestAnimationFrame
// === INPUT                 → KEYS{}, processHeldKeys(), handleKeyPress()
// === MOVEMENT              → tryMove(), walkable()
// === COMBAT                → playerAtk(), dealDmgM(), onMDeath(), lvCheck()
// === MONSTER AI            → updateMonsters(), tryMMove(), mAtk(), mRangedAtk()
// === SKILLS (USE)          → useSkill(i), nearest()
// === BOSS SPAWN            → checkBossSpawn(), spawnBoss()
// === LOOT                  → pickLoot()
// === MERCHANT              → openMerchant(), closeMerchant(), buyItem()
// === ZONE SUMMARY          → showZoneSummary(), proceedToNextZone(), showVictory()
// === DEATH                 → playerDie(), respawn()
// === EFFECTS               → shake(), flashBorder(), spawnFT(), spawnEffect(), showFade()
// === UI UPDATE             → updateUI(), updateCDUI(), updateInvUI(), useInventoryItem()
// === CHAT LOG              → addLog(txt, cls)
// === START                 → startGame()
```

---

## 5. SISTEMAS IMPLEMENTADOS — ESTADO DETALLADO

### Mapa
- Generación procedural via cellular automata (4 iteraciones)
- Seed reproducible (visible en sidebar)
- BFS de conectividad garantiza exit alcanzable
- Tipos de tile: 0=wall, 1=floor, 2=stairs locked, 3=stairs open, 4=torch, 5=merchant
- Tamaños: zona 1=30×30, zona 2=32×32, zona 3=34×34, zona 4=36×36

### Combate
- Auto-attack: caminar sobre tile de monstruo
- Fórmula: `dmg = max(1, atk + random(0,6) - monster.def)`
- Screenshake en cada hit (intensidad variable)
- Flash blanco 200ms en monstruo golpeado
- Border flash rojo al recibir daño, verde al curar

### Monsters AI
- Aggro a 7 tiles de distancia
- Chase: prioriza eje X, luego Y, luego diagonal
- Wander: dirección persistente con cambio cada 2-4 segundos
- Stunned: skippea turnos
- Ranged (Necromancer): ataca desde distancia ≤7, efecto de proyectil visual

### Skills (teclas 1 2 3 4)
| Key | Skill | CD | MP | Efecto |
|-----|-------|----|----|--------|
| 1 | Heal | 5s | 20 | +32% maxHP |
| 2 | Power Strike | 5s | 15 | 2.5× daño al más cercano |
| 3 | Fireball | 10s | 30 | AoE radio 1 tile al más cercano |
| 4 | Shield Bash | 6s | 10 | Stun 3 turnos + 0.8× daño |

### Progresión
- EXP threshold: `100 * 1.6^(nivel-1)`
- Por nivel: +12 maxHP, +6 maxMP, +1 ATK, +def cada 4 niveles
- Zona 1: minLevel 1 | Zona 2: minLevel 4 | Zona 3: minLevel 8 | Zona 4: minLevel 13

### Inventario
- 5 columnas, slots de 34×34px
- Hover → tooltip con nombre, efecto, instrucción
- Clic derecho → usar consumible (pociones, elixires)
- Equipment drops de boss → auto-equip al recoger
- Gold stackeable, keys individuales

### Shop (tile 💰 en cada zona)
- Zona 1: HP Potion (20gp), MP Potion (15gp)
- Zona 2: + War Amulet (100gp, +3ATK permanente)
- Zona 3: + Full Elixir (60gp), Mega Potion (80gp)
- Zona 4: todos los anteriores

### Boss system
- Spawn al matar 60% de monstruos regulares
- HP = 3× base, ATK = 1.6× base
- Barra de HP dedicada en canvas
- Phase 2 al 50% HP (Demon Lord): +50% ATK, color naranja, screenshake + flash pantalla
- Drop: gold + key + equipment único por boss

### Equipment drops por boss
| Boss | Item | Stat | Bonus |
|------|------|------|-------|
| Giant Rat | Sewer Blade 🗡 | ATK | +3 |
| Orc Warrior | Orc Shield 🛡 | DEF | +4 |
| Necromancer | Death Robe 🧥 | ATK | +5 |
| Demon Lord | Demon Crown 👑 | ATK | +8 |

---

## 6. DECISIONES DE DISEÑO TOMADAS (no revertir sin razón)

**D1 — Skills en 1/2/3/4, no Q/W/E/R**
Razón: W conflicto con WASD. Decisión irreversible mientras se use WASD.

**D2 — Pociones guardadas en inventario, no consumo inmediato**
Razón: consumo inmediato desperdicia pociones compradas con HP llena. Clic derecho es estándar de género (Diablo, Tibia original).

**D3 — BFS de conectividad obligatorio en generación de mapa**
Razón: sin BFS, ~15-20% de mapas tienen el exit en isla desconectada. No negociable.

**D4 — Boss spawn al 60% de kills, no manual ni automático**
Razón: fuerza exploración sin bloquear artificialmente. Probado y funciona bien.

**D5 — Equipment auto-equip al recoger (no sistema de selección)**
Razón: mantiene la complejidad manejable para un single-file sin UI de equipment. Revisable si se añade un sistema de inventario más complejo.

**D6 — Damage formula incluye defensa del monstruo**
Razón: crea diferenciación táctica entre monstruos. Sin defensa, todos se sienten igual.

---

## 7. PROBLEMAS CONOCIDOS PENDIENTES

### P1 — Sin audio (prioridad media)
El juego no tiene ningún sonido. No hay efectos de sonido ni música. Impacta directamente el game feel. Ver sección 8 para plan de implementación.

### P2 — Sprites son rectángulos con letras (prioridad alta cuando haya assets)
Los monstruos y el jugador son rectángulos de colores con una letra encima. Funciona visualmente pero no tiene el aesthetic pixel-art de Tibia. Pendiente de assets.

### P3 — Sin persistencia entre sesiones (prioridad baja)
El juego no guarda progreso. Cada recarga empieza desde cero. Implementable con localStorage.

### P4 — Sin variación de monstruos avanzada (prioridad baja)
Todos los monstruos del mismo tipo tienen stats idénticos. Podría añadirse variación ±20% para más imprevisibilidad.

### P5 — Merchant no se cierra al alejarse (prioridad baja)
Actualmente el merchant se abre al caminar sobre el tile y se cierra con Escape o el botón Close. No se cierra automáticamente al alejarse.

---

## 8. PRÓXIMOS PASOS PRIORIZADOS

### Alta prioridad

**NEXT-1 — Integrar sprites PNG**
Cuando haya assets en `assets/sprites/`, reemplazar los rectángulos del renderer por `drawImage()`.
- Player: `assets/sprites/player/player.png`
- Monstruos: `assets/sprites/monsters/{type}.png`
- Tiles: `assets/sprites/tiles/tileset.png` (spritesheet 32×32 por tile)
- El código de dibujo está en las funciones `drawPlayer()`, `drawMonster()`, `drawTile()`

**NEXT-2 — Añadir audio**
Web Audio API, sin dependencias externas. Plan:
- Efectos: hit, death, levelup, skill_use, loot_pickup, boss_spawn
- Música: loop ambiental por zona (dungeon, forest, ruins, lava)
- Archivos en `assets/audio/{nombre}.mp3` o `.ogg`
- Toggle mute en UI

### Media prioridad

**NEXT-3 — Más tipos de monstruos por zona**
Actualmente 2 tipos por zona + boss. Añadir un tercero para más variedad táctica.

**NEXT-4 — Sistema de quests mínimo**
Un NPC en cada zona con un objetivo (matar X monstruos, conseguir Y gold) que recompense con XP o gold extra.

**NEXT-5 — Persistencia con localStorage**
Guardar: level, gold, inventory, current zone. Cargar al abrir el juego.

### Baja prioridad

**NEXT-6 — Tiles animados**
Antorchas ya tienen efecto de flicker. Agua, lava, portales podrían tener animación de frame.

**NEXT-7 — Monstruo con AI de flanqueo**
Un tipo de monstruo que no chase en línea recta sino que intenta rodear al jugador (movimiento perpendicular). Diferenciación táctica real.

---

## 9. CONVENCIONES DE CÓDIGO

- Nombres cortos para el estado de juego: `G` (game state), `p` (player), `m` (monster)
- Funciones de render: `draw*()` — solo dibujan, sin lógica de juego
- Funciones de lógica: verbos directos (`tryMove`, `playerAtk`, `dealDmgM`)
- `addLog(texto, clase)` para todos los mensajes al chat — clases: p, m, h, lv, sy, lo, bs, sk, eq
- `spawnFT(texto, x, y, color, big)` para floating text en canvas
- `shake(intensidad, duracion_ms)` para screenshake
- Estado del mapa en `G.map.tiles[y][x]` — siempre Y primero, X segundo
- Coordenadas del mundo en tiles, no en píxeles

---

## 10. CONTEXTO DEL DESARROLLADOR

- Solo developer, no programador profesional
- Plataforma: PC Desktop, Chrome/Firefox
- Workflow: editar el HTML directamente, abrir en navegador para testear
- Preferencia: código comprensible sobre código óptimo
- El juego debe seguir siendo un single HTML file sin dependencias externas
- Assets visuales y de audio se añadirán progresivamente desde la carpeta `assets/`

---

*Documento generado: Abril 2026*
*Versión del juego documentada: v3*
