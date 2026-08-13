# Hotel Mirra — Sitio web

Sitio de una sola página para Hotel Mirra: hospedaje, restaurante y eventos.
HTML y CSS estáticos, sin dependencias ni proceso de build.

## Estructura

```
index.html          Toda la página (estructura, estilos y scripts)
img/
  logo.png          Logotipo geométrico (header y footer)
  logo-script.png   Logotipo caligráfico (sección Eventos)
  hero.jpg          Alberca — portada
  habitacion.jpg    Hospedaje
  gastro.jpg        Restaurante
  cocina.jpg        Restaurante
  desayuno.jpg      Restaurante
  eventos.jpg       Salón montado — panorámica
  ev-*.jpg          Galería de banquetes
```

## Cómo editar

**Colores.** Todos viven en el bloque `:root` al inicio de `index.html`.

| Variable | Valor | Uso |
|---|---|---|
| `--vino` | `#6E1410` | Botones, acentos, números |
| `--vino-osc` | `#401210` | Hover de botones, footer |
| `--arena` | `#E5D69C` | Detalles sobre fondo oscuro |
| `--marfil` | `#F8F8EC` | Fondo base |
| `--negro` | `#050505` | Texto y menú móvil |

**Fotos.** Reemplaza el archivo en `img/` conservando el mismo nombre.
Las verticales funcionan mejor en 3:4 y la panorámica de eventos en 1080x495.

**Textos.** Están directamente en el HTML, dentro de cada `<section>`.

## Pendientes antes de salir a producción

- [ ] Teléfono, correo y dirección reales (están como `000`)
- [ ] Confirmar capacidades de salones y horarios del restaurante
- [ ] Conectar el formulario de reserva al motor de reservas
- [ ] Conectar el formulario de contacto a un correo o CRM
- [ ] Enlace real de Instagram
- [ ] Aviso de privacidad

## Desarrollo local

No requiere servidor: abre `index.html` en el navegador.
