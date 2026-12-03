# 00 · Documento de inicio del proyecto

**Proyecto:** PhishLab — plataforma de aprendizaje antiphishing.  
**Estado:** propuesta académica; funcionalidades todavía previstas, no implementadas.  
**Fecha de esta versión:** 2026-12-03.

## 1. Datos del alumno/a

| Dato | Valor |
|---|---|
| Nombre del autor | Gael García |
| Usuario de GitHub | `gaelgarciiag1` |
| Repositorio | [proyecto-daw-garcia](https://github.com/gaelgarciiag1/proyecto-daw-garcia) |
| Ciclo y curso | DAW, 2.º, curso 2026-2027 |
| Fecha | 2026-12-03 |

## 2. Nombre del proyecto

**PhishLab.** Aplicación web educativa y API REST para practicar cómo detectar mensajes de phishing, SMS fraudulentos y páginas web falsas, sin enviar ataques reales.

## 3. Qué quiero hacer

Quiero desarrollar una plataforma web en la que una persona pueda registrarse, acceder a simulaciones ficticias de correos, SMS y páginas web, y decidir si cada ejemplo es legítimo o fraudulento. La aplicación explicará por qué una respuesta es correcta o incorrecta, permitirá escoger dificultad y guardará los resultados para consultar el progreso. La información se almacenará en una base de datos a través de una API REST. Un administrador podrá mantener los contenidos de entrenamiento. La primera versión será de uso educativo y trabajará con datos de prueba, sin enviar correos o SMS ni solicitar credenciales reales de terceros.

## 4. Problema o necesidad

Muchas personas tienen dificultades para reconocer fraudes digitales. La formación exclusivamente teórica no permite comprobar fácilmente qué señales detecta cada usuario. PhishLab propone ejercicios breves y seguros con explicación inmediata, reforzando los conocimientos mediante práctica. Justificación y fuentes en [`01-analisis.md`](01-analisis.md), apartados 1 y 2.

## 5. Para quién

Estudiantes, particulares y personas que quieran mejorar sus hábitos de ciberseguridad. A futuro podría adaptarse a centros educativos o pequeñas empresas; no forma parte del alcance de la primera versión una implantación empresarial real.

## 6. Funcionalidades principales

| # | Funcionalidad | ¿Imprescindible para la primera versión? |
|---|---|---|
| 1 | Registro, acceso y cierre de sesión | Sí |
| 2 | Simulaciones de correo electrónico, SMS y páginas web | Sí |
| 3 | Clasificación legítimo/fraudulento y explicación de las señales | Sí |
| 4 | Tres niveles de dificultad | Sí |
| 5 | Puntuación e historial/estadísticas personales | Sí |
| 6 | Gestión de las simulaciones por un administrador y eliminación de cuenta | Sí |

## 7. Tecnologías previstas

**Propuesta para validar con el tutor antes de programar:**

| Tecnología | Para qué | Nivel de partida / necesidad de aprendizaje |
|---|---|---|
| HTML5, CSS3 y JavaScript | Interfaz web | Visto en el ciclo; consolidación práctica pendiente |
| Java 21 y Spring Boot | API REST y lógica de negocio | Java visto en el ciclo; Spring Boot por aprender o afianzar |
| PostgreSQL y SQL | Almacenamiento persistente | SQL visto en el ciclo; integración pendiente |
| Git y GitHub | Control de versiones y documentación | Uso inicial ya realizado |
| Postman o equivalente | Pruebas de API | Por practicar |

La decisión comparada y sus riesgos figuran en [`02-diseno.md`](02-diseno.md), apartado 2. Ninguna tecnología implica que el sistema esté ya desarrollado.

## 8. Módulos de 2.º en los que se integra

- [x] Desarrollo web en entorno cliente (0612): pantallas e interacción JavaScript.
- [x] Desarrollo web en entorno servidor (0613): API, validación y persistencia.
- [x] Despliegue de aplicaciones web (0614): publicación, configuración y comprobaciones de seguridad.
- [x] Diseño de interfaces web (0615): accesibilidad, adaptación móvil y navegación.

## 9. Datos y empresas

Proyecto académico individual, no encargado por una empresa. No se utilizarán datos de terceros ni material confidencial de prácticas; para desarrollo y pruebas se emplearán cuentas y mensajes ficticios. Un despliegue público con usuarios reales requeriría resolver previamente los aspectos legales y de privacidad.

## 10. Riesgos y dudas iniciales

Alcance demasiado amplio, tiempo limitado, aprendizaje de autenticación segura, diseño de simulaciones no peligrosas y necesidad de comprobar con pruebas que la API protege los datos de otros usuarios. Se limitará la versión inicial a las funciones de la tabla anterior.

## 11. Qué espero aprender

Diseñar e implementar una API REST completa, aplicar seguridad básica en una plataforma educativa y conectar frontend, backend y base de datos dentro de un mismo proyecto.

---

## Aprobación del tutor

*Este apartado corresponde exclusivamente al tutor; no se marca por adelantado.*

| Criterio mínimo | Cumple |
|---|---|
| Necesidad real y documentada | ☐ |
| Alcance abordable | ☐ |
| Integra al menos tres módulos de 2.º | ☐ |
| No utiliza datos personales reales de prueba | ☐ |

**Estado:** ☐ Aprobada · ☐ Aprobada con cambios · ☐ Necesita rehacerse  
**Fecha y comentarios:** pendiente de revisión del tutor.
