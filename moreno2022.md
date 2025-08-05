# **Resumen Técnico del Trabajo de Maestría: Modelo de Evolución Arquitectónica para el Sistema ISys** {ignore=true}

## **Índice de Navegación** {ignore=true}

[TOC]

***

### **1. Título Completo**
Modelo de Evolución Arquitectónica de Monolito a Microservicios para el Sistema de Información ISys de la Dirección Nacional de Admisiones de la Universidad Nacional de Colombia (Moreno Bernal, 2022, p. 1).

### **2. Tipo de Documento**
Trabajo Final de Maestría para optar al título de Magíster en Ingeniería - Ingeniería de Sistemas y Computación (Moreno Bernal, 2022, p. 3).

### **3. Autor**
Sebastián David Moreno Bernal.

### **4. Año de Publicación**
2022.

### **5. Institución Académica**
Universidad Nacional de Colombia (UNAL), Facultad de Ingeniería, Departamento de Ingeniería de Sistemas e Industrial (Moreno Bernal, 2022, p. 3).

### **6. Resumen Original**
"El trabajo final presenta el estudio de caso de la evolución de un sistema de información con arquitectura monolítica hacia microservicios. El trabajo realizado se basa en la creación, implementación y validación de un modelo de evolución que surge a partir del contexto del sistema identificado mediante el análisis arquitectónico detallado y en consideración a los requisitos técnicos y operativos de la Dirección Nacional de Admisiones de la Universidad Nacional de Colombia. El modelo de evolución permite priorizar los módulos del sistema mediante el análisis de dependencias ascendentes y el impacto positivo previsto de la evolución, y presenta las adaptaciones requeridas a tres patrones de arquitectura utilizados como estrategia principal para la evolución de manera iterativa e incremental, sin necesidad de interrumpir parcial o totalmente la operación del sistema o la dependencia" (Moreno Bernal, 2022, p. x).

### **7. Objetivos**

#### **7.1. Objetivo General**
Diseñar un modelo de evolución arquitectónica de monolito a microservicios para el sistema de información ISys de la Dirección Nacional de Admisiones de la Universidad Nacional de Colombia mediante estrategias de desacoplamiento (Moreno Bernal, 2022, p. 3).

#### **7.2. Objetivos Específicos**
1.  Analizar la descomposición modular del sistema de información ISys actual mediante elementos, relaciones y propiedades arquitectónicas.
2.  Analizar los componentes y conectores del sistema de información ISys actual mediante elementos, relaciones y propiedades arquitectónicas.
3.  Diseñar una estrategia de transición progresiva del sistema de información ISys a una arquitectura de microservicios a partir de los análisis de la arquitectura monolítica.
4.  Validar el modelo de evolución implementando la estrategia de transición a un submódulo del sistema de información ISys (Moreno Bernal, 2022, p. 3).

### **8. Preguntas de Investigación**
El documento no formula una hipótesis o preguntas de investigación de manera explícita. El trabajo se centra en el diseño, implementación y validación de un modelo de evolución como una solución de ingeniería a una problemática específica (Moreno Bernal, 2022, p. x).

### **9. Problemática Abordada**
El sistema de información de admisiones (ISys) de la Universidad Nacional de Colombia (UNAL) posee una arquitectura monolítica que presenta una serie de retos significativos:

*   **Falta de capacidad de respuesta:** Dificultad para responder de forma eficiente a los contextos dinámicos y cambiantes de los procesos de admisión.
*   **Escalamiento inflexible:** Problemas para escalar de manera flexible los servicios que se sobrecargan en escenarios específicos (p. ej., durante las inscripciones o consulta de resultados).
*   **Obsolescencia tecnológica y seguridad:** La necesidad de una actualización tecnológica es fundamental para mantener el sistema seguro, pero el alto acoplamiento y las dependencias del monolito generan conflictos de versión que hacen la transición tecnológica "sumamente riesgoso y compleja" (Moreno Bernal, 2022, p. 2).
*   **Continuidad operativa:** La necesidad de evolucionar la arquitectura sin afectar la operación constante del sistema, conservando los datos históricos y evitando reprocesos operativos (Moreno Bernal, 2022, p. 1).

### **10. Metodología Utilizada**
La investigación propone y valida un **Modelo de Evolución Arquitectónica** propio, diseñado para guiar la transición de un monolito a microservicios de forma iterativa e incremental. La metodología se estructura en los siguientes pasos clave:

