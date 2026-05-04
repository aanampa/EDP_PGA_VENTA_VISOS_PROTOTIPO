# Requerimiento de Negocio — Venta de Avisos / Solicitud de Publicación

## Versión
| Campo | Valor |
|-------|-------|
| Versión | 1.0 |
| Fecha | 2026-05-03 |
| Autor | |
| Aprobado por | |

---

## Contexto

El Diario Oficial El Peruano publica dispositivos legales enviados por sus clientes. Estos clientes pueden ser personas naturales, personas jurídicas e instituciones gubernamentales.

Actualmente el proceso de recepción de solicitudes de publicación se realiza de forma **presencial o por correo electrónico**, lo que genera:
- Demoras en la recepción y validación de documentos.
- Dificultad para hacer seguimiento del estado de cada solicitud.
- Riesgo de pérdida o extravío de archivos adjuntos.
- Carga operativa elevada en el área de atención al cliente.
- Falta de trazabilidad sobre quién realizó cada acción.

---

## Problema / Necesidad

Los clientes no disponen de un canal digital propio para registrar sus solicitudes de publicación. Todo el proceso depende de la intervención manual del personal de El Peruano, lo que limita la escalabilidad del servicio y genera fricciones innecesarias para el cliente.

---

## Objetivo del módulo

Proveer a los clientes externos un portal web donde puedan registrar y enviar solicitudes de publicación de forma autónoma, adjuntando los archivos requeridos y proporcionando sus datos de facturación, sin necesidad de asistencia presencial o por correo.

---

## Beneficios esperados

- Reducir el tiempo de recepción de una solicitud de horas/días a minutos.
- Eliminar el proceso manual de recepción y registro en el área de atención.
- Proveer al cliente un número de expediente y trazabilidad en tiempo real.
- Centralizar todos los archivos adjuntos en un repositorio digital.
- Generar bitácora automática de cada acción para auditoría interna.
- Escalar la capacidad de recepción sin incrementar personal.

---

## Usuarios involucrados

| Rol | Descripción | Área |
|-----|-------------|------|
| Cliente externo | Persona natural, jurídica o institución que desea publicar un aviso | Externo |
| Agencia | Intermediario que gestiona publicaciones a nombre de terceros | Externo |
| Operador interno | Personal de El Peruano que revisa y procesa las solicitudes recibidas | Comercial / Editorial |
| Supervisor | Aprueba o rechaza solicitudes especiales | Jefatura comercial |

---

## Restricciones del negocio

- El archivo principal del aviso es **obligatorio** en todo caso.
- Para clientes no agencia: el archivo principal debe estar en formato WORD o EXCEL.
- Para agencias: el archivo principal debe estar en formato PDF.
- El aviso original es obligatorio y debe estar en formato PDF o JPG.
- El tamaño máximo por archivo es **25 MB**.
- Los avisos gratuitos requieren documento de sustento (Carta u Oficio con número, año y sigla).
- No se puede eliminar una solicitud enviada; solo se puede anular con justificación.
- Toda acción queda registrada en la bitácora con usuario y fecha.

---

## Criterios de aceptación del negocio

- [ ] El cliente puede registrar una solicitud completa en menos de 5 minutos.
- [ ] El sistema valida el formato y tamaño de los archivos antes de permitir el envío.
- [ ] Al enviar la solicitud, el cliente recibe un número de expediente.
- [ ] El operador interno puede ver todas las solicitudes recibidas con sus archivos adjuntos.
- [ ] Cada acción sobre una solicitud queda registrada en la bitácora.
- [ ] El sistema diferencia correctamente entre cliente agencia y no agencia.
- [ ] Los avisos gratuitos requieren y validan el documento de sustento.

---

## Glosario del negocio

| Término | Definición |
|---------|-----------|
| Aviso | Texto legal o dispositivo que el cliente desea publicar |
| Solicitud de publicación | Registro digital que agrupa el aviso, los archivos y los datos de facturación |
| Agencia | Cliente intermediario que publica en nombre de terceros |
| Aviso gratuito | Publicación sin costo, sustentada con documento oficial |
| Expediente | Código único asignado a la solicitud al ser enviada |
| Dispositivo legal | Norma, resolución, edicto u otro instrumento publicable en el Diario Oficial |
| Bitácora | Log de acciones realizadas sobre una solicitud (creación, revisión, aprobación, rechazo) |

---

## Historial de cambios

| Fecha | Autor | Descripción |
|-------|-------|-------------|
| 2026-05-03 | | Creación inicial basada en contexto del módulo |
