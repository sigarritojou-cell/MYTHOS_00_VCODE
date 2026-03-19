# Mythos Fase 0

Implementacion base de Mythos v0.1 en Godot 4 + C# con flujo canonico:

`PatchProposal -> Validators -> Commit -> GameState -> Save/Load`

## Estructura

- `src/Mythos.Core`: nucleo de estado, validacion, orquestacion, commit log y persistencia.
- `src/Mythos.Game`: runtime Godot, input/camara/interaccion y panel dev.
- `tests/Mythos.Core.Tests`: pruebas unitarias + smoke headless del pipeline canonico.

## Flujo principal

1. Runtime genera un `PatchProposal` al hablar con NPC o usar objeto.
2. `MythosOrchestrator` valida con catalogo base (`Continuity`, `NavigationStub`, `EconomyStub`, `TemporalStub`, `PerformanceGuard`).
3. Si pasa, abre sesion de mutacion y aplica `Ops` en `GameState`.
4. Registra `CommitEntry` append-only con hashes antes/despues y resumen de validadores.
5. `JsonSaveRepository` persiste snapshot + cola de commits.

## Escena smoke

- `src/Mythos.Game/Scenes/SmokeTest.tscn`
- Incluye `Player`, `NpcKeeper`, `LeverObject` y `DevPanel`.
- Acciones:
  - `WASD` mover
  - `Space` salto
  - `E` interactuar
  - `F1` panel dev
  - `F5` guardar
  - `F9` cargar

## CI

Workflow: `.github/workflows/ci.yml`

- Build de solucion.
- Tests unitarios.
- Smoke test headless (`Trait Category=Smoke`).

