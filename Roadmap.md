# Roadmap — Galaga 1981 (V2)

**Última actualización**: 2026-10-23
**Estado**: M3 implementado — falta sólo el playtest en device. El modo roguelite sigue en exploración.
**Escena viva**: `Assets/Scenes/V2/V2_Main.unity` (portrait 1080x1920, cámara ortho 9.6).
**Último commit**: `522971a` — build de Itch disparada (run `40041829649`).

## Dónde estamos

| Milestone | Estado | Qué incluye |
|---|---|---|
| M0 — Base jugable | ✅ | Player + InputDrag + Autofire + Bullet + ScoreManager + GameFlow |
| M1 — Formaciones | ✅ | Olas infinitas, grilla 4/8/12, entrada curva, picadas, puntaje por estado/tipo, Boss 2 HP, pool |
| M2 — Tractor + Dual + Challenging | ✅ | Tractor telegrafiado, captura/rescate, Dual Fighter, challenging cada 4 niveles, HUD de nivel |
| M3 — Riesgo y game over | 🟢 implementado | Vidas, daño, GameOver, retry, récord, bonus x1.5, escalado y juice. Falta playtest en device. |
| R — Modo roguelite | 🔬 exploración | Ver [Roguelite](Roguelite) |

## Estado de M3

| Unidad | Estado | Qué incluye | Verificación |
|---|---|---|---|
| U0 — Test harness | ✅ | `V2.asmdef` + `Assets/Tests/EditMode` (5 suites) | 25/25 tests verdes; 0 refs serializadas rotas |
| U1a — Riesgo | ✅ | 3 vidas, daño por distancia (radio 0.5), i-frames 1.5 s + blink, captura −1 vida, se pierde el dual al morir, HUD `VIDAS n` | Play Mode real: 3→2→1, segundo golpe en el mismo frame rechazado |
| U1b — GameOver | ✅ | `GameOver` real, limpieza total, retry con 8 invariantes | Dos retries consecutivos verificados |
| U2 — Récord local | ✅ | `PlayerPrefs` `galaga1981.v2.record` + `RÉCORD: n` sólo en GameOver | Menor no pisa, igual no escribe, mayor guarda; reiniciar a mitad de run no escribe |
| U3 — Bonus x1.5 | ✅ | Kill a ≤2.5 u → `base*3/2` | Runtime: 225/150/75; 2.51 u paga base; `+1000` del challenging intacto |
| U4 — Escalado | ✅ | `Difficulty.ForLevel` con clamps (dives 5-8 → 2.5-4 s, 2→4 divers, 1→1.5×, spawn 0.35→0.20) | Readback L1/L5/L10/L20; L20 == L100 |
| U5 — Juice | ✅ | `FxPool` (12 flashes), camera shake, starfield de 2 capas | 0 ParticleSystem, 0 Instantiate por kill, shake restaura exacto |

**Pendiente de M3**: playtest en Android + WebGL (3 runs a nivel ≥5, ≥55 fps, audio y `PlayerPrefs` en WebGL) y decidir si el clamp de velocidad de picada queda en 1.5 o baja a 1.4.

**Desviación conocida (W2)**: el flash de muerte del player mide 1.0 u y el spec pedía 0.48 u. Los de enemigo sí son 0.48. Es cosmético; falta decidir si se escala el sprite o se corrige el spec.

**Bug encontrado al implementar U1**: las picadas frenaban en `y=-6` y el player está en `-7.5`, así que nunca podían tocarte. Ahora `StartDive(x, y)` apunta a la Y real del jugador. Sin ese fix, M3 entero era decorativo.

## Qué falta para que sea un juego y no un prototipo

1. ~~**No hay derrota.**~~ Resuelto en M3 U1: el juego ya se puede perder y el retry es limpio.
2. **No hay balas enemigas** en el código V2. El bullethell se construye desde cero.
3. **El techo de DPS son 2 balas simultáneas.** Mientras eso no suba, "+daño" y "+cadencia" no se sienten.
4. **La fantasía visual es mínima a propósito.** Hay flash, shake y starfield, pero **0 ParticleSystem**: el "deplome" de verdad es trabajo del roguelite, no tuning.

