# Roguelite — diseño exploratorio

**Estado**: exploración cerrada, implementación **no iniciada**.
**Objetivo**: validar si el loop de mejoras + boss bullethell engancha, y medir en qué nivel aburre.
**Decisiones cerradas**: modo **endless** para el primer test, movimiento híbrido, mejora cada 2 oleadas.
**Fuente completa**: Engram `sdd/v2-roguelite/explore` (exploración técnica) y `sdd/galaga1981/roadmap`.

## Visión (en palabras del autor)

> Cada X tiempo o Y oleadas el jugador elige una mejora. La gracia es que se arme un deplome de partículas y muchas cosas brillando y parpadeando. Ajustar enemigos y oleadas para que aguanten algo. Cada Z tiempo, un boss con mecánicas bullethell para poner a prueba la habilidad. Que las mejoras no sean solo estadísticas: escudos, láseres, cuanto más fantástico mejor.

## Decisiones

| Tema | Estado | Decisión |
|---|---|---|
| Estructura de run | ✅ cerrado | **Endless**. Sin victory. La run termina cuando morís. |
| Mejora | ✅ cerrado | Cada **2 oleadas completadas** + una garantizada tras cada boss. No por tiempo. |
| Movimiento | ✅ cerrado | **X-only en oleadas**, **Y libre en boss**. Transición con input bloqueado + lerp. |
| Boss | ✅ cerrado | Cada **8 niveles**, bullethell, 3 fases. |
| Mejoras no estadísticas | ✅ cerrado | Escudos, láseres, drones, órbitas, área, tiempo. Mínimo 12 en el primer slice. |
| Vidas | ✅ implementado en M3 U1 | 3 vidas. Golpe = -1 vida + 1.5 s i-frames + blink. |
| Captura del tractor | ✅ implementado en M3 U1 | -1 vida. Deja de ser decorativo. |
| Habilidad activa | 🟡 propuesta | Un botón (dash o bomba). El juego es dodge + build, no disparo manual. |
| Catálogo | 🟡 propuesta | 24 mejoras al ship, 12-14 en el MVP. |
| Colisiones de peligro | 🟡 propuesta | **Matemática (distancias), no física**. Física solo para balas propias vs enemigos. |

## Loop de run (endless)

```
Home (tap Jugar)
  -> Run start: 3 vidas, nivel 1, 0 mejoras, score 0
  -> Nivel normal: entrada, dives, disparo enemigo
       -> grilla vacía = nivel completado
       -> cada 2 niveles: pausa + 3 cartas de mejora (elegir 1)
  -> Nivel multiplo de 4: Challenging (bonus, sin riesgo)
  -> Nivel multiplo de 8: Boss bullethell (3 fases), prioridad sobre challenging
       -> al morir el boss: mejora garantizada + nivel siguiente
  -> Golpe: -1 vida, i-frames 1.5 s, limpieza de balas en 2.5 u
  -> 0 vidas: GameOver (score + nivel alcanzado + tiempo) -> Retry
```

### Curva de dificultad

Orden de impacto: **densidad > HP > velocidad > patrones**. Más enemigos hace brillar multishot/AoE; HP solo alarga; velocidad castiga sin enseñar.

| Niveles | Enemigos | HP Grunt/Guard/Boss | Spawn | Dives | Nuevo |
|---|---|---|---|---|---|
| 1-3 | 24 | 1 / 2 / 4 | 0.35 s, 1/tick | 5-8 s, 2 | base |
| 4-7 | 28 | 1 / 2 / 5 | 0.30 s, 1/tick | 5-7 s, 2 | Shooter |
| 8-11 | 32 | 2 / 3 / 6 | 0.25 s, 2/tick | 4-6 s, 2 | Kamikaze |
| 12-15 | 36 | 2 / 4 / 8 | 0.22 s, 2/tick | 4-6 s, 3 | Elite |
| 16-19 | 40 | 3 / 5 / 10 | 0.20 s, 2/tick | 3-5 s, 3 | — |
| 20+ | **48 (tope)** | +1 cada 2 niveles | 0.18 s, 3/tick | 3-5 s, 3 | patrones nuevos |

