<h1 align="center"> 
<img align="center" src="https://portal.usac.edu.gt/wp-content/uploads/2022/08/escudo-color-USAC-2022.png" alt="Logo USAC" height="100" width="100"/>
<img align="center" src="https://dtt-ecys.org/static/build/images/ecys/logo-ecys-fiusac-min.png" alt="Logo ECYS" height="100" width="400"/> 
<img align="center" src="https://ingenieria.usac.app/res/drawable/logo-192x192.png" alt="Logo FIUSAC" height="100" width="100"/>
</h1>

<h1 align="center">Facultad de Ingeniería</h1>

<h2 align="center">Herramientas & Tecnologías:</h2>
<p align="center">
  <a href="https://www.labcenter.com/" target="_blank" rel="noreferrer"> <img src="https://img.icons8.com/color/48/electronics.png" alt="proteus" width="40" height="40"/> </a>
  <a href="https://www.tinkercad.com/circuits" target="_blank" rel="noreferrer"> <img src="https://img.icons8.com/color/48/electrical.png" alt="tinkercad" width="40" height="40"/> </a>
  <a href="https://www.kicad.org/" target="_blank" rel="noreferrer"> <img src="https://img.icons8.com/color/48/circuit.png" alt="kicad" width="40" height="40"/> </a>
  <a href="https://www.python.org/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/python/python-icon.svg" alt="python" width="40" height="40"/> </a>
  <a href="https://github.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/github/github-icon.svg" alt="git" width="40" height="40"/> </a> 
</p>

<h1 align="center" style="color:red;">P1_ORGA_G03</h1>

<h1 align="center" style="color:red;">Visualizador de 7 Segmentos: MUSA37</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Curso-Organizaci%C3%B3n_Computacional-1F3D6E?style=flat" alt="Curso">
  <img src="https://img.shields.io/badge/Simulaci%C3%B3n-Proteus_8_Pro-006699?style=flat" alt="Proteus">
  <img src="https://img.shields.io/badge/Validaci%C3%B3n-Tinkercad_Circuits-F57C00?style=flat" alt="Tinkercad">
  <img src="https://img.shields.io/badge/Esquem%C3%A1ticos-KiCad_%2B_ngspice-314CB0?style=flat" alt="KiCad">
  <img src="https://img.shields.io/badge/L%C3%B3gica-TTL_74LS-4CAF50?style=flat" alt="TTL">
  <img src="https://img.shields.io/badge/Transistor-2N2222A-795548?style=flat" alt="2N2222A">
  <img src="https://img.shields.io/badge/USAC-Ingenieria-green?style=flat" alt="USAC">
  <img src="https://img.shields.io/badge/Secci%C3%B3n-N_|_Grupo_3-blueviolet?style=flat" alt="Grupo">
</p>

<p align="center">
  <a href="https://drive.google.com/drive/folders/1ZAHBxgbtBRL6tY0DtD_YOUK5Dni405qe?usp=sharing" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/Video-Ver_en_Google_Drive-EA4335?style=for-the-badge&logo=googledrive&logoColor=white" alt="Video"></a>
</p>

# Práctica No. 1 - Circuitos Combinacionales

> **Universidad de San Carlos de Guatemala**  
> **Facultad de Ingeniería**  
> **Escuela de Ingeniería en Ciencias y Sistemas**  
> **Organización Computacional (964) - Vacaciones de Diciembre 2026**  
> **Sección N - Grupo 3**  
> **Tutor:** Josué Antonio Cux Barrientos  
>
> **Estudiante:** Gueslim Jhoans Fernández Rivera (201700900)  
> **Estudiante:** David Antonio Meza Silva (202500708)  
> **Estudiante:** Brandon Augusto Gramajo Paniagua (202504449)  
> **Estudiante:** José Daniel Tejaxún Xicón (202504673)  
> **Estudiante:** José Andrés Díaz Maldonado (202505653)  
> **Estudiante:** Diego Arturo López Chutan (202307806)

# Visualizador de 7 Segmentos MUSA37

Este repositorio contiene el diseño, la simulación y el montaje físico de un visualizador de siete segmentos con punto decimal que muestra la palabra **MUSA37**. Cuatro interruptores (W, X, Y, Z) forman un código binario que se traduce a los ocho LEDs de un display construido a mano: siete segmentos (a–g) y el punto (PT).