1.  **Análisis Arquitectónico del Monolito:** Se realiza un análisis exhaustivo del sistema ISys a través de múltiples vistas arquitectónicas (descomposición, capas, usos, modelo de datos, componentes y conectores, y despliegue) para comprender su estado actual (Moreno Bernal, 2022, p. 2).
2.  **Priorización de Módulos para Evolución:** Se utiliza un **modelo de priorización de dos ejes** para identificar los módulos candidatos a ser evolucionados primero. Este modelo grafica los módulos del sistema basándose en dos métricas (Moreno Bernal, 2022, p. 36):
    *   **Eje X:** Número de **dependencias ascendentes** (menor número implica menor esfuerzo de extracción).
    *   **Eje Y:** **Impacto positivo** esperado de la evolución (calificado de 1 a 10 por expertos).
    Los módulos en el cuadrante superior derecho (bajo acoplamiento y alto impacto) son los candidatos ideales para iniciar la evolución.
3.  **Diseño y Extracción mediante Patrones de Evolución:** Se aplica un conjunto de patrones de arquitectura adaptados para la transición incremental:
    *   **Patrón Aplicación Estranguladora (Strangler Fig Pattern):** Para extraer gradualmente la funcionalidad del monolito hacia nuevos microservicios, permitiendo la coexistencia de ambas arquitecturas (Moreno Bernal, 2022, p. 36).
    *   **Patrón API Gateway:** Para centralizar y gestionar el acceso a los servicios del monolito y los nuevos microservicios, proporcionando una fachada única para los clientes (Moreno Bernal, 2022, p. 38).
    *   **Patrón Token de Acceso (JWT):** Para manejar la seguridad y la autenticación de manera unificada entre el sistema monolítico (stateful) y los microservicios (stateless) (Moreno Bernal, 2022, p. 39).
4.  **Validación del Modelo:** El modelo se valida mediante la aplicación práctica al sistema ISys, evolucionando un submódulo específico ("calificación del módulo Idioma") y demostrando los resultados a través de las vistas arquitectónicas actualizadas del sistema (Moreno Bernal, 2022, p. 45).

### **11. Tecnologías, Modelos y Marcos Aplicados**

| Categoría | Tecnología/Modelo/Marco | Aplicación en el Proyecto |
| :--- | :--- | :--- |
| **Arquitectura de Software** | Arquitectura Monolítica, Arquitectura de Microservicios | Son los dos estilos arquitectónicos que definen el punto de partida y el objetivo de la evolución (Moreno Bernal, 2022, p. 1). |
| **Modelado de Dominio** | Diseño Guiado por el Dominio (DDD) | Se utiliza como enfoque para modelar el contexto del negocio y definir los límites de los microservicios (Moreno Bernal, 2022, p. 16). |
| **Análisis Colaborativo** | Event Storming | Se emplea como una técnica de DDD para identificar eventos, comandos y agregados del dominio de forma colaborativa (Moreno Bernal, 2022, p. 37). |
| **Stack Tecnológico Base** | Java, Spring MVC, Struts | Tecnologías del sistema monolítico original ISys (Moreno Bernal, 2022, p. 22). |
| **Stack Tecnológico Propuesto** | Java, Spring Cloud, Angular, Apache Kafka | Tecnologías seleccionadas para la implementación de los nuevos microservicios y la capa de presentación (Moreno Bernal, 2022, p. 44). |
| **Seguridad** | JSON Web Token (JWT) | Estándar utilizado para crear tokens de acceso que permiten la autenticación y autorización entre el monolito y los microservicios (Moreno Bernal, 2022, p. 40). |
| **Análisis de Dependencias** | Structure 101 | Herramienta de análisis de código fuente utilizada para generar la matriz de dependencias del sistema monolítico (Moreno Bernal, 2022, p. 28). |

### **12. Resultados Relevantes**
*   **Modelo de Evolución Arquitectónica:** La principal contribución es el **modelo de evolución validado**, que proporciona un conjunto de estrategias iterativas e incrementales para la transición de un monolito a microservicios, aplicable a sistemas complejos que deben mantener la continuidad operativa (Moreno Bernal, 2022, p. 3).
*   **Priorización de Módulos del Sistema ISys:** Mediante el análisis de dependencias ascendentes y de impacto, se identificaron los módulos **Idioma, Calificación e Inscripción** como los mejores candidatos para iniciar el proceso de evolución, siendo **Idioma** el seleccionado para la validación por ser considerado un "ambiente seguro para experimentar" (Moreno Bernal, 2022, p. 43).
*   **Validación del Modelo mediante un Caso Práctico:** Se demostró la aplicabilidad del modelo al extraer exitosamente el submódulo "calificación" del módulo "Idioma" del monolito ISys y convertirlo en un microservicio. Este proceso se documenta a través de las vistas arquitectónicas actualizadas del sistema, que muestran la coexistencia del monolito con el nuevo microservicio (Moreno Bernal, 2022, pp. 45-48).
*   **Diseño Arquitectónico Evolucionado:** El resultado de la primera iteración de la evolución es una arquitectura híbrida donde el monolito y el nuevo microservicio de calificación coexisten. Se presenta un diseño detallado de cómo el API Gateway gestiona las rutas, cómo se manejan las sesiones con JWT y cómo se recompone la arquitectura en capas y componentes (Moreno Bernal, 2022, pp. 46-49).

