# Módulo: Venta de Avisos — Solicitud de Publicación

## Versión
| Campo | Valor |
|-------|-------|
| Versión | 1.0 |
| Fecha | 2026-05-03 |
| Autor | |
| Aprobado por | |

---

## Objetivo

Permitir que los clientes del Diario Oficial El Peruano registren y envíen solicitudes de publicación de dispositivos legales de forma digital, con adjunto de archivos y datos de facturación, eliminando el proceso manual actual.

---

## Alcance

### Incluye
- Registro de solicitud de publicación mediante un wizard de 3 pasos.
- Adjunto de archivos del aviso (texto original, aviso PDF/JPG, archivos complementarios).
- Captura de datos de facturación y datos del cliente (persona natural, jurídica o institución gubernamental).
- Resumen de la solicitud antes del envío.
- Generación de número de expediente al confirmar la solicitud.
- Bitácora de acciones sobre cada solicitud.

### No incluye
- Aprobación interna de solicitudes (módulo separado — backoffice).
- Liquidación y emisión de comprobante (módulo de facturación).
- Publicación efectiva en el diario (proceso editorial).

---

## Equipo

| Rol | Nombre |
|-----|--------|
| Product Owner | |
| Tech Lead | |
| Analista | |
| Desarrollador(es) | |

---

## Artefactos

| # | Fase | Tipo | Archivo | Responsable | Estado |
|---|------|------|---------|-------------|--------|
| 1 | Requerimientos | Requerimiento negocio | 01_requerimiento_negocio.md | Analista | En desarrollo |
| 2 | Requerimientos | Req. funcionales | 02_requerimientos_funcionales.md | Analista | Pendiente |
| 3 | Requerimientos | Req. no funcionales | 03_requerimientos_no_funcionales.md | Analista | Pendiente |
| 4 | Diseño UX | Prototipo wizard | ../prototipo/registro_solicitud.html | Analista | En desarrollo |
| 5 | Diseño técnico | Modelo de datos | 05_modelo_datos.md | Tech Lead | Pendiente |
| 6 | Diseño técnico | Arquitectura | 06_arquitectura_modulo.md | Tech Lead | Pendiente |
| 7 | Spec técnica | CRUD Solicitud | 07_crud_solicitud_publicacion.md | Dev | Pendiente |
| 8 | Spec técnica | CRUD Bitácora | 08_crud_solicitud_bitacora.md | Dev | Pendiente |
| 9 | Spec técnica | Endpoint | 09_endpoint_solicitud_publicacion.md | Dev | Pendiente |
| 10 | Spec técnica | Pantalla wizard | 10_pantalla_registro_solicitud.md | Dev | Pendiente |
| 11 | Spec técnica | Proceso envío | 11_proceso_envio_solicitud.md | Dev | Pendiente |

**Estados válidos:** `Pendiente` | `En revisión` | `Aprobado` | `En desarrollo` | `Implementado` | `Observado`

---

## Reglas de negocio generales

- Los clientes pueden ser: persona natural, persona jurídica o institución gubernamental.
- Toda solicitud inicia en estado **"Pendiente"**.
- Toda acción sobre una solicitud queda registrada en la bitácora con usuario, fecha y descripción de la acción.
- No se elimina físicamente ningún registro; la baja es lógica (`SituacionRegistro = 'I'`).
- El archivo principal es obligatorio: formato WORD/EXCEL para clientes no agencia, PDF para agencias.
- El archivo secundario (aviso original) es obligatorio en todos los casos.
- El tamaño máximo por archivo es **25 MB**.

---

## Glosario

| Término | Definición |
|---------|-----------|
| Aviso | Texto legal o dispositivo que el cliente desea publicar en el Diario Oficial El Peruano |
| Solicitud de publicación | Registro que agrupa el aviso, los archivos adjuntos y los datos de facturación |
| Agencia | Cliente que actúa como intermediario entre el anunciante y el diario |
| Aviso gratuito | Publicación exonerada de pago, sustentada con documento oficial |
| Expediente | Número único asignado a una solicitud al ser enviada |
| Bitácora | Registro de todas las acciones realizadas sobre una solicitud |
| Dispositivo legal | Norma, resolución, edicto u otro instrumento legal publicable |

---

## Historial de cambios

| Fecha | Autor | Descripción |
|-------|-------|-------------|
| 2026-05-03 | | Creación inicial del módulo |