Después del nivel 20 la densidad se congela: la escalada pasa a HP, velocidad y repertorio de patrones. Los números son estimación inicial y se tunean en playtest.

## Sistema de mejoras

### Reglas

- **3 cartas por elección**, idealmente de categorías distintas (evita "3 cartas de daño").
- Rarezas: común 60%, rara 30%, épica 10%. Épicas desde nivel 6.
- Pity: al menos 1 rara cada 4 elecciones.
- Nunca ofrecer una mejora con stacks al máximo.
- Stacking con tope (1-3 por mejora).
- **Sinergias**: post-MVP. Cuando entren, se resuelven como bonus en `RunState.Recompute()`, no como grafo.

### Cuántas mejoras hacen falta

| Objetivo | Cantidad |
|---|---|
| Validar el loop en el primer slice | 12-14 |
| Ship con replay decente (3-5 runs) | 24 |
| Loop rejugable de verdad (10+ runs) | 30-36 |

### Catálogo propuesto (24)

| # | Nombre | Efecto | Cat. | Rareza | Tope |
|---|---|---|---|---|---|
| 1 | Cañón Gemelo | +1 bala por andanada | Ofensiva | Común | 2 |
| 2 | Sobrecarga | -15% intervalo de disparo | Ofensiva | Común | 3 |
| 3 | Munición Pesada | +1 daño por bala | Ofensiva | Común | 3 |
| 4 | Perforante | +1 enemigo atravesado | Ofensiva | Rara | 2 |
| 5 | Abanico | 3 balas en cono de 24° | Ofensiva | Rara | 1 |
| 6 | Misiles Buscadores | Cada 2.5 s, 2 misiles al enemigo más cercano | Ofensiva | Rara | 2 |
| 7 | Láser de Plasma | Haz continuo, 6 DPS | Ofensiva | Épica | 1 |
| 8 | Cadena de Plasma | Al matar, 30% de saltar a otro a 3 u | Ofensiva | Épica | 2 |
| 9 | Fuego Cruzado | 1 bala hacia atrás cada 0.5 s | Ofensiva | Rara | 1 |
| 10 | Escudo de Energía | Absorbe 1 golpe; recarga 12 s | Defensiva | Común | 2 |
| 11 | Núcleo Compacto | Hitbox del player -20% | Defensiva | Común | 2 |
| 12 | Reparación de Emergencia | +1 vida | Defensiva | Rara | 2 |
| 13 | Dron Escudero | Orbita y bloquea 1 bala; se recarga | Defensiva | Rara | 2 |
| 14 | Nova Defensiva | Al recibir golpe, borra balas en 3.5 u | Defensiva | Rara | 1 |
| 15 | Regeneración | +1 vida cada 4 oleadas | Defensiva | Épica | 1 |
| 16 | Propulsores | +20% velocidad de arrastre | Movilidad | Común | 3 |
| 17 | Impulso de Emergencia | Dash 2.5 u, 0.25 s invulnerable, CD 6 s | Movilidad | Rara | 1 |
| 18 | Dron de Combate | +1 dron que dispara cada 0.9 s | Exótica | Rara | 2 |
| 19 | Órbitas Letales | 2 orbes giran y dañan al contacto | Exótica | Rara | 2 |
| 20 | Singularidad | Cada 12 kills, implosión 4 u que atrae y daña 8 | Exótica | Épica | 1 |
| 21 | Campo Temporal | Balas enemigas 25% más lentas | Exótica | Épica | 1 |
| 22 | Bomba de Pantalla | 1 carga por oleada: limpia balas y 4 daño global | Exótica | Rara | 2 |
| 23 | Sinfonía de Plasma | Cada 6 kills, explosión 2.5 u con 3 daño | Exótica | Épica | 2 |
| 24 | Codicia | +25% puntos | Economía | Común | 3 |

**MVP (12-14)**: 1, 2, 3, 4, 5, 10, 11, 12, 16, 18, 19, 22 + (7 si el tiempo alcanza).

### Formato de datos

**Un solo `UpgradeCatalog` ScriptableObject** con `List<UpgradeDefinition>`, `UpgradeId` enum y `UpgradeApplier` con switch. **No 24 ScriptableObjects**: 24 assets, 24 metas y ruido de merge para un catálogo que se tunea en un solo lugar.

