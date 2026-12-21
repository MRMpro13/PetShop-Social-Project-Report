<div align="center">

<img src="images/image6.png" width="300" alt="UPC" />

**Universidad Peruana de Ciencias Aplicadas**

**1ASI0726 · Sistemas Operativos**

Carrera de Ingeniería de Software · NRC 8838 · Periodo 202610

**Informe del Trabajo Final (TB2)**

**Proyecto:** PetShop Social

2026

</div>

---

**PetShop Social** es la red social de PetShop Online, una tienda de alimento y accesorios para mascotas, donde los dueños publican fotos, textos y comentarios sobre sus mascotas. Este trabajo completa su arquitectura de tres capas en Azure: una capa de presentación con **Nginx en Docker** que sirve la web y actúa como proxy hacia la **API REST en Node.js y Express**, que a su vez guarda las publicaciones en **MongoDB**. Las tres capas corren en contenedores dentro de una máquina virtual **Ubuntu Server 24.04** y se comunican mediante redes Docker.

| Capa | Contenedor | Tecnología |
|---|---|---|
| Presentación | `petsocial-web` | Nginx 1.27 (alpine), HTML5, CSS3 y JavaScript con Fetch API |
| Aplicación | `petsocial-pc4-api` | Node.js y Express con el driver oficial de MongoDB |
| Datos | `mongo-petsocial` | MongoDB 8.0 |

---

## Tabla de contenido