Por indicación del enunciado y aclaración del auxiliar, el visualizador es **un solo circuito mixto**: los segmentos a, b, c, d y f salen de compuertas hechas con transistores 2N2222A y resistencias, y los segmentos e, g y PT salen de los integrados **74LS04**, **74LS08** y **74LS32**. El display es de **ánodo común**: los ocho ánodos van a +5 V y cada cátodo vuelve por su resistencia de 1 kΩ hacia la lógica que lo enciende.

## Características Principales

- **Diseño desde la tabla de verdad:** codificación de los 6 caracteres, condiciones de no importa en los códigos 0110–1111 y 8 mapas de Karnaugh resueltos (uno por segmento y el punto), con suma de productos y producto de sumas.
- **W desaparece de las funciones:** gracias a las condiciones de no importa, ningún segmento depende de W; el circuito solo usa X, Y y Z.
- **Lógica híbrida en un solo montaje:** a, b, c, d y f con lógica resistencia-transistor (ramas en serie = AND, en paralelo = OR) que hunde directamente el cátodo del LED; e, g y PT con compuertas TTL y el LED en sumidero.
- **Brillo parejo:** 1 kΩ en las ocho ramas de LED, unos 3 mA por segmento tanto en las ramas de transistor como en las TTL.
- **Esquemáticos generados y verificados:** un script genera los esquemáticos de KiCad, la netlist y la lista de conexiones para Proteus, y simula los 6 códigos con ngspice (niveles lógicos y consumo).
- **Montaje guiado:** proyecto de Tinkercad paso a paso en 2 protoboards de 830 puntos y una maqueta del display aparte (87 cables), con guía visual para seguir desde el teléfono.

## Estructura del Repositorio

```text
.
├── Practica 1/
│   ├── documentacion/      # Documento técnico de la práctica
│   │   └── P1_G03.pdf      # Informe completo en PDF (entregable)
│   ├── proteus/            # Simulación del circuito
│   │   └── P1_G03_MUSA37.pdsprj  # Proyecto único de Proteus 8 Professional
│   ├── logica/             # Diseño lógico
│   │   ├── musa37.py       # Tabla de verdad, mapas de Karnaugh y funciones (fuente de verdad)
│   │   └── PROCEDIMIENTO.md  # Procedimiento completo de diseño y verificación
│   ├── kicad/              # Esquemáticos y simulación eléctrica
│   │   ├── generar.py      # Genera esquemáticos, netlist y conexiones; simula con ngspice
│   │   ├── seccion_A.*     # Circuito mixto completo (.kicad_sch, .cir, _conexiones.csv)
│   │   └── verificacion.txt  # Resultado de la simulación de los 6 códigos
│   ├── tinkercad/          # Montaje en protoboard
│   │   ├── guiado.js       # Generador del montaje guiado (2 placas + maqueta)
│   │   └── verificar.js    # Compara el montaje con la netlist de KiCad
│   ├── guia/               # Guía de armado
│   │   ├── P1_G03_Procedimiento_y_Armado.pdf
│   │   └── montaje/        # Guía visual HTML con capturas paso a paso
│   └── fotografias/        # Evidencia del montaje físico y de la simulación
│                           # (el video está en Google Drive, ver «Video de la Práctica»)
└── README.md               # Este archivo
```

## Palabra Implementada

La palabra **MUSA37** se selecciona con las entradas W X Y Z (W es el bit más significativo). Los glifos siguen la tabla oficial §3.5 del enunciado; el punto decimal enciende únicamente cuando el carácter es un número.

| W X Y Z | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110–1111 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Carácter** | M | U | S | A | 3 | 7 | no importa |
| **Segmentos** | a b d f | b c d e f | b e | a b c d e g | a b c d g + PT | a b c + PT | — |

## Funciones Booleanas

Funciones simplificadas con mapas de Karnaugh de 4 variables, aprovechando los códigos 0110–1111 como condiciones de no importa.

