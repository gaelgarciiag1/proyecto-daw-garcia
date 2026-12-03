# 01b · Estado del arte (SOTA) de PhishLab

**Proyecto:** PhishLab — plataforma web de aprendizaje antiphishing.  
**Versión:** ampliación H2, 2026-12-03.  
**Método:** revisión de documentación pública, mayoritariamente de los propios proveedores y organizaciones técnicas; no se han probado planes comerciales ni se ha contratado ningún servicio. Las fuentes enlazadas fueron revisadas con asistencia de IA y **deben ser contrastadas personalmente por el alumno antes de la entrega**.

## 1. Problema y preguntas de búsqueda (CE 1c)

**Problema:** existe la necesidad de aprender a identificar intentos de phishing, smishing y páginas fraudulentas practicando con ejemplos seguros y obteniendo información sobre los errores cometidos.

| # | Pregunta | Dónde busqué / fuente principal | Fecha |
|---|---|---|---|
| P1 | ¿Qué opciones de entrenamiento antiphishing se ofrecen ya? | [KnowBe4](https://www.knowbe4.com/products/security-awareness-training) y [Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) | 2026-12-03 |
| P2 | ¿Qué ofrecen las soluciones de concienciación y cómo muestran el progreso? | [Hoxhunt](https://support.hoxhunt.com/hc/en-us/articles/4413899603730-Progressing-in-the-Hoxhunt-Phishing-Training) y [Proofpoint](https://www.proofpoint.com/es/products/security-awareness-training/phishing-simulations) | 2026-12-03 |
| P3 | ¿Qué riesgos debe evitar una aplicación educativa con API? | [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) y [OWASP A01](https://top10.owasp.org/2021/es/A01_2021-Broken_Access_Control/) | 2026-12-03 |
| P4 | ¿Qué tecnologías permiten construir una API web con base de datos? | [Spring REST](https://spring.io/guides/gs/rest-service) y [MDN cliente-servidor](https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview) | 2026-12-03 |
| P5 | ¿Cómo garantizar el uso desde teclado y móvil? | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) y [MDN accesibilidad](https://developer.mozilla.org/es/docs/Learn/Accessibility) | 2026-12-03 |

## 2. Soluciones existentes (CE 1a, 1c, 2a)

| Solución | Para quién | Qué hace | Modelo de precio | Enlace y fecha de acceso | Estado |
|---|---|---|---|---|---|
| KnowBe4 | Empresas | Formación en seguridad y simulaciones de phishing | Comercial; precio según contratación | [KnowBe4](https://www.knowbe4.com/products/security-awareness-training), 2026-12-03 | leído |
| Hoxhunt | Organizaciones | Entrenamiento antiphishing con progresión | Comercial; condiciones por consultar | [Hoxhunt](https://support.hoxhunt.com/hc/en-us/articles/4413899603730-Progressing-in-the-Hoxhunt-Phishing-Training), 2026-12-03 | leído |
| SoSafe | Organizaciones | Formación y simulaciones de phishing/smishing | Comercial; condiciones por consultar | [SoSafe](https://support.sosafe.de/hc/en-us/articles/38268806074781-Phishing-Simulation), 2026-12-03 | leído |
| Proofpoint | Empresas | Simulación de phishing y seguimiento de formación | Comercial; precio según producto | [Proofpoint](https://www.proofpoint.com/es/products/security-awareness-training/phishing-simulations), 2026-12-03 | leído |
| Microsoft Attack Simulation Training | Organizaciones con Microsoft 365 | Simulaciones y campañas de aprendizaje | Incluido en licencias concretas, como Defender for Office 365 P2; no es gratis universalmente | [Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started), 2026-12-03 | leído |
| Gophish | Personal técnico autorizado | Herramienta libre para campañas de simulación, no centrada en juego educativo individual | Código abierto; costes de infraestructura a cargo del usuario | [Gophish GitHub](https://github.com/gophish/gophish), 2026-12-03 | leído |
| Fichas y cuestionarios en papel | Aulas o formación presencial | Casos impresos, respuesta manual y corrección docente | Material elaborado internamente; coste variable de impresión | Método no digital; [material divulgativo INCIBE](https://www.incibe.es/aprendeciberseguridad/phishing), 2026-12-03 | leído |

**Interpretación:** la comparación se refiere a las funcionalidades descritas públicamente. No significa que se hayan probado las herramientas. Los precios comerciales no se estiman sin una tarifa o presupuesto verificable.

## 3. Modelos de negocio (CE 1d, 1e)

| Patrón | Soluciones que lo usan | Ventaja | Riesgo |
|---|---|---|---|
| Suscripción/licencia empresarial | KnowBe4, Hoxhunt, SoSafe y Proofpoint | Soporte, gestión organizativa y contenido especializado | Coste recurrente y dependencia del proveedor |
| Integración en un paquete de licencias | Microsoft Defender for Office 365 | Uso de un entorno ya adoptado por la empresa | Requiere licencias y permisos concretos |
| Código abierto autogestionado | Gophish | Acceso al código y control técnico | Instalación, mantenimiento y uso responsable recaen en quien lo utiliza |
| Formación no digital | Fichas/charlas | Muy fácil de iniciar | Corrección y seguimiento menos automáticos |

**Casos representativos:** KnowBe4 responde a un modelo de venta de formación a organizaciones; Microsoft incorpora simulaciones dentro de un ecosistema de seguridad empresarial; Gophish es una alternativa de software libre dirigida a equipos técnicos. Son modelos distintos del proyecto propuesto.

**Modelo de PhishLab:** aplicación educativa académica sin monetización en la versión inicial. Si se transformara en servicio en el futuro, se estudiarían validación con usuarios, privacidad y viabilidad económica antes de decidir entre gratuidad y licencias para centros.

## 4. Herramientas y tecnologías (CE 2a, 2b)

Criterios comparables: madurez, licencia, gasto incremental para un estudiante, aprendizaje, encaje con DAW. **La elección es de diseño, no una afirmación de que el producto ya está programado.**

| Decisión | Opción | Madurez | Licencia | Coste académico inicial | Curva de aprendizaje | Encaje con el ciclo | Elegida |
|---|---|---|---|---|---|---|---|
| Backend/API | Java 21 + Spring Boot | Alta | Código abierto (framework) | 0 € en local | Media | Alto: Java, arquitectura y SQL | **Sí** |
| Backend/API | Node.js + Express | Alta | Código abierto | 0 € en local | Media | Alto en JavaScript; otra pila de servidor | No |
| Datos | PostgreSQL | Alta | Código abierto | 0 € en local | Media | Alto: base de datos relacional y SQL | **Sí** |
| Datos | MySQL Community | Alta | Edición comunitaria disponible | 0 € en local | Media | Alto: SQL visto en clase | No |
| Interfaz | HTML, CSS y JavaScript sin framework | Alta | Estándares web | 0 € | Baja-media | Muy alto: módulos de cliente e interfaces | **Sí** |
| Interfaz | React | Alta | Código abierto | 0 € en local | Media-alta | Útil, pero añade herramientas y complejidad | No |
| Autenticación | Sesión del lado del servidor + cookie segura | Alta | Implementación propia sobre herramientas abiertas | 0 € | Media | Adecuado a una sola web y API | **Sí** |
| Autenticación | Tokens JWT en navegador | Alta | Implementaciones abiertas | 0 € | Media-alta | Más superficie de gestión y revocación | No en MVP |
| Desarrollo | Entorno local + GitHub para código | Alta | Gratuito para el alcance previsto | 0 € incremental | Baja | Alto y permite pruebas sin pagar alojamiento | **Sí** |
| Despliegue | Hosting comercial en Internet | Variable | Según proveedor | Por presupuestar | Media | Interesa al final, pero no al inicio | No en esta fase |

Fuentes técnicas: [Spring REST](https://spring.io/guides/gs/rest-service), [Node.js](https://nodejs.org/en), [Express](https://expressjs.com/), [PostgreSQL](https://www.postgresql.org/about/), [MySQL Community](https://dev.mysql.com/downloads/mysql/), [MDN](https://developer.mozilla.org/es/docs/Learn_web_development/), [React](https://react.dev/), [OWASP API](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) y [GitHub Pricing](https://github.com/pricing). Consulta de documentación: 2026-12-03. La disponibilidad de planes gratuitos y licencias se deberá comprobar al instalar.

## 5. Hueco y diferenciación (CE 1e)

PhishLab se centrará en una experiencia sencilla en español para **aprendizaje individual**, con simulaciones ficticias visuales, corrección explicada y puntuación. No pretende competir en funciones empresariales con plataformas como KnowBe4 o Microsoft, que ofrecen capacidades de administración y campañas más amplias. Tampoco realizará envío de campañas reales como las herramientas de simulación técnicas. Su valor diferencial es el alcance académico, comprensible y seguro.

## 6. Decisiones derivadas (CE 1e, 1f, 2b)

- **Tipo de proyecto:** plataforma educativa web de entrenamiento antiphishing, alineada con [`01-analisis.md`](01-analisis.md), apartado 3.
- **Requisitos funcionales clave:** RF-02 a RF-07 y RF-09: escenarios, evaluación, niveles, puntos, resultados y API.
- **Límites de seguridad:** RNF-02, RNF-03 y RNF-06: protección de contraseñas y permisos; contenido simulado sin envío real.
- **Decisión de stack:** [ADR 0001](../decisiones/0001-stack-tecnologico.md).
- **Decisión de simulaciones seguras:** [ADR 0002](../decisiones/0002-simulaciones-y-seguridad.md).

## 7. Fuentes y calidad (CE 2a)

| # | Fuente (enlace) | Tipo | Fecha de acceso | Fiabilidad y motivo |
|---|---|---|---|---|
| F1 | [INCIBE sobre phishing](https://www.incibe.es/aprendeciberseguridad/phishing) | Institucional / divulgativa | 2026-12-03 | Alta para describir amenazas; no estima demanda local |
| F2 | [Microsoft Learn - simulaciones](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) | Documentación de producto | 2026-12-03 | Alta para requisitos y funciones de su producto, no para compararse imparcialmente |
| F3 | [KnowBe4](https://www.knowbe4.com/products/security-awareness-training) | Documentación comercial | 2026-12-03 | Media para valorar ventajas, requiere comprobar límites y precios |
| F4 | [Gophish en GitHub](https://github.com/gophish/gophish) | Código y documentación de proyecto abierto | 2026-12-03 | Alta para conocer disponibilidad del código; uso requiere autorización |
| F5 | [Spring - API REST](https://spring.io/guides/gs/rest-service) | Documentación oficial | 2026-12-03 | Alta para la viabilidad técnica del backend |
| F6 | [MDN - modelo cliente-servidor](https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview) | Documentación técnica independiente | 2026-12-03 | Alta para fundamentos de arquitectura web |
| F7 | [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) | Referencia comunitaria de seguridad | 2026-12-03 | Alta para riesgos de API, no sustituye pruebas |
| F8 | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Norma/recomendación técnica | 2026-12-03 | Alta para criterios de accesibilidad |
| F9 | [PostgreSQL](https://www.postgresql.org/about/) | Información del proyecto | 2026-12-03 | Alta para funciones y licencia; no demuestra rendimiento en PhishLab |

## 8. Límites

- No se dispone de precios finales de las soluciones comerciales ni se han utilizado planes de pago.
- No se ha hecho un estudio de mercado con clientes reales ni pruebas de usabilidad, por lo que la demanda y el valor económico son hipótesis.
- No se ha implementado ni medido todavía la solución propuesta; los umbrales son **objetivos** para las pruebas, no resultados conseguidos.
- Las comparaciones de productos proceden de su documentación pública. La revisión personal de enlaces y del material generado con IA sigue pendiente.
- Los costes de trabajo del estudiante y los del posible alojamiento comercial son estimaciones o decisiones futuras, no facturas.

---

## Criterios de evaluación que alimenta este documento (texto literal de la plantilla)

- **1a)** Se han clasificado las empresas del sector por sus características organizativas y el tipo de producto o servicio que ofrecen.
- **1c)** Se han identificado las necesidades más demandadas a las empresas.
- **1d)** Se han valorado las oportunidades de negocio previsibles en el sector.
- **1e)** Se ha identificado el tipo de proyecto requerido para dar respuesta a las demandas previstas.
- **1f)** Se han determinado las características específicas requeridas al proyecto.
- **2a)** Se ha recopilado información relativa a los aspectos que van a ser tratados en el proyecto.
- **2b)** Se ha realizado el estudio de viabilidad técnica del mismo.
