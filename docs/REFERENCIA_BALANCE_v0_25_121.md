# Referencia de balance (v0.25.121)

Números de referencia de `audit:balance` y `audit:copa` con 2.000 temporadas y semilla fija, para comparar con ellos cualquier cambio futuro de la simulación.

**Es solo una medición:** no cambia el juego, el balance ni los scripts.

- **Versión:** v0.25.121, `main` en `cf52718`, con `vite` 8.4.0.
- **Por qué 2.000 temporadas:** con 100, las ligas del Athletic van de 6 a 16 solo por azar (ver `docs/INFORME_BALANCE_DETERMINISTA_v0_25_121.md`). Con 2.000, cada ejecución tarda unos 10 segundos.

## Cómo se repite

```powershell
npm run audit:balance:100 -- --sims=2000 --seed=1
npm run audit:copa:100 -- --sims=2000 --seed=1
```

- Las dos usan el perfil `balanced`, la dificultad normal, todas las épocas (1928-2025) y el 4-3-3. El once automático tiene media 83.
- **`audit:copa:100` juega las mismas temporadas** que `audit:balance:100`, con el mismo resumen, y además añade la tabla de rondas de Copa del Athletic.
- Con la misma semilla y la misma simulación, la salida es idéntica byte a byte, salvo las líneas de compilación de Vite.

## Los números

Porcentaje sobre 2.000 temporadas. La referencia es la semilla 1. Las semillas 2 y 3 muestran cuánto se mueve cada número solo por el azar.

### Liga y resumen

| Dato | Semilla 1 | Semilla 2 | Semilla 3 | Franja |
| --- | --- | --- | --- | --- |
| Puesto medio del Athletic | 3,7.º | 3,6.º | 3,6.º | 3,6-3,7 |
| Puntos del Athletic | 62,8 | 62,9 | 62,8 | 62,8-62,9 |
| Top 4 del Athletic | 71,4 % | 73,8 % | 73,2 % | 2,4 puntos |
| **Ligas del Athletic** | **11,9 %** | 11,7 % | 12,4 % | 0,7 puntos |
| Ligas del Real Madrid | 47,2 % | 49,4 % | 45,9 % | 3,5 puntos |
| Ligas del FC Barcelona | 25,9 % | 24,7 % | 26,0 % | 1,3 puntos |
| Ligas del Atlético de Madrid | 8,6 % | 8,8 % | 9,4 % | 0,8 puntos |
| Descensos del Real Oviedo | 56,1 % | 60,5 % | 57,5 % | 4,4 puntos |
| Descensos del Villarreal | 2,7 % | 3,5 % | 3,0 % | 0,9 puntos |

### Copa

| Dato | Semilla 1 | Semilla 2 | Semilla 3 | Franja |
| --- | --- | --- | --- | --- |
| **Copas del Athletic** | **15,9 %** | 16,4 % | 15,6 % | 0,8 puntos |
| Copas de la élite (Real Madrid, Barcelona y Atlético) | 26,7 % | 27,8 % | 25,4 % | 2,4 puntos |
| El Athletic cae en dieciseisavos | 28,8 % | 28,2 % | 30,0 % | 1,8 puntos |
| … en octavos | 18,8 % | 18,9 % | 18,1 % | 0,9 puntos |
| … en cuartos | 13,6 % | 13,2 % | 13,5 % | 0,5 puntos |
| … en semifinales | 10,3 % | 10,2 % | 10,2 % | 0,2 puntos |
| … en la final (subcampeón) | 12,8 % | 13,3 % | 12,8 % | 0,5 puntos |

Las semillas 1 y 3 dan exactamente 255 finales perdidas cada una, de ahí el mismo 12,8 %.

La semilla 1 coincide con la medida del informe de balance determinista, que se hizo antes de `vite` 8.4.0: 11,9 % de ligas, 15,9 % de copas, 71,4 % de top 4, 26,7 % de copas de la élite y 2,7 % de descensos del Villarreal. El cambio de Vite no movió nada.

## Cómo comparar en la próxima versión

1. **Ejecutar los dos comandos de arriba, con `--seed=1`.**
2. **Si la salida es idéntica,** la simulación no ha cambiado.
3. **Si cambia,** comparar cada dato con la tabla:
   - si la diferencia con la semilla 1 cabe en la franja de su fila, puede ser azar;
   - si la supera claramente, por ejemplo el doble, es un cambio de balance real.
4. **Ante la duda,** repetir con `--seed=2` y `--seed=3` y comparar cada semilla con su columna.

**Al hacer un cambio de balance aprobado,** hay que renovar esta referencia: mismos comandos y un documento nuevo con la versión en el nombre.
