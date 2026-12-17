# Strips compatibles con Elite Insights

Fecha: 2026-12-17. Alcance: `fight_analysis_danger` unicamente. Publicado como v0.2.38
(fuente `4550e78`, distribucion `b35f05c`); la DLL no se copio al juego.

## Resultado

El combate `20261217-195419` pasa de **14 a 19 strips** para el jugador POV, que es el
mismo valor que publica Elite Insights (`support.boonStrips = 19`). La causa era un
unico filtro (`ev.value == 0`) en `src/evtc.rs`; Elite Insights no filtra por duracion
restante. Ademas se anadio Alacrity a la lista de boons seguidos.

## Causa raiz

`src/evtc.rs` (antes del cambio) descartaba cualquier retirada de boon con duracion
restante cero:

```rust
if !(remove_all || ev.is_buffremove == 1)
    || !is_tracked_boon(ev.skill_id)
    || ev.value == 0          // <-- descartaba retiradas completas legitimas
    || ev.dst_agent == 0
    || ev.src_instid == ev.dst_instid
```

En el EVTC de `20261217-195419` hay exactamente cinco retiradas completas
(`is_statechange = 72`, `is_buffremove = 1`, `value = 0`) cuyo removedor es el POV
(agente 3633, Phoskitos). Al quitar el filtro se cuentan las cinco. Comprobadas en el
EVTC descomprimido (tiempo, victima, skill, removedor):

| Tiempo ms | Victima | Skill ID | Bendicion | value | statechange | is_buffremove |
| ---: | ---: | ---: | --- | ---: | ---: | ---: |
| 7532 | 4014 | 873 | Resolution | 0 | 72 | 1 |
| 8547 | 2621 | 719 | Swiftness | 0 | 72 | 1 |
| 9532 | 4686 | 873 | Resolution | 0 | 72 | 1 |
| 11532 | 4686 | 717 | Protection | 0 | 72 | 1 |
| 12532 | 4163 | 726 | Vigor | 0 | 72 | 1 |

La victima esta en `src_agent` y el removedor en `dst_agent`, igual que en Elite
Insights. El credito va al removedor.

## Referencias exactas a Elite Insights

