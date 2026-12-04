# Travel AI Backend

Backend API para un asistente de inteligencia artificial especializado en consultas sobre coberturas y condiciones de planes de asistencia al viajero.

El sistema permite consultar información de planes de distintas compañías, responder preguntas en lenguaje natural y contrastar datos estructurados con las condiciones contractuales correspondientes.

## Objetivo

Desarrollar una API que permita a un asistente de IA responder consultas específicas sobre planes de asistencia al viajero utilizando información almacenada y documentación contractual como fuentes de referencia.

El asistente debe ofrecer respuestas precisas, fundamentadas y verificables, sin inventar información ni realizar recomendaciones comerciales.

## Alcance del MVP

- Consultar coberturas y montos de planes.
- Buscar información sobre prestaciones específicas.
- Consultar condiciones generales, exclusiones y restricciones.
- Comparar coberturas entre dos o más planes.
- Responder preguntas en lenguaje natural.
- Identificar la fuente de cada respuesta.
- Solicitar aclaraciones cuando una consulta sea ambigua.
- Informar cuando no exista información suficiente para responder.

## Arquitectura prevista

- **Python:** lenguaje principal.
- **FastAPI:** framework para la API REST.
- **PostgreSQL:** almacenamiento de compañías, planes y coberturas.
- **pgvector:** búsqueda semántica sobre información documental.
- **LLM:** modelo de lenguaje para interpretar consultas y redactar respuestas.
- **AI Orchestration:** integración y coordinación de herramientas del asistente.

## Funcionalidades del asistente

El backend expondrá herramientas controladas para que el modelo pueda consultar información:

- `search_plans`: buscar planes por nombre o compañía.
- `get_plan_coverages`: obtener las coberturas de un plan.
- `get_coverage_details`: consultar detalles de una prestación.
- `search_conditions`: buscar cláusulas, exclusiones y restricciones.
- `compare_plans`: comparar coberturas entre planes.

El modelo no tendrá acceso directo ni libre a la base de datos. Las consultas se realizarán mediante funciones controladas por el backend.

## Principios del sistema

1. Las respuestas deben basarse en información disponible en la base de datos o documentación.
2. Los importes y límites de cobertura deben respetar los datos originales.
3. Las condiciones generales deben utilizarse para contextualizar coberturas, exclusiones y restricciones.
4. No se deben asumir coberturas que no estén expresamente documentadas.
5. Ante información contradictoria o insuficiente, el asistente debe indicarlo.
6. El sistema informa y compara; no recomienda ni selecciona planes.

## Estado del proyecto

**Etapa:** Desarrollo inicial del MVP.

La estructura definitiva de módulos, endpoints y servicios se irá incorporando a medida que avance el desarrollo.