| Segmento | Función simplificada | Implementación |
|:---:|:---|:---|
| a | X + YZ + Y′Z′ | 2N2222A |
| b | 1 | 2N2222A (siempre conduce) |
| c | X + Z | 2N2222A |
| d | Y′Z′ + X′Z | 2N2222A |
| e | X′(Y + Z) | 74LS04 / 74LS32 |
| f | X′Y′ | 2N2222A |
| g | YZ + XZ′ | 74LS04 / 74LS08 / 74LS32 |
| PT | X | 74LS04 |

## Componentes Utilizados

| Componente | Cantidad | Uso |
|:---|:---:|:---|
| Transistor 2N2222A | 17 | 3 inversores (X′, Y′, Z′) + 14 en las ramas de a, b, c, d, f |
| Circuito integrado 74LS04 | 1 | Inversores (e, g, PT) |
| Circuito integrado 74LS08 | 1 | Compuertas AND (g) |
| Circuito integrado 74LS32 | 1 | Compuertas OR (e, g) |
| Resistencia 10 kΩ | 20 | 17 de base + 3 pull-ups de los pares en serie (a, d, f) |
| Resistencia 1 kΩ | 12 | 8 ramas de LED + 3 colectores de inversor + pull-down de W |
| Resistencia 330 Ω | 3 | Pull-down de X, Y, Z |
| LED rojo 5 mm | 8 | Segmentos a–g y PT en la maqueta del display (ánodo común) |
| DIP switch de 4 posiciones | 1 | Entradas W, X, Y, Z |
| Protoboard de 830 puntos | 2 | Lógica de transistores y bloque TTL |
| Cable sólido 22 AWG | ~5.6 m | 87 tramos de cableado |
| Fuente de 5 V | 1 | Alimentación (límite de corriente 0.30 A) |

El presupuesto con los gastos totales del grupo está en el documento técnico.

## Cómo Reproducir el Proyecto

### Simulación en Proteus

1. Abrir `Practica 1/proteus/P1_G03_MUSA37.pdsprj` con **Proteus 8 Professional**.
2. Iniciar la simulación con el botón de reproducción.
3. Recorrer los códigos 0000 a 0101 con el DIP switch y comprobar que el display muestre M, U, S, A, 3 y 7, con el punto encendido solo en 3 y 7.

### Simulación en Tinkercad

El montaje en protoboard está en el proyecto [MUSA37 – Montaje guiado](https://www.tinkercad.com/things/dbBxNjIdf3Q). Después de mover el DIP switch hay que detener la simulación y volver a iniciarla para que las lecturas se actualicen.

### Verificación de los esquemáticos

Con Python 3, ngspice y Node.js instalados, desde `Practica 1/`:

```bash
python3 logica/musa37.py      # tabla de verdad, mapas y funciones
python3 kicad/generar.py      # esquemáticos, conexiones y simulación de los 6 códigos
node tinkercad/verificar.js   # el montaje de Tinkercad coincide con la netlist
```

### Montaje físico

1. Seguir la guía visual de `Practica 1/guia/montaje/index.html`, paso a paso, con P1 arriba, P2 abajo y la maqueta del display a la derecha.
2. Alimentar los rieles con una fuente regulada de **5 V**, con un solo par +5 V / GND por enlace entre placas.
3. Montar la maqueta del display con los ocho ánodos unidos a +5 V y llevar cada cátodo a su resistencia de 1 kΩ.
4. Probar cada etapa con el multímetro según la tabla de la guía y, al final, recorrer los 6 códigos.

## Documento Técnico

El informe completo se encuentra en [`Practica 1/documentacion/P1_G03.pdf`](Practica%201/documentacion/P1_G03.pdf) e incluye la tabla de verdad, los mapas de Karnaugh reducidos, las funciones booleanas de cada segmento, los diagramas del circuito en Proteus y en protoboard, el equipo utilizado, el presupuesto, el aporte individual de cada integrante y las conclusiones.

## Video de la Práctica

El video explicativo del funcionamiento del circuito, con la participación de los 6 integrantes, está en esta carpeta de Google Drive:

**[Ver el video en Google Drive](https://drive.google.com/drive/folders/1ZAHBxgbtBRL6tY0DtD_YOUK5Dni405qe?usp=sharing)**

---

_Práctica desarrollada para el Laboratorio de Organización Computacional, USAC, Vacaciones de Diciembre 2026._