- [1 Resumen](#1-resumen)
- [2 Descripción del problema: caso del negocio](#2-descripción-del-problema-caso-del-negocio)
  - [2.1 Usuarios concurrentes y potenciales](#21-usuarios-concurrentes-y-potenciales)
  - [2.2 Tamaño de transacción](#22-tamaño-de-transacción)
  - [2.3 Transporte de datos y comunicaciones](#23-transporte-de-datos-y-comunicaciones)
- [3 Objetivo del trabajo](#3-objetivo-del-trabajo)
- [4 Impacto en el negocio](#4-impacto-en-el-negocio)
- [5 Arquitectura de la solución: análisis técnico-económico (por capas)](#5-arquitectura-de-la-solución-análisis-técnico-económico-por-capas)
  - [5.1 Resumen de la arquitectura por capas](#51-resumen-de-la-arquitectura-por-capas)
  - [5.2 Software de la capa de presentación](#52-software-de-la-capa-de-presentación)
  - [5.3 Sistema operativo del servidor web](#53-sistema-operativo-del-servidor-web)
  - [5.4 Hardware y presupuesto de las tres capas](#54-hardware-y-presupuesto-de-las-tres-capas)
  - [5.5 Integración y seguridad](#55-integración-y-seguridad)
  - [5.6 Comparación: contenedores frente a máquinas virtuales](#56-comparación-contenedores-frente-a-máquinas-virtuales)
- [6 Evidencias de servicios configurados](#6-evidencias-de-servicios-configurados)
  - [6.1 Capa de presentación en Docker](#61-capa-de-presentación-en-docker)
  - [6.2 Integración con la API y la base de datos](#62-integración-con-la-api-y-la-base-de-datos)
  - [6.3 Ejecución desde una computadora cliente](#63-ejecución-desde-una-computadora-cliente)
- [7 Conclusiones](#7-conclusiones)
- [8 Anexos](#8-anexos)
- [En .env: API_UPSTREAM=http://petsocial-pc4-api:3000 y WEB_BIND=80](#en-env-api_upstreamhttppetsocial-pc4-api3000-y-web_bind80)
- [9 Referencias](#9-referencias)

---

# 1 Resumen

PetShop Social es la red social que el equipo construyó sobre PetShop Online para que los dueños de mascotas publiquen fotos, textos y comentarios entre una compra y otra. En la PC3 se desplegó MongoDB en un contenedor de la VM PC3-DATOS. En la PC4 se publicó, en otro contenedor de la misma VM, una API REST en Node.js y Express que crea, consulta, edita y elimina publicaciones. Faltaba la capa que usa el cliente final.

Este trabajo añade la capa de presentación en el contenedor petsocial-web con Nginx, dentro de la VM existente PC3-DATOS. Las tres capas lógicas comparten una máquina virtual y se comunican mediante redes Docker. Desde Chrome en la computadora cliente se creó, consultó, editó y eliminó una publicación a través de Nginx. Consultas independientes a MongoDB confirmaron la persistencia del texto editado y su eliminación. El acceso HTTP 80 está habilitado únicamente para la IP del equipo.

El informe estima la carga de la plataforma (3 000 usuarios concurrentes y 1 500 solicitudes por segundo en hora pico) y justifica el software, el sistema operativo y el hardware de cada capa con matrices de cinco opciones. También compara la solución en contenedores con la de máquinas virtuales del Trabajo Parcial.

# 2 Descripción del problema: caso del negocio

PetShop Online vende alimento y accesorios para mascotas, pero sus clientes compran pocas veces al año. Para que vuelvan entre compras, el equipo incorporó PetShop Social: perfiles, publicaciones, comentarios y reacciones sobre las mascotas. Los pedidos siguen en MySQL y las publicaciones con sus metadatos se guardan en MongoDB.

Hasta la PC4, las operaciones solo podían ejecutarse con curl desde la propia VM, porque la API escuchaba en la interfaz local. Un dueño de mascota no usa curl: necesita una página que funcione en cualquier navegador. Esa página no debe exponer la API ni la base de datos a Internet, y la plataforma debe dimensionarse para su carga real. El enunciado pide analizar tres aspectos de esa carga.

## 2.1 Usuarios concurrentes y potenciales

La estimación parte de las metas definidas en la PC3 y añade un supuesto para la base de usuarios registrados.

**Tabla 1.** Estimación de usuarios y solicitudes

| Indicador                                           | Valor             | Origen o supuesto                                                                         |
|-----------------------------------------------------|-------------------|-------------------------------------------------------------------------------------------|
| Usuarios registrados (potenciales) en el primer año | 50 000            | Supuesto de diseño: los usuarios activos diarios equivalen al 30 % de la base registrada. |
| Usuarios activos al día                             | 15 000            | Meta de la PC3.                                                                           |
| Usuarios concurrentes en hora pico                  | 3 000             | 20 % de los usuarios activos diarios (PC3).                                               |
| Solicitudes a la API en hora pico                   | 1 500 por segundo | 0,5 solicitudes por segundo por usuario concurrente (PC3).                                |
| Sesiones nuevas en hora pico                        | 5 por segundo     | Sesión promedio de 10 minutos: 3 000 usuarios / 600 s.                                    |

La prueba de laboratorio utiliza un solo cliente. Estas cifras dimensionan el entorno de producción (sección 5.4).

## 2.2 Tamaño de transacción

Una red social no mueve solo texto. Cada tipo de contenido tiene un tamaño y un destino distintos. Por eso la arquitectura separa los metadatos, que pasan por la API, de los archivos, que no deberían atravesarla.

**Tabla 2.** Tamaño de los elementos de una transacción

| Elemento                                          | Tamaño típico                                                                           | Límite propuesto                        | Dónde se guarda                           |
|---------------------------------------------------|-----------------------------------------------------------------------------------------|-----------------------------------------|-------------------------------------------|
| Texto de la publicación (con emojis)              | Hasta 500 caracteres. Un emoji ocupa 4 bytes en UTF-8, así que el texto no supera 2 KB. | 500 caracteres (la API ya lo valida)    | MongoDB, colección posts                  |
| Documento JSON de la publicación                  | 1–2 KB (autor, fecha, texto, contadores y URL de archivos)                              | 16 MB por documento (límite de MongoDB) | MongoDB                                   |
| Foto                                              | 200 KB–2 MB tras compresión                                                             | 5 MB                                    | Blob Storage + CDN; MongoDB guarda la URL |
| Nota de voz                                       | 128 kbps, cerca de 1 MB por minuto                                                      | 2 minutos                               | Blob Storage + CDN                        |
| Video corto                                       | 15–60 s a 1,5–2,5 Mbps: de 3 a 19 MB                                                    | 50 MB                                   | Blob Storage + CDN                        |
| Archivo adjunto (p. ej., carné de vacunas en PDF) | 100 KB–2 MB                                                                             | 10 MB                                   | Blob Storage                              |
| Página web (HTML, CSS y JS)                       | 13,3 KB sin comprimir                                                                   | —                                       | Imagen petsocial-web                      |

El laboratorio prueba publicaciones de texto, que es el contrato implementado en la PC4. En producción, el navegador subiría cada archivo directamente a Blob Storage con un enlace temporal y la API guardaría solo su URL.

## 2.3 Transporte de datos y comunicaciones

Para estimar el ancho de banda en hora pico se combinan los usuarios de la Tabla 1 con los tamaños de la Tabla 2.

**Tabla 3.** Ancho de banda estimado en hora pico

| Flujo                    | Supuesto                                                               | Ancho de banda |
|--------------------------|------------------------------------------------------------------------|----------------|
| Llamadas a la API (JSON) | 1 500 solicitudes/s × 2 KB                                             | 24 Mbps        |
| Carga de la página       | 5 sesiones nuevas/s × 13,3 KB                                          | 0,5 Mbps       |
| Fotos del feed           | Cada usuario concurrente ve una foto de 300 KB cada 10 s (300 fotos/s) | 720 Mbps       |
| Video                    | 10 % de los concurrentes (300) reproduce video a 1,5 Mbps              | 450 Mbps       |
| Notas de voz             | 5 % de los concurrentes (150) escucha audio a 128 kbps                 | 19,2 Mbps      |
| Total multimedia         | Fotos + video + voz                                                    | 1,19 Gbps      |

La página y la API necesitan unos 25 Mbps, mientras que el contenido multimedia se acerca a 1,2 Gbps, cerca del 98 % del total. Ese volumen debe salir de una CDN conectada a Blob Storage y no de las VMs. Así, la capa de presentación puede dimensionarse por conexiones y no por ancho de banda.

Proveedor de red. Microsoft Azure provee la red virtual, las IP públicas y los grupos de seguridad de red (NSG). En producción se añadiría Azure Front Door o Azure CDN. Los usuarios llegan desde el proveedor de Internet de su hogar o desde su operador móvil. Con 1 Mbps estable, una sesión de texto y fotos funciona; el video necesita cerca de 2 Mbps.

Voz y datos. Esta fase no incluye llamadas en tiempo real. La voz viaja como nota de audio, es decir, como un archivo más. Si en el futuro se agregan llamadas, WebRTC con el códec Opus consumiría entre 30 y 100 kbps por participante y requeriría conexiones persistentes para la señalización.

Protocolos. El acceso cliente configurado utiliza HTTP en el puerto 80; en producción se requiere HTTPS. Nginx llama a la API por HTTP en la red Docker petsocial-tb2, usando petsocial-pc4-api:3000. La API se comunica con MongoDB por TCP 27017 en petsocial-db_default. La comprobación inicial utiliza 127.0.0.1:8080 en la VM.

# 3 Objetivo del trabajo

Objetivo general. Completar la arquitectura de tres capas de PetShop Social con una capa de presentación en contenedores. Esta capa debe permitir que un usuario cree, consulte, edite y elimine publicaciones desde su navegador a través de la API REST de la PC4, sin acceso directo a la API ni a MongoDB desde Internet.

Objetivos específicos.

- Reutilizar Docker en la VM PC3-DATOS y ejecutar petsocial-web con Nginx para alojar la página.
- Adaptar la página HTML, CSS y JavaScript para consumir la API REST existente a través del proxy de Nginx y una red Docker compartida.
- Seleccionar el software, el sistema operativo y el hardware de cada capa mediante matrices de cinco opciones con sustento técnico y económico.
- Evidenciar desde una computadora cliente el ciclo completo de una publicación y confirmar cada cambio en MongoDB.
- Comparar la solución en contenedores con la de máquinas virtuales del Trabajo Parcial y elaborar el diagrama de arquitectura final.

Criterio de aceptación. La página, abierta desde una computadora fuera de Azure, indica que la API está conectada. Crear, leer, editar y eliminar devuelven 201, 200, 200 y 204, y una lectura posterior devuelve 404. En cada paso, la consulta en MongoDB coincide con lo que muestra la página.

# 4 Impacto en el negocio

La red social incorpora una interfaz de navegador. La web quedó desplegada y la integración se verificó desde Chrome en la computadora cliente, usando HTTP 80 y la IP pública de PC3-DATOS.

El navegador utiliza Nginx como único origen de la aplicación. La API conserva su mapeo administrativo 127.0.0.1:18084 y Nginx la alcanza por una red Docker. MongoDB conserva la configuración previa de la PC3: puerto 27017 publicado en la VM y una regla NSG limitada a una IP administrativa; no debe describirse como un puerto sin publicar.

La interfaz cambia sin detener la tienda. Una nueva versión de la página se publica reconstruyendo la imagen petsocial-web, sin tocar la API, los datos ni el flujo de compra en MySQL. Si la versión falla, se vuelve a la etiqueta anterior de la imagen.

El laboratorio reutiliza PC3-DATOS y no añade otra VM, disco ni dirección IP. La presentación no agrega un cargo fijo de infraestructura, aunque comparte los recursos y el consumo de la VM existente. Los importes de la sección 5.4 son estimaciones académicas heredadas; no corresponden a una factura verificada de esta cuenta.

Indicadores. Para medir el efecto en el negocio se propone seguir a los clientes que publican al menos una vez en 30 días y las compras iniciadas desde una publicación. Para medir el servicio, el tiempo de carga de la página, el porcentaje de respuestas 5xx registradas por Nginx y la latencia del percentil 95 de /api/v1/posts.

# 5 Arquitectura de la solución: análisis técnico-económico (por capas)

La solución mantiene tres capas lógicas en tres contenedores sobre una sola VM de Azure: petsocial-web para presentación, petsocial-pc4-api para aplicación y mongo-petsocial para datos. Todos se alojan en PC3-DATOS, con Ubuntu Server 24.04 LTS y tamaño Standard_B2as_v2. Esta adaptación reutiliza la infraestructura disponible. La Figura 1 muestra la separación lógica; para producción se propone separar los dominios de falla.

## 5.1 Resumen de la arquitectura por capas

**Tabla 4.** Componentes de la solución por capa

| Capa                        | Hardware                                                                   | Sistema operativo                       | Software                                                                         |
|-----------------------------|----------------------------------------------------------------------------|-----------------------------------------|----------------------------------------------------------------------------------|
| Presentación (cliente)      | PC, laptop o smartphone del usuario                                        | Windows 11, macOS, Linux, Android o iOS | Navegador web que ejecuta la página (HTML5, CSS3 y JavaScript con Fetch API)     |
| Presentación (servidor web) | VM PC3-DATOS: Azure B2as v2, 2 vCPU y 8 GiB, compartida por las tres capas | Ubuntu Server 24.04 LTS                 | Docker Engine y Compose; contenedor petsocial-web con Nginx 1.27 (alpine)        |
| Aplicación                  | VM PC3-DATOS: Azure B2as v2, 2 vCPU y 8 GiB, compartida                    | Ubuntu Server 24.04 LTS                 | Contenedor petsocial-pc4-api: Node.js y Express con el driver oficial de MongoDB |
| Datos                       | VM PC3-DATOS: disco de 64 GiB                                              | Ubuntu Server 24.04 LTS                 | Contenedor mongo-petsocial: MongoDB 8.0, base petsocial, colección posts         |

Nota: el software de la API (Node.js y Express) y el de datos (MongoDB) se justificaron con matrices de cinco opciones en la PC4 y la PC3. Las matrices de este informe se centran en la capa nueva.

**Figura 1.** Diagrama de arquitectura de la solución final: hardware, sistema operativo y software en las tres capas

<img src="images/image3.png" width="666" />

Nota: elaboración propia del despliegue adaptado. Las tres capas lógicas se separan mediante contenedores y redes Docker dentro de PC3-DATOS. HTTP 80 está habilitado solo para la IP del equipo. La integración Nginx/API/MongoDB se comprobó en el puerto 80 del anfitrión.

## 5.2 Software de la capa de presentación

El servidor web sirve archivos estáticos, reenvía /api al contenedor de aplicación, limita peticiones y añade cabeceras de seguridad. Se comparan cinco opciones de software. Nginx se despliega en la VM existente; una VM dedicada se mantiene como alternativa de dimensionamiento.

**Tabla 5.** Matriz comparativa de servidores web para la capa de presentación

<table>
<thead>
<tr>
<th>Alternativa</th>
<th>Análisis técnico</th>
<th>Análisis económico</th>
</tr>
</thead>
<tbody>
<tr>
<td>Nginx 1.27 (alpine)<br />
Elegido</td>
<td>Modelo por eventos: un proceso atiende miles de conexiones. Combina archivos estáticos y proxy inverso [3]. Incluye limit_req para limitar peticiones [4]. La imagen oficial genera la configuración desde plantillas con variables de entorno [2].</td>
<td>Sin licencia de software. El bajo consumo favorece reutilizar la VM existente; una B1s se considera únicamente como alternativa dedicada. El equipo ya trabajó con Nginx en la PC2.</td>
</tr>
<tr>
<td>Apache HTTP Server 2.4</td>
<td>Maduro, con mod_proxy y MPM event. Sus módulos y .htaccess no aportan nada a una página estática y la configuración es más extensa.</td>
<td>Sin licencia. Con prefork, cada conexión consume más memoria que en Nginx, lo que acerca la VM al límite de 1 GiB.</td>
</tr>
<tr>
<td>Caddy 2</td>
<td>Configuración breve, proxy inverso integrado y HTTPS automático. El HTTPS automático necesita un dominio y el laboratorio solo tiene una IP pública.</td>
<td>Sin licencia. Sería atractivo en producción con dominio, pero el equipo tendría que aprender otra herramienta.</td>
</tr>
<tr>
<td>Lighttpd 1.4</td>
<td>Muy liviano. Su módulo de proxy y sus controles de limitación son más básicos, y no cuenta con imagen oficial en Docker Hub.</td>
<td>Sin licencia. El ahorro de memoria frente a Nginx es marginal y mantener una imagen propia agrega trabajo.</td>
</tr>
<tr>
<td>Node.js + Express (express.static y proxy)</td>
<td>Usa el mismo lenguaje que la API. Agrega un runtime completo y dependencias npm para una tarea estática, con más superficie de ataque.</td>
<td>Sin licencia, pero consume más memoria: probablemente obligaría a pasar a B1ms (USD 15,11 frente a 7,59 al mes).</td>
</tr>
</tbody>
</table>

Para comparar las cinco opciones con un mismo criterio se asignó un puntaje de 1 a 5 en cuatro dimensiones. Rendimiento pesa más porque el servidor atiende todas las conexiones del pico; costo total incluye la VM que cada opción obliga a contratar.

**Tabla 6.** Puntaje ponderado de los servidores web (1 = deficiente, 5 = excelente)

| Criterio (peso)                           | Nginx | Apache | Caddy | Lighttpd | Node.js + Express |
|-------------------------------------------|-------|--------|-------|----------|-------------------|
| Rendimiento (30 %)                        | 5     | 4      | 4     | 4        | 3                 |
| Costo total (25 %)                        | 5     | 4      | 4     | 5        | 3                 |
| Seguridad (20 %)                          | 4     | 4      | 5     | 3        | 3                 |
| Operación y experiencia del equipo (25 %) | 5     | 3      | 3     | 2        | 4                 |
| Puntaje ponderado                         | 4,80  | 3,75   | 3,95  | 3,55     | 3,25              |

La matriz de valoración asigna 4,80 a Nginx y 3,95 a Caddy según los criterios y pesos definidos por el equipo. Son valoraciones de diseño, no resultados de una prueba comparativa de rendimiento. Para el laboratorio se conserva Nginx y se reutiliza PC3-DATOS; Caddy puede evaluarse cuando exista un dominio y se requiera HTTPS automático.

La página en sí se escribió en HTML, CSS y JavaScript sin frameworks. Con cuatro operaciones y un registro de peticiones, un framework como React añadiría un paso de compilación sin beneficio para este alcance.

## 5.3 Sistema operativo del servidor web

El sistema operativo debe ejecutar Docker de forma estable y recibir parches. Se comparan cinco opciones como análisis de selección; el despliegue real reutiliza Ubuntu Server 24.04 LTS en PC3-DATOS, con 8 GiB de RAM.

**Tabla 7.** Matriz comparativa de sistemas operativos para el anfitrión Docker

<table>
<thead>
<tr>
<th>Sistema</th>
<th>Análisis técnico</th>
<th>Análisis económico</th>
</tr>
</thead>
<tbody>
<tr>
<td>Ubuntu Server 24.04 LTS<br />
Elegido</td>
<td>Docker publica paquetes oficiales para esta versión [1]. Es el mismo SO de PC3-DATOS, con AppArmor activo y soporte estándar de cinco años. Sin entorno gráfico, deja la mayor parte de la RAM para los contenedores.</td>
<td>Imagen de Azure sin recargo de licencia de Ubuntu. Reutilizar la VM evita mantener un segundo sistema operativo para el laboratorio.</td>
</tr>
<tr>
<td>Debian 13</td>
<td>Base liviana y estable para contenedores, con soporte oficial de Docker. Sus paquetes cambian con menos frecuencia, y el equipo tendría que validar repositorios y procedimientos distintos.</td>
<td>Sin licencia. Ahorra poco frente a Ubuntu y duplica la documentación de operación.</td>
</tr>
<tr>
<td>Rocky Linux 9</td>
<td>SELinux en modo estricto aísla mejor los procesos. Usa dnf y Podman por defecto, por lo que Docker se instala desde el repositorio de CentOS.</td>
<td>Imagen comunitaria sin licencia. Conviene si el equipo ya administra la familia RHEL, que no es el caso.</td>
</tr>
<tr>
<td>Flatcar Container Linux</td>
<td>SO inmutable pensado solo para contenedores, con Docker incluido y actualizaciones atómicas. Se configura con Ignition, no con comandos interactivos.</td>
<td>Sin licencia. Obligaría a rehacer el aprovisionamiento de las VMs, un costo de tiempo que el laboratorio no justifica.</td>
</tr>
<tr>
<td>Windows Server 2022</td>
<td>No ejecuta de forma nativa la imagen Linux de Nginx y su versión con escritorio pide al menos 2 GB de RAM [10], el doble de la B1s.</td>
<td>La licencia se cobra en el precio por hora. En la PC3, Windows elevaba el costo de la B2as_v2 de USD 65,11 a 81,32 al mes.</td>
</tr>
</tbody>
</table>

**Tabla 8.** Puntaje ponderado de los sistemas operativos (1 = deficiente, 5 = excelente)

| Criterio (peso)                           | Ubuntu 24.04 | Debian 13 | Rocky 9 | Flatcar | Windows 2022 |
|-------------------------------------------|--------------|-----------|---------|---------|--------------|
| Rendimiento (30 %)                        | 4            | 4         | 4       | 4       | 2            |
| Costo total (25 %)                        | 5            | 5         | 5       | 5       | 1            |
| Seguridad (20 %)                          | 4            | 4         | 5       | 5       | 4            |
| Operación y experiencia del equipo (25 %) | 5            | 4         | 2       | 1       | 2            |
| Puntaje ponderado                         | 4,50         | 4,25      | 3,95    | 3,70    | 2,15         |

Ubuntu (4,50) y Debian (4,25) quedan cerca en rendimiento y costo. Ubuntu se elige porque iguala el entorno de PC3-DATOS, lo que reduce los errores de operación. Windows Server queda último (2,15): cuesta más y no ejecuta la imagen Linux de Nginx sin una capa adicional.

## 5.4 Hardware y presupuesto de las tres capas

La Tabla 9 distingue el laboratorio realmente desplegado de un escenario de producción. El laboratorio comparte una sola PC3-DATOS y no incorpora recursos de pago adicionales. Los valores monetarios provienen del borrador y de las estimaciones de la PC3/PC4 para otras regiones; se conservan para comparación académica y requieren cotización actual antes de contratar. No se verificó la facturación de esta suscripción.

**Tabla 9.** Dimensionamiento del hardware por capa

| Capa         | Laboratorio                                                                    | Producción (3 000 concurrentes)                                                                      | Justificación                                                                                                                                                                                                                                                          |
|--------------|--------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Presentación | Contenedor en PC3-DATOS: B2as_v2, 2 vCPU y 8 GiB compartidos; sin VM adicional | 2 × B2als_v2: 2 vCPU, 4 GiB, detrás de un balanceador                                                | La prueba funcional valida archivos estáticos y operaciones JSON. El dimensionamiento de producción es una hipótesis: conexiones de Nginx, memoria, CPU y latencia deben comprobarse con una prueba de carga antes de afirmar que soporta 3 000 usuarios concurrentes. |
| Aplicación   | Contenedor en PC3-DATOS (B2as_v2: 2 vCPU, 8 GiB, compartida)                   | 2 × B4as_v2: 4 vCPU, 16 GiB, detrás de un balanceador (PC4)                                          | 1 500 solicitudes/s se reparten en unas 750 por nodo. El trabajo está dominado por la espera de E/S hacia MongoDB. Falta una prueba de carga para confirmar el margen.                                                                                                 |
| Datos        | Contenedor en PC3-DATOS, disco de 64 GiB                                       | B2as_v2 dedicada; E2as_v5 (16 GiB) si los datos activos superan la caché; Blob Storage para archivos | Por defecto, WiredTiger reserva 50 % de (RAM − 1 GB) como caché: 3,5 GB con 8 GiB \[12\]. Como posts guarda solo metadatos de 1–2 KB, 64 GiB alcanzan para decenas de millones de publicaciones.                                                                       |

Como alternativa a la consolidación se comparan cinco tamaños de VM para dedicar un anfitrión a Nginx. Ninguna VM de esta tabla se creó para la presentación: el despliegue utiliza la PC3-DATOS existente.

**Tabla 10.** Alternativas de VM dedicada para presentación (no desplegadas)

<table>
<thead>
<tr>
<th>Tamaño</th>
<th>vCPU / RAM</th>
<th>USD/mes¹</th>
<th>Evaluación</th>
</tr>
</thead>
<tbody>
<tr>
<td>B1ls</td>
<td>1 / 0,5 GiB</td>
<td>3,80</td>
<td>La más barata, pero Ubuntu y Docker dejan poco margen; un apt upgrade o la construcción de la imagen pueden agotar la memoria.</td>
</tr>
<tr>
<td>B2ats_v2</td>
<td>2 / 1 GiB</td>
<td>6,86</td>
<td>Dos vCPU por menos dinero, pero con un rendimiento base bajo que depende de los créditos. Hay que verificar su disponibilidad en Chile Central y en la suscripción de estudiante.</td>
</tr>
<tr>
<td>B1s<br />
Alternativa dedicada</td>
<td>1 / 1 GiB</td>
<td>7,59</td>
<td>Opción considerada en el diseño original por su memoria y bajo consumo esperado. No se desplegó y no se verificó que las horas gratuitas o su disponibilidad apliquen a esta suscripción.</td>
</tr>
<tr>
<td>B1ms</td>
<td>1 / 2 GiB</td>
<td>15,11</td>
<td>Duplica la memoria para construir imágenes con holgura, pero también duplica el costo sin beneficio para servir archivos estáticos.</td>
</tr>
<tr>
<td>B2als_v2<br />
Elegido (producción)</td>
<td>2 / 4 GiB</td>
<td>27,45</td>
<td>Dos workers de Nginx y margen para caché y registros. Se usan dos nodos para no depender de uno solo.</td>
</tr>
</tbody>
</table>

¹ Solo cómputo durante 730 horas, Linux de pago por uso \[9\]. B2als_v2 usa el valor de la PC4. El disco y la IP se presupuestan aparte.

**Tabla 11.** Presupuesto mensual estimado por capa (USD)

<table>
<thead>
<tr>
<th>Capa</th>
<th>Laboratorio</th>
<th>Producción</th>
</tr>
</thead>
<tbody>
<tr>
<td>Presentación</td>
<td>0,00 adicional<br />
Comparte PC3-DATOS; no se añadió VM, disco ni IP</td>
<td>81,60<br />
2 × B2als_v2 54,90 + 2 discos 4,80 + balanceador 18,25 + IP 3,65</td>
</tr>
<tr>
<td>Aplicación</td>
<td>0,00 adicional<br />
Comparte PC3-DATOS</td>
<td>282,12<br />
2 × B4as_v2, discos, balanceador e IP (PC4)</td>
</tr>
<tr>
<td>Datos</td>
<td>68,76<br />
PC3-DATOS con disco e IP (PC3)</td>
<td>65,11<br />
B2as_v2 + disco de 64 GiB, sin IP pública (PC3)</td>
</tr>
<tr>
<td>Total mensual</td>
<td>68,76¹</td>
<td>428,83</td>
</tr>
</tbody>
</table>

¹ Estimación heredada de PC3 para la VM existente; no es una cotización vigente ni una factura de esta cuenta. El costo incremental fijo de desplegar la presentación es cero. El escenario de producción es orientativo y no incluye CDN, Blob Storage ni todas las transferencias.

La propuesta de producción concentra la mayor parte del presupuesto estimado en la aplicación, pero no fue desplegada ni sometida a pruebas de carga. En el laboratorio, la presentación comparte la VM existente: su costo incremental depende del consumo de recursos, no de una nueva VM B1s. Las cifras de producción deben actualizarse con región, tarifas, horas y volúmenes reales.

## 5.5 Integración y seguridad

El navegador utilizará la página y /api en el mismo origen. Nginx reenvía las llamadas a http://petsocial-pc4-api:3000 por petsocial-tb2; la API consulta MongoDB por petsocial-db_default. Las redes son puentes Docker dentro de PC3-DATOS. No existe una segunda VM de presentación ni tráfico entre dos VMs.

**Figura 2.** Redes Docker y acceso cliente restringido del laboratorio

<img src="images/image16.png" width="720" />

Nota: elaboración propia. petsocial-tb2 conecta Nginx con la API y petsocial-db_default une la API con MongoDB. HTTP 80 está limitado por el NSG a la IP del equipo. La API conserva su acceso administrativo por localhost.

### Recorrido de una publicación

1.  La dirección web configurada es http://57.156.68.173. La comprobación local utiliza http://127.0.0.1.
2.  GET /api/health pasa por Nginx a /health de la API y devuelve 200 tras comprobar MongoDB.
3.  POST /api/v1/posts se reenvía a petsocial-pc4-api:3000 por la red petsocial-tb2.
4.  La API valida text e inserta la publicación en petsocial.posts; devuelve 201 y el nuevo \_id.
5.  La web usa el \_id en GET, PATCH y DELETE; después de eliminar, la lectura debe devolver 404.

**Tabla 12.** Servicios de integración (middleware y APIs)

| Componente                             | Función                                                             | Configuración en la solución                                                                                                                       |
|----------------------------------------|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Nginx 1.27 como proxy inverso          | Une la capa de presentación con la de aplicación sin exponer la API | location /api/v1/ → http://petsocial-pc4-api:3000/api/v1/ y /api/health → /health \[3\]. API_UPSTREAM se define en .env; no contiene credenciales. |
| API REST petsocial-pc4-api (PC4)       | Contrato JSON entre la página y los datos                           | POST, GET, PATCH y DELETE sobre /api/v1/posts, y GET /health. Valida text y filtra por el autor de laboratorio.                                    |
| Driver oficial de MongoDB para Node.js | Conecta la API con la base de datos                                 | Pool de hasta 10 conexiones. La URI llega en la variable MONGODB_URI y no se guarda en la imagen.                                                  |
| Redes Docker                           | Comunican contenedores por nombre                                   | petsocial-tb2 conecta petsocial-web con petsocial-pc4-api. petsocial-db_default conserva la conexión entre la API y mongo-petsocial.               |
| Fetch API del navegador                | Invoca la API desde la página                                       | Envía y recibe JSON y registra en pantalla el método, la ruta, el código HTTP y el tiempo de cada llamada \[5\].                                   |

Usar Nginx como origen único evita configurar CORS para el flujo de la web y mantiene la dirección interna de la API fuera del código del navegador. Nginx también concentra los límites de peticiones y las cabeceras de seguridad.

**Tabla 13.** Herramientas y políticas de seguridad de la información

| Control                       | Herramienta                                                                             | Qué protege                                                                                                                                                                                                                |
|-------------------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Filtrado de red               | NSG de Azure \[11\]                                                                     | PC3-DATOS conserva SSH 22 y MongoDB 27017 limitados a la IP pública del equipo (/32). La API sigue en 127.0.0.1:18084. La regla Allow-HTTP-TB2-Equipo permite TCP 80 solo desde la IP pública de la computadora cliente del equipo; fue aplicada para la prueba del cliente. |
| Proxy de mismo origen         | Nginx proxy_pass                                                                        | El navegador nunca conoce la dirección de la API ni de MongoDB.                                                                                                                                                            |
| Limitación de peticiones      | Nginx limit_req \[4\]                                                                   | 20 solicitudes por segundo por IP hacia /api/v1/, con ráfaga de 40. El exceso recibe 503 antes de llegar a la API.                                                                                                         |
| Tamaño y formato de los datos | client_max_body_size 8k y validación de la API                                          | Un cuerpo de más de 8 KB recibe 413 en Nginx. La API acepta solo text, de 1 a 500 caracteres.                                                                                                                              |
| Cabeceras del navegador       | Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy \[6\] | Solo se ejecutan scripts y conexiones del propio origen, y la página no puede incrustarse en otro sitio. Además, app.js inserta el texto con textContent, nunca como HTML.                                                 |
| Gestión de secretos           | Variables de entorno                                                                    | Las credenciales de MongoDB están solo en el contenedor de la API. La imagen web solo recibe la URL interna de la API.                                                                                                     |
| Aislamiento                   | Contenedores y redes Docker en una VM compartida                                        | La red web/API se separa de la red API/MongoDB. Los contenedores comparten el kernel y los recursos de PC3-DATOS; no existe aislamiento entre máquinas virtuales ni tolerancia a la caída del anfitrión.                   |
| Pendiente para producción     | HTTPS y autenticación                                                                   | El laboratorio usa HTTP y un autor fijo. En producción se necesitan certificados TLS (Let's Encrypt o Azure Front Door) y sesiones por usuario que comprueben la propiedad de cada publicación.                            |

**Tabla 14.** Contrato entre la página y la API REST

| Acción en la página      | Solicitud                              | Respuesta esperada                                       |
|--------------------------|----------------------------------------|----------------------------------------------------------|
| Carga inicial            | GET /api/health → GET /health          | 200 e indicador «API y MongoDB conectados»               |
| Publicar                 | POST /api/v1/posts {"text": "…"}       | 201 y documento con el nuevo \_id                        |
| Recargar o buscar por ID | GET /api/v1/posts/{id}                 | 200 con el texto guardado; 400 si el ID está mal formado |
| Guardar cambios          | PATCH /api/v1/posts/{id} {"text": "…"} | 200 con el texto corregido; autor y fecha se conservan   |
| Eliminar                 | DELETE /api/v1/posts/{id} y luego GET  | 204 sin cuerpo y después 404                             |

## 5.6 Comparación: contenedores frente a máquinas virtuales

En el Trabajo Parcial (PC1, PC2 y TB1), cada capa de PetShop Online se desplegó en su propia máquina virtual de Azure y los servicios (MySQL, Nginx y Node.js) se instalaron directamente sobre el sistema operativo. En el Trabajo Final, cada servicio se empaqueta en una imagen Docker y las VMs actúan como anfitriones. La Tabla 15 compara ambos enfoques con los datos de este proyecto.

**Tabla 15.** Comparación técnica: tres VMs dedicadas frente a contenedores en una VM

| Criterio                  | Máquinas virtuales (Trabajo Parcial)                            | Contenedores (Trabajo Final)                                                                                                                                           |
|---------------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unidad de despliegue      | Una VM por capa, con paquetes instalados a mano sobre el SO     | Una imagen por servicio: petsocial-web, petsocial-pc4-api y mongo-petsocial                                                                                            |
| Aislamiento               | Hipervisor: cada VM tiene su propio kernel                      | Espacios de nombres y cgroups del kernel del anfitrión; los contenedores de una VM comparten kernel \[13\]                                                             |
| Puesta en marcha          | Crear la VM, instalar y configurar paquetes: decenas de minutos | docker compose up -d --build: segundos una vez descargada la imagen base                                                                                               |
| Consumo de recursos       | Cada VM carga un SO completo con sus servicios                  | La medición real de petsocial-web fue de 3,191 MiB de memoria y 0,00 % de CPU en reposo (Figura 7); no representa carga máxima.                                        |
| Densidad y costo          | Tres VMs para tres capas                                        | Una VM existente para las tres capas. La presentación no añade otra VM, disco ni IP. Los importes comparativos son estimaciones académicas, no facturación verificada. |
| Reproducibilidad          | Depende de repetir los pasos manuales en cada VM                | Dockerfile y docker-compose.yml versionables: la misma imagen corre en cualquier host con Docker                                                                       |
| Actualización y reversión | apt upgrade sobre la VM o restaurar un snapshot                 | Construir una imagen con nueva etiqueta y, si falla, volver a la anterior                                                                                              |
| Escalabilidad             | Clonar la VM completa                                           | Réplicas del contenedor detrás de un balanceador o en un orquestador como AKS                                                                                          |
| Riesgos                   | Más costo y más sistemas operativos que mantener                | Si PC3-DATOS cae, las tres capas se detienen. Comparten kernel, CPU y memoria; se requieren límites, supervisión, copias de seguridad y mantenimiento de imágenes.     |

El despliegue combina una VM como anfitrión y contenedores para separar y empaquetar los servicios. La consolidación reduce recursos de infraestructura, pero la VM es un punto único de falla para las tres capas. En producción deben separarse dominios de falla y validarse las metas de capacidad mediante pruebas.

# 6 Evidencias de servicios configurados

Las Figuras 3 a 15 contienen capturas reales del portal de Azure, de comandos ejecutados en PC3-DATOS y de Chrome en la computadora cliente el 29 de noviembre de 2026. Las Figuras 10 a 15 documentan la carga de la web, creación, edición y eliminación, junto con consultas independientes a MongoDB. HTTP 80 está habilitado solo para la IP del equipo.

**Tabla 16.** Secuencia de prueba de extremo a extremo

| Paso | Acción                                                  | Resultado esperado                       | Figura |
|------|---------------------------------------------------------|------------------------------------------|--------|
| 1    | Abrir la página desde la computadora cliente            | Página cargada; /api/health devuelve 200 | 10     |
| 2    | Crear «TB2: Luna pasea por el parque» a través de Nginx | POST 201 con \_id                        | 11     |
| 3    | Editar a «TB2: Luna pasea por el parque Kennedy»        | PATCH 200                                | 12     |
| 4    | Buscar el \_id en MongoDB                               | Documento con el texto corregido         | 13     |
| 5    | Eliminar la publicación                                 | DELETE 204 y GET posterior 404           | 14     |
| 6    | Contar el \_id en MongoDB                               | 0 documentos                             | 15     |

## 6.1 Capa de presentación en Docker

**Figura 3.** Máquina virtual PC3-DATOS en Azure

<p align="center"><img src="images/image10.jpg" width="551" /></p>

Se reutilizó la VM existente para las tres capas. No se creó TB2-PRESENTACION.

**Figura 4.** Reglas de entrada del NSG PC3-DATOSNSG

<p align="center"><img src="images/image15.jpg" width="551" /></p>

La API no tiene un puerto de acceso externo en este flujo. MongoDB conserva su regla administrativa previa limitada por IP.

**Figura 5.** Docker disponible en PC3-DATOS

<p align="center"><img src="images/image7.jpg" width="550" /></p>

Se reutilizó la instalación existente; no se atribuye una reinstalación ni un origen de paquetes que no se verificó.

**Figura 6.** Construcción y ejecución de petsocial-web

<p align="center"><img src="images/image11.jpg" width="551" /></p>

La imagen se construyó desde nginx:1.27-alpine. Después de la comprobación inicial en localhost:8080, se publicó el puerto 80 de la VM, protegido por la regla NSG limitada al equipo.

**Figura 7.** Recursos observados en reposo

<p align="center"><img src="images/image14.jpg" width="550" /></p>

Estas mediciones corresponden a reposo y a una prueba funcional de un cliente. No demuestran capacidad para 3 000 usuarios concurrentes.

## 6.2 Integración con la API y la base de datos

**Figura 8.** API y redes Docker conservadas

<p align="center"><img src="images/image5.jpg" width="551" /></p>

La comunicación de las tres capas ocurre dentro de la misma VM mediante dos redes Docker.

**Figura 9.** Conexión Nginx → API → MongoDB

<p align="center"><img src="images/image12.jpg" width="551" /></p>

La prueba confirma la integración local con la API y su base de datos. nginx -t también informó que la sintaxis de la configuración era correcta.

## 6.3 Ejecución desde una computadora cliente

**Figura 10.** Aplicación cargada desde Chrome en la computadora cliente

<p align="center"><img src="images/image9.jpg" width="479" /></p>

La página http://57.156.68.173 cargó en Chrome y mostró «API y MongoDB conectados». El registro de peticiones confirmó GET /api/health con HTTP 200. Se verificó el acceso desde una computadora fuera de la VM.

**Figura 11.** Creación desde Chrome a través de Nginx

<p align="center"><img src="images/image2.jpg" width="551" /></p>

La acción Publicar devolvió HTTP 201 y el \_id 6b0c4341ed74e3252e92bc6e. Fecha createdAt confirmada en MongoDB: 2026-11-29T15:22:41.312Z (10:22:41, hora de Lima).

**Figura 12.** Edición desde Chrome con HTTP 200

<p align="center"><img src="images/image1.jpg" width="551" /></p>

Se editó la publicación a «TB2: Luna pasea por el parque Kennedy». Chrome registró PATCH /api/v1/posts/6b0c4341ed74e3252e92bc6e con HTTP 200 y mostró el texto actualizado.

**Figura 13.** Consulta independiente a MongoDB

<p align="center"><img src="images/image13.jpg" width="551" /></p>

Una conexión separada a petsocial.posts encontró el \_id 6b0c4341ed74e3252e92bc6e, count: 1 y el texto editado. La comprobación consultó MongoDB directamente, sin reutilizar la respuesta del endpoint.

**Figura 14.** Eliminación y lectura posterior

<p align="center"><img src="images/image8.jpg" width="551" /></p>

Al eliminar la publicación 6b0c4341ed74e3252e92bc6e desde Chrome, la web registró DELETE 204 y GET posterior 404. El mensaje de confirmación y ambos códigos aparecen en la captura.

**Figura 15.** Ausencia confirmada en MongoDB

<p align="center"><img src="images/image4.jpg" width="551" /></p>

La consulta independiente del mismo \_id devolvió count: 0 y document: null. El ciclo funcional desde Chrome terminó correctamente y la publicación de esta prueba ya no existe en la colección.

# 7 Conclusiones

La capa de presentación quedó desplegada y conectada con la API y MongoDB dentro de PC3-DATOS. La demostración desde Chrome en una computadora cliente verificó carga de la web, creación 201, edición 200 y eliminación 204 con GET posterior 404. Consultas independientes a MongoDB confirmaron el texto editado y luego count: 0. Se cumplió el criterio de aceptación funcional de extremo a extremo para un cliente.

Nginx proporciona un origen único para la web y la API, sin necesidad de CORS en ese flujo. La API conserva su puerto de administración en localhost. El laboratorio mantiene HTTP y un autor fijo; antes de usarlo con datos reales requiere HTTPS y autenticación por usuario. MongoDB conserva un acceso administrativo limitado por IP, documentado de forma explícita.

Las matrices de valoración favorecen Nginx (4,80) y Ubuntu Server 24.04 LTS (4,50) según los criterios del equipo. El despliegue real utiliza la B2as_v2 existente y la presentación consume unos 3,2 MiB en reposo. Los presupuestos de producción son hipótesis académicas que requieren tarifas y pruebas de capacidad actuales.

Frente a tres VMs dedicadas, el laboratorio consolida las tres capas en una VM y conserva su separación lógica mediante contenedores. Esto evita una VM adicional, pero concentra todos los servicios en un punto único de falla. El diseño de producción debe separar dominios de falla, limitar recursos y verificar la capacidad bajo carga.

Por último, el multimedia representa cerca del 98 % del tráfico estimado. Antes de agregar VMs, la plataforma debe llevar fotos, audio y video a Blob Storage y a una CDN.

# 8 Anexos

### A. Archivos de la capa de presentación

La imagen petsocial-web se construye con los archivos del ZIP suministrado y la adaptación de Compose para PC3-DATOS. El despliegue reside en `/opt/petsocial-web-tb2`. `site/` contiene `index.html`, `styles.css` y `app.js`.

```
petsocial-web/
├── Dockerfile
├── docker-compose.yml
├── .env                         # API_UPSTREAM=http://petsocial-pc4-api:3000
├── nginx/default.conf.template
└── site/ (index.html, styles.css, app.js)
```

**Dockerfile**

```dockerfile
FROM nginx:1.27-alpine
COPY nginx/default.conf.template /etc/nginx/templates/default.conf.template
COPY site/ /usr/share/nginx/html/
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://127.0.0.1/ >/dev/null || exit 1
```

**docker-compose.yml**

```yaml
services:
  web:
    build: .
    image: petsocial-web:1.0
    container_name: petsocial-web
    ports:
      - "${WEB_BIND:-127.0.0.1:8080}:80"
    environment:
      API_UPSTREAM: ${API_UPSTREAM:?Define API_UPSTREAM en el archivo .env}
    restart: unless-stopped
    networks: [tb2]

networks:
  tb2:
    external: true
    name: petsocial-tb2
```

**nginx/default.conf.template** (extracto)

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=20r/s;

server {
    listen 80;
    server_tokens off;
    root /usr/share/nginx/html;

    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none'" always;

    location / { try_files $uri $uri/ /index.html; }

    location /api/v1/ {
        limit_req zone=api burst=40 nodelay;
        client_max_body_size 8k;
        proxy_pass ${API_UPSTREAM}/api/v1/;
    }

    location = /api/health { proxy_pass ${API_UPSTREAM}/health; }
}
```

### B. Comandos de despliegue y verificación

En PC3-DATOS se conservó la API de la PC4 y se añadió una red para la presentación. Estos comandos describen el despliegue ejecutado; no deben volver a ejecutarse si la red ya existe.

```bash
docker network create petsocial-tb2
docker network connect --alias petsocial-pc4-api petsocial-tb2 petsocial-pc4-api
docker port petsocial-pc4-api 3000/tcp        # 127.0.0.1:18084
```

Docker y Compose ya estaban instalados. La web se construyó y arrancó desde `/opt/petsocial-web-tb2`.

```bash
cd /opt/petsocial-web-tb2
# En .env: API_UPSTREAM=http://petsocial-pc4-api:3000 y WEB_BIND=80
docker compose up -d --build
curl -i http://127.0.0.1/api/health
docker exec petsocial-web nginx -t
```

Se aplicó la regla HTTP 80 limitada al equipo y se configuró `WEB_BIND=80`. La secuencia de la Tabla 16 se completó desde Chrome en la IP pública de PC3-DATOS y se verificó mediante consultas independientes a MongoDB.

# 9 Referencias

\[1\]        Docker, "Install Docker Engine on Ubuntu", Docker Docs. \[En línea\]. Disponible en: https://docs.docker.com/engine/install/ubuntu/

\[2\]        Docker, "nginx – Docker Official Image", Docker Hub. \[En línea\]. Disponible en: https://hub.docker.com/\_/nginx

\[3\]        NGINX, "Module ngx_http_proxy_module", nginx documentation. \[En línea\]. Disponible en: https://nginx.org/en/docs/http/ngx_http_proxy_module.html

\[4\]        NGINX, "Module ngx_http_limit_req_module", nginx documentation. \[En línea\]. Disponible en: https://nginx.org/en/docs/http/ngx_http_limit_req_module.html

\[5\]        MDN Web Docs, "Using the Fetch API", Mozilla. \[En línea\]. Disponible en: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch

\[6\]        MDN Web Docs, "Content Security Policy (CSP)", Mozilla. \[En línea\]. Disponible en: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP

\[7\]        Microsoft, "B-series burstable virtual machine sizes", Microsoft Learn. \[En línea\]. Disponible en: https://learn.microsoft.com/en-us/azure/virtual-machines/sizes-b-series-burstable

\[8\]        Microsoft, "Basv2 sizes series", Microsoft Learn. \[En línea\]. Disponible en: https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/basv2-series

\[9\]        Microsoft, "Linux Virtual Machines Pricing", Microsoft Azure. \[En línea\]. Disponible en: https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/

\[10\]        Microsoft, "Hardware requirements for Windows Server", Microsoft Learn. \[En línea\]. Disponible en: https://learn.microsoft.com/en-us/windows-server/get-started/hardware-requirements

\[11\]        Microsoft, "Azure network security groups overview", Microsoft Learn. \[En línea\]. Disponible en: https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview

\[12\]        MongoDB, "WiredTiger Storage Engine", MongoDB Manual. \[En línea\]. Disponible en: https://www.mongodb.com/docs/manual/core/wiredtiger/

\[13\]        Docker, "What is a container?", Docker Docs. \[En línea\]. Disponible en: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/
