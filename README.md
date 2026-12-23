```text
+--------------------------------------------------------------+
|                                                              |
|     _   _   _      ____    _    _   _  ___  ____    _        |
|    | |_| |_| |    / ___|  / \  | \ | |/ _ \/ ___|  / \       |
|    |   ___   |   | |     / _ \ |  \| | | | \___ \ / _ \      |
|    |  |   |  |   | |___ / ___ \| |\  | |_| |___) / ___ \     |
|    |__|___|__|    \____/_/   \_\_| \_|\___/|____/_/   \_\    |
|                                                              |
|  > Reserva de castillos encantados y minijuego de descuentos |
|                                                              |
+--------------------------------------------------------------+
```

---

## Qué es

**CANOSA** (*Castillos del Norte S.A.*) es una aplicación de escritorio en Java Swing para explorar y reservar estancias en castillos encantados, acompañada de un minijuego para obtener descuentos.

- Catálogo interactivo con filtros por precio máximo y tipo de encantamiento.
- Flujo completo de reserva (selección de fechas, personas, habitaciones y registro).
- Minijuego de cazafantasmas con premios de hasta el 25% de descuento asociados al DNI.
- Interfaz bilingüe (español / inglés) y sistema de ayuda integrado con JavaHelp (`F1`).

```text
cpm-canosa/
|-- src/
|   |-- uo294255/cpm/modulo/   # Main, game, model, service, ui, util
|   |-- img/                   # Recursos graficos
|   +-- rcs/                   # Bundles de idioma (ES / EN)
|-- files/                     # Catalogo de castillos, reservas y descuentos
|-- help/                      # Documentacion JavaHelp (Ayuda.hs)
+-- lib/
    +-- jhall.jar              # Libreria JavaHelp
```

---

## Tecnologías

![Java](https://img.shields.io/badge/Java-JDK-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-GUI-007396?style=flat-square)
![JavaHelp](https://img.shields.io/badge/JavaHelp-Ayuda-555555?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-ES%20%7C%20EN-2ea44f?style=flat-square)

---

## Cómo probarlo

Requiere **JDK 11 o superior**. Puedes importarlo directamente en Eclipse (*Existing Projects into Workspace*) y ejecutar `Main.java`, o lanzarlo desde terminal:

```bash
git clone https://github.com/DiegoLangreo7/cpm-canosa.git
cd cpm-canosa
```

**Windows (PowerShell):**

```powershell
mkdir bin
javac -encoding UTF-8 -cp lib\jhall.jar -d bin (Get-ChildItem src -Recurse -Filter *.java | % FullName)
java -cp "bin;src;lib\jhall.jar" uo294255.cpm.modulo.Main
```

**Linux / macOS:**

```bash
mkdir -p bin
javac -encoding UTF-8 -cp lib/jhall.jar -d bin $(find src -name "*.java")
java -cp "bin:src:lib/jhall.jar" uo294255.cpm.modulo.Main
```

---

## Autor

- **Diego García González** ([@DiegoLangreo7](https://github.com/DiegoLangreo7))
