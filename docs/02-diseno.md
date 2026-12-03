# 02 · Diseño de PhishLab (RA2)

**Proyecto:** plataforma web de entrenamiento antiphishing con API REST.  
**Autor:** Gael García · **Ciclo:** DAW 2.º, 2026-2027 · **H2:** 21-01-2027.  
**Versión documental:** 2026-12-03.  
**Estado:** propuesta de diseño; no presupone que los componentes, endpoints, pruebas o métricas ya estén implementados. Se han integrado las plantillas de las semanas 3 y 4 en **un único documento**.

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

Se desglosan todos los recursos necesarios para **desarrollar el prototipo en local**. Los recursos ya disponibles se contabilizan con coste incremental 0 €, no como recursos sin valor.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| Trabajo del estudiante | personal | 60 horas (plan estimado) | Análisis, diseño, backend, frontend, pruebas y documentación |
| Ordenador personal ya disponible | material | 1 | Desarrollo, pruebas y almacenamiento local |
| Conexión a Internet ya disponible | material | 1 | Consulta de documentación y GitHub |
| Visual Studio Code o IDE equivalente gratuito | material (software) | 1 | Edición y depuración |
| Java 21 / JDK de distribución abierta | material (software) | 1 | Backend |
| Spring Boot | material (software) | 1 | API REST |
| PostgreSQL | material (software) | 1 | Persistencia |
| Git y GitHub Free | material (software/servicio) | 1 | Repositorio y control de versiones |
| Navegador y herramienta de peticiones HTTP | material (software) | 1 | Pruebas funcionales |
| Almacenamiento local para copias | material | 1 (en equipo existente) | Respaldo de documentación y datos ficticios |

No se incluyen aquí un servidor de producción, dominio de Internet ni suscripciones externas, pues su contratación aún no se ha decidido.

## 6. Presupuesto (CE 2f)

