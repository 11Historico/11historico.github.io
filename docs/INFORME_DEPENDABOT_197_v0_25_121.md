# El PR de Dependabot #197 (v0.25.121)

El usuario pidió «mide el #197». Es el PR [#197](https://github.com/11Historico/11historico.github.io/pull/197), del grupo `minor-and-patch`, con 2 subidas.

**Es solo una auditoría:** no fusiona, cierra ni comenta el PR, y no cambia el juego.

> **Nota (5 de diciembre):** Dependabot cerró el #197 el 3 de diciembre sin fusionarlo y lo sustituyó por el [#199](https://github.com/11Historico/11historico.github.io/pull/199). Trae las mismas dos subidas, con `vitest` a la 5.1.2, y cuatro más, entre ellas `vite` 8.4.0, que compila el juego. Lo medido aquí no vale para el #199, que se mide aparte.

## Qué sube

Las 2 son herramientas de desarrollo (`devDependencies`). Ninguna dependencia del juego cambia. El PR está sobre `main` actual (`bdd4de7`, ya con `zod` 4.6.7) y solo toca `package.json` y `package-lock.json`.

| Paquete | De | A | Tipo |
| --- | --- | --- | --- |
| `typescript-eslint` | 8.73.0 | 8.74.0 | menor |
| `vitest` | 5.1.0 | 5.1.1 | parche |

En el `package-lock.json` cambian además, por arrastre:
- el resto de paquetes de `typescript-eslint`, a 8.74.0;
- `@vitest/mocker` y `@vitest/spy`, a 5.1.1;
- `tinybench`, de 6.2.2 a 6.2.5;
- `ignore`, de 7.0.14 a 7.0.16, dentro de `@typescript-eslint/eslint-plugin`.

`typescript-eslint` 8.74.0 sigue pidiendo `typescript <6.1.0`, así que el [#34](https://github.com/11Historico/11historico.github.io/pull/34) (TypeScript 7) sigue bloqueado. Ver `docs/INFORME_DEPENDABOT_34_v0_25_120.md`.

## Cómo se ha medido

- **GitHub:** las comprobaciones del PR pasan (`build`).
- **En local,** con dos copias limpias del repo, `main` y el PR, cada una con su `npm ci`:
  - el bundle de producción, fichero a fichero;
  - las comprobaciones de siempre, e2e incluidos;
  - auditorías de simulación con semilla fija;
  - `npm audit`.
- **Por qué copias limpias:** la copia de trabajo tiene configuración local que entra en el bundle. No se ha abierto ni copiado esa configuración.

## Resultados

### El bundle de producción

Los 48 ficheros de `dist` son **idénticos byte a byte**, incluido el nombre con hash (`index-Cl0OOdGc.js` en los dos). Desde la v0.25.121 el bundle ya no lleva `package.json`, así que subir herramientas no lo cambia.

### Las comprobaciones

En la copia del PR pasan:
- `npm run typecheck`;
- `npx eslint src scripts`: `typescript-eslint` 8.74.0 no saca avisos nuevos;
- `npm test` (272), con `vitest` 5.1.1;
- `npm run qa:ci` (30 scripts);
- `npm run build`;
- `npm run test:e2e`: 22 pasan y 2 se saltan, como en `main`. No hace falta descargar otro Chromium, porque Playwright no cambia.

### La simulación

| Auditoría | Qué juega | `main` y PR |
| --- | --- | --- |
| `npm run audit:balance:100` | 100 temporadas de Liga y Copa, semilla 1 | Idénticas |
| `npm run audit:copa:100` | 100 Copas, semilla 1 | Idénticas |
| `npm run audit:europe-tiebreak` | 45.000 fases de liga europeas | Idénticas |
| `npm run audit:oviedo` | La media del Oviedo en la Liga | Idénticas |

La única línea distinta en cada salida es el tiempo de compilación de Vite («built in … ms»).

### Avisos de seguridad (`npm audit`)

0 en `main` y 0 en el PR.

## Qué propongo

**Fusionar el #197** (ya no se puede: ver la nota de arriba). Solo cambia herramientas, el juego publicado queda idéntico, la simulación da los mismos resultados y todas las comprobaciones pasan.
- No necesita versión nueva del juego.
- Después, en local, basta con `npm ci`.
