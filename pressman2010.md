### **Resumen Estructurado y Verificable de "Ingeniería del Software: Un Enfoque Práctico", 7ª Edición (Pressman, 2010)**

La séptima edición de la obra de Roger S. Pressman se consolida como una guía fundamental para la disciplina de la ingeniería de software, dirigida tanto a estudiantes como a profesionales. El libro presenta un enfoque pragmático que busca equilibrar el rigor metodológico con la agilidad necesaria en el desarrollo de software moderno. La filosofía central se basa en una tecnología de capas (Figura 1.3, p. 12) donde un **compromiso con la calidad** es la base, soportada por un **proceso** definido, sobre el cual se aplican **métodos** técnicos, habilitados por **herramientas** automatizadas.

#### **Parte 1: El Proceso del Software (Capítulos 1-3)**

Esta primera parte establece el marco conceptual para todas las actividades de la ingeniería de software.

- **Capítulo 111: El software y la ingeniería de software:** Introduce la naturaleza dual del software como producto y como vehículo para entregar un producto (p. 2). Define la ingeniería de software como "la aplicación de un enfoque sistemático, disciplinado y cuantificable al desarrollo, operación y mantenimiento de software" (p. 11). Se presentan las cinco actividades estructurales genéricas (Comunicación, Planeación, Modelado, Construcción y Despliegue) y las actividades sombrilla (p. 12) que forman la base de cualquier proceso.

- **Capítulo 2: Modelos del proceso:** Se describen los modelos de proceso **prescriptivos** o tradicionales, diseñados para traer orden y estructura al desarrollo. Se analizan:

  - **Modelo de Cascada y Modelo en V (pp. 33-35):** Enfoques secuenciales adecuados para proyectos con requerimientos estables.
  - **Modelos de Proceso Incremental (p. 35):** Entrega de funcionalidad en incrementos operativos.
  - **Modelos Evolutivos (pp. 36-40):** Incluyen el **Hacer Prototipos** (para aclarar requerimientos) y el **Modelo Espiral** (impulsado por el riesgo).
  - **El Proceso Unificado (pp. 45-48):** Un marco de trabajo "impulsado por el caso de uso, centrado en la arquitectura, iterativo e incremental", estrechamente ligado a UML.

- **Capítulo 3: Desarrollo ágil:** Se presenta como una respuesta a la necesidad de agilidad en un entorno de negocios cambiante.
  - **Filosofía Ágil:** Se basa en el "Manifiesto por el desarrollo ágil de software" (p. 55), que valora a los individuos, el software funcional, la colaboración con el cliente y la respuesta al cambio.
  - **Modelos Ágiles:** Se detalla la **Programación Extrema (XP)** (pp. 61-67) con sus valores (comunicación, simplicidad, retroalimentación, valentía) y su proceso (planeación, diseño, codificación, pruebas). También se introducen otros modelos como **Scrum**, **Cristal**, **Desarrollo impulsado por las características (DIC)** y **Desarrollo esbelto de software (DES)**.

#### **Parte 2: Modelado (Capítulos 4-13)**

Esta parte es el núcleo técnico del libro y detalla los métodos para el análisis de requerimientos y el diseño de software.

- **Capítulos 4-7: Análisis y Modelado de Requerimientos:**

  - **Principios de la Práctica (Cap. 4):** Se establecen los principios fundamentales que guían todas las actividades, destacando la comunicación, la planeación y la necesidad de "dividir y vencerás" (p. 85).
  - **Ingeniería de Requerimientos (Cap. 5):** Se describen las siete tareas clave: concepción, indagación, elaboración, negociación, especificación, validación y administración (p. 102).
  - **Técnicas de Modelado (Caps. 6-7):** Se enfoca en la creación de modelos que representen los requerimientos desde múltiples perspectivas, utilizando **UML** como notación principal. Los elementos clave del modelo incluyen:
    - **Modelos basados en escenarios:** Usan **Casos de Uso** para describir la interacción del sistema desde el punto de vista del actor.
    - **Modelos basados en clases:** Identifican clases de análisis, sus atributos, operaciones y colaboraciones (modelado **CRC**).
    - **Modelos de comportamiento y flujo:** Utilizan diagramas de estado y de flujo de datos para representar la dinámica del sistema.

- **Capítulos 8-13: Diseño de Software:**
  - **Conceptos de Diseño (Cap. 8):** Se introducen los conceptos fundamentales que definen un diseño de calidad: **abstracción**, **arquitectura**, **patrones**, **modularidad**, **ocultamiento de información** e **independencia funcional (cohesión y acoplamiento)**.
  - **Diseño Arquitectónico (Cap. 9):** Se define como "la estructura general del software" (p. 190). Se exploran diversos **estilos arquitectónicos** (centrado en datos, de flujo de datos, de llamar y regresar, en capas) y la importancia de tomar decisiones de diseño tempranas.
  - **Diseño a Nivel de Componente y de Interfaz (Caps. 10-11):** Se traduce la arquitectura en un diseño detallado de componentes, especificando sus estructuras de datos internas, algoritmos e interfaces. Se establecen las "tres reglas doradas" para el diseño de interfaces de usuario: 1) Dejar el control al usuario, 2) Reducir la carga de memoria del usuario y 3) Hacer la interfaz consistente (p. 266).
  - **Diseño Basado en Patrones y para WebApps (Caps. 12-13):** Se introduce el uso de **patrones de diseño** como soluciones probadas a problemas recurrentes (p. 296). Se presentan técnicas de diseño específicas para **WebApps**, considerando sus características únicas como el diseño de contenido, estético, de navegación y de la arquitectura.

#### **Parte 3: Administración de la Calidad (Capítulos 14-23)**

Esta sección se dedica a los conceptos y técnicas para asegurar y controlar la calidad del software.

- **Conceptos de Calidad y Revisiones (Caps. 14-15):** Se define la calidad desde múltiples perspectivas (p. 339) y se introduce el concepto de **costo de la calidad** (p. 346). Se presentan las **revisiones técnicas formales (RTF)** como el filtro más efectivo para la detección temprana de errores (p. 362).
- **Aseguramiento de la Calidad (ACS) (Cap. 16):** El ACS es una actividad sombrilla que abarca estándares, revisiones, pruebas y administración del cambio. Se discuten los enfoques formales como **Seis Sigma** (p. 375) y estándares como **ISO 9001** (p. 378).
- **Estrategias y Tácticas de Pruebas (Caps. 17-20):** Se presenta una estrategia de pruebas que avanza desde "lo pequeño" a "lo grande":

  - **Prueba de unidad:** Se enfoca en componentes individuales.
  - **Prueba de integración:** Ensambla los componentes en una arquitectura funcional (enfoques descendente, ascendente y de "humo").
  - **Prueba de validación:** Asegura que se cumplen los requerimientos del cliente (pruebas alfa y beta).
  - **Prueba del sistema:** Valida el software en su entorno operativo final.
    Se detallan las técnicas de **caja blanca** (prueba de ruta básica) y **caja negra** (partición de equivalencia, análisis de valor de frontera). Se presentan estrategias específicas para aplicaciones **orientadas a objetos (Cap. 19)** y para **WebApps (Cap. 20)**.

- **Temas Avanzados de Calidad (Caps. 21-23):** Se abordan los **métodos formales** y la **ingeniería de software de cuarto limpio** como enfoques matemáticamente rigurosos para la verificación (Cap. 21). Se detalla la **Administración de la Configuración del Software (ACS)** como el arte de identificar, organizar y controlar las modificaciones (Cap. 22). Finalmente, se introducen las **métricas de producto** para evaluar cuantitativamente la calidad de los modelos de diseño y el código (Cap. 23).

#### **Parte 4: Administración de Proyectos de Software (Capítulos 24-29)**

Esta parte se enfoca en la planificación, monitoreo y control de los proyectos de software.

- **Conceptos de Administración (Cap. 24):** Se introduce el espectro administrativo de las "cuatro P": **Personal, Producto, Proceso y Proyecto** (p. 555). Se discute la importancia de los líderes de equipo y de crear equipos "cuajados". Se presenta el **Principio W5HH** (Por qué, Qué, Cuándo, Quién, Dónde, Cómo, Cuánto) como guía para la planificación (p. 567).
- **Métricas, Estimación y Calendarización (Caps. 25-27):** Se distingue entre métricas de proceso (estratégicas) y de proyecto (tácticas). Se detallan las técnicas de estimación basadas en la descomposición (usando **LOC** o **Puntos de Función**) y los modelos empíricos (como **COCOMO II** y la **ecuación de software**). Se describe cómo crear y dar seguimiento a un calendario de proyecto usando redes de tareas y diagramas de Gantt.
- **Administración del Riesgo (Cap. 28):** Se presenta un proceso proactivo que incluye la identificación, proyección (análisis de probabilidad e impacto) y el desarrollo de un **plan de mitigación, monitoreo y manejo (MMMR)** (p. 651).
- **Mantenimiento y Reingeniería (Cap. 29):** Se aborda el desafío de la evolución del software. Se describen las actividades de **ingeniería inversa** (comprender un sistema), **reestructuración** (mejorar el código o los datos sin cambiar la funcionalidad) e **ingeniería hacia adelante** (reconstruir un sistema para mejorar su calidad y mantenibilidad).

#### **Parte 5: Temas Avanzados (Capítulos 30-32)**

La parte final del libro explora la mejora continua y las tendencias futuras.

- **Mejoramiento del Proceso de Software (MPS) (Cap. 30):** Se presentan los marcos de trabajo para el MPS, con un enfoque en la **Integración del Modelo de Madurez de Capacidades (CMMI)** (p. 685), que evalúa la madurez de un proceso en cinco niveles.
- **Tendencias Emergentes (Cap. 31):** Se discuten las "tendencias blandas" (complejidad, software de mundo abierto, requerimientos emergentes) y las direcciones tecnológicas como el **desarrollo impulsado por modelo (MDD)** y el **desarrollo impulsado por pruebas (TDD)**.
- **Comentarios Finales (Cap. 32):** Pressman concluye reflexionando sobre la responsabilidad del ingeniero de software y el **Código de Ética y Práctica Profesional** (p. 721), enfatizando la necesidad de actuar siempre en favor del interés público.
