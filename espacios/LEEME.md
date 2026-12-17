# Espacios de trabajo del Gemelo Digital

Cada espacio del centro (aulas, talleres, aulas tecnológicas, espacios singulares, urbanización y servicios) tiene **su propia carpeta** con **su ficha**. El responsable de cada espacio trabaja **solo en su carpeta**, sin tocar el resto del gemelo.

- `espacios.json`: la lista y el orden de los espacios. **La gestiona el coordinador** (para crear un espacio nuevo).
- `<id>/espacio.json`: la ficha del espacio. **La completa su responsable.**
- `<id>/`: aquí van también sus fotos, su foto 360° y su vídeo.

Mientras un espacio tenga `"estado": "construccion"`, el gemelo lo muestra con la etiqueta **EN CONSTRUCCIÓN**. Cuando esté listo, se cambia a `"publicado"`.

## La ficha (`espacio.json`)

```json
{
  "id": "at-metrologia",
  "nombre": "Aula tecnológica de Metrología",
  "tipo": "aula-tecnologica",
  "familia": "Fabricación Mecánica",
  "estado": "construccion",
  "responsable": "usuario-de-github",
  "ubicacion": { "edificio": "Talleres de Metal", "planta": "baja", "punto": null },
  "descripcion": "Una o dos frases: qué es este espacio.",
  "equipamiento": ["Máquina de medir por coordenadas", "Rugosímetro"],
  "actividades": ["Control dimensional de piezas", "Calibración de instrumentos"],
  "fotos": [ { "archivo": "metrologia-01.jpg", "pie": "Vista general" } ],
  "foto360": "metrologia-360.jpg",
  "video": "metrologia.mp4"
}
```

| Campo | Qué poner |
| --- | --- |
| `tipo` | `aula`, `taller`, `departamento`, `aula-tecnologica`, `singular`, `exterior` o `servicio` (no cambiarlo sin hablar con el coordinador) |
| `familia` | nombre exacto de la familia, o `null` si es del centro |
| `estado` | `construccion` o `publicado` |
| `responsable` | usuario de GitHub del colaborador constructor |
| `ubicacion.punto` | lo rellena el coordinador o Claude (coordenadas del 3D) |
| `descripcion` | corta: el visor muestra poco texto |
| `equipamiento`, `actividades` | listas cortas (3 a 6 elementos) |
| `fotos` | archivos JPG de esta carpeta, con un pie corto |
| `foto360` | JPG equirectangular (2:1) de esta carpeta. Subid el original: se optimiza al integrarlo. Si hay **varias 360 hechas desde puntos distintos**, se pone una lista: `[{"archivo": "entrada-360.jpg", "pie": "Entrada"}, {"archivo": "fondo-360.jpg", "pie": "Fondo del aula"}]`. Cada una sale como una miniatura para saltar de un punto a otro |
| `video` | MP4, 15 s como máximo, sin audio |

**Privacidad:** personas solo con autorización de imagen; si son menores, de sus familias. Nada de datos personales.

**Ojo con el JSON:** comillas dobles, comas entre elementos y ninguna coma después del último. Si hay un error, el espacio no aparece.

Espacios con vista propia (Aula RV, Espacio Europa) llevan un campo `accion`: no lo quitéis.
