# Café Byte · web de ejemplo para aprender Git

Repositorio de práctica de la presentación **«Git paso a paso: el caso Café Byte»**.

La web es muy sencilla (`index.html`, `menu.html` y `reservas.html`) porque lo importante es el historial de Git.

## Ejercicio: resolver un conflicto

La rama `feature-horario-verano` (Marcos) y la rama `main` (Alex) han cambiado **las mismas líneas**:

- `index.html`: cada uno ha puesto un horario distinto.
- `menu.html`: cada uno ha añadido un café nuevo en el mismo sitio.

Pasos:

```bash
git clone https://github.com/spablohe/cafe-byte-web.git
cd cafe-byte-web
git merge origin/feature-horario-verano
```

Git avisará de un conflicto en los dos archivos. Resuélvelo con VS Code o con Eclipse:

1. En `index.html`, quédate con **un** horario (el correcto es el de verano).
2. En `menu.html`, quédate con **los dos** cafés.
3. Guarda, añade los archivos (`git add .`) y haz commit (`git commit`).

La versión `v1.0.0` está marcada con una etiqueta.
