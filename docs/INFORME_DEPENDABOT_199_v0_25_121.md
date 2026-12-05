# El PR de Dependabot #199 (v0.25.121)

El usuario pidió medir el PR [#199](https://github.com/11Historico/11historico.github.io/pull/199), del grupo `minor-and-patch`, con 6 subidas. Sustituye al #197, que Dependabot cerró el 3 de diciembre (ver `docs/INFORME_DEPENDABOT_197_v0_25_121.md`).

**Es solo una auditoría:** no fusiona, cierra ni comenta el PR, y no cambia el juego.

## Qué sube

Las 6 son herramientas de desarrollo (`devDependencies`). Ninguna dependencia del juego cambia. El PR está sobre `bdd4de7` y solo toca `package.json` y `package-lock.json`.

| Paquete | De | A | Tipo |
| --- | --- | --- | --- |
| `vite` | 8.3.8 | 8.4.0 | menor |
| `eslint` | 10.15.0 | 10.16.0 | menor |
| `typescript-eslint` | 8.73.0 | 8.74.0 | menor |
| `vitest` | 5.1.0 | 5.1.2 | parche |
| `@types/node` | 26.6.6 | 26.6.11 | parche |
| `@types/react` | 19.3.0 | 19.3.3 | parche |

En el `package-lock.json` cambian además, por arrastre:
- `rolldown`, el empaquetador de Vite, de 1.2.19 a 1.3.4, con sus binarios por plataforma, y `@oxc-project/types`;
- `postcss` y `source-map-js`, de Vite;
- el resto de paquetes de `typescript-eslint` y `vitest`, `@eslint/config-array`, `tinybench` e `ignore`;
- salen 5 paquetes de WebAssembly que ya no hacen falta (`@emnapi/*`, `@napi-rs/wasm-runtime`, `@tybys/wasm-util` y `tslib`);
- entra uno: **`napi-windows-process-start-time` 0.1.0**.

### El paquete nuevo

- Lo pide `vite` 8.4.0 como dependencia **opcional**, solo en Windows (x64 y arm64). En GitHub Actions, que usa Linux, no se instala.
- Es un complemento nativo pequeño que lee la hora de inicio de un proceso en Windows.
- Lo publica sapphi-red, que también mantiene `vite`. El repositorio es `github.com/sapphi-red/napi-windows-process-start-time`.
- **No ejecuta scripts al instalarse:** en el lock, el único paquete con script de instalación sigue siendo `fsevents`, como en `main`.

`typescript-eslint` 8.74.0 sigue pidiendo `typescript <6.1.0`, así que el [#34](https://github.com/11Historico/11historico.github.io/pull/34) (TypeScript 7) sigue bloqueado.

## Cómo se ha medido

- **GitHub:** las comprobaciones del PR pasan (`build`).
- **En local,** con dos copias limpias del repo, `main` (`2beeda5`) y el PR, cada una con su `npm ci`:
  - el bundle de producción, fichero a fichero y, donde cambia, trozo a trozo;
  - las comprobaciones de siempre, e2e incluidos;
  - auditorías de simulación con semilla fija;
  - `npm audit`.
- **Por qué copias limpias:** la copia de trabajo tiene configuración local que entra en el bundle. No se ha abierto ni copiado esa configuración.

## Resultados

### El bundle de producción: cambia, pero hace lo mismo

Vite 8.4.0 trae `rolldown` 1.3.4, con un minificador más nuevo, así que el bundle cambia.

| | `main` | PR |
| --- | --- | --- |
| Ficheros | 48 | 48 |
| JS | 938.389 bytes | 937.937 bytes (−452) |
| CSS | 169.087 bytes | 169.087 bytes |
| HTML, imágenes y manifiesto | | Idénticos, salvo los nombres con hash |

- **Solo 6 ficheros JS cambian por dentro.** El resto son idénticos o iguales salvo los nombres con hash de los ficheros que importan.
- **5 trozos pequeños** (`CoachRound`, `MatchLineDuelBars`, `PlayerRound`, `europeanSemifinalChance` y `LeagueSimulatorView`) solo cambian:
  - el orden de los `import`;
  - los nombres cortos de las variables;
  - en `LeagueSimulatorView`, `45.5/91*W` pasa a `W*.5`. Es la misma cuenta ya hecha, porque 45,5/91 = 0,5.
- **`index.js` (−457 bytes):** casi todo son optimizaciones del minificador, sobre todo dentro de React:
  - números escritos en hexadecimal (`1073741823` pasa a `0x3fffffff`);
  - etiquetas `a:` y `break a` que sobran;
  - `case` con el mismo cuerpo juntados;
  - `switch` de un caso convertidos en `?:`;
  - variables temporales quitadas.
  - En código del juego, lo mismo: constantes de las semillas en hexadecimal (`2166136261` pasa a `0x811c9dc5`) y, en `src/career/matchCards.ts`, los `case` de las cartas `plus6` y `double_or_nothing`, que en el código fuente ya devuelven exactamente lo mismo, se juntan.
- **El único cambio de comportamiento es del cargador de Vite** (`__vitePreload`), para el CSS de las pantallas que se cargan aparte:
  - antes, si fallaba la carga de ese CSS (por ejemplo, por un corte de red), Vite seguía dando por buena la etiqueta `<link>` fallida y no volvía a intentarlo;
  - ahora borra la marca y, en un segundo intento, cambia la etiqueta fallida por una nueva;
  - solo actúa cuando falla la red.

### Las comprobaciones

En la copia del PR pasan:
- `npm run typecheck`;
- `npx eslint src scripts` y `npm run lint`: `eslint` 10.16.0 y `typescript-eslint` 8.74.0 no sacan avisos nuevos;
- `npm test` (272), con `vitest` 5.1.2;
- `npm run qa:ci` (30 scripts);
- `npm run build`;
- `npm run test:e2e`: 22 pasan y 2 se saltan, como en `main`. En local, los e2e compilan y sirven el bundle del PR (`build` + `preview`), así que prueban el bundle nuevo.

### La simulación

| Auditoría | Qué juega | `main` y PR |
| --- | --- | --- |
| `npm run audit:balance:100` | 100 temporadas de Liga y Copa, semilla 1 | Idénticas |
| `npm run audit:copa:100` | 100 Copas, semilla 1 | Idénticas |
| `npm run audit:europe-tiebreak` | 45.000 fases de liga europeas | Idénticas |
| `npm run audit:europe` | Fase inicial y previa: 3 competiciones × 5 ratings × 3 formas de decidir | Idénticas |
| `npm run audit:oviedo` | La media del Oviedo en la Liga | Idénticas |

Las auditorías también se compilan con Vite. Las únicas líneas distintas son la versión de Vite, el tamaño del script compilado y el tiempo de compilación.

### Avisos de seguridad (`npm audit`)

| | `main` | PR |
| --- | --- | --- |
| Total | 2 (1 crítico, 1 bajo) | 2 (los mismos) |
| En las dependencias del juego (`--omit=dev`) | 0 | 0 |

- **Son avisos nuevos, publicados después del #196** (que dejó `npm audit` en 0). No los trae el #199: salen igual en `main`.
  - `cross-spawn` 7.0.6, crítico: inyección de órdenes en Windows al lanzar procesos. Lo trae `eslint`.
  - `minimatch` 11.0.8, bajo: lo traen `eslint` y `typescript-eslint`.
- **Los dos son de herramientas de lint** y no llegan al juego publicado.
- `npm audit fix` los arregla (probado en seco): `cross-spawn` a 7.1.2 y `minimatch` a 11.0.10. Queda fuera de este PR.

## Qué propongo

- **Fusionar el #199.**
  - Sube solo herramientas.
  - El juego publicado cambia de bytes pero hace lo mismo, salvo la mejora del cargador de Vite cuando falla la red.
  - La simulación da los mismos resultados y todas las comprobaciones pasan, e2e incluidos sobre el bundle nuevo.
  - No necesita versión nueva del juego. Al pasar el despliegue, el bundle publicado cambia de hash.
  - Después, en local, `npm ci`.
- **Después, aparte:** `npm audit fix` para `cross-spawn` y `minimatch`, como se hizo con `zod` en el #196.
