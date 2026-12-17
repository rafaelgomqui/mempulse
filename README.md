# MemPulse

Agente automatizado de triaje forense de memoria RAM. Proyecto del módulo de Hacking Ético (Curso de Especialización en Ciberseguridad), curso 2026-2027.

Cuando el SIEM lanza una alerta, MemPulse vuelca la memoria del equipo sospechoso, la analiza en local con Volatility 3 y envía al servidor central solo los indicadores de compromiso. El volcado no sale del equipo.

## Estado

Fase F1 (Kick-Off y definición de requisitos). Todavía no hay código ejecutable: el repositorio contiene la documentación de arranque del proyecto.

## Estructura

```
mempulse/
├── docs/            Documento de Inicio de Proyecto (DIP) y diagramas
│   ├── MemPulse_DIP_v1.0.docx
│   ├── MemPulse_DIP_v1.0.pdf
│   └── img/         arquitectura.png, gantt.png, logo.png
├── agent/           Agente Java 21 (a partir de F3)
├── analyzer/        Motor de análisis Python + Volatility 3 (a partir de F3)
├── server/          API REST Spring Boot 3 (a partir de F3)
├── console/         Consola web React + TypeScript (a partir de F4)
└── deploy/          docker-compose y configuración de Nginx (a partir de F6)
```

## Autor

Rafael Gómez Quintero. MemPulse es un proyecto individual.

## Proyecto relacionado

MemPulse se integrará en la fase F5 con el SIEM que desarrolla Carlos Manuel Iglesias Gallardo en un proyecto independiente. Las alertas de ese SIEM llegarán a MemPulse por webhook según el contrato de integración que se acuerde en F2. Hasta entonces, Wazuh actúa como fuente de alertas en el laboratorio.

## Flujo de trabajo Git

- `main` está protegida: el código entra por pull request desde ramas de funcionalidad.
- Una rama por tarea del WBS: `feature/3.4-modulo-procesos`, `docs/1.4-requisitos`.
- Mensajes de commit con el formato `tipo(ámbito): descripción`, por ejemplo `docs(dip): añade requisitos no funcionales`.
- Cada versión del DIP lleva su etiqueta: `v0.1`, `v0.2` ... `v1.0`.

## Aviso legal

Las pruebas de ataque del proyecto se ejecutan solo en el laboratorio propio del equipo, en una red aislada. No uses MemPulse sobre sistemas para los que no tengas autorización expresa.
