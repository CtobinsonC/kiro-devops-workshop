# kiro-devops-workshop

[![Integración Continua - Lint, Pruebas y Construcción](https://github.com/CtobinsonC/kiro-devops-workshop/actions/workflows/ci.yml/badge.svg)](https://github.com/CtobinsonC/kiro-devops-workshop/actions/workflows/ci.yml)

Workshop de DevOps para aprender a usar Kiro — automatización de pipelines CI/CD con GitHub Actions, Node.js y despliegue en AWS.

## Stack

- **Runtime:** Node.js 20
- **Framework:** Express
- **Testing:** Jest
- **Deploy:** AWS (Lambda / ECS)
- **CI/CD:** GitHub Actions

## Scripts disponibles

| Comando          | Descripción                         |
|------------------|-------------------------------------|
| `npm test`       | Ejecuta las pruebas con Jest        |
| `npm run lint`   | Verifica el código con ESLint       |
| `npm run build`  | Construye el artefacto del proyecto |

## Instalación

```bash
npm ci
```