```csharp
public enum UpgradeId { TwinShot, Overclock, HeavyRounds, Piercing, Spread /* ... */ }

[Serializable]
public class UpgradeDefinition {
    public UpgradeId id;
    public string title;
    [TextArea] public string description;
    public UpgradeCategory category;
    public Rarity rarity;
    public int maxStacks;
}
```

La lógica pura (`RunState`, `UpgradeApplier`, `RollChoices`) vive fuera de MonoBehaviour y se testea en EditMode.

## Movimiento híbrido

- **Oleadas**: X-only, Y fija en -7.5. Identidad Galaga: esquive posicional en carriles.
- **Boss**: Y habilitado en la banda -8.5 a -5.5. Esquive 2D real.
- **Transiciones**: input bloqueado + lerp ~0.4 s + i-frames. **Nunca teleport**.
- `ResetPosition`, `Respawn` y `ResetForRun` siempre vuelven a `fixedY`.
- `InputDrag` ya expone `DragScreenDelta.y`; hoy `PlayerController` lo ignora. El cambio es chico.
- Consecuencia: los patrones del boss deben asumirse 2D. Si se diseñan para X-only, el Y los vuelve triviales.
- **Riesgo de mobile**: la banda vertical cae en zona de pulgar. Validar en device; si molesta, subir la banda sin tocar el resto.

## Boss bullethell

Cadencia: cada 8 niveles, con prioridad sobre challenging:

```
if (level % 8 == 0) Boss
else if (level % 4 == 0) Challenging
else Normal
```

El boss se mueve en la franja superior (y 4.5-6.5, x sinusoidal ±2.5) y nunca baja. 3 fases por HP.

| Fase | Patrón | Implementación |
|---|---|---|
| 1 | Abanico apuntado: 5 balas en cono de 30° cada 1.6 s | Dirección al player rotada ±15° |
| 2 | Espiral: 2 balas opuestas cada 0.12 s, rotando 9°, 3 s on / 1.5 s off | Ángulo acumulado, 4.5 u/s |
| 2 | Abanico cada 2.4 s | Presión constante sin saturar |
| 3 | Muro con hueco: 12 balas en línea, bajan a 3.5 u/s, hueco de 2 balas | Hueco elegido lejos de la X del player |
| 3 | Ráfaga apuntada cada 3 s | Castiga quedarse quieto |

Reglas de fairness:

- Telegraph de 0.5-0.8 s antes de cada volley (flash + glow del cañón). Nunca disparar sin aviso.
- Ningún patrón cubre el 100% del ancho: siempre hueco de ~0.6 u.
- Balas lentas (3.5-6 u/s). El bullethell se lee por densidad, no por velocidad.
- Cap duro: ≤120 balas enemigas (pool 160).
- I-frames 1.5 s + limpieza de balas en 2.5 u al golpe.
- Enrage <15%: +15% velocidad, **no** +densidad.
- El boss no colisiona con el player.

HP estimado (a ajustar): boss 1 ≈ 600, boss 2 ≈ 1500, boss 3 ≈ 3000. En endless, después del tercero se reusa el patrón con multiplicador. Si una pelea pasa de 75 s, bajar HP, no densidad.

Implementación: **reusar `Enemy` + un componente `BossPattern`**. No un `BossController` que duplique HP, muerte, score y audio. `Enemy` suma `BeginBoss(Vector2)` y `HpRatio`.

## Juice / VFX

Contexto verificado: **Built-in Render Pipeline, Gamma, sin URP ni Bloom, cero ParticleSystem en la escena**. El glow es additive falso con sprites.

| Recurso | Presupuesto |
|---|---|
| Balas enemigas vivas | ≤120 (pool 160) |
| Balas propias vivas | ≤24 (pool 32) |
| Partículas vivas | ≤300 total |
| Sistemas de partículas | ≤6 pooleados |
| Score popups | ≤12 (TMP pooleado) |
| Camera shake | 1, amplitud 0.08-0.15 u, 0.1-0.15 s |
| Hitstop | 1, 40-60 ms |
| Fades fullscreen | **0** (overdraw letal en WebGL) |

