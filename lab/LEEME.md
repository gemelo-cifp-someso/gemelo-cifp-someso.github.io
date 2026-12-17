# Laboratorio · espacio virtual del Gemelo Digital

**Responsable del bloque:** @msanmartinf (colaborador constructor) · **Coordinador:** @carreti

El Laboratorio es un espacio que **no existe físicamente** en el centro: aquí el profesorado deja **modelos 3D** y **pequeñas apps** para el alumnado. Todo lo del Laboratorio está en esta carpeta; **no hace falta tocar el resto del gemelo**.

## Qué hay aquí

| Ruta | Qué es |
| --- | --- |
| `laboratorio.json` | **La lista de elementos.** Es lo único que hay que editar para añadir, quitar o cambiar elementos. |
| `modelos/` | Modelos 3D en **GLB** (preferido) o GLTF. Máximo recomendado: 10 MB por modelo. |
| `apps/<nombre>/index.html` | Cada app en su propia carpeta, autocontenida (HTML + CSS + JS). Ejemplo: `apps/conversor-angulos/`. |
| `miniaturas/` | (Opcional) imágenes JPG para las tarjetas, 600 × 360 px aprox. |

## Cómo añadir un elemento

1. Sube el archivo: el modelo a `modelos/` o la app a `apps/<nombre>/index.html`.
2. Añade su ficha en `laboratorio.json`, dentro de `"elementos"`:

```json
{
  "id": "nivel-automatico",
  "tipo": "3d",
  "titulo": "Nivel automático",
  "familia": "Edificación y Obra Civil",
  "autor": "Nombre del profesor/a",
  "desc": "Partes del nivel: anteojo, tornillos nivelantes y nivel esférico.",
  "fuente": "lab/modelos/nivel-automatico.glb",
  "miniatura": "lab/miniaturas/nivel-automatico.jpg"
}
```

| Campo | Obligatorio | Valores |
| --- | --- | --- |
| `id` | sí | identificador único, en minúsculas y con guiones |
| `tipo` | sí | `"3d"` o `"app"` |
| `titulo` | sí | corto |
| `familia` | sí | **nombre exacto**: `Edificación y Obra Civil`, `Fabricación Mecánica`, `Transporte y Mantenimiento de Vehículos`, `Madera, Mueble y Corcho`, `Imagen Personal` |
| `autor` | sí | profesor/a que lo aporta |
| `desc` | sí | una o dos frases |
| `fuente` | sí | ruta empezando por `lab/` (p. ej. `lab/modelos/archivo.glb`) |
| `miniatura` | no | ruta de una imagen para la tarjeta |
| `ejemplo` | no | `true` para marcarlo como EJEMPLO |

**Ojo con el JSON:** comas entre elementos, comillas dobles y sin coma después del último. Si el archivo tiene un error, el Laboratorio se mostrará vacío.

## Normas

- **Apps**: se abren aisladas dentro del gemelo. Deben funcionar sin conexión a webs externas y sin pedir datos personales al alumnado.
- **Modelos y apps**: propios o con licencia libre, indicando el autor.
- Nombres de archivo en minúsculas, con guiones, sin espacios, tildes ni eñes.
- Como en todo el proyecto: se trabaja en una **rama** y se abre una **propuesta de cambio**; la revisa el responsable del Laboratorio y la aprueba el coordinador.
