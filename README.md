# Obrix – Agente de Gestión Comercial

## Descripción del proyecto

Obrix es una plataforma orientada a ferreterías, corralones y comercios de materiales para la construcción en Argentina.

Este proyecto consiste en el desarrollo de un agente de inteligencia artificial automatizado con n8n, diseñado para asistir en la gestión y el seguimiento comercial de potenciales clientes de Obrix.

El agente analiza las consultas recibidas, identifica necesidades comerciales, clasifica el nivel de interés y propone respuestas y acciones de seguimiento.

## Objetivo

Automatizar parte del proceso de gestión comercial para:

- Registrar potenciales comercios interesados.
- Analizar sus consultas y necesidades.
- Clasificar el nivel de interés comercial.
- Identificar problemas y oportunidades.
- Recomendar soluciones de Obrix.
- Proponer respuestas y próximas acciones.
- Mantener un historial centralizado de seguimiento.

## Arquitectura y tecnologías

- **n8n:** automatización y coordinación del flujo de trabajo.
- **NVIDIA Nemotron:** modelo de inteligencia artificial utilizado por el agente.
- **Supabase:** almacenamiento y recuperación de documentación mediante búsqueda vectorial.
- **Google Gemini Embeddings:** generación de embeddings para consultas documentales.
- **Google Sheets:** registro e historial de seguimiento comercial.

## Funcionamiento del workflow

1. Un Webhook recibe los datos del potencial comercio.
2. Un nodo IF valida que estén presentes el nombre del comercio y la consulta.
3. Se recupera el historial comercial desde Google Sheets.
4. Se combinan los datos recibidos con los antecedentes.
5. El agente de IA analiza la información y consulta la documentación de Obrix mediante RAG.
6. Un Structured Output Parser valida la estructura de la respuesta.
7. Los resultados se registran en Google Sheets.
8. El sistema devuelve una respuesta al origen de la solicitud.

Si los datos obligatorios están incompletos, el sistema devuelve un error HTTP 400 con un mensaje descriptivo.

## Datos procesados

El agente genera los siguientes campos:

- Comercio
- Rubro
- Nivel de interés (ALTO, MEDIO o BAJO)
- Problema detectado
- Solución Obrix
- Respuesta recomendada
- Próxima acción

## Inteligencia artificial y RAG

El agente utiliza recuperación aumentada por generación (RAG) para consultar información documental de Obrix almacenada en Supabase.

Esto permite fundamentar las respuestas en documentación del proyecto y reducir la generación de información comercial no confirmada.

El agente debe evitar inventar precios, comisiones, promociones o condiciones comerciales.

## Estructura del repositorio

```text
obrix-agente-gestion-comercial/
├── README.md
├── workflow/
│   └── obrix-agente-gestion-comercial.json
├── documentacion/
│   └── Obrix_Entrega_Final_Agente_Gestion_Comercial.pdf
├── evidencias/
│   ├── workflow-completo.png
│   ├── ejecucion-exitosa.png
│   └── validacion-error-400.png
└── prompts/
    └── prompt-agente.md
```

## Pruebas realizadas

Se realizaron pruebas para verificar:

- Recepción de datos mediante Webhook.
- Validación de campos obligatorios.
- Respuesta de error HTTP 400 ante datos incompletos.
- Análisis de consultas comerciales mediante IA.
- Consulta de documentación mediante Supabase Vector Store.
- Generación de una salida estructurada.
- Registro de resultados en Google Sheets.

## Documentación

La documentación completa del proyecto se encuentra en la carpeta `documentacion`.

## Autor

Proyecto académico desarrollado sobre el caso de negocio Obrix.
