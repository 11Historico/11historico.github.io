# Informe: el PR de Dependabot #209 (v0.25.121)

Medición del #209, que sube 3 paquetes de desarrollo. **Solo es una medición:** no fusiona el #209 ni cambia el juego, el balance o los scripts.

- **Versión:** v0.25.121, `main` en `c0b0dbd`.
- **#209:** commit `1c7f4e9`, creado el 24 de diciembre sobre `c0b0dbd`, el `main` actual. Solo toca `package.json` y `package-lock.json`, y GitHub lo da por fusionable.
- **Cómo se midió:** dos copias limpias, una de `c0b0dbd` y otra de `1c7f4e9`, cada una con `npm ci` y `npx vite build`.

## Resumen

**Se puede fusionar.** El JS baja 10,5 KB (un 1,1 %) porque el minificador de `rolldown` 1.5 hace dos cosas nuevas. Las dos dan el mismo comportamiento:

- quita una envoltura `(0, …)` en las llamadas a funciones de React;
- mete dentro de quien las llama las funciones que solo se usan una vez.

Pasan todas las comprobaciones, incluidos los e2e de la CI con el bundle nuevo. Las 7 auditorías con semilla dan exactamente lo mismo que en `main` y que en la referencia de balance.

## Qué sube

| Paquete | De | A |
| --- | --- | --- |
| `vite` | 8.4.3 | 8.4.5 |
| `typescript-eslint` | 8.76.0 | 8.77.0 |
| `@playwright/test` | 1.66.0 | 1.66.1 |

**El lock:**
- **Cambian 34 entradas, todas de desarrollo.** Ninguna dependencia del juego cambia.
- **Paquetes:** no entra ninguno nuevo ni se va ninguno.
- **Scripts de instalación:** el único paquete que tiene uno sigue siendo `fsevents`, solo para macOS.
- **Lo que más importa para el bundle** es `rolldown`, que `vite` usa para empaquetar y minificar. Pasa de 1.4.0 a 1.5.1, junto con sus 16 binarios por plataforma y `@oxc-project/types` 0.163.0.

## El bundle

Siguen siendo los mismos 48 ficheros en `dist`.

| | `main` | #209 |
| --- | --- | --- |
| Todo el JS | 937.919 B | 927.421 B (−10.498) |
| `index-*.js` | 420.531 B | 417.171 B |
| CSS, HTML, imágenes y manifiesto | igual | igual |

Cambian por dentro 20 de los 21 ficheros de JS. Solo `sources.js` queda igual.

### Cambio 1: llamadas a React sin `(0, …)` (unos 8,2 KB)

```js
// main
(0,t.jsx)(`p`,{className:`european-qualification-eyebrow`, …})
// #209
t.jsx(`p`,{className:`european-qualification-eyebrow`, …})
```

- **Qué hacía `(0, f)()`:** llama a `f` sin pasarle el objeto como `this`.
- **Qué llamadas cambian:** de las 2.055 que había, cambian 2.050, y son todas funciones de React que no usan `this`:

  | Función | Llamadas |
  | --- | --- |
  | `jsx` | 1.187 |
  | `jsxs` | 673 |
  | `useState` | 96 |
  | `useMemo` | 40 |
  | `useEffect` | 18 |
  | `lazy` | 11 |
  | `useCallback` | 11 |
  | `useRef` | 8 |
  | `useLayoutEffect` | 4 |

- **Las 5 que se quedan como estaban** son llamadas internas de React (`_init`, `_result`, `onUncaughtError`, `onCaughtError` y `onRecoverableError`). Ahí `this` sí podría importar, y el minificador no las toca.

### Cambio 2: funciones de un solo uso integradas (unos 2,3 KB)

Una función que solo se llama desde un sitio pasa a escribirse en ese sitio. A veces queda como `function(e){…}(e)`. Por ejemplo, en `europeanSemifinalChance` el texto «lo normal era pasar a semifinales…» ya no llama a `v(n)`, sino que lleva su expresión escrita dentro.

Hace las mismas operaciones, en el mismo orden y con los mismos argumentos. Esto también aparece en tres ficheros de lógica y datos del juego, revisados uno por uno:

- `europeanQualification` (−16 B): las etiquetas y explicaciones de la plaza europea.
- `europeanSemifinalChance` (−26 B): el texto de la probabilidad.
- `athletic-data` (−29 B): la normalización de nombres y las posiciones tácticas.

Los valores y las reglas de esos ficheros no cambian.

## Comprobaciones

En la copia del #209:

- **Pasan todas las de este equipo:** `npm run typecheck`, `npm run lint`, `npx eslint src scripts`, `npm test` (43 ficheros, 272 tests) y `npm run qa:ci`.
- **e2e:** en la CI del #209 (run `51650851991`) pasan 22 y se saltan 2, como siempre. Esos tests juegan en el navegador con el bundle compilado, así que prueban precisamente los dos cambios del minificador.
- **Chromium:** Playwright 1.66.1 pide un Chromium nuevo, la versión 1260 (Chrome for Testing 161.0.8219.4). En este equipo solo está la 1255, así que los e2e no se ejecutaron aquí. Instalarlo es una descarga.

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

Además, `audit:copa:100` con 2.000 temporadas y semilla 1 coincide con `docs/REFERENCIA_BALANCE_v0_25_121.md`. **La simulación no cambia.**

## `npm audit`

0 vulnerabilidades, igual que en `main`.

## El #210 (TypeScript 7.1)

Dependabot cerró el #34 el 24 de diciembre y lo sustituyó por el #210, que sube TypeScript a 7.1.2.

Su CI falla en `npm ci` porque `typescript-eslint` sigue exigiendo una versión de TypeScript menor que 6.1. Pasa con la 8.77 de este PR y con la 8.79, la última a 29 de diciembre. Sigue el mismo bloqueo que el informe del #34.

## Propuesta

1. **Fusionar el #209.**
2. **Después, en este equipo:**
   - `npm ci`;
   - si se quieren los e2e en local, `npx playwright install chromium`, que descargaría el Chromium 1260, no el 1259.
3. **El #210, esperar** hasta que `typescript-eslint` admita TypeScript 7.
