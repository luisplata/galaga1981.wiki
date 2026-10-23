# Roadmap — Galaga 1981 (V2)

**Última actualización**: 2026-10-23
**Estado**: exploración de diseño. Nada de lo planificado acá está implementado todavía.
**Escena viva**: `Assets/Scenes/V2/V2_Main.unity` (portrait 1080x1920, cámara ortho 9.6).

## Dónde estamos

| Milestone | Estado | Qué incluye |
|---|---|---|
| M0 — Base jugable | ✅ | Player + InputDrag + Autofire + Bullet + ScoreManager + GameFlow |
| M1 — Formaciones | ✅ | Olas infinitas, grilla 4/8/12, entrada curva, picadas, puntaje por estado/tipo, Boss 2 HP, pool |
| M2 — Tractor + Dual + Challenging | ✅ | Tractor telegrafiado, captura/rescate, Dual Fighter, challenging cada 4 niveles, HUD de nivel |
| M3 — Riesgo y game over | ⬜ pendiente | Vidas, GameOver real, récord local, graze, escalado por nivel, audio/explosiones/starfield |
| R — Modo roguelite | 🔬 exploración | Ver [Roguelite](Roguelite) |

## Qué falta para que sea un juego y no un prototipo

Tres agujeros que hoy hacen que el prototipo no tenga stakes:

1. **No hay derrota.** `GameOver` es inalcanzable y nada te hace daño.
2. **No hay balas enemigas** en el código V2. El bullethell se construye desde cero.
3. **El techo de DPS son 2 balas simultáneas.** Mientras eso no suba, "+daño" y "+cadencia" no se sienten.

## Dirección nueva: roguelite endless (exploratorio)

La idea es reusar las mecánicas de M0-M2 y montar arriba un loop de run con mejoras entre oleadas, bosses bullethell y una fantasía visual fuerte (partículas, brillos, parpadeos).

**Por qué endless primero**: queremos medir la mecánica antes de comprometernos a una curva cerrada. La pregunta no es "¿es divertido?" sino **"¿en qué nivel empieza a aburrir y por qué?"**.

Detalle completo de diseño, catálogo de mejoras y decisiones abiertas: [Roguelite](Roguelite).

## Plan por slices

| # | Slice | Contenido | Esfuerzo (est.) | Qué valida |
|---|---|---|---|---|
| A | **Núcleo roguelite** | Vidas, daño al player, GameOver real, balas enemigas pooleadas, Shooter, escalado por nivel, 12 mejoras + UI de 3 cartas con pausa, feedback mínimo | 10-14 h | ¿Elegir mejoras se siente? ¿El poder se nota? ¿Hay riesgo? |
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
