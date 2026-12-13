# Scripts en Ensamblador MIPS

Colección de programas básicos en lenguaje ensamblador **MIPS32** (para simuladores como **MARS** o **SPIM**) que utilizan llamadas al sistema (`syscall` para lectura/impresión de enteros y cadenas).

## Archivos

- `fibonacci.asm`: solicita un número $n$ de términos e imprime la serie de Fibonacci comenzando en `0, 1`.
- `numMayor.asm`: lee tres números enteros introducidos por el usuario y muestra cuál es el mayor.
- `numMenor.asm`: lee tres números enteros introducidos por el usuario y muestra cuál es el menor.

## Requisitos

- Simulador MIPS compatible con syscalls estándar (`1`, `4`, `5`, `10`), como **MARS** o **SPIM**.

## Cómo ejecutar

Abre cualquiera de los archivos `.asm` en **MARS** (ensamblar y ejecutar) o ejecútalo con `spim` desde consola:

```bash
spim -file fibonacci.asm
```
