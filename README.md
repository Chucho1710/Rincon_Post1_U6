# Lab 6 - Instrucciones y Direccionamiento x86
**Arquitectura de Computadores — Ingeniería de Sistemas 2026**
**Estudiante: Juan Rincon**

## Descripción General
Programa en lenguaje ensamblador NASM para arquitectura x86 que demuestra
el uso de las cuatro categorías fundamentales de instrucciones: transferencia
de datos, operaciones aritméticas, manipulaciones lógicas y control de flujo.
Compilado y ejecutado en DOSBox como archivo .COM de DOS.

---

## Bloques del Programa

### Bloque 1: Transferencia de Datos
Carga valores desde memoria hacia registros usando MOV, LEA, XCHG y PUSH/POP.
- `MOV ax, [valor_a]` → copia el contenido de memoria al registro
- `LEA si, [valor_a]` → carga la dirección de la variable, no su contenido
- `XCHG cx, dx` → intercambia los valores entre dos registros
- `PUSH/POP` → preserva y restaura valores en la pila

### Bloque 2: Operaciones Aritméticas
Realiza suma, resta, incremento, decremento, multiplicación y división.
- `ADD ax, [valor_b]` → AX = 45 + 12 = 57
- `SUB ax, [valor_a]` → AX = 12 - 45 = -33
- `INC / DEC` → no afectan el flag CF
- `MUL bl` → AX = AL * BL = 70
- `DIV bl` → AL = cociente, AH = resto

### Bloque 3: Operaciones Lógicas
Manipulación de bits individuales con AND, OR, XOR, TEST y desplazamientos.
- `AND al, [mascara]` → limpia bits, conserva solo los 4 bits bajos
- `OR al, 0F0h` → activa los 4 bits altos
- `XOR al, 0FFh` → invierte todos los bits
- `XOR bx, bx` → pone BX en 0 (más eficiente que MOV bx, 0)
- `TEST al, 01h` → verifica bit sin modificar AL
- `SHL / SHR` → desplazamiento equivale a multiplicar/dividir por 2

### Bloque 4: Control de Flujo
Estructura if/else con CMP y saltos condicionales, seguida de un bucle contado.
- `CMP ax, [valor_b]` → compara sin guardar resultado
- `JG .mayor` → salta si AX > valor_b
- `JE .igual` → salta si AX == valor_b
- `LOOP .bucle_suma` → decrementa CX y repite si CX != 0

---

## Tabla de Registros y Flags Observados

| Instrucción        | AX    | Flags relevantes        |
|--------------------|-------|--------------------------|
| ADD ax, [valor_b]  | 0039h (57)  | ZF=0, CF=0, OF=0   |
| SUB ax, [valor_a]  | FFDFh (-33) | SF=1, OF=0         |
| AND al, [mascara]  | 0007h       | ZF=0, CF=0         |
| TEST al, 01h       | 00B7h (sin cambio) | ZF=0 (impar) |
| CMP ax, [valor_b]  | 002Dh (45)  | ZF=0, SF=0, CF=0   |
| LOOP (fin bucle)   | 000Fh (15)  | CX=0000            |

---

## Variante Factorial (Checkpoint 3)

Se modificó el bucle de suma para calcular **5! = 120**:

```asm
MOV ax, 1           ; acumulador empieza en 1
MOV cx, 5           ; contador
MOV bx, 1           ; valor inicial
.bucle_factorial:
    MUL bx          ; AX = AX * BX
    INC bx
    LOOP .bucle_factorial
; Resultado: AX = 120
```

### LOOP vs DEC/JNZ

| Característica | LOOP | DEC/JNZ |
|---|---|---|
| Registro usado | Solo CX | Cualquier registro |
| Instrucciones | 1 | 2 |
| Velocidad en CPU modernas | Más lento | Más rápido |
| Legibilidad | Más compacto | Más explícito |

**¿Cuándo usar cada uno?**
- `LOOP` es preferible cuando el código es para DOS o entornos antiguos
donde la compatibilidad importa más que la velocidad, y cuando CX
está disponible como contador.
- `DEC/JNZ` es preferible cuando se necesita usar un registro diferente
a CX como contador, o cuando se busca mejor rendimiento en
procesadores modernos.

---

## Compilación y Ejecución
```bash
# Dentro de DOSBox con la carpeta montada:
nasm -f bin inst.asm -o inst.com
inst.com

# Para depuración:
debug inst.com
```