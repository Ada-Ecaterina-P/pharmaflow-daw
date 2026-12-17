<div class="portada">

<span class="badge">PROYECTO INTERMODULAR · 2º DAW</span>

<h1 class="titulo-portada">PHARMAFLOW</h1>

<p class="subtitulo-portada">Sistema Web Integral de Gestión de Stock, Fidelización de Clientes (CRM), Integración CIMA y Asistencia IA para Oficina de Farmacia</p>

<hr class="separador-portada">

| Ficha del Proyecto | Detalle |
| :--- | :--- |
| **Centro Educativo** | CESUR – Formación Profesional |
| **Ciclo Formativo** | Grado Superior en Desarrollo de Aplicaciones Web (DAW) |
| **Alumna** | Andrada Ecaterina Petrovici |
| **Tutor del Proyecto** | Gonzalo Pérez Crespo |
| **Documento** | Segunda Entrega — Análisis, Viabilidad y Diseño del Proyecto |
| **Fecha** | Diciembre 2026 |

</div>

<div class="salto-pagina"></div>

<div class="indice-caja">

## Índice de Contenidos

- [Índice de Contenidos](#índice-de-contenidos)
- [1. Resumen o Introducción](#1-resumen-o-introducción)
  - [1.1. Presentación del proyecto y finalidad](#11-presentación-del-proyecto-y-finalidad)
  - [1.2. Justificación de la elección del tema](#12-justificación-de-la-elección-del-tema)
  - [1.3. Descripción general del sistema](#13-descripción-general-del-sistema)
- [2. Planteamiento del Problema o Necesidad](#2-planteamiento-del-problema-o-necesidad)
  - [2.1. Situación o contexto actual](#21-situación-o-contexto-actual)
  - [2.2. Problema o necesidad detectada](#22-problema-o-necesidad-detectada)
  - [2.3. Público objetivo o usuarios finales](#23-público-objetivo-o-usuarios-finales)
- [3. Objetivos del Proyecto](#3-objetivos-del-proyecto)
  - [3.1. Objetivo general](#31-objetivo-general)
  - [3.2. Objetivos específicos](#32-objetivos-específicos)
- [4. Análisis Previo y Estudio de Viabilidad](#4-análisis-previo-y-estudio-de-viabilidad)
  - [4.1. Requisitos Funcionales y No Funcionales](#41-requisitos-funcionales-y-no-funcionales)
    - [4.1.1. Requisitos Funcionales — Núcleo Prioritario (MVP)](#411-requisitos-funcionales--núcleo-prioritario-mvp)
    - [4.1.2. Requisitos Funcionales — Ampliación Opcional (Fase 2)](#412-requisitos-funcionales--ampliación-opcional-fase-2)
    - [4.1.3. Requisitos No Funcionales (RNF)](#413-requisitos-no-funcionales-rnf)
  - [4.2. Tecnologías, lenguajes y herramientas seleccionadas](#42-tecnologías-lenguajes-y-herramientas-seleccionadas)
  - [4.3. Justificación de las decisiones técnicas adoptadas](#43-justificación-de-las-decisiones-técnicas-adoptadas)
  - [4.4. Estudio de viabilidad técnica, económica y temporal](#44-estudio-de-viabilidad-técnica-económica-y-temporal)
- [5. Diseño de la Aplicación](#5-diseño-de-la-aplicación)
  - [5.1. Arquitectura del sistema: capas, módulos y patrones de diseño](#51-arquitectura-del-sistema-capas-módulos-y-patrones-de-diseño)
  - [5.2. Modelo de Datos y Diagrama Entidad-Relación (ERD)](#52-modelo-de-datos-y-diagrama-entidad-relación-erd)
  - [5.3. Diagramas UML](#53-diagramas-uml)
    - [5.3.1. Diagrama de Casos de Uso](#531-diagrama-de-casos-de-uso)

</div>

<div class="salto-pagina"></div>

## 1. Resumen o Introducción

### 1.1. Presentación del proyecto y finalidad

**PharmaFlow** es una plataforma web SaaS (*Software as a Service*) integral, diseñada específicamente para optimizar la gestión operativa, comercial, clínica y de inventario en una oficina de farmacia comunitaria.

A diferencia de los programas de gestión (ERP) tradicionales de escritorio —instalados en servidores locales cerrados y con interfaces obsoletas—, PharmaFlow se plantea como una solución web moderna, accesible y escalable. Su finalidad principal es centralizar en un único entorno la administración de existencias con trazabilidad por lotes y caducidades, la fidelización personalizada de pacientes/clientes, el control de compras y albaranes por roles de empleado y la consulta oficial de medicamentos en tiempo real.

### 1.2. Justificación de la elección del tema

La elección de desarrollar un sistema integral para oficinas de farmacia responde a una doble motivación, tanto profesional como académica:

* **Necesidad real de modernización en el sector farmacéutico:** Las farmacias de barrio gestionan diariamente un volumen elevado de referencias sanitarias críticas, recetas pendientes y clientes habituales que requieren una atención ágil y personalizada. Sin embargo, muchas siguen dependiendo de herramientas heredadas poco intuitivas, registros manuales para encargos o "fianzas" y consultas lentas de prospectos extensos en PDF.
* **Integración completa de las competencias de 2º DAW:** Desde el punto de vista técnico, PharmaFlow reúne de forma natural todos los pilares del ciclo de *Desarrollo de Aplicaciones Web*: diseño de una interfaz SPA rápida y accesible (*Frontend*), desarrollo de una API REST desacoplada con autenticación y autorización granular por roles (*Backend*), modelado transaccional estricto en base de datos relacional (*Persistencia*), consumo de APIs externas oficiales (AEMPS CIMA) junto con asistencia mediante Inteligencia Artificial, y contenerización con Docker para su despliegue.

### 1.3. Descripción general del sistema

PharmaFlow se estructura en cinco módulos funcionales interconectados que cubren todo el flujo de trabajo diario de la farmacia:

1. **Gestión de Usuarios, Control de Accesos (RBAC) y Auditoría RGPD:** Autenticación obligatoria mediante *tokens* JWT con permisos granulares para tres perfiles diferenciados (*Titular/Manager*, *Farmacéutico/Técnico en Mostrador* y *Personal de Almacén/Logística*), junto con un registro de auditoría inmutable para garantizar la trazabilidad de datos de salud conforme al RGPD.
2. **Módulo CRM y Fidelización Avanzada:** Ficha completa del paciente/cliente con histórico de compras, saldo acumulado y control de deudas o ventas pendientes de cobro (*fianzas*). Incluye un motor de reglas de descuento automatizado según segmento (ej. 10 % de bienvenida, 10 % para mayores de 65 años, 5 % en puericultura para familias) y un módulo de notificaciones automáticas vía **WhatsApp** (*WhatsApp Cloud API / Webhook*).
3. **Gestión de Inventario, Lotes y Recepción de Pedidos:** Control de existencias por Código Nacional (CN), número de lote y fecha de caducidad bajo criterio FEFO (*First Expired, First Out*), con alertas dinámicas por caducidad próxima (< 3 meses) y stock bajo mínimos, además de recepción de albaranes de cooperativas.
4. **Integración con la API CIMA (AEMPS) y Asistencia Clínica con IA:** Conexión directa con la base de datos oficial de la Agencia Española de Medicamentos y Productos Sanitarios para consultar fichas técnicas, prospectos en PDF y estado de desabastecimiento, complementada con un asistente inteligente que resume puntos clave de posología y advertencias para agilizar la explicación al paciente en mostrador.
5. **Punto de Venta (POS Web) y Dashboard Analítico:** Interfaz ágil de caja registradora web con aplicación automática de descuentos según el cliente seleccionado, y un panel de dirección con gráficos de facturación diaria, productos más vendidos y balance global de deudas.

En el siguiente esquema se representa la visión general del sistema, diferenciando los tres perfiles de acceso, el núcleo prioritario de la aplicación (MVP), los módulos de ampliación opcional y las conexiones externas:

<div class="diagrama-caja">

![Arquitectura general de PharmaFlow](../diagramas/arquitectura_general.drawio.png)

</div>

## 2. Planteamiento del Problema o Necesidad

### 2.1. Situación o contexto actual

En España existen más de 22.000 oficinas de farmacia comunitarias que actúan como el primer punto de acceso sanitario para la población. A pesar de la importancia crítica de su labor asistencial y comercial, una gran parte de estas farmacias —especialmente las de barrio o tamaño pequeño y mediano— siguen operando con programas de gestión (ERP) tradicionales instalados localmente en equipos de escritorio, diseñados hace más de dos décadas.

Estos sistemas heredados presentan interfaces poco intuitivas, una curva de aprendizaje elevada para nuevo personal y una fuerte dependencia de la infraestructura física del local. Además, es habitual que tareas cotidianas como el seguimiento de encargos de pacientes, el control de entregas a cuenta o "fianzas" por recetas pendientes, y las campañas de fidelización sigan gestionándose de manera fragmentada mediante hojas de cálculo externas, mensajería informal o anotaciones manuales en papel.

### 2.2. Problema o necesidad detectada

Tras analizar la operativa diaria de una oficina de farmacia, se identifican cinco carencias principales que motivan el desarrollo de **PharmaFlow**:

1. **Mermas económicas por falta de control preventivo de caducidades:** Cuando el inventario no prioriza la salida por fecha de caducidad (criterio FEFO, *First Expired, First Out*) ni genera alertas tempranas antes de que un lote alcance los últimos 3 meses de vida útil, los medicamentos caducados se convierten en pérdidas directas.
2. **Fidelización manual y pérdida de oportunidades comerciales:** Los programas clásicos carecen de un motor ágil de CRM que aplique automáticamente descuentos personalizados según el perfil del paciente (por ejemplo, mayores de 65 años o familias en etapa de puericultura), o que automatice recordatorios y avisos de llegada de encargos.
3. **Descontrol en saldos y "fianzas" de clientes:** La dispensación adelantada de medicación pendiente de receta o el registro de pagos parciales suele anotarse de forma informal, generando errores de caja y dificultad para auditar las deudas acumuladas.
4. **Lentitud en la consulta de información farmacológica en mostrador:** Ante dudas rápidas de un paciente sobre posología, contraindicaciones o desabastecimientos, el farmacéutico se ve obligado a abrir portales externos y navegar por prospectos en PDF de gran extensión, ralentizando la atención en horas punta.
5. **Falta de trazabilidad y separación de permisos (RGPD):** En muchos mostradores varios empleados comparten una misma sesión abierta, impidiendo auditar quién realizó una venta o consultó una ficha clínica, y exponiendo funciones críticas de caja o configuración a personal de almacén que no debería tener acceso.

### 2.3. Público objetivo o usuarios finales

**PharmaFlow** está orientado a oficinas de farmacia comunitarias independientes o pequeños grupos farmacéuticos que buscan modernizar su gestión mediante una herramienta web unificada. Dentro de la farmacia, el sistema distingue **tres perfiles de usuario interno** con permisos claramente delimitados:

* **Titular / Manager de Farmacia:** Responsable del negocio. Necesita visión global en tiempo real: métricas de facturación diaria, análisis de productos más vendidos, balance de deudas de clientes, configuración de políticas de descuento, gestión de empleados y auditoría completa de operaciones.
* **Farmacéutico / Técnico en Mostrador:** Usuario principal en la atención al público. Requiere un Punto de Venta (POS) ágil para dispensar, consultar en segundos la ficha oficial CIMA (y su resumen clínico asistido), gestionar fichas de clientes, aplicar promociones y registrar encargos o fianzas.
* **Personal de Almacén / Logística:** Encargado de la recepción de pedidos y albaranes de cooperativas farmacéuticas, control de entradas por Código Nacional, lote y caducidad, y seguimiento de faltas o stock bajo mínimos. *(Por seguridad, este perfil tiene restringido el acceso a ventas y datos financieros de pacientes).*

De manera indirecta, el sistema beneficia también al **cliente o paciente final** de la farmacia (especialmente pacientes crónicos mayores de 65 años y familias), quien recibe una atención más rápida, descuentos aplicados con transparencia y avisos oportunos sobre sus encargos y promociones.

## 3. Objetivos del Proyecto

### 3.1. Objetivo general

> Diseñar y desarrollar **PharmaFlow**, una aplicación web SaaS integral, segura y modular para oficinas de farmacia, capaz de unificar en una sola plataforma la gestión de inventario con trazabilidad por lotes y caducidades, la fidelización avanzada de clientes (CRM), el control de accesos por roles y la consulta oficial de medicamentos en tiempo real mediante la integración con la API CIMA de la AEMPS y asistencia clínica con Inteligencia Artificial.

### 3.2. Objetivos específicos

Para alcanzar el propósito principal del proyecto, se establecen los siguientes objetivos concretos y verificables:

1. **Implementar un sistema seguro de autenticación y control de acceso basado en roles (RBAC):** Diferenciar estrictamente los permisos de *Titular/Manager*, *Farmacéutico/Técnico en Mostrador* y *Personal de Almacén*, garantizando además la trazabilidad de accesos y dispensaciones mediante un registro de auditoría conforme al RGPD.
2. **Desarrollar un módulo CRM con motor de reglas de descuento automatizado:** Centralizar el historial de compras, saldo a favor y control de deudas (*fianzas*) de cada cliente, aplicando promociones personalizadas automáticamente en caja según su segmento (nuevos clientes, mayores de 65 años o puericultura).
3. **Automatizar la gestión de inventario por Código Nacional (CN), lotes y caducidades:** Incorporar la recepción de albaranes de proveedores y un sistema de alertas dinámicas para detectar productos bajo stock mínimo y lotes con caducidad inferior a 3 meses bajo criterio FEFO (*First Expired, First Out*).
4. **Integrar en tiempo real la API REST CIMA de la AEMPS:** Permitir la búsqueda inmediata de medicamentos por Código Nacional o nombre comercial para consultar su estado de suministro (desabastecimientos), fichas técnicas y prospectos oficiales en PDF.
5. **Incorporar un asistente clínico con Inteligencia Artificial en mostrador:** Generar resúmenes claros y estructurados de posología, advertencias y conservación a partir de la información oficial de CIMA para agilizar la atención al paciente bajo supervisión del farmacéutico.
6. **Construir un Punto de Venta (POS Web) ágil y un Dashboard analítico:** Facilitar el cobro rápido en mostrador con cálculo automático de descuentos y ofrecer al titular gráficos en tiempo real sobre facturación diaria, productos más vendidos y balance de deudas.
7. **Implementar un módulo de notificaciones automatizadas vía WhatsApp:** Habilitar el envío de avisos automáticos mediante integración con WhatsApp (con registro histórico y modo de prueba) para bienvenidas, promociones segmentadas y avisos de llegada de encargos.
8. **Garantizar la calidad, portabilidad y despliegue reproducible del sistema:** Aplicar una arquitectura web desacoplada, control de versiones mediante estrategia de ramas, batería de pruebas automatizadas y contenerización para facilitar su evaluación y despliegue en producción.

## 4. Análisis Previo y Estudio de Viabilidad

### 4.1. Requisitos Funcionales y No Funcionales

Siguiendo una estrategia de desarrollo incremental, los requisitos funcionales se dividen en un **Núcleo Prioritario (MVP)** —que garantiza el funcionamiento completo e independiente de la farmacia— y unos **Módulos de Ampliación Opcional** para fases posteriores.

#### 4.1.1. Requisitos Funcionales — Núcleo Prioritario (MVP)

* **RF-01 (Autenticación rápida de operador):** El sistema identificará obligatoriamente al empleado antes de operar o confirmar una venta mediante nombre de usuario o código de empleado (selección rápida en terminal) y contraseña/PIN verificados en el servidor. Tras validarlo, el servidor emitirá un *token* JWT firmado con su identidad y rol, garantizando que toda venta o movimiento quede registrado a nombre del trabajador exacto que lo realizó.
* **RF-02 (Control de acceso basado en roles — RBAC en servidor):** Cada petición al servidor validará estrictamente los permisos del usuario según su perfil (*Titular/Manager*, *Farmacéutico/Técnico en Mostrador* o *Personal de Almacén*). El personal de almacén tendrá bloqueado en el servidor el acceso a caja y a los datos privados de clientes.
* **RF-03 (Gestión de inventario, reposición y trazabilidad por lotes):** Cada producto identificado por Código Nacional (CN) controlará su **stock actual, stock mínimo, stock máximo y unidades encargadas al proveedor** para facilitar la reposición. Asimismo, las existencias se desglosarán internamente en lotes (código de lote y fecha de caducidad) para controlar las caducidades sin entorpecer la operativa en caja.
* **RF-04 (Alta de productos y cálculo automático de margen):** El sistema dispondrá de una pestaña para dar de alta nuevos medicamentos o productos desde la propia interfaz (con autocompletado opcional desde la API CIMA mediante el Código Nacional). Permitirá clasificar el tipo de producto (*Medicamento con receta, OTC/Publicitario, Parafarmacia/Puericultura, Psicótropo, Estupefaciente, Veterinaria y Homeopatía*), definir sus límites de stock y calcular automáticamente el PVP sugerido aplicando un margen comercial configurable (por defecto 30 % en productos de precio libre) más su IVA correspondiente.
* **RF-05 (Pedidos y albaranes de proveedores):** Registro de proveedores y cooperativas farmacéuticas, emisión de pedidos de reposición y recepción de albaranes que incrementan automáticamente el stock del lote correspondiente.
* **RF-06 (Control de caducidades, alertas y regularización de lotes):** El sistema priorizará por defecto el descuento del lote más próximo a caducar (criterio FEFO), mostrando además un aviso visual preventivo en el POS cuando existan lotes con caducidad inferior a 90 días y un informe mensual de revisión/devolución. Para productos sin código QR *Datamatrix* (como OTC o parafarmacia), el POS permitirá cambiar el lote seleccionado en un clic y el módulo de almacén dispondrá de una opción de **regularización de stock por lote** para corregir posibles descuadres físicos en cajonera.
* **RF-07 (Gestión de clientes, modalidades de tarjeta y fianzas):** Ficha de cliente (empleando datos ficticios en desarrollo y defensa) donde se asignará su modalidad de fidelización (**`PharmaFlow`** para cliente estándar o **`PharmaFlow +65`** para mayores de 65 años), junto con su histórico de compras, saldo a favor y control de deudas o pagos pendientes por recetas (*fianzas*).
* **RF-08 (Punto de Venta — POS Web y descuento automático por CN):** Interfaz ágil de caja registradora con búsqueda rápida por CN o nombre comercial y emisión de comprobante de venta. Si el cliente seleccionado pertenece a **`PharmaFlow +65`**, el sistema aplicará automáticamente un **10 % de descuento** en los productos de parafarmacia (aquellos cuyo Código Nacional empiece por un dígito inferior a 6), manteniendo **0 % de descuento** en medicamentos (Código Nacional que empiece por 6 o superior), cumpliendo la normativa legal vigente.
* **RF-09 (Control legal en psicótropos, estupefacientes y receta veterinaria):** Al añadir al ticket del POS un producto clasificado como *Psicótropo*, *Estupefaciente* o *Veterinaria*, el sistema lanzará un aviso obligatorio que impedirá finalizar el cobro hasta registrar los datos del **paciente** (nombre y DNI), del **adquirente** que retira físicamente el producto (nombre y DNI) y del **médico o veterinario prescriptor** (nombre y número de colegiado), dejando constancia auditable.
* **RF-10 (Integración con la API CIMA de la AEMPS y tolerancia a fallos):** Consulta en tiempo real a la API REST oficial de la AEMPS para visualizar fichas técnicas, prospectos en PDF y estado de suministro (desabastecimientos). Si un código no figura en CIMA o el servicio externo no está disponible, el sistema mostrará un aviso claro al usuario sin bloquear en ningún caso el proceso de venta local.
* **RF-11 (Dashboard de dirección):** Panel con métricas de facturación diaria, productos más vendidos, alertas de stock/caducidad y balance global de deudas.

#### 4.1.2. Requisitos Funcionales — Ampliación Opcional (Fase 2)

* **RF-12 *(Opcional)* Notificaciones automatizadas vía WhatsApp:** Envío de avisos automáticos mediante integración con WhatsApp (*WhatsApp Cloud API / Webhook*) para bienvenidas o avisos de llegada de encargos, con historial registrado en la base de datos.
* **RF-13 *(Opcional)* Fidelización avanzada:** Reglas combinadas por categoría y campañas automatizadas por cumpleaños.
* **RF-14 *(Opcional)* Asistente de apoyo con IA sobre prospectos CIMA:** Generación de resúmenes orientativos de posología y advertencias a partir de la información oficial de CIMA para agilizar la atención en mostrador. *Limitación explícita:* esta función actúa únicamente como apoyo informativo bajo supervisión humana y **en ningún caso sustituye las fuentes oficiales de la AEMPS ni el criterio clínico del farmacéutico**.

#### 4.1.3. Requisitos No Funcionales (RNF)

* **RNF-01 (Seguridad de credenciales y sesiones):** Las contraseñas de los empleados se almacenarán cifradas de forma irreversible mediante el algoritmo **BCrypt** (nunca en texto plano). Las sesiones funcionarán sin estado en el servidor (*stateless*) mediante *tokens* **JWT** firmados y la verificación de permisos se ejecutará siempre en el servidor.
* **RNF-02 (Protección de datos — RGPD y uso de datos ficticios):** Al tratarse de un entorno sanitario, durante todo el desarrollo, pruebas y defensa se utilizarán exclusivamente **datos ficticios**. Se aplicará el principio de minimización de datos (sin almacenar información clínica innecesaria) y se mantendrá un registro de auditoría de operaciones sensibles.
* **RNF-03 (Integridad transaccional — ACID):** Todas las operaciones de venta y recepción de albaranes se ejecutarán como transacciones atómicas en la base de datos (*"todo o nada"*), evitando descuadres de stock o deudas ante cortes o errores inesperados.
* **RNF-04 (Rendimiento y disponibilidad frente a fallos externos):** Las búsquedas locales en mostrador responderán en menos de 300 ms. Las peticiones externas a CIMA contarán con tiempos máximos de espera (*timeouts*) controlados para evitar que una caída de la AEMPS congele la caja.
* **RNF-05 (Portabilidad y despliegue reproducible):** Toda la aplicación estará contenerizada mediante Docker para garantizar una ejecución idéntica en cualquier equipo de evaluación sin dependencias complejas.
* **RNF-06 (Usabilidad y accesibilidad):** La interfaz web funcionará de forma fluida sin recargas de página (*SPA*), adaptada a pantallas de mostrador y cumpliendo criterios de contraste y legibilidad accesibles (WCAG 2.1 AA).

### 4.2. Tecnologías, lenguajes y herramientas seleccionadas

Para el desarrollo de **PharmaFlow** se ha definido una arquitectura web moderna, desacoplada y basada en estándares empresariales de 2º DAW:

| Área | Tecnología / Herramienta | Función dentro del proyecto |
| :--- | :--- | :--- |
| **Backend (Servidor)** | **Java 21 + Spring Boot 3** (Spring Security, Spring Data JPA) | Lógica de negocio, API RESTful, control de permisos RBAC en servidor y conexión con la API CIMA. |
| **Frontend (Cliente)** | **React + TypeScript + Vite + Tailwind CSS** | Interfaz web fluida (SPA) para mostrador (POS), almacén y panel de dirección. |
| **Base de Datos** | **PostgreSQL 16 + pgAdmin 4** | Almacenamiento relacional transaccional (ACID) de productos, lotes, clientes, ventas y auditoría. |
| **Contenedores** | **Docker & Docker Compose** | Empaquetado aislado de la base de datos y servicios para garantizar un despliegue idéntico en cualquier equipo. |
| **Entornos de Desarrollo (IDE)** | **IntelliJ IDEA** (Backend) y **Visual Studio Code** (Frontend y Docs) | Desarrollo especializado en Java/Spring Boot por un lado, y TypeScript/React/Markdown por otro. |
| **Modelado y Diseño** | **draw.io** y **Figma** | Elaboración de diagramas UML/Entidad-Relación y diseño de bocetos (*wireframes*). |
| **Control de Versiones y Pruebas** | **Git + GitHub** (`main`, `develop`, `feature/*`) y **Postman** | Trazabilidad del código por ramas y verificación de peticiones de la API REST. |

### 4.3. Justificación de las decisiones técnicas adoptadas

Cada herramienta ha sido seleccionada tras comparar sus ventajas frente a las principales alternativas del mercado en el contexto de una oficina de farmacia:

1. **Backend — Java 21 + Spring Boot 3 (frente a Java clásico, Node.js/Express, PHP/Laravel o Python):**
   * *Solidez empresarial en entornos críticos:* Las principales empresas del sector financiero, asegurador y sanitario apuestan por **Java** porque es un lenguaje **compilado y fuertemente tipado**. En una farmacia —donde se manejan datos sensibles de salud, dispensación de psicótropos/estupefacientes, recetas, importes exactos y márgenes comerciales—, esta característica aporta una **seguridad y fiabilidad superior**, detectando incoherencias de tipos en compilación antes de llegar a producción.
   * *Frente a Java clásico (Servlets / JDBC):* Evita configuraciones XML extensas, servidores Tomcat externos y consultas SQL repetitivas a mano, ya que Spring Boot integra el servidor y automatiza la persistencia con **Spring Data JPA**.
   * *Frente a Node.js (Express), PHP (Laravel) o Python (FastAPI):* Frente a lenguajes de tipado dinámico o frameworks minimalistas sin estructura fija, Spring Boot impone una **arquitectura limpia por capas** (`Controller → Service → Repository`) y aporta **Spring Security**, uno de los estándares más auditados del mercado para garantizar que el control de acceso por roles (RBAC) se valide siempre en el servidor.

2. **Frontend — React + TypeScript + Vite + Tailwind CSS (frente a Angular, Vue.js o JavaScript puro):**
   * *Frente a Angular:* Angular es un *framework* completo muy rígido y pesado con una curva de aprendizaje elevada. React es más ligero, flexible, está basado en componentes reutilizables (ideales para las tarjetas de producto o el carrito de caja) y es actualmente la librería con mayor demanda laboral.
   * *Frente a Vue.js:* Aunque Vue es muy intuitivo, React cuenta con un ecosistema más amplio de librerías para cuadros de mando y gráficos (como *Recharts*) y mayor presencia en entornos empresariales.
   * *Por qué TypeScript frente a JavaScript puro:* TypeScript añade verificación de tipos en el editor (*type-safety*), asegurando que las estructuras de medicamentos, lotes y respuestas JSON de la API coincidan exactamente con las del backend Java y evitando fallos silenciosos en pantalla.
   * *Por qué Vite y Tailwind CSS:* Vite sustituye a herramientas lentas antiguas como *Create React App* con arranque instantáneo; Tailwind CSS permite construir una interfaz sanitaria limpia y responsiva sin mantener hojas CSS gigantes.

3. **Base de Datos — PostgreSQL 16 (frente a MySQL o bases NoSQL como MongoDB):**
   * *Frente a MongoDB (NoSQL):* Un sistema farmacéutico con inventario, lotes, ventas, fianzas de clientes y trazabilidad legal exige relaciones estrictas entre tablas y **transacciones atómicas (ACID)** para que nunca se descuadre el stock si falla una operación a mitad; esto lo garantiza una base de datos relacional.
   * *Frente a MySQL:* PostgreSQL ofrece un cumplimiento del estándar SQL más estricto, mejor rendimiento en consultas analíticas complejas (informes de facturación y alertas de caducidad), soporte nativo **`JSONB`** para almacenar datos complementarios de CIMA y disparadores (*triggers*) robustos para proteger el registro de auditoría.

4. **IDEs — IntelliJ IDEA + Visual Studio Code (frente a Eclipse o usar un único editor):**
   * *IntelliJ IDEA frente a Eclipse y VS Code en Java:* Aunque Eclipse es habitual en entornos educativos, resulta más lento y pesado para proyectos Spring Boot modernos. IntelliJ IDEA es el estándar profesional para Java: analiza anotaciones de Spring al vuelo, gestiona Maven de forma fluida y permite refactorizar clases de forma segura.
   * *VS Code para el Frontend y documentación:* Es mucho más ligero que abrir dos instancias pesadas de IntelliJ para TypeScript, Tailwind, Docker y redacción en Markdown.

5. **Infraestructura y Diseño — Docker, draw.io, Git/GitHub y Postman:**
   * **Docker & Docker Compose:** Evita el problema de *"en mi equipo sí funciona"* al aislar PostgreSQL, pgAdmin y la aplicación en contenedores reproducibles en macOS, Windows o Linux.
   * **draw.io y Figma:** Permiten diseñar diagramas UML/ERD versionables y bocetos de interfaz limpios antes de escribir código.
   * **Postman:** Permite probar y validar cada *endpoint* de la API REST (incluyendo bloqueos de seguridad por roles) de forma independiente al Frontend.

### 4.4. Estudio de viabilidad técnica, económica y temporal

* **Viabilidad técnica:** La arquitectura desacoplada basada en API REST (*Spring Boot*) y cliente SPA (*React*) permite escalar ambos extremos de forma independiente y adaptarse tanto a un terminal único de mostrador como a futuras farmacias multi-puesto. El uso de **Docker** garantiza que el sistema pueda desplegarse en servidores locales de farmacia o en infraestructura *cloud* sin fricción. Asimismo, la integración con la API pública CIMA de la AEMPS se realiza mediante estándares REST abiertos, y la interfaz funciona tanto con teclado/ratón como con lectores USB convencionales de código de barras sin requerir hardware propietario cerrado.
* **Viabilidad económica:**
  * *Coste de desarrollo y licencias:* **0 €** en licencias de software gracias al uso de tecnologías *Open Source* consolidadas en producción (*Java, Spring Boot, React, PostgreSQL, Docker*), eliminando la dependencia de licencias privativas costosas.
  * *Coste operativo y modelo escalable:* En producción, el despliegue contenerizado en infraestructura *cloud* requiere una inversión mensual mínima de servidor y base de datos gestionada, fácilmente sostenible frente al elevado coste de instalación, licencias y mantenimiento presencial de los ERPs tradicionales de escritorio.
* **Viabilidad temporal:** La hoja de ruta del proyecto se planifica de forma iterativa e incremental, asegurando primero un **Producto Mínimo Viable (MVP)** operativo y robusto antes de incorporar módulos avanzados de automatización:

| Hito / Fase | Periodo estimado | Objetivo y entregable técnico |
| :--- | :--- | :--- |
| **Fase 1: Definición de Producto** | Noviembre – Diciembre 2026 | Análisis de necesidades del sector farmacéutico, alcance funcional y arquitectura conceptual. |
| **Fase 2: Arquitectura y Modelado** | Diciembre 2026 – Enero 2027 | Especificación de requisitos MVP, modelado relacional PostgreSQL, diagramas UML y prototipos UI (*wireframes*). |
| **Fase 3: Desarrollo MVP y QA** | Enero – Marzo 2027 | Construcción del backend seguro (RBAC/JWT), POS web, inventario FEFO/lotes, integración CIMA y pruebas automatizadas. |
| **Fase 4: Despliegue y Ampliaciones** | Marzo – Abril 2027 | Despliegue en entorno *cloud* productivo, validación integral e incorporación modular de WhatsApp y asistente IA. |

## 5. Diseño de la Aplicación

### 5.1. Arquitectura del sistema: capas, módulos y patrones de diseño

**PharmaFlow** adopta una **arquitectura cliente-servidor desacoplada basada en API REST**, separando completamente la interfaz de usuario (SPA en React) de la lógica de negocio y el acceso a datos (servidor en Java Spring Boot + PostgreSQL).

#### Estructura por capas y flujo de comunicación

1. **Capa de Presentación (Frontend SPA — React + TypeScript):** Se ejecuta en el navegador del terminal de mostrador, almacén o dirección. Se comunica con el servidor exclusivamente mediante peticiones HTTP/HTTPS en formato JSON, adjuntando el *token* JWT en la cabecera de autorización.
2. **Capa de Seguridad (Spring Security + Filtro JWT):** Intercepta cada petición entrante en el servidor antes de llegar a la lógica de negocio, validando la firma del *token*, su fecha de expiración y comprobando el rol del usuario (*Titular*, *Mostrador* o *Almacén*).
3. **Capa de Negocio y Control (Backend — Spring Boot):** Organizada internamente en tres niveles:
   * **Controladores REST (`Controller`):** Exponen los *endpoints* agrupados por módulos (`/api/auth`, `/api/productos`, `/api/pedidos`, `/api/ventas`, `/api/clientes`, `/api/cima`).
   * **Servicios (`Service`):** Contienen las reglas de negocio farmacéuticas: cálculo de margen comercial (+30 %), motor de descuento `PharmaFlow +65` según el Código Nacional (`< 6` vs `>= 6`), priorización FEFO de lotes, validación obligatoria de paciente/adquirente/colegiado en psicótropos, estupefacientes o veterinaria, y cálculo de estadísticas.
   * **Conector Externo (`CimaIntegrationService`):** Gestiona las consultas en tiempo real a la API REST de la AEMPS con tiempos de espera limitados (*timeouts*). Si un medicamento no existe en CIMA o el servicio gubernamental sufre una caída, el conector captura la excepción y devuelve una respuesta controlada informando al usuario, sin interrumpir nunca el cobro en caja.
4. **Capa de Persistencia (Repositorios JPA + PostgreSQL 16):** Traduce las entidades Java a consultas SQL transaccionales (ACID), garantizando la integridad de existencias, lotes y deudas.

En el siguiente diagrama se detalla la comunicación completa entre capas durante el flujo de una venta con consulta opcional a CIMA:

<div class="diagrama-caja">

![Flujo de arquitectura en capas y comunicación de PharmaFlow](../diagramas/flujo_arquitectura_capas.drawio.png)

</div>

#### Patrones de diseño aplicados

* **Arquitectura en Capas (*Layered Architecture*):** Desacopla presentación, control, lógica de negocio y persistencia, facilitando el mantenimiento y las pruebas unitarias.
* **Patrón DTO (*Data Transfer Object*):** Desacopla las tablas reales de la base de datos de los objetos JSON enviados al navegador, evitando exponer campos sensibles (como *hashes* de contraseñas) o información innecesaria.
* **Patrón Repository (Spring Data JPA):** Abstrae las operaciones de acceso a PostgreSQL mediante interfaces limpias.
* **Patrón Adapter / Facade (Integración CIMA):** Encapsula la complejidad del formato JSON devuelto por la AEMPS en un servicio único, protegiendo al resto del sistema frente a cambios o fallos de la API externa.

### 5.2. Modelo de Datos y Diagrama Entidad-Relación (ERD)

La persistencia de **PharmaFlow** se ha modelado sobre una base de datos relacional en **PostgreSQL 16**, diseñada para garantizar la consistencia de stock, facturación y trazabilidad legal sin duplicidad de información.

#### Estructura de entidades por bloques funcionales

1. **Seguridad y Auditoría (`ROLES`, `USUARIOS`, `AUDITORIA_RGPD`):**
   * `ROLES` (`1:N` con `USUARIOS`) define los tres perfiles de acceso (`ROLE_TITULAR`, `ROLE_MOSTRADOR`, `ROLE_ALMACEN`).
   * `USUARIOS` separa su clave primaria técnica (`id`) del identificador de mostrador (`codigo_empleado`, `UK`) y almacena contraseñas cifradas irreversiblemente mediante BCrypt (`password_hash`). Los empleados dados de baja se desactivan (`activo = false`) sin borrarse para conservar el historial de operaciones.
   * `AUDITORIA_RGPD` registra de forma inmutable (protegida contra `UPDATE` y `DELETE`) las acciones críticas realizadas por cada usuario.
2. **Clientes y Fidelización (`CLIENTES`, `REGLAS_DESCUENTO`, `NOTIFICACIONES_LOG`):**
   * `CLIENTES` utiliza exclusivamente datos ficticios durante desarrollo y pruebas. Almacena `fecha_nacimiento` para validar automáticamente la edad, su `modalidad_fidelizacion` (`PHARMAFLOW` o `PHARMAFLOW_65`), `saldo_favor` y `deuda_acumulada` (*fianzas*).
   * `REGLAS_DESCUENTO` parametriza las promociones activas desde base de datos sin necesidad de modificar el código fuente.
   * `NOTIFICACIONES_LOG` registra el historial de avisos (módulo opcional de WhatsApp).
3. **Catálogo, Inventario y Proveedores (`CATEGORIAS`, `PRODUCTOS`, `LOTES`, `PROVEEDORES`, `PEDIDOS`, `LINEAS_PEDIDO`, `ALBARANES`, `LINEAS_ALBARAN`):**
   * `PRODUCTOS` identifica cada referencia mediante `codigo_nacional` (`UK`), clasifica su `tipo_medicamento` (*Receta, OTC, Parafarmacia, Psicótropo, Estupefaciente, Veterinaria, Homeopatía*) y controla `stock_minimo`, `stock_maximo` y `unidades_encargadas`.
   * `LOTES` (`1:N` desde `PRODUCTOS`) desglosa las existencias por número de lote y fecha de caducidad para aplicar el criterio FEFO y permitir la regularización manual de cajonera en productos sin QR *Datamatrix*.
   * `PEDIDOS` y `LINEAS_PEDIDO` permiten tanto reposiciones de almacén como **encargos personalizados** para un cliente concreto mediante la clave foránea opcional `cliente_id`.
   * `ALBARANES` (`0..1:N` desde `PEDIDOS`) y `LINEAS_ALBARAN` registran las entradas reales de proveedores (con restricción única compuesta por proveedor y número de albarán), actualizando el stock por lote.
4. **Punto de Venta y Trazabilidad Legal (`VENTAS`, `LINEAS_VENTA`, `DISPENSACIONES_ESPECIALES`):**
   * `VENTAS` y `LINEAS_VENTA` enlazan cada ticket con el empleado que realizó el cobro, el cliente (opcional), los productos y los lotes descontados.
   * `DISPENSACIONES_ESPECIALES` (`1:0..1` con `LINEAS_VENTA`) exige obligatoriamente los datos del paciente, del adquirente (DNI) y del médico o veterinario (número de colegiado) cuando se dispensa un *Psicótropo*, *Estupefaciente* o receta *Veterinaria*.

#### Garantía de integridad referencial y consistencia

* **Claves Primarias (`PK`) y Únicas (`UK`):** Todas las tablas utilizan claves primarias numéricas autoincrementales independientes de los códigos de negocio (`codigo_nacional`, `dni_nie`, `codigo_empleado`, `numero_pedido`), evitando rupturas si cambia una nomenclatura.
* **Claves Foráneas (`FK`) con restricciones:** Impiden crear registros huérfanos (por ejemplo, una línea de venta sin lote válido) o eliminar productos/usuarios que ya tengan historial comercial.
* **Transacciones ACID:** Cada venta y cada recepción de albarán se ejecutan como una unidad atómica (*"todo o nada"*), garantizando que el stock y la facturación permanezcan siempre sincronizados.

<div class="diagrama-medio">

![Diagrama Entidad-Relación (ERD) de PharmaFlow](../diagramas/erd_pharmaflow.drawio.png)

</div>

<div class="salto-pagina"></div>

### 5.3. Diagramas UML

Para modelar el comportamiento, los permisos y la estructura orientada a objetos del sistema en Java, se incluyen los tres diagramas UML fundamentales: Casos de Uso, Clases y Secuencia.

#### 5.3.1. Diagrama de Casos de Uso

Este diagrama representa la interacción de los tres perfiles internos de la farmacia y la API externa de la AEMPS con las funcionalidades del sistema, aplicando **herencia de actores** para el *Titular / Manager*:

* **Farmacéutico / Técnico en Mostrador:** Opera el Punto de Venta (POS) con cálculo automático de descuentos (`PharmaFlow +65`), registra dispensaciones especiales (psicótropos, estupefacientes y veterinaria), gestiona fichas de clientes/fianzas, consulta CIMA, realiza altas de productos (+30 % de margen), emite pedidos/encargos y recepciona albaranes.
* **Personal de Almacén:** Da de alta productos, recepciona albaranes de proveedores y realiza la regularización de lotes y caducidades, teniendo bloqueadas las ventas y los pedidos a cooperativas.
* **Titular / Manager:** Hereda los permisos operativos de ambos perfiles y añade el acceso exclusivo al panel de analítica financiera, registro de auditoría RGPD y gestión de usuarios.

<div class="diagrama-uml-medio">

![Diagrama de Casos de Uso UML de PharmaFlow](../diagramas/casos_uso_pharmaflow.drawio.png)

</div>