Ruta base: `C:\proyectos\ultimo-intento\build\investigacion-03\EI-src\GW2EI.Library\GW2EI.Services\GW2EIEvtcParser\`

- `ParsedData/CombatEvents/BuffEvents/BuffRemoves/AbstractBuffRemoveEvent.cs:9-14`:
  `RemovedDuration = evtcItem.Value; By = GetAgent(DstAgent); To = GetAgent(SrcAgent)`.
  Confirma que la victima es `src` y el removedor es `dst`, y que `value` es solo la
  duracion retirada, no un criterio de validez.
- `ParsedData/CombatEvents/BuffEvents/BuffRemoves/BuffRemoveAllEvent.cs:14-18`:
  el constructor EVTC no comprueba `Value`; guarda `BuffDmg` y `Result` (stacks).
- `ParsedData/CombatEvents/CombatEventFactory.cs:748-784` (`AddBuffRemoveEvent`):
  crea `BuffRemoveAllEvent` para `StateChange.BuffRemoveAll` (72) o `BuffRemove.All` (1),
  sin mirar `Value`.
- `ParserHelpers/ArcDPSEnums.cs:181-194` y `:336-337`: `BuffRemove.All = 1`,
  `Single = 2`, `Manual = 3`; `BuffRemoveSingle = 71`, `BuffRemoveAll = 72`.
- `ParsedData/CombatEvents/BuffEvents/BuffEvent.cs:13`: `CreditedBy => By.GetFinalMaster()`,
  equivalente al `owner(dst, dst_master_instid)` de FAD.
- `EIData/Statistics/SupportPerAllyStatistics.cs:16-68`: cuenta cada `BuffRemoveAllEvent`
  como strip (foe/unknown) sin filtrar por `RemovedDuration`; la duracion solo se suma
  y se limita con `Math.Min`.
- `EIData/Statistics/SupportStatistics.cs:39-50`: `BoonStripCount` suma las retiradas
  sobre enemigos y sobre objetivo desconocido (no las amistosas).
- `EIData/Statistics/DefensePerTargetStatistics.cs:48-70` (`GetStripData`): `strip++`
  por evento; solo excluye removedor desconocido y, para defensa, las retiradas propias
  (`excludeSelf`). La duracion se limita, nunca se exige mayor que cero.
- `EIData/Statistics/DefensePerTargetStatistics.cs:149-150`: la misma funcion se usa
  para boons y para condiciones (`BuffClassification.Condition`).
- `EIData/Buffs/CommonBuffs.cs:14-29`: los 12 boons son Might, Fury, Quickness,
  Alacrity, Protection, Regeneration, Vigor, Aegis, Stability, Swiftness,
  Retaliation (historico), Resistance y Resolution.
- `EIData/Buffs/CommonBuffs.cs:36-49`: condiciones.
- `ParserHelpers/IDs/SkillIDs.cs:1746`: `Alacrity = 30328`.

Con `SupportPerAllyStatistics` + `SupportStatistics`, el JSON de EI del combate da
`support.boonStrips = 19` y `support.boonStripsTime = 40.031` para Phoskitos. Las cinco
retiradas de duracion cero suman 0 al tiempo, pero 5 al contador.

## Cambios realizados

- `src/evtc.rs`, calculo de strips: se sustituye `ev.value == 0` por `ev.value < 0`.
  Se acepta duracion cero o positiva; una duracion negativa sigue considerandose dato
  invalido. Una retirada completa con removedor real, victima distinta y boon seguido
  cuenta una sola vez, sin importar stacks ni duracion.
- `src/evtc.rs`, `is_tracked_boon`: se anade `30328` (Alacrity). La lista queda con los
  12 boons que clasifica Elite Insights.
- `src/healing.rs`, limpias de condiciones: `ev.value > 0` pasa a `ev.value >= 0`, por
  la misma semantica de EI (`DefensePerTargetStatistics` linea 150 no filtra duracion).
  Una duracion negativa sigue excluida.
- `README.md` y `readme.html`: se documenta que se cuentan los 12 boons y las retiradas
  con duracion cero.
- `PROGRESO.md`: entrada de la investigacion.
- Tests de regresion:
  - `strips_count_zero_duration_full_removals_and_keep_attribution_rules`: formato
    ArcDPS original, atribucion victima/removedor, retirada completa frente a single
    y manual, expiracion sin removedor, retirada propia, skill no seguido, filtro
    `vs_players_only` y Alacrity.
  - `strips_count_modern_buff_remove_all_statechanges_with_zero_duration`: formato
    del medidor propio (`statechange = 72`, incluido `is_buffremove = 0`).
  - `live_counts_zero_duration_full_removals_including_alacrity`: misma ruta en
    memoria en directo.
  - `cleanses_count_full_conditions_not_stacks_without_healing_extension`: actualizado
    para duracion cero (cuenta) y negativa (no cuenta).

No se toco la interfaz, las kills, las muertes, los derribos, el dano ni la curacion.

## Rutas de calculo revisadas

- Lectura de EVTC: `evtc::parse` -> `analyze_events` (`src/evtc.rs`). Es la unica ruta
  que incrementa `Player::strips`.
- Memoria en directo: `live::Live` -> `evtc::live_fight` -> `analyze_events`
  (`src/live.rs`, `src/evtc.rs`). Usa el mismo codigo, asi que el fix cubre ambas.
- Estadisticas individuales, equipos e Highlights: `danger::score`, `danger::rank`,
  `ui::team_strips` y las filas de la UI solo leen `Player::strips`; no hay otro
  contador que corregir.
- Limpias/corrupciones: `healing::collect` (`src/healing.rs`) es la unica ruta.
- En las partidas de validacion, las retiradas de condicion con duracion cero y
  removedor real son 0 en 1954/1510/1506 y 16/4/1 en los tres combates de 1446.
  Solo afectarian al contador de limpias si receptor y limpiador son miembros del
  escuadron, que es el filtro existente.

## Comparativa antes/despues

Comando: `cargo run --quiet --example analyze -- <archivo.zevtc> 10 es` con `VERBOSE=1`.
La columna EI es `support.boonStrips` del jugador POV en el JSON detalado.

| Partida | Archivo | POV antes | POV despues | EI | Observacion |
| --- | --- | ---: | ---: | ---: | --- |
| 1446 | 20261217-144515 | 0 | 0 | 82 | No comparable: el log solo identifica un color enemigo (WVW_TEAMS sin mapear el team 2), y el filtro existente de equipos descarta las retiradas sobre enemigos. No cambia con este fix. |
| 1446 | 20261217-144555 | 0 | 0 | 17 | Igual: equipo enemigo sin color identificado. |
| 1446 | 20261217-144651 | 0 | 0 | 44 | Igual: equipo enemigo sin color identificado. |
| 1506 | 20261217-150656 | 0 | 0 | sin JSON | Sin cambio. |
| 1510 | 20261217-151024 | 2 | 2 | 2 | Coincide. |
| 1954 | 20261217-195419 | 14 | 19 | 19 | Coincide. |

En `20261217-195419` tambien cambia un enemigo: el agente 3187 pasa de 3 a 4 strips
(retirada completa con removedor en t=16329 ms, tambien con `value = 0`). El agente
3618 sigue con 1. No hay cambio en 1506 ni en 1510.

## Pruebas ejecutadas

- `cargo run --quiet --example analyze -- ...\partida-1954\20261217-195419.zevtc 10 es`:
  antes 14 strips (POV), despues 19.
- `cargo test --quiet`: 111 tests de libreria + 2 de configuracion, todos correctos.
- `cargo fmt --check`: correcto.
- `cargo build --release`: correcto (`target\release\fight_analysis_danger.dll`).
- `cargo clippy --all-targets -- -D warnings`: falla por lints preexistentes
  (escapes octales en literales de test, `chunks_exact_to_as_chunks`, `needless_lifetimes`,
  etc.). Ninguno corresponde al codigo nuevo de este cambio.

## Posibles regresiones y limitaciones

- EI cuenta cualquier `BuffRemoveAllEvent`, incluso con `RemovedDuration` negativo;
  FAD sigue rechazando duraciones negativas. En las cuatro carpetas de validacion no
  hay ninguna retirada completa con valor negativo, asi que no hay diferencia observada.
- El formato moderno (`statechange = 72`) se trata como retirada completa aunque
  `is_buffremove` no sea 1, igual que `AddBuffRemoveEvent` de EI. Ya era asi.
- La atribucion depende de que los equipos esten identificados en el log. En
  `partida-1446` solo se mapea uno de los dos equipos enemigos, por lo que el filtro
  existente deja el POV en 0 strips aunque EI muestre retiradas. Es una limitacion
  anterior a este cambio y no se ha modificado.
- Anadir Alacrity puede subir el contador en otros combates donde un jugador retire
  Alacrity; es la lista de 12 boons de EI.
- Las limpias de condiciones solo se registran con la extension de Healing Stats
  habilitada. Se acepta duracion cero, pero se mantiene el filtro de miembros de
  escuadron y de duracion negativa.
- No se probo dentro del juego y no se copio la DLL al juego. La release
  `fight-analysis-danger-v0.2.38` publica la DLL (1.150.464 bytes, MD5
  `6d028182da000b87ef1b23300ed918cf`) y su sidecar con `--latest=false`.
