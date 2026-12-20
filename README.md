# job-archivo-admin  DEMO  

```
Mi trabajo en un hospital conocido de un pqeuño pueblo del estado donde vivo. decí hacer una interfaz de bitacora personal . sobre expedients y mi experiencia para no revelar datos  y proteger la privacidad seriamente de usuarios, es como RLS en base de datos, a epsar de no haccer nada ILEGAL ni fuera de las reglas de la empresa, lo hice bien
```


# Job Archivo Admin



<img width="1296" height="964" alt="image" src="https://github.com/user-attachments/assets/45a622a8-65ad-4d96-9193-21eed57313ea" />


**Prototipo local de gestión administrativa de archivo y agenda.**

Proyecto experimental desarrollado para explorar interfaces web y herramientas de organización administrativa mediante tecnologías web nativas.

## Descripción

Job Archivo Admin es un prototipo independiente que permite registrar citas de demostración, consultar un inventario simulado de expedientes y administrar registros locales desde una interfaz web.

El proyecto está diseñado como una demostración técnica y educativa. No depende de servidores, servicios externos ni bases de datos institucionales.

## Funcionalidades

### 1. Agenda administrativa
- Registro de citas de demostración.
- Selección de fecha, hora y área de servicio.
- Identificadores ficticios.
- Registro de ubicación y estado de carpeta.
- Edición y eliminación de registros.
- Búsqueda y filtrado por fecha, área, ubicación y estado.
- Resumen de registros mediante indicadores.

### 2. Buscador e inventario simulado
- Consulta de identificadores demostrativos del 1 al 32,000.
- Navegación por bloques de mil registros.
- Generación dinámica de ubicaciones ilustrativas.
- Integración de identificadores ficticios con la agenda.

### 3. Respaldo local
- Exportación de registros en formato JSON.
- Importación de respaldos JSON.
- Eliminación de datos almacenados localmente.

### 4. Impresión
- Vista adaptada para impresión.
- Posibilidad de generar documentos PDF mediante la función de impresión del navegador.

## Tecnologías

- HTML5
- CSS3
- JavaScript nativo (Vanilla JS)
- JSON
- LocalStorage
- API del navegador

Sin frameworks ni dependencias externas.

## Estructura actual

```text
job-archivo-admin/
│
├── README.md
├── index.html
└── panel-archivo-agenda-demo.html
```

## Ejecución

No requiere instalación ni configuración de servidores.

1. Clonar o descargar el repositorio.
2. Abrir `index.html` en un navegador moderno.
3. Utilizar los módulos disponibles desde la interfaz.

## Almacenamiento

Los registros se almacenan mediante LocalStorage en el navegador.

Esto significa que los datos:
- Permanecen en el navegador donde fueron registrados.
- No se sincronizan automáticamente entre equipos.
- No cuentan con cifrado ni controles de acceso.
- Pueden perderse al borrar los datos del navegador.

## Seguridad y privacidad

Este proyecto es exclusivamente demostrativo.

**No utilizar con información real de pacientes, expedientes clínicos, CURP, nombres, teléfonos, credenciales o información institucional.**

Los identificadores, ubicaciones y registros deben ser completamente ficticios.

LocalStorage no constituye un mecanismo de almacenamiento seguro ni sustituye una infraestructura institucional autorizada.

## Alcance del proyecto

El objetivo es experimentar con la organización de información administrativa, la interacción entre módulos y el almacenamiento local, manteniendo una arquitectura sencilla y comprensible.

No representa un sistema institucional, no está integrado con servicios de salud y no pretende sustituir herramientas oficiales de gestión documental.

## Estado

Prototipo en desarrollo.

Las funcionalidades actuales corresponden a una primera implementación local con tecnologías web nativas.

---

**Autor:** os-cruz  
**Repositorio:** `os-cruz/job-archivo-admin`

Proyecto independiente de demostración técnica y aprendizaje.
