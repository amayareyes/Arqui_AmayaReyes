# Proyecto de Arquitectura - Amaya Reyes

Este repositorio contiene mi proyecto final de **Arquitectura de Computadoras**. Se implementa un procesador MIPS con arquitectura Pipeline de 5 etapas y un decodificador en Python que traduce instrucciones en ensamblador a binario para ejecutarlas en el procesador.

---

## Introducción

La arquitectura de computadoras moderna busca eficiencia y velocidad. La arquitectura **MIPS** (Microprocessor without Interlocked Pipeline Stages), bajo filosofía **RISC**, usa un conjunto reducido de instrucciones de 32 bits, muchas ejecutables en un solo ciclo de reloj, lo que facilita el paralelismo.

Este proyecto usa **Pipeline de 5 etapas**:

1. **IF (Instruction Fetch):** Obtiene la instrucción desde la memoria usando el Program Counter (PC).  
2. **ID (Instruction Decode):** Decodifica la instrucción y lee registros.  
3. **EX (Execute):** La ALU hace operaciones aritméticas/lógicas y calcula direcciones.  
4. **MEM (Memory Access):** Lectura o escritura en memoria de datos.  
5. **WB (Write Back):** Escribe el resultado en el registro destino.

El hardware está hecho en **Verilog**, y el decodificador en **Python**, que convierte instrucciones a binario en formato **Big Endian**.

---

## Objetivo

**General:** Diseñar un procesador MIPS con Pipeline de 5 etapas en Verilog y un decodificador en Python que traduzca ensamblador a binario.  

**Particulares:**

- Crear un decodificador en Python (GUI) para instrucciones Tipo R, I y J.  
- Implementar módulos en Verilog: PC, MemoriaDeInstrucciones, Sumador, Banco de Registros, ALU, MemoriaDatos, UnidadControl, SignExtend, Multiplexor, TortaAhogada y TestBench.  
- Integrar la arquitectura usando buffers intermedios (IF/ID, ID/EX, EX/MEM, MEM/WB).  
- Validar el procesador con un algoritmo simulado en ModelSim.

---

## Contenido del repositorio

| Carpeta / Archivo | Descripción |
|------------------|------------|
| `Decodificador/`  | Código Python del decodificador y archivos de instrucciones. |
| `Verilog/`       | Módulos en Verilog del procesador. |
| `Simulaciones/`  | Imágenes de consola y diagramas de ondas (waveforms). |
| `Ensamblador.txt` | Código ensamblador usado en las pruebas. |
| `ProyectoFinal_AmayaReyes.pdf` | Documento final del proyecto. |
| `README.md`      | Este archivo con la descripción del proyecto. |

---

## Decodificador de instrucciones (Python)

- Interfaz gráfica con **Tkinter**.  
- Funciona como ensamblador de dos pasadas:  
  1. Detecta etiquetas (labels) y calcula direcciones.  
  2. Traduce mnemónicos a código máquina de 32 bits.  
- Genera salida en **4 líneas de 8 bits (Big Endian)** compatible con Verilog.  
- Soporta instrucciones:  
  - Tipo R: ADD, SUB, AND, OR, SLT  
  - Tipo I: ADDI, ANDI, ORI, LW, SW, BEQ  
  - Tipo J: J  
- Permite cargar `.asm` o `.txt` y guardar el resultado.

---

## Procesador (Verilog)

- MIPS32 de 32 bits, Pipeline de 5 etapas.  
- Módulos principales:
  - **PC**: Program Counter  
  - **MemoriaDeInstrucciones**: Almacena instrucciones  
  - **Sumador**: Calcula direcciones de salto  
  - **Banco de Registros**: 32x32 bits  
  - **ALU y ALU Control**: Operaciones aritmético-lógicas  
  - **MemoriaDatos**: Lectura/escritura de datos  
  - **UnidadControl**: Señales de control  
  - **SignExtend**: Extiende valores inmediatos  
  - **Multiplexor**: Selección de datos  
  - **TortaAhogada**: Módulo top donde se instancian los demás  
  - **TestBench**: Simulación y pruebas

---

## Pruebas

- Algoritmo de "Selección de Máximo": compara dos valores y guarda el mayor.  
- Valida aritmética (ADDI), lógica (SLT), control (BEQ, J) y memoria (SW).  
- Simulado en **ModelSim Intel FPGA Starter Edition**.  
- Resultados verificados en consola y diagramas de ondas (waveforms).

---

## Conclusiones

- Se logró implementar un procesador MIPS funcional y un decodificador en Python.  
- Aplicación práctica de conceptos de Arquitectura de Computadoras.  
- Los módulos preexistentes en clase fueron integrados en el módulo final **TortaAhogada**.  
- Se cumplió en gran medida con los objetivos del proyecto.

---

## Link al repositorio

[Arqui_AmayaReyes en GitHub](https://github.com/amayareyes/Arqui_AmayaReyes)

---

## Referencias

- Patterson, D. A., & Hennessy, J. L. (2014). *Computer Organization and Design: The Hardware/Software Interface*. MIPS Edition (5th Ed.).  
- MIPS Technologies, Inc. (2014). *MIPS32® Architecture For Programmers Volume II: The MIPS32® Instruction Set*.  
- Funcionamiento del camino de datos uniciclo: instrucción BEQ [Video](https://www.youtube.com/watch?v=COrCpeTL98k&pp=ygUIYmVxIG1pcHM%3D)  
- Mishra, J. (2024). *MIPS Instruction Set Architecture*. Jyotiprakash’s Blog.  
- Guía de ensamblador MIPS para estudiantes. Scribd.  
- Arquitectura MIPS: Formato de la instrucción máquina. Ucm.es.  