### **13. Conclusiones y Recomendaciones Clave**
**Conclusiones:**
*   El modelo de evolución presentado permite una transición arquitectónica de monolito a microservicios de manera transitiva, manteniendo la disponibilidad, los datos históricos y la seguridad del sistema (Moreno Bernal, 2022, p. 51).
*   El modelo es flexible y su implementación iterativa apoya la priorización de servicios y el diálogo con expertos (Moreno Bernal, 2022, p. 51).
*   La adaptación de los patrones de arquitectura (Strangler Fig, API Gateway, Token de Acceso) en el modelo propuesto "brinda ventajas técnicas que permiten asumir los retos particulares del sistema en su proceso de evolución" (Moreno Bernal, 2022, p. 51).

**Recomendaciones (Trabajo Futuro):**
*   Continuar la aplicación del modelo de evolución para completar la migración del módulo de Idioma y posteriormente los demás módulos del sistema (Moreno Bernal, 2022, p. 51).
*   Realizar una evaluación de rendimiento del API Gateway en escenarios de *streaming* o *sockets* para verificar su efectividad (Moreno Bernal, 2022, p. 51).
*   Implementar un modelo de cultura organizacional y automatización (DevOps) que complemente el modelo de evolución técnica (Moreno Bernal, 2022, p. 51).
*   Realizar mediciones de diferentes atributos de calidad para determinar las ventajas y desventajas técnicas y tecnológicas resultantes de la implementación (Moreno Bernal, 2022, p. 51).

### **14. Clasificación del Antecedente**
**Internacional.** El trabajo fue desarrollado en la Universidad Nacional de Colombia, lo que lo clasifica como un antecedente internacional para una investigación realizada en el Perú.

### **15. Justificación Académica del Uso como Antecedente**
Este trabajo de maestría es un antecedente de excepcional valor para una tesis de ingeniería de sistemas por las siguientes razones:

*   **Valor Metodológico:** A diferencia de muchos trabajos que solo describen una migración, este documento **propone y valida un "Modelo de Evolución" formal y reutilizable**. La metodología de priorización basada en una matriz de dos ejes (dependencias vs. impacto) es una técnica cuantitativa y rigurosa que puede ser directamente adaptada y aplicada para justificar las decisiones de planificación en cualquier proyecto de evolución de software.
*   **Valor Contextual:** El caso de estudio es el sistema de admisiones de una de las universidades públicas más grandes de América Latina (UNAL). Este contexto es extremadamente relevante para la Universidad Nacional del Altiplano, ya que comparte desafíos similares: sistemas de información críticos (legados o no), necesidad de alta disponibilidad, grandes volúmenes de usuarios en picos de demanda y la obligación de mantener la continuidad operativa durante las actualizaciones tecnológicas.
*   **Valor Tecnológico:** El trabajo aborda de manera profunda y práctica los retos de la evolución incremental. Detalla la aplicación de patrones de software clave como el **Strangler Fig Pattern**, el **API Gateway** y la gestión de la seguridad en un entorno híbrido (sesiones *stateful* en el monolito y tokens *stateless* en microservicios). Esta solución a la coexistencia de modelos de seguridad es una contribución técnica de gran valor para cualquier proyecto de migración que no pueda permitirse una interrupción del servicio (Big Bang).

### **16. Referencias**
Moreno Bernal, S. D. (2022). *Modelo de Evolución Arquitectónica de Monolito a Microservicios para el Sistema de Información ISys de la Dirección Nacional de Admisiones de la Universidad Nacional de Colombia* [Tesis de maestría, Universidad Nacional de Colombia]. Repositorio Institucional UNAL. [https://repositorio.unal.edu.co/handle/unal/81788](https://repositorio.unal.edu.co/handle/unal/81788)