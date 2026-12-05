# FORM-TL-03 — Taller de casos de uso del PFC en herramienta CASE

**ISR-401 · UTEQ · Software 4.º B · SPA 2026–2027**

**PFC:** Plataforma de ventas con módulo de recomendación basado en IA para establecimientos eléctricos.

## Equipo y responsabilidades

- **Rivera Suarez Jonathan Javier:** estructura del informe, actores y límite del sistema, diagrama de casos de uso, CU-01, integración.
- **Cedeño Avila Winston Damian:** CU-02, historia de usuario de CU-02, revisión de redacción de pasos, declaración de uso de IA.
- **Paca Pilataza Luis Alberto:** CU-03, historia de usuario de CU-03, referencias, exportación del diagrama.

## Estructura

- `main.tex`: archivo principal.
- `referencias.bib`: referencias en estilo IEEE.
- `secciones/`: una sección por archivo.
- `modelo/`: fuente editable del modelo (herramienta CASE).
- `figuras/`: diagrama exportado (`diagrama-cu.png`).
- `sga/hoja_sga.tex`: hoja de una página para el SGA.

## Compilación

Requisitos: TeX Live 2023 o posterior (o MiKTeX) con `biblatex`, `biblatex-ieee`, `biber`, `babel-spanish`, `tabularx`, `booktabs`, `enumitem`, `float`, `xcolor`, `graphicx`, `hyperref` y `xurl`.

Desde la carpeta `PFC/FORM-TL-03`:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

El resultado es `main.pdf`.

Para la hoja del SGA, desde `PFC/FORM-TL-03/sga`:

```bash
pdflatex hoja_sga.tex
```

## Modelo

Herramienta CASE: StarUML, versión por indicar. Archivo: `modelo/`, nombre por indicar.
