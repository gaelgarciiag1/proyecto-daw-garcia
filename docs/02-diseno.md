# 02 · Diseño de PhishLab (RA2)

**Proyecto:** plataforma web de entrenamiento antiphishing con API REST.  
**Autor:** Gael García · **Ciclo:** DAW 2.º, 2026-2027 · **H2:** 21-01-2027.  
**Versión documental:** semana 3 (26-11 a 03-12-2026).  
**Estado:** propuesta de diseño de semana 3 (apartados 1 a 4 y 8.1 completos). No presupone que los componentes o pruebas ya estén implementados.

## 1. Información recopilada (CE 2a)

Las fuentes se han consultado para preparar este borrador con ayuda de IA. **Estado `leído`** significa que se revisó contenido público durante esa consulta; el alumno debe abrir personalmente las fuentes antes de presentar la versión final. Por cada tema se incluyen **al menos dos entidades independientes**.

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado |
|---|---|---|---|---|
| Necesidad de educar sobre phishing | Los fraudes buscan que las personas confíen en mensajes o enlaces falsos; la formación ayuda a identificar señales. | [INCIBE](https://www.incibe.es/aprendeciberseguridad/phishing) | 2026-12-03 | leído |
| Necesidad de educar sobre phishing | Existen ejercicios de simulación benigna con seguimiento de formación; sirve para comparar enfoques. | [Microsoft Learn](https://learn.microsoft.com/en-us/defender-office-365/attack-simulation-training-get-started) | 2026-12-03 | leído |
| Arquitectura de la API | Un servicio Spring puede gestionar peticiones HTTP y responder en JSON. | [Spring REST](https://spring.io/guides/gs/rest-service) | 2026-12-03 | leído |
| Arquitectura de la API | El navegador actúa como cliente y el servidor procesa y devuelve recursos, incluidos JSON. | [MDN cliente-servidor](https://developer.mozilla.org/es/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview) | 2026-12-03 | leído |
| Seguridad y autenticación | Las comprobaciones de permisos deben realizarse en la API y en cada objeto solicitado. | [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) | 2026-12-03 | leído |
| Seguridad y autenticación | El control de acceso no puede basarse únicamente en ocultar botones del navegador. | [OWASP A01](https://top10.owasp.org/2021/es/A01_2021-Broken_Access_Control/) | 2026-12-03 | leído |
| Accesibilidad | El contenido debe poder operarse con teclado y mantener estructura y etiquetas comprensibles. | [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/) | 2026-12-03 | leído |
| Accesibilidad | HTML semántico facilita formularios y navegación más accesibles. | [MDN accesibilidad](https://developer.mozilla.org/es/docs/Learn/Accessibility) | 2026-12-03 | leído |
| Datos persistentes | PostgreSQL ofrece una base relacional abierta apta para SQL. | [PostgreSQL](https://www.postgresql.org/about/) | 2026-12-03 | leído |
| Datos persistentes | Spring Data proporciona herramientas para acceder a almacenes de datos en aplicaciones Spring. | [Spring Data](https://spring.io/projects/spring-data) | 2026-12-03 | leído |
| Privacidad | Si en el futuro se tratan datos personales reales, habrá obligaciones sobre finalidad, seguridad y derechos. | [RGPD (UE)](https://eur-lex.europa.eu/eli/reg/2016/679/oj?locale=es) | 2026-12-03 | leído |
| Privacidad | La legislación española complementa el RGPD. | [LOPDGDD (BOE)](https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673) | 2026-12-03 | leído |

**Conclusión de la investigación:** la aplicación puede plantearse como plataforma educativa con ejercicios simulados, API REST y persistencia local, siguiendo controles de acceso verificables y sin ejecutar campañas reales. Véase [`01b-sota.md`](01b-sota.md) para alternativas y limitaciones.

## 2. Viabilidad técnica (CE 2b)

Se comparan dos alternativas completas. El sistema será un proyecto académico individual, con presupuesto inicial de licencias de 0 € y preferencia por tecnologías trabajadas en DAW.

| Criterio | Alternativa A: Java 21 + Spring Boot + PostgreSQL | Alternativa B: Node.js + Express + PostgreSQL |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Java y SQL forman parte del trabajo de entorno servidor; Spring requiere aprendizaje adicional | JavaScript se utiliza en entorno cliente; Express requeriría aprender el backend específico |
| Coste incremental de licencias | 0 € usando herramientas abiertas y entorno local | 0 € usando herramientas abiertas y entorno local |
| ¿Cubre mis requisitos? | API REST, validación, capas, acceso a base relacional, autenticación y pruebas | También puede cubrir esas funciones mediante librerías y diseño adecuados |
| Principal riesgo | Curva de aprendizaje de Spring Security y configuración de la aplicación | Gestionar correctamente librerías, autenticación, permisos y estructura del proyecto |
| Facilidad de verificar | Pruebas Java y HTTP, consultas SQL, controles de acceso | Pruebas JavaScript y HTTP, consultas SQL, controles de acceso |
| Encaje con el objetivo académico | Alto: Java, arquitectura por capas, SQL | Alto: JavaScript, API y SQL, pero no reutiliza tanto la práctica de Java |

**Decisión y motivo:** se propone la **alternativa A**. Se complementará con frontend sencillo en HTML, CSS y JavaScript, Git/GitHub y Postman o una herramienta HTTP equivalente. La elección reutiliza conocimientos de Java y SQL y facilita separar responsabilidades en controlador, servicio y repositorio. Antes de empezar a programar se confirmará con el tutor; un cambio de tecnología requerirá actualizar este documento y la ADR correspondiente.

**Viabilidad:** viable como prototipo local si se limita el contenido inicial y se trabaja por fases. No se afirma que exista ya una versión funcional, pruebas ejecutadas o alojamiento contratado. La publicación externa requerirá resolver infraestructura, HTTPS y privacidad.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Interfaz web (HTML/CSS/JavaScript) | Inicio, registro, sesión, catálogo, ejercicio, resultado, perfil y panel de administración | RF-01 a RF-08, RF-11, RNF-04, RNF-05 |
| API REST en Java/Spring Boot | Validación de peticiones, endpoints, códigos HTTP, sesiones y respuestas JSON | RF-01, RF-03, RF-04, RF-06 a RF-11, RNF-01 a RNF-03 |
| Módulo de simulaciones | Escenarios de correo, SMS y páginas ficticias, niveles, respuesta correcta y explicación | RF-02 a RF-05, RNF-06 |
| Módulo de puntuaciones | Registro de una respuesta única por usuario y simulación, cálculo de puntos y resumen | RF-06, RF-07 |
| Persistencia (PostgreSQL) | Tablas de usuarios, simulaciones y respuestas; integridad y borrado vinculado | RF-08 a RF-11 |
| Autorización y seguridad | Roles usuario/administrador, hash de contraseña, validación de sesiones, control de acceso por propietario | RF-01, RF-08, RNF-02, RNF-03 |
| Pruebas y documentación | Casos funcionales, comprobaciones de seguridad, accesibilidad y rendimiento, especificación de API | RF-01 a RF-11, RNF-01 a RNF-06 |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Gestionar cuentas | Un usuario de prueba puede registrarse, acceder, salir y eliminar su cuenta (RF-01, RF-11) |
| OBJ-02 Enseñar a reconocer el fraude digital | Hay una simulación mínima por tipo; permite responder, explica el resultado y muestra 3 dificultades (RF-02 a RF-05, RNF-06) |
| OBJ-03 Medir el progreso | El cálculo asigna 10/0 puntos por simulación única; las estadísticas muestran respuestas, aciertos, errores y porcentaje (RF-06, RF-07) |
| OBJ-04 Gestionar y almacenar datos | El administrador hace CRUD y la API mantiene los datos tras reiniciar (RF-08 a RF-10) |
| OBJ-05 Ofrecer una aplicación segura y fácil de usar | Se superan los umbrales de RNF-01 a RNF-05 descritos en el apartado 9 |

| Entra en el proyecto (MVP) | No entra (y por qué) |
|---|---|
| Registro e inicio/cierre de sesión con datos de prueba | Registro con servicios externos (añade dependencia y complejidad) |
| Ejercicios ficticios de correo, SMS y páginas | Campañas enviadas a correos o móviles reales (fuera del objetivo y mayor riesgo) |
| Niveles, explicaciones, resultados y perfil | Análisis de mensajes reales de terceros (más datos sensibles y complejidad) |
| CRUD para administrador | Panel multiempresa, facturación o licencias comerciales (no necesario en prototipo) |
| API REST y base relacional | Integraciones con servicios antiphishing externos (no imprescindibles) |
| Pruebas y demostración local | Garantías de disponibilidad empresarial o despliegue productivo (fuera del alcance académico inicial) |

**Alcance de seguridad:** contenido totalmente ficticio, sin formularios de captura de credenciales de servicios de terceros y sin enlaces activos a dominios fraudulentos. La respuesta correcta se almacena en el servidor y no debe enviarse al navegador antes de que el usuario responda.

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["Usuario: aprende y consulta resultados"] -->|"Navegador web"| P["PhishLab"]
    A["Administrador: mantiene simulaciones"] -->|"Panel web"| P
    P -->|"Guarda y consulta datos"| B[("Base de datos relacional")]
```

**Cómo leerlo:** el usuario utiliza la web para realizar simulaciones y ver su evolución; el administrador accede a las funciones de gestión. Ambos se comunican con PhishLab, que consulta una base de datos. No hay integraciones externas obligatorias ni envío real de mensajes.

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