**Criterio contable:** presupuesto **económico orientativo** de trabajo propio y **desembolso de caja real**. La hora de trabajo se valora de manera hipotética en 10 € para mostrar el esfuerzo del proyecto; **no es un salario, una tarifa de mercado comprobada ni dinero que se vaya a pagar**. Para equipo, conexión y software ya disponibles, el coste adicional presupuestado es 0 €. La ausencia de gastos nuevos no elimina su valor o posibles costes futuros.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Trabajo personal (valoración hipotética, no pagada) | 60 h | 10 €/h | 600 € | **Estimación propia**, no precio externo; 2026-12-03 |
| Ordenador personal existente | 1 | 0 € incremental | 0 € | **Recurso propio existente**, sin compra nueva; 2026-12-03 |
| Conexión a Internet existente | 1 | 0 € incremental | 0 € | **Conexión existente**, sin contrato nuevo; 2026-12-03 |
| IDE gratuito | 1 | 0 € | 0 € | [VS Code](https://code.visualstudio.com/), 2026-12-03, leído |
| JDK abierto | 1 | 0 € | 0 € | [Eclipse Temurin](https://adoptium.net/), 2026-12-03, leído |
| Spring Boot | 1 | 0 € licencia | 0 € | [Spring Boot](https://spring.io/projects/spring-boot), 2026-12-03, leído |
| PostgreSQL | 1 | 0 € licencia | 0 € | [PostgreSQL](https://www.postgresql.org/about/), 2026-12-03, leído |
| Git + GitHub Free | 1 | 0 € para el alcance previsto | 0 € | [GitHub Pricing](https://github.com/pricing), 2026-12-03, leído |
| Navegador y herramienta HTTP gratuita | 1 | 0 € | 0 € | [Bruno API Client](https://www.usebruno.com/), 2026-12-03, leído |
| Copias en almacenamiento local existente | 1 | 0 € incremental | 0 € | **Recurso propio existente**; 2026-12-03 |
| **Total económico estimado** | | | **600 €** | Incluye 600 € de trabajo no remunerado |
| **Gasto en efectivo previsto para arrancar** | | | **0 €** | No incluye alojamiento externo eventual |

El presupuesto se actualizará si el estudiante necesita comprar equipo o contratar servicios. El tiempo real se consignará en `docs/registro-tutoria.md`, no se dará por ejecutado el estimado.

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** **0 € de desembolso nuevo**, porque se utilizarán recursos disponibles y software sin coste de licencia en el alcance académico. **Valor económico estimado de la dedicación:** 600 € (aportación personal no monetaria).

| Origen del dinero o aportación | Cantidad | Condiciones |
|---|---|---|
| Aportación personal en tiempo de trabajo | 600 € de valoración no monetaria | 60 horas planificadas a 10 €/h teóricos; no se recibe ni se paga dinero |
| Equipo, conexión y almacenamiento ya disponibles | 0 € de desembolso adicional | Uso de recursos existentes; no hay compra nueva prevista |
| Capital externo, créditos o subvenciones | 0 € | No se solicitan ni se consideran garantizados |
| **Financiación monetaria necesaria al inicio** | **0 €** | Sin contratación de hosting externo en esta fase |

**Aclaración:** los 600 € son una estimación del trabajo realizado por el propio estudiante, **no una subvención ni financiación bancaria**. Si se publica una versión real, deberán investigarse precios de alojamiento y condiciones legales antes de rehacer este apartado.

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

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["Usuario o administrador"] --> N["Navegador: HTML + CSS + JavaScript"]
    N -->|"HTTP / JSON"| C["API REST: controladores Spring Boot"]
    C --> S["Servicios: validación, simulaciones y puntuación"]
    S --> A["Autenticación y autorización"]
    S --> R["Repositorios de persistencia"]
    R --> B[("PostgreSQL")]
```

**Cómo leerlo:** la interfaz realiza solicitudes HTTP y la API decide qué puede hacer cada usuario. Los servicios aplican reglas y permisos y guardan datos mediante repositorios. **La verificación de permisos y la puntuación se hacen en el servidor**, no solo en el navegador.

**Contrato REST propuesto (rutas orientativas, no endpoints ya desarrollados):**

| Método y ruta propuesta | Función | Acceso |
|---|---|---|
| `POST /api/auth/register` | Crear usuario de prueba | Público |
| `POST /api/auth/login` | Iniciar sesión | Público |
| `POST /api/auth/logout` | Cerrar sesión | Autenticado |
| `GET /api/me` | Consultar perfil propio | Usuario |
| `DELETE /api/me` | Eliminar cuenta y resultados propios | Usuario |
| `GET /api/simulaciones?tipo=&nivel=` | Listar simulaciones sin revelar la solución | Usuario |
| `GET /api/simulaciones/{id}` | Ver escenario ficticio sin respuesta correcta | Usuario |
| `POST /api/respuestas` | Registrar una respuesta y devolver corrección/puntos | Usuario |
| `GET /api/me/estadisticas` | Consultar estadísticas propias | Usuario |
| `POST /api/admin/simulaciones` | Crear simulación | Administrador |
| `PUT /api/admin/simulaciones/{id}` | Modificar simulación | Administrador |
| `DELETE /api/admin/simulaciones/{id}` | Eliminar simulación | Administrador |

**Regla de puntuación:** una única respuesta computable por pareja usuario-simulación, con restricción de unicidad en la base de datos y comprobación transaccional en backend. Una respuesta correcta suma 10 puntos, incorrecta 0; reintentos no duplican puntuación. La información sobre legitimidad y señales explicativas solo se revela cuando se registra o consulta el resultado autorizado.

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o{ RESPUESTA : "realiza"
    SIMULACION ||--o{ RESPUESTA : "recibe"
    USUARIO {
        int id PK
        string email UK
        string password_hash
        string rol
        datetime creado_en
    }
    SIMULACION {
        int id PK
        string tipo
        string nivel
        string titulo
        text contenido_ficticio
        boolean es_fraude
        text explicacion
    }
    RESPUESTA {
        int id PK
        int usuario_id FK
        int simulacion_id FK
        boolean marcado_como_fraude
        boolean acertada
        int puntos
        datetime respondida_en
    }
```

**Cómo leerlo:** una persona puede realizar muchas respuestas y una simulación puede recibir respuestas de distintas personas. Cada respuesta pertenece a un usuario y a una simulación. El correo se usa para la autenticación, la contraseña **no se almacena en texto plano** y el rol distingue usuario/administrador.

**Restricciones previstas:** `USUARIO.email` único; pareja `(usuario_id, simulacion_id)` única en `RESPUESTA`; cascada o borrado controlado de respuestas al eliminar usuario; validación de `tipo` (correo/SMS/web) y `nivel` (fácil/medio/difícil). Los datos de ejemplos serán ficticios. El perfil calcula los totales a partir de respuestas existentes, evitando duplicar datos derivados.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Inicio y acceso | Visitante | Descripción, registro e inicio de sesión | RF-01, RNF-04, RNF-05 |
| Catálogo | Usuario | Selección por tipo de simulación y dificultad | RF-02, RF-05 |
| Ejercicio | Usuario | Mensaje o página ficticia y dos opciones de clasificación | RF-02, RF-03, RNF-06 |
| Resultado | Usuario | Acierto/error y explicación de las señales | RF-04, RF-06 |
| Perfil y progreso | Usuario | Puntos, aciertos, errores y porcentaje; eliminación de cuenta | RF-07, RF-11 |
| Administración | Administrador | Alta, listado, edición y baja de simulaciones | RF-08, RNF-03 |

```mermaid
flowchart LR
    I["Inicio"] -->|"Registro o acceso"| L["Sesión iniciada"]
    L --> C["Catálogo"]
    C -->|"Elegir tipo y nivel"| E["Ejercicio"]
    E -->|"Clasificar mensaje"| R["Resultado explicado"]
    R -->|"Otro ejercicio"| C
    L --> P["Perfil y estadísticas"]
    P --> C
    L -->|"Solo rol administrador"| A["Gestión de simulaciones"]
```

**Cómo leerlo:** la persona inicia sesión, selecciona una simulación, responde y recibe la explicación; puede repetir con otra simulación o mirar sus estadísticas. Las funciones de administración se muestran solo a perfiles autorizados **y se protegen también en el backend**.

**Criterios visuales previstos:** diseño adaptado a 360 y 1280 píxeles sin desplazamiento horizontal, estructura semántica y formularios con etiquetas, manejo por teclado, mensajes de error comprensibles y contraste revisado con herramientas de accesibilidad.

## 9. Calidad a controlar (CE 2i)

Los siguientes son **umbrales para aceptar el prototipo**, no mediciones realizadas. Se relacionan con el análisis inicial y se comprobarán cuando exista código.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Rendimiento (RNF-01) | Al menos 95 de 100 consultas de lectura resuelven en **≤ 2 s** con 10 usuarios concurrentes en el entorno local | Prueba de carga documentada, anotando hardware y tiempos |
| Autenticación (RNF-02) | **0** contraseñas en texto plano; hash seguro con sal. En publicación, HTTPS obligatorio | Inspeccionar base de datos con usuarios ficticios, verificar configuración de hash y URL HTTPS |
| Autorización (RNF-03) | **0** accesos permitidos a datos ajenos o rutas de administración sin permiso | Pruebas negativas: 401 si falta sesión y 403 si no hay rol; comprobar propiedad de resultados |
| Adaptación móvil (RNF-04) | **0** pantallas principales con desplazamiento horizontal a 360 y 1280 px | Herramientas de desarrollador de navegador |
| Accesibilidad (RNF-05) | Todas las tareas principales operables solo con teclado y todos los campos con etiqueta accesible | Recorrido Tab/Enter, revisión manual y comprobación automática complementaria |
| Seguridad educativa (RNF-06) | **0** correos/SMS enviados; **0** enlaces activos fraudulentos y **0** formularios para recoger claves reales de terceros | Revisión de simulaciones, tráfico saliente y controles del contenido |
| Corrección de resultados (RF-06 y RF-07) | 2 aciertos y 1 error producen 20 puntos, 3 respuestas y 66,67 % de aciertos; reenvío no suma puntos | Test automatizado y consulta de estadísticas |
| Persistencia (RF-10) | Los datos ficticios permanecen después de reiniciar la API | Crear datos de prueba, reiniciar y consultar la base |
| Trazabilidad de cambios | Todos los cambios importantes documentados mediante commit/PR; sin secretos | Revisar historial, PR y lista de privacidad antes de publicar |

**Estado de comprobación:** pendiente de implementar y ejecutar pruebas. Sus resultados y evidencias se añadirán en el hito de desarrollo/pruebas; no se marcarán como superados antes de medirlos.