## Dirección nueva: roguelite endless (exploratorio)

La idea es reusar las mecánicas de M0-M2 y montar arriba un loop de run con mejoras entre oleadas, bosses bullethell y una fantasía visual fuerte (partículas, brillos, parpadeos).

**Por qué endless primero**: queremos medir la mecánica antes de comprometernos a una curva cerrada. La pregunta no es "¿es divertido?" sino **"¿en qué nivel empieza a aburrir y por qué?"**.

Detalle completo de diseño, catálogo de mejoras y decisiones abiertas: [Roguelite](Roguelite).

## Plan por slices

| # | Slice | Contenido | Esfuerzo (est.) | Qué valida |
|---|---|---|---|---|
| A | **Núcleo roguelite** | Balas enemigas pooleadas, Shooter, 12 mejoras + UI de 3 cartas con pausa, feedback mínimo. Vidas/daño/GameOver ya vienen de M3 | 8-11 h | ¿Elegir mejoras se siente? ¿El poder se nota? |
| B | **Boss 1** | Boss bullethell con 3 fases y 3 patrones, movimiento Y en boss, telegraph, victoria de fase | 6-8 h | ¿El bullethell es legible y justo en portrait? |
| C | **Deplome** | Pool de explosiones, shake, hitstop, starfield, popups, additive glow, audio limitado | 4-6 h | ¿Se siente la fantasía? ¿Los fps aguantan? |
| D | **Contenido y replay** | 24 mejoras, sinergias, Kamikaze/Elite, curva endless, boss cada 8 niveles | 8-10 h | ¿Hay builds distintas y ganas de otra run? |
| E | **Perf y QA** | Android medio + WebGL, profiling, caps de balas/partículas, balance | 4-6 h | ¿60 fps estables? |

Primer jugable real: **A**. Primer loop completo: **A+B**. Vertical slice con fantasía: **A+B+C**.

Los tiempos son estimaciones, no mediciones.

## Experimento: medir el aburrimiento

El objetivo de arrancar en endless es generar datos, no solo sensaciones. Instrumentación mínima:

| Dato | Para qué |
|---|---|
| Nivel alcanzado y tiempo total | Métrica base de la run |
| Tiempo por nivel (últimos 5) | Detecta cuándo el ritmo se cae |
| Mejoras ofrecidas / elegidas | Detecta si el pool se agota o se repite |
| Daño hecho por segundo por tramo | Detecta si el poder del jugador despega del HP enemigo |
| Causa de muerte | Bala, cuerpo, tractor, boss |
| Vidas perdidas por nivel | Curva de dificultad real |

**Hipótesis a refutar**: el aburrimiento aparece cuando (a) todas las mejoras están al tope y no hay nada nuevo que elegir, (b) el DPS supera tanto al HP que las oleadas se derriten, o (c) los patrones se repiten sin variación. Cada una tiene un fix distinto, así que hay que distinguirlas con datos.

## Deuda conocida (heredada de M1/M2)

1. `StartGame` a mitad de ola deja enemigos huérfanos. Con retry pasa a ser camino de usuario real: **hay que limpiar la formación antes de arrancar**.
2. La build publicada en Itch está desactualizada en arte (fix de PPU 32 + hitboxes).
3. `Enemy.Discard()` no notifica a `FormationManager` a propósito; el full clear del challenging se validó con kills simulados.
4. Sin menú propio de V2. El `Home` actual alcanza para el primer slice.

## Enlaces

- [Roguelite](Roguelite) — diseño, catálogo de mejoras, boss, VFX, arquitectura
- [Ship Factory](Ship-Factory) · [Bullet Factory](Bullet-Factory) · [Builder](Builder) — arquitectura vieja, referencia histórica
