# nvo-apptecnico

Prototipo del módulo de **ejecución de servicios e informes** para Córdoba Desinfecciones.

El técnico completa el servicio desde el celular (datos, puntos de control, plagas y productos, fotos, firma) y al terminar se genera el certificado de servicio.

## Contenido

- `index.html`: la aplicación completa en un solo archivo (formulario del técnico y vista del informe). Incluye el logo embebido.
- `assets/logo.png`: logo con fondo transparente.

## Cómo probarlo

Abrí `index.html` en el navegador del celular o la computadora. También se puede publicar con GitHub Pages (en repositorios privados requiere un plan pago de GitHub).

## Qué funciona y qué no, según dónde se abra

| Función | Abierto desde acá (GitHub / archivo) | Dentro de claude.ai |
| --- | --- | --- |
| Formulario, fotos, firma, plano | Sí | Sí |
| Certificado con los datos cargados | Sí | Sí |
| Redacción del informe con IA | No (sale un informe básico) | Sí |
| Dictado por voz y carga automática de estaciones | No | Sí, en navegadores basados en Chrome |

Las funciones con IA y el dictado usan el acceso a Claude que ofrece solo la página publicada dentro de claude.ai. Para tenerlas en una web propia hace falta un servidor intermedio.

## Próximos pasos

1. Servidor intermedio que reciba los datos del formulario, los guarde en MySQL y llame a la API de Claude con una clave guardada en el servidor (nunca en el navegador).
2. Esquema MySQL para las tablas nuevas (ejecución de servicio, puntos de control, productos, fotos, firma e informe), ligadas a clientes y órdenes de trabajo del sistema actual en Visual FoxPro.
3. Certificado en PDF con el logo, guardado en la base para consultarlo desde el sistema actual.
4. Dictado por voz propio, con el reconocimiento de voz del navegador o un servicio de voz.