**Barato y efectivo**: flash blanco 40-60 ms + scale punch al morir; 1 explosión pooleada de 24-40 partículas; additive glow detrás de balas y boss; shake y hitstop solo en boss/élite; starfield de 80-120 partículas en 2 capas; popup de score; audio limitado a 8-10 voces.

**Caro y riesgoso**: Bloom/URP; fades fullscreen; TrailRenderer por bala; un ParticleSystem por enemigo; luces 2D; 1000+ partículas; `PlayOneShot` sin rate limit; TMP nuevo por popup.

**Deplome en 3 capas**: kill individual (flash + partículas + popup + sonido) → kill múltiple (bursts, shake leve, hitstop 20 ms si son ≥4) → boss/épica (60 partículas, shake 0.15 u, hitstop 60 ms, flash additive).

## Arquitectura

```
GameFlow (hub de run)
 ├─ RunState (puro): vidas, nivel, stacks, stats
 ├─ UpgradeCatalog (SO) + UpgradeApplier (switch)
 ├─ UpgradeChoiceUI (3 cartas, pausa)
 ├─ PlayerHit (i-frames, escudo, limpieza)
 ├─ BossStage (fase, HP)
 └─ WaveManager (olas, nivel, ruteo)
      ├─ FormationManager (slots, pool, composicion)
      ├─ ChallengingStage (bonus)
      └─ BossStage (boss)
Enemy (HP, muerte, score) <- Bullet (damage/pierce) / Laser / Orbits
Autofire <- RunState (volley, interval, cap, damage, spread)
EnemyBulletPool <- BossPattern / EnemyShooter
FxPool / Starfield / ScorePopup (presentacion)
```

### Archivos

**Reusar tal cual**: `InputDrag`, `ScoreManager`, `ChallengingStage`, `TractorBeam`.

**Refactor chico**:

| Archivo | Cambio |
|---|---|
| `Bullet.cs` | `Init(speed, damage, pierce, dir)` + pooling |
| `Autofire.cs` | Leer volley/cap/intervalo/daño de `RunState`; pool compartido. Hoy el tope de 2 balas es el techo real de DPS |
| `Enemy.cs` | `TakeDamage`, `SetStats(maxHp, speedMul)`, `HpRatio`, `BeginBoss`, tint por arquetipo |
| `FormationManager.cs` | `ConfigureForLevel`, stats por spawn, `ClearAll`, `Active` de solo lectura |
| `WaveManager.cs` | `LevelCleared`, ruteo boss, spawn escalado |
| `GameFlow.cs` | Vidas, pausa de mejora, GameOver real, limpieza de run en `StartGame` |
| `PlayerController.cs` | Modo de movimiento con Y, i-frames, radio de núcleo |

**Nuevos**: `RunState`, `UpgradeCatalog` (SO), `UpgradeDefinition`, `UpgradeApplier`, `UpgradeChoiceUI`, `EnemyBullet`, `EnemyBulletPool`, `BossStage`, `BossPattern`, `PlayerHit`, `FxPool`, `Starfield`, `ScorePopup`, `DroneOrbit`.

**Qué NO hacer**: DI container, event bus, interfaces por sistema, FSM por componente para el boss, ScriptableObject por mejora, pooling genérico.

## Riesgos

1. **Performance en WebGL**: 120 balas + 300 partículas + 48 enemigos puede pasar en Android medio y caer en WebGL. Mitigación: stress test temprano, caps duros, pools.
2. **La fantasía visual no existe todavía**: el deplome es trabajo nuevo, no tuning.
3. **Endless sin datos**: sin instrumentación, la pregunta "¿hasta qué punto aburre?" se responde con opiniones. Ver [Roadmap](Roadmap#experimento-medir-el-aburrimiento).
4. **Movimiento híbrido**: dos esquemas de control en una misma run. Necesita transición clara y validación en device.

## Orden recomendado

**M3-lite ya está implementado** (vidas, daño, GameOver y retry limpio; commit `3149a83`). Lo que sigue: cerrar M3 (récord, bonus x1.5, escalado, juice) y después el slice A, después el boss. El menú puede esperar: el Home actual alcanza.
