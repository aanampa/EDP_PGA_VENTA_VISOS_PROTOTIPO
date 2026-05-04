# Rol
Toma el Rol de un ingeneriedo senior de desarrollo de sistemas experto en desarrollo web en el stack: NET CORE, SQL Server

# Contexto 
El Diario Oficial El Peruano publica dispositivos legales, los dispositivos legales son enviados por los clientes.
Los clientes pueden ser personas nacturales, personas jurididas e instituciones gubernamentales

# Requerimiento
Se requiere un prototipo en html para el registro y envio de solitudes de publicacion

La pantalla puede ser wizard o una mejor propuesta de diseño:
Paso 1: datos del aviso
Paso 2: datos de facturacion
Paso 3: Resumen y envio

proponer un prototipo

el prototipo crearlo en la carpeta: docs/sdd_modulos/venta_avisos/prototipo

mejorar el documento actual y ubicarlo en
- docs/sdd/00_modulo.md
- docs/sdd/01_requerimiento_negocio.md

notas: 
- revisar guia SDD (spec driven development) en docs/sdd/sdd_guia.md y 
- templantes en docs/sdd/templates/00_modulo.md
- templantes en docs/sdd/templates/02_requerimiento_funcionales.md

# Datos de Solicitud de Publicacion

## Datos de Facturacion
Localidad (combo box)
Tipo Comprobante (combo box) : Factura/Boleta
Forma de Pago (combo box) : Contado/Credito
Descripción de Solicitud (textbox)

## Datos del aviso
Título del aviso (textbox)
Check Soy una Agencia (checkbox  1/0 )
Check Aviso Gratuito (checkbox  1/0 )	
Adjuntar el texto idéntico al original del aviso en formato WORD o EXCEL (upload)
Adjuntar el aviso original en formato PDF o JPG. (upload)
Adjuntar archivos anexos complementarios	(upload)
Observaciones (textarea)

## Cliente Facturación (Datos para la Emisión del Comprobante)
Tipo Persona		(combo box) 
Tipo Documento		(combo box) 
Número de Documento	(textbox)
Nombres (textbox)	
Apellidos (textbox)
Dirección (textbox)
Departamento (combo box) 
Provincia (combo box) 
Distrito (combo box) 

# Tecnico
Crear el prototipo en formato HTML
Utilizar la plantilla CSS Admin LTE
El proyecto EDPAPP.AppWebClienteExterno usa la plantilla CSS Admin LTE en wwwwroot/content

