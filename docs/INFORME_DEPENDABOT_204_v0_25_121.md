# Informe: el PR de Dependabot #204 (v0.25.121)

Medición del #204, que sube 8 paquetes de desarrollo. **Solo es una medición:** no fusiona el #204 ni cambia el juego, el balance o los scripts.

- **Versión:** v0.25.121, `main` en `45b7914`.
- **#204:** commit `303a0f0`, creado el 17 de diciembre sobre `9c0b5ad`. Solo toca `package.json` y `package-lock.json`, y GitHub lo da por fusionable sin conflictos.
- **Cómo se midió:** dos copias limpias de `45b7914`. A una se le pusieron el `package.json` y el `package-lock.json` del #204. Así el código fuente es el mismo y solo cambian las dependencias. Cada copia con `npm ci` y `npx vite build`.

## Resumen

**Se puede fusionar.** El bundle cambia en 18 bytes porque el nuevo minificador quita lecturas de variables que sobran. El comportamiento es el mismo. Pasan todas las comprobaciones, y las 7 auditorías con semilla dan exactamente lo mismo que en `main` y que en la referencia de balance.

## Qué sube

| Paquete | De | A |
| --- | --- | --- |
| `vite` | 8.4.0 | 8.4.3 |
| `@vitejs/plugin-react` | 6.3.0 | 6.3.1 |
| `@playwright/test` | 1.65.1 | 1.66.0 |
| `eslint` | 10.16.0 | 10.17.0 |
| `typescript-eslint` | 8.74.0 | 8.76.0 |
| `globals` | 17.14.0 | 17.15.0 |
| `@types/node` | 26.6.11 | 26.6.12 |
| `@types/react` | 19.3.3 | 19.3.4 |

**El lock:**
- **Cambian 43 entradas, todas de desarrollo:** 41 suben de versión y 2 se van. Ninguna dependencia del juego cambia.
- **Lo que más importa para el bundle** es `rolldown`, que `vite` usa para empaquetar y minificar. Pasa de 1.3.4 a 1.4.0, junto con sus 16 binarios por plataforma.
- **Se van 2 paquetes** (`esrecurse` y `@types/esrecurse`), porque `eslint-scope` 9.1.3 ya no los usa. No entra ninguno nuevo.
- **Scripts de instalación:** el único paquete que tiene uno sigue siendo `fsevents`, solo para macOS, igual que en `main`.

## El bundle

Los mismos 48 ficheros en `dist`. Solo 2 cambian por dentro; el resto es idéntico salvo los hashes de los nombres.

| Fichero | `main` | #204 |
| --- | --- | --- |
| `index-*.js` | 420.545 B | 420.531 B (−14) |
| `LeagueSimulatorView-*.js` | 63.166 B | 63.162 B (−4) |
| Todo el JS | 937.937 B | 937.919 B (−18) |
| CSS, HTML, imágenes y manifiesto | igual | igual |

**Por qué cambia:** el minificador de `rolldown` 1.4.0 deja de repetir una variable justo después de asignarla. Pasa en 8 sitios:

- **2 en nuestro código** (`LeagueSimulatorView`, el bucle de partidos):

  ```js
  // main
  if((a=kn({previousContext:e,nextContext:t,result:c.result}),a))break
  // #204
  if(a=kn({previousContext:e,nextContext:t,result:c.result}))break
  ```

- **6 dentro de React DOM** (`index.js`), del mismo tipo. Por ejemplo, `e?(e=ki,e):ki` pasa a `e?e=ki:ki`.

En JavaScript, una asignación ya vale lo que se asigna, así que las dos formas hacen lo mismo. No hay más cambios.

## Comprobaciones

En la copia con el #204:

- **Pasan todas las de este equipo:** `npm run typecheck`, `npm run lint`, `npx eslint src scripts`, `npm test` (43 ficheros, 272 tests) y `npm run qa:ci`.
- **e2e:** en la CI del #204 (run `50135721268`), con Playwright 1.66.0 y su Chromium nuevo (1259), pasan 22 y se saltan 2, como siempre. En este equipo no se ejecutaron, porque Playwright 1.66 pide ese mismo Chromium 1259 y aquí solo está el 1255. Instalarlo es una descarga.

## Auditorías con semilla

Mismo resultado en las dos copias, salvo las líneas de compilación de Vite:

| Auditoría | Líneas | Diferencias |
| --- | --- | --- |
| `audit:balance:100` | 79 | 0 |
| `audit:copa:100` | 96 | 0 |
| `audit:balance:100 -- --sims=2000 --seed=1` | 80 | 0 |
| `audit:copa:100 -- --sims=2000 --seed=1` | 106 | 0 |
| `audit:europe-tiebreak` | 24 | 0 |
| `audit:europe` | 54 | 0 |
| `audit:oviedo` | 17 | 0 |

Además, `audit:copa:100` con 2.000 temporadas y semilla 1 coincide con `docs/REFERENCIA_BALANCE_v0_25_121.md`: 11,9 % de ligas, 15,9 % de copas, 71,4 % de top 4 y 53 descensos del Villarreal. **La simulación no cambia.**

## `npm audit`

- **1 aviso moderado, igual en `main` y en el #204:** `semver` 6.3.1 tiene un problema de expresiones regulares lentas ([GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)).
- **No lo trae el #204:** apareció después del 5 de diciembre, cuando `npm audit` daba 0.
- **No llega al juego:** es de desarrollo; lo piden `@babel/core` y `@babel/helper-compilation-targets`.
- **Tiene arreglo:** `semver` 6.3.2 ya existe, y `npm audit fix` lo subiría solo en el lock, como en el #201.

## El #34 (TypeScript 7)

Sigue bloqueado. `typescript-eslint` 8.76.0 todavía exige una versión de TypeScript menor que 6.1.

## Propuesta

1. **Fusionar el #204.**
2. **Después, en este equipo:**
   - `npm ci`;
   - si se quieren los e2e en local, `npx playwright install chromium`, que descarga el Chromium 1259.
3. **Aparte, un PR con `npm audit fix`** para `semver` 6.3.2, que solo cambia el lock.
