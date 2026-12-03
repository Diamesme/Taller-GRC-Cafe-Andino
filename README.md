# Taller práctico de gobernanza, riesgo y cumplimiento (GRC) – Café Andino S.A.S.

Repositorio académico que reúne el informe paso a paso del ejercicio realizado con **CISO Assistant Community Edition 4.3.4**, instalado sobre **Kali Linux** mediante Docker.

> **Modalidad de ejecución:** este taller se desarrolló de manera **individual** por Juan Jose Pineda Giraldo. Aunque la guía académica describe una organización del trabajo en pareja, en esta entrega no se atribuyen actividades, revisiones ni commits a un segundo integrante. Las cuentas de Analista de Seguridad, Gerencia General y Auditoría Interna configuradas en CISO Assistant son identidades funcionales simuladas; no representan participantes reales independientes.

## Información académica

- **Caso de estudio:** Café Andino S.A.S.
- **Autor:** Ing. Juan Jose Pineda Giraldo.
- **Institución:** Fundación Universitaria Los Libertadores.
- **Programa:** Maestría en Seguridad de la Información.
- **Asignatura:** Gobernanza.
- **Año:** 2026.
- **Marco principal:** ISO/IEC 27001:2022.
- **Referencia complementaria:** ISO/IEC 27002:2022.

## Objetivo

Documentar el uso de CISO Assistant Community Edition para modelar los componentes iniciales de un Sistema de Gestión de Seguridad de la Información (SGSI) para Café Andino S.A.S., desde la configuración del dominio y el alcance hasta la gestión de activos, el análisis y tratamiento de riesgos, la auditoría de requisitos y la consolidación ejecutiva. El informe explica el procedimiento seguido, las decisiones adoptadas y las limitaciones identificadas.

## Alcance del caso

Café Andino S.A.S. se utiliza como organización de referencia para una operación de comercialización de café mediante canales digitales. El perímetro definido fue **“SGSI - Comercio electrónico y procesos tecnológicos de soporte”**, que comprende los procesos digitales de clientes, pedidos, ventas, inventario y finanzas, junto con los activos tecnológicos que los soportan.

El laboratorio Kali Linux se utilizó como entorno de despliegue de la herramienta; no se registró como activo de Café Andino S.A.S.

## Desarrollo y resultados por fase

| Fase | Trabajo documentado | Resultados principales |
|---|---|---|
| 1. Instalación y configuración inicial | Preparación de Docker y Docker Compose en Kali Linux, despliegue de CISO Assistant, creación del dominio y del perímetro, y configuración de perfiles funcionales. | Dominio **Café Andino S.A.S. - Pineda**, un perímetro del SGSI y perfiles funcionales de administración, análisis, aprobación y lectura/revisión. |
| 2. Contexto y gobierno del SGSI | Registro de cuestiones internas y externas, partes interesadas, objetivos, política y matriz RACI. | 10 cuestiones de contexto (incluido cambio climático), 6 objetivos medibles, política **POL-SI-01**, matriz de partes interesadas **REG-PI-01** y matriz RACI **REG-RACI-01**. Los objetivos quedaron en borrador, la política en progreso y los documentos como documentos de trabajo. |
| 3. Inventario de activos y BIA | Registro de activos primarios y de soporte, dependencias y análisis de impacto al negocio. | 9 activos: 4 principales y 5 de soporte. Se creó **BIA-01** y se valoraron los cuatro activos primarios. Los RTO, RPO y MTD son objetivos propuestos; no se ejecutaron pruebas de recuperación. |
| 4. Evaluación y tratamiento de riesgos | Definición de matriz cualitativa 3×3, registro y valoración de escenarios, controles y tratamientos, y aceptación de riesgos. | Evaluación **RA-01** con 8 escenarios. R-01 a R-07 quedaron con riesgo actual Alto y residual Moderado; R-08 con riesgo actual Moderado y residual Bajo. Se registró **ACEP-01** mediante una cuenta funcional de Gerencia General. El informe advierte una discrepancia: la descripción de la aceptación excluye R-08, pero la relación de escenarios contiene los ocho riesgos. |
| 5. Auditoría, tareas y hallazgo | Creación de auditoría sobre el marco ISO/IEC 27001:2022, evaluación de una muestra de requisitos y registro del plan de acción. | **AUD-01**: 20 requisitos evaluados de los 81 asociados al marco: 10 parcialmente conformes, 10 no conformes y 61 sin evaluar. Se registraron 3 tareas pendientes (**TAR-01**, **TAR-02**, **TAR-03**) y un hallazgo global de gravedad Alta (**FND-01**). |
| 6. Consolidación ejecutiva | Integración de resultados, análisis de decisiones y recomendaciones priorizadas. | Recomendaciones para formalizar la política y responsabilidades, ejecutar los tratamientos pendientes, validar y probar la continuidad, corregir la inconsistencia de ACEP-01 y ampliar la auditoría con evidencias. |

## Contribución al trabajo

