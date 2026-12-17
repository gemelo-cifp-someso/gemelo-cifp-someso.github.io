# SOMESO EN VIVO · capa 2 del Gemelo Digital (sensorización)

**Qué es:** la capa que muestra, en tiempo real, cómo están los espacios del centro: ocupación, plazas libres de aparcamiento, CO₂, radón, temperatura, humedad y ruido.

**Principio de diseño (coordinador):** el 3D **no cambia**; los colores y la estética se mantienen. SOMESO EN VIVO es solo una **pastilla discreta** en la esquina inferior derecha y, al pulsarla, una **ventana pequeña** con los datos del centro y la lista de espacios sensorizados. Desde la lista se abre la ficha del espacio, que añade sus valores en directo.

**Privacidad:** sin cámaras ni datos personales. La ocupación es siempre **solo un número**.

**Proyecto de aprendizaje:** en él participarán muchos compañeros y compañeras (y alumnado): elegir sensores, instalarlos, conectarlos, tratar los datos e interpretarlos.

---

## Fases

| Fase | Qué | Espacios | Estado |
| --- | --- | --- | --- |
| **0 · Base** | Pastilla y ventana en el gemelo, contrato de datos y **datos simulados** (etiqueta SIMULACIÓN) | — | ✅ Hecha |
| **1 · Piloto** | Elegir sensores y forma de conexión, instalarlos, enviar datos reales, ajustar umbrales y gráficas de 24 h | **Aula de Edificación** y **Taller de Construcción** | Pendiente |
| **2 · Ampliación** | Replicar el piloto | Hasta **5 o 6 espacios** en total, no más | Pendiente |

### Fase 1 · tareas previstas
1. **Elegir sensores** (parte del proyecto): magnitudes, precisión, alimentación (red o pilas), conexión (wifi, LoRaWAN, Zigbee…), coste y mantenimiento.
2. **Elegir dónde se guardan los datos** (plataforma o servidor del centro) y cómo se publican para el gemelo.
3. **Instalar** en el aula y en el taller piloto.
4. **Publicar** los datos en el formato de abajo (`datos.json` o un enlace equivalente) y quitar `"simulado": true`.
5. **Ajustar** umbrales del semáforo y añadir la gráfica de las últimas 24 h en la ficha del espacio.

---

## Magnitudes y semáforo (valores iniciales, a revisar en la fase 1)

| Magnitud | Unidad | Verde | Ámbar | Rojo |
| --- | --- | --- | --- | --- |
| Ocupación | personas | — | — | — |
| Aparcamiento | plazas libres / total | > 20 % libres | 5 – 20 % | < 5 % |
| CO₂ | ppm | < 800 | 800 – 1200 | > 1200 |
| Radón | Bq/m³ | < 200 | 200 – 300 | > 300 |
| Temperatura | °C | 19 – 25 | 17 – 27 | fuera |
| Humedad | % | 40 – 60 | 30 – 70 | fuera |
| Ruido | dB | < 55 | 55 – 70 | > 70 |

El radón se mide como **media de horas o días**, no al minuto.

---

## Contrato de datos (`docs/en-vivo/datos.json`)

El gemelo lee este archivo **cada minuto**. Cualquier sistema de sensores sirve, siempre que publique sus datos con esta forma:

```json
{
  "simulado": false,
  "actualizado": "2027-02-15T10:32:00+01:00",
  "centro": { "ocupacion": 412, "aparcamiento": { "libres": 38, "total": 120 }, "co2": 640, "radon": 95, "temperatura": 20.5, "humedad": 52, "ruido": 48 },
  "espacios": [
    { "id": "aula-edificacion",    "valores": { "ocupacion": 22, "co2": 580, "radon": 88, "temperatura": 21.0, "humedad": 50, "ruido": 46 } },
    { "id": "taller-construccion", "valores": { "ocupacion": 15, "co2": 1050, "temperatura": 17.5, "humedad": 63, "ruido": 72 } }
  ]
}
```

- `id` es el identificador del espacio en `docs/espacios/`.
- Si un sensor no mide algo, se omite ese campo.
- `centro` es el resumen del centro (media, o suma en el caso de la ocupación). `aparcamiento` va solo en `centro`: plazas libres y plazas totales.
- En la fase 1 se decidirá si este archivo lo escribe un programa en el servidor del centro o si el gemelo lee directamente de la plataforma de sensores.

Los espacios sensorizados llevan en su ficha (`docs/espacios/<id>/espacio.json`) un apartado `"sensores"` con la fase y las magnitudes.
