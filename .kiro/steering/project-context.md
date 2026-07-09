# Contexto del Proyecto

## Propósito

Este proyecto es un **workshop de DevOps para aprender a usar Kiro**, el entorno de desarrollo con IA de AWS. El objetivo es practicar la creación de pipelines de CI/CD, automatización de tareas y buenas prácticas de desarrollo usando las capacidades de Kiro.

---

## Stack Tecnológico

| Componente     | Tecnología         |
|----------------|--------------------|
| Runtime        | Node.js 20         |
| Framework web  | Express            |
| Testing        | Jest               |
| Deploy target  | AWS (Lambda o ECS) |

### Node.js + Express

- El servidor está construido con **Express** como framework HTTP.
- Seguir las convenciones estándar de Express para rutas, middlewares y manejo de errores.
- Usar `npm ci` para instalar dependencias en entornos de CI.

### Jest

- Todos los tests se escriben con **Jest**.
- Los archivos de test siguen el patrón `*.test.js` o `*.spec.js`.
- Comando para correr tests: `npm test`
- Comando para lint: `npm run lint`
- Comando para build: `npm run build`

### AWS como destino de despliegue

El proyecto puede desplegarse en dos targets de AWS:

- **AWS Lambda**: Para funciones serverless. Considerar el tamaño del bundle, cold starts y límites de ejecución.
- **AWS ECS**: Para contenedores. Considerar la creación de Dockerfile, configuración de tareas y servicios ECS.

Cuando se genere código o configuración relacionada con el despliegue, tener en cuenta ambas opciones y preguntar cuál aplica si no está claro en el contexto.

---

## Preferencias de Comunicación

- **Responder siempre en español**, tanto en explicaciones como en comentarios de código, nombres de workflows y documentación generada.
- Usar terminología técnica en inglés cuando sea el estándar de la industria (ej: `handler`, `middleware`, `deploy`, `pipeline`), pero las explicaciones y contexto deben estar en español.

---

## Notas para Kiro

- Al sugerir o generar código, tener en cuenta que el contexto es de aprendizaje: incluir comentarios explicativos cuando sea útil.
- Priorizar ejemplos prácticos y concretos sobre soluciones muy abstractas.
- Los workflows de GitHub Actions deben seguir los estándares definidos en `devops-standards.md`.