El ejercicio se realizó individualmente. Por transparencia, la siguiente tabla identifica la responsabilidad real y deja constancia de que no hubo revisión cruzada entre dos integrantes.

| Fase / producto | Responsable | Contribución realizada | Revisión independiente |
|---|---|---|---|
| Fase 1. Instalación y configuración | Juan Jose Pineda Giraldo | Preparación del entorno, despliegue y configuración inicial de la instancia. | No aplica; ejecución individual. |
| Fase 2. Contexto y gobierno | Juan Jose Pineda Giraldo | Registro de contexto, partes interesadas, objetivos, política y RACI. | No aplica; ejecución individual. |
| Fase 3. Activos y BIA | Juan Jose Pineda Giraldo | Inventario, dependencias y análisis de impacto al negocio. | No aplica; ejecución individual. |
| Fase 4. Riesgos | Juan Jose Pineda Giraldo | Criterios, escenarios, valoraciones, tratamientos y registro de aceptación. | No aplica; ejecución individual. |
| Fase 5. Auditoría y hallazgos | Juan Jose Pineda Giraldo | Evaluación de requisitos, tareas correctivas y hallazgo consolidado. | No aplica; ejecución individual. |
| Fase 6. Consolidación ejecutiva | Juan Jose Pineda Giraldo | Síntesis de resultados, análisis y recomendaciones. | No aplica; ejecución individual. |
| Informe PDF | Juan Jose Pineda Giraldo | Elaboración del informe paso a paso y selección de evidencias. | No hubo coautoría ni revisión cruzada independiente. |
| README y repositorio | Juan Jose Pineda Giraldo | Documentación y publicación del material académico. | No aplica; contribución individual. |
| Video | Pendiente | Se preparará y publicará como producto posterior. | Se indicará la participación real en el video. |

Esta tabla no reemplaza la condición de trabajo en pareja descrita en la guía académica. Expone la modalidad en que efectivamente se desarrolló la actividad.

## Hallazgos y limitaciones relevantes

Los resultados corresponden a una **configuración académica inicial**, no a una certificación ni a una declaración de conformidad de la organización. En particular:

- La política POL-SI-01 no quedó aprobada; los objetivos permanecieron en borrador y los documentos de gobierno son registros de trabajo.
- Los objetivos de recuperación del BIA son propuestos y no han sido probados mediante ejercicios de restauración.
- La aceptación ACEP-01 presenta una diferencia entre la justificación de exclusión de R-08 y los escenarios asociados; debe corregirse antes de usarla como aceptación formal en una organización real.
- La auditoría evaluó 20 de 81 requisitos; los otros 61 quedaron sin evaluar. No se debe interpretar la falta de evaluación como conformidad.
- Las tres tareas del plan de acción quedaron pendientes y el hallazgo FND-01 quedó asignado. Su registro no significa que las acciones correctivas estén implementadas.
- Las cuentas funcionales no demuestran independencia de funciones, aprobación efectiva ni revisión independiente porque la ejecución del ejercicio fue individual.

## Contenido del repositorio

```text
Taller-GRC-Cafe-Andino/
├── README.md
└── Taller_CISO_CafeAndino_PinedaGiraldoJuanJose.pdf
```

El PDF contiene 29 páginas e incorpora el procedimiento de cada fase, las capturas de la instancia utilizada, el análisis de las decisiones y las referencias. Las exportaciones automáticas de CISO Assistant no se incorporaron como sustituto del informe.

## Herramientas y recursos

- **CISO Assistant Community Edition:** <https://github.com/intuitem/ciso-assistant-community>
- **Repositorio complementario de instalación de CISO Assistant:** <https://github.com/lemrei2024/Taller_CISO-Asistent>

  Este último enlace se incluye únicamente como material de referencia para la instalación. **No es el repositorio del taller GRC de Café Andino S.A.S.**
- **Entorno de laboratorio:** Kali Linux, Docker Engine y Docker Compose.

## Referencias

[1] ISO/IEC, *ISO/IEC 27001:2022, Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. Geneva, Switzerland: ISO, 2022.

[2] ISO/IEC, *ISO/IEC 27002:2022, Information security, cybersecurity and privacy protection — Information security controls*. Geneva, Switzerland: ISO, 2022.

[3] Congreso de Colombia, Ley Estatutaria 1581 de 2012, “Por la cual se dictan disposiciones generales para la protección de datos personales”, 17 de octubre de 2012.

[4] Presidencia de la República de Colombia, Decreto 1074 de 2015, Decreto Único Reglamentario del Sector Comercio, Industria y Turismo, 26 de mayo de 2015.

[5] Intuitem, “CISO Assistant Community Edition,” repositorio de software. [En línea]. Disponible en: <https://github.com/intuitem/ciso-assistant-community>. Consultado: 1 dic. 2026.

---

**Nota de transparencia:** este repositorio conserva la autoría y el historial de contribuciones reales. No simula la participación de un segundo integrante ni presenta las cuentas funcionales de la plataforma como usuarios humanos independientes.
