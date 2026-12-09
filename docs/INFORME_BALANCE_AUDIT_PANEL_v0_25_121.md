# Informe: el panel `BalanceAuditPanel` (v0.25.121)

Medición del panel interno de auditoría de balance, pendiente desde el informe de balance determinista. **Solo es una medición:** no cambia el juego, el balance ni los scripts.

- **Versión:** v0.25.121, `main` en `9c0b5ad`.
- **Ficheros medidos:** `src/components/BalanceAuditPanel.tsx` (371 líneas) y `src/components/BalanceAuditPanel.css` (177 líneas).

## Resumen

**El panel no se usa:** ningún fichero lo importa, no entra en el bundle y no se ve en la web. Si se borra, el bundle sale idéntico byte a byte y todas las comprobaciones pasan. La semilla por hora que señalaba el informe de balance determinista no afecta a nada, porque el código nunca se ejecuta.

## Qué es

- **Origen:** se añadió en v0.15.0 (`docs/v0_15_0_balance_audit_lab.md`) al final de la pantalla de simulación. Lanzaba 50 temporadas completas con el once del jugador y tenía botones para 10, 25 y 50.
- **Estado actual:** ya estaba desconectado en la subida inicial del repositorio (`bd24fd4`, 19 de junio). Ningún fichero de esa versión lo importa.
- **Último cambio:** `e992ee6` (v0.23.3b, 5 de julio), una limpieza de hooks que memoizó `runAudit`. Después no se ha vuelto a tocar.

## Lo medido

1. **Nadie lo importa.** `git grep BalanceAuditPanel` en `src` solo encuentra el propio fichero, sin importaciones normales ni diferidas (`import()`). Las clases CSS (`balance-audit-*`) y los textos (`Auditoría automática de balance`, `balance_audit_`) tampoco aparecen en ningún otro fichero de `src`, `scripts` o los tests.
2. **No está en el bundle.**
   - En la web publicada (`index-GVCZY42S.js`, `europeanQualification-BeMuH7wd.js`, `athletic-data-XzZ7LeUh.js` e `index-DxSHSuWY.css`) no hay ningún rastro de esos textos ni clases.
   - Tampoco aparece en ninguno de los 48 ficheros de `dist` de una build limpia de `main`.
3. **Si se borra, no cambia nada.** Se compararon dos copias limpias de `9c0b5ad`, cada una con `npm ci` y `npx vite build`:
   - `main` tal cual;
   - `main` sin los dos ficheros del panel y sin las 2 líneas de `scripts/qaHooksSimulationDeps.ts` que lo leen.

   Resultado: los mismos 48 ficheros, con el mismo SHA-256 cada uno. El JS suma 937.937 bytes en las dos.
4. **Todo pasa sin el panel.** `npm run typecheck`, `npm run lint`, `npx eslint src scripts`, `npm test` (272) y `npm run qa:ci`.
5. **Lo único que depende de él** es una comprobación de calidad: `scripts/qaHooksSimulationDeps.ts`, líneas 89 y 96. Lee el texto del fichero para confirmar que `runAudit` está memoizado. Si el panel desaparece, esa comprobación ya no tiene sentido.

## Qué hace la herramienta de consola que el panel no hace

`scripts/balanceAuditCli.ts` (`npm run audit:balance` y `audit:copa`) empezó como una copia del panel: tiene las mismas funciones (`createBalanceWarning`, `createAggregate`, `applyDifficultyToTeamRating`…) y llama igual a la simulación. No importa nada del panel, así que no depende de él.

| | Panel | Consola |
| --- | --- | --- |
| Se puede usar hoy | No (no está montado) | Sí |
| Temporadas | 10, 25 o 50 | Las que se pidan (`--sims`) |
| Semilla fija | No (usa la hora) | Sí (`--seed`, por defecto 1) |
| Once | El que haya elegido el jugador | Automático por perfil (`--profile`) y época (`--range`) |
| Dificultad | La de la partida | `--difficulty`, con la misma corrección de media |
| Rondas de Copa | No | Sí (`audit:copa`) |
| Exportar | No | JSON y CSV |

La única diferencia a favor del panel es que usaba el once del jugador. Como no está montado, hoy tampoco se puede usar para eso.

## Opciones

- **A. Borrarlo (recomendada).** Hay que cambiar 3 ficheros:
  - borrar `src/components/BalanceAuditPanel.tsx`;
  - borrar `src/components/BalanceAuditPanel.css`;
  - quitar las líneas 89 y 96 de `scripts/qaHooksSimulationDeps.ts`.

  **Riesgo:** ninguno para el juego, porque el bundle sale idéntico. Se pierde código que no se ejecuta, y sigue en el historial de Git si alguna vez hiciera falta. Los documentos de versiones antiguas que lo citan (`v0_15_0_balance_audit_lab.md`, `v0_23_3b_HOOKS_SIMULATION_DEPS_CLEANUP.md`, `v0_25_45_TEAM_NAME.md` y `FASE16_MARCA.md`) se dejan como están, porque son históricos.
- **B. Dejarlo como está.** No cuesta nada, pero sigue apareciendo en las búsquedas, lo revisan `typecheck` y `lint`, y una comprobación de calidad vigila código muerto.
- **C. Volver a montarlo con semilla fija.** No se recomienda: cambia la interfaz del juego, y la consola ya cubre ese trabajo con más opciones.

## Cómo validar la opción A

```powershell
npm run typecheck
npm run lint
npm test
npm run qa:ci
npm run build
```

Para confirmar que el bundle no cambia, hay que compilar `main` y la rama en dos copias limpias (`npm ci` y `npx vite build`) y comparar el SHA-256 de cada fichero de `dist`.
