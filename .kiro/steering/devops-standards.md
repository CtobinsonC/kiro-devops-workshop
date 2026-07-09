# Estándares DevOps - Equipo Carvajal

Este archivo define los estándares y convenciones que deben seguirse en todos los proyectos del equipo para pipelines de CI/CD, workflows y configuraciones de infraestructura.

---

## 1. Plataforma de CI/CD

- **Todos los pipelines deben implementarse usando GitHub Actions** (`.github/workflows/`).
- No se permite el uso de otras plataformas de CI/CD (Jenkins, CircleCI, etc.) sin aprobación explícita del equipo.

---

## 2. Nomenclatura de Workflows

- Los workflows deben tener **nombres descriptivos en español** usando la clave `name:`.
- El nombre debe reflejar claramente el propósito del workflow.

**Ejemplos correctos:**
```yaml
name: Integración Continua - Validación y Construcción
name: Despliegue a Producción
name: Verificación de Calidad de Código
```

**Ejemplos incorrectos:**
```yaml
name: CI
name: build
name: workflow1
```

---

## 3. Steps Obligatorios en Todo Workflow

Cada workflow de integración/entrega debe incluir los siguientes pasos **en este orden**:

1. **Lint** — Verificación de estilo y calidad estática del código.
2. **Test** — Ejecución de pruebas unitarias e integración.
3. **Build** — Compilación o empaquetado del artefacto.

**Estructura mínima de un job:**
```yaml
jobs:
  validacion:
    name: Lint, Pruebas y Construcción
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Instalar dependencias
        run: npm ci

      - name: Ejecutar Lint
        run: npm run lint

      - name: Ejecutar Pruebas
        run: npm test

      - name: Construir artefacto
        run: npm run build
```

---

## 4. Versión de Node.js

- **Usar Node.js 20 como versión por defecto** en todos los workflows que requieran Node.
- Siempre usar la acción `actions/setup-node@v4` para configurar el entorno.

```yaml
- name: Configurar Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

---

## 5. Manejo de Secrets

- **Todos los secrets deben usar el prefijo `CARVAJAL_`** para identificarlos como propios del equipo.
- Los secrets se referencian en los workflows usando `${{ secrets.CARVAJAL_NOMBRE_DEL_SECRET }}`.
- **Nunca** incluir valores de secrets directamente en el código o en los archivos de workflow.

**Ejemplos de nombres de secrets:**
```
CARVAJAL_NPM_TOKEN
CARVAJAL_DEPLOY_KEY
CARVAJAL_SLACK_WEBHOOK_URL
CARVAJAL_DOCKER_PASSWORD
CARVAJAL_SONAR_TOKEN
```

**Uso correcto en workflow:**
```yaml
env:
  NPM_TOKEN: ${{ secrets.CARVAJAL_NPM_TOKEN }}
```

---

## 6. Notificación a Slack en Caso de Fallo

- **Todo workflow debe incluir una notificación a Slack cuando ocurra un fallo**, usando el secret `CARVAJAL_SLACK_WEBHOOK_URL`.
- La notificación debe ejecutarse con la condición `if: failure()` para que solo se active ante errores.
- El mensaje debe identificar el repositorio, rama, autor y enlace a la ejecución fallida.

**Step de notificación estándar:**
```yaml
- name: Notificar fallo en Slack
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    payload: |
      {
        "text": ":red_circle: *Fallo en el pipeline*",
        "blocks": [
          {
            "type": "section",
            "text": {
              "type": "mrkdwn",
              "text": ":red_circle: *Fallo en el pipeline*\n*Repositorio:* ${{ github.repository }}\n*Rama:* ${{ github.ref_name }}\n*Autor:* ${{ github.actor }}\n*Workflow:* ${{ github.workflow }}\n*Ver detalles:* <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|Ver ejecución>"
            }
          }
        ]
      }
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.CARVAJAL_SLACK_WEBHOOK_URL }}
    SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

---

## 7. Ejemplo de Workflow Completo

El siguiente es un ejemplo de workflow que cumple con todos los estándares definidos:

```yaml
name: Integración Continua - Validación y Construcción

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  validacion:
    name: Lint, Pruebas y Construcción
    runs-on: ubuntu-latest

    steps:
      - name: Obtener código fuente
        uses: actions/checkout@v4

      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Instalar dependencias
        run: npm ci

      - name: Ejecutar Lint
        run: npm run lint

      - name: Ejecutar Pruebas
        run: npm test

      - name: Construir artefacto
        run: npm run build

      - name: Notificar fallo en Slack
        if: failure()
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": ":red_circle: *Fallo en el pipeline*",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": ":red_circle: *Fallo en el pipeline*\n*Repositorio:* ${{ github.repository }}\n*Rama:* ${{ github.ref_name }}\n*Autor:* ${{ github.actor }}\n*Workflow:* ${{ github.workflow }}\n*Ver detalles:* <${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}|Ver ejecución>"
                  }
                }
              ]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.CARVAJAL_SLACK_WEBHOOK_URL }}
          SLACK_WEBHOOK_TYPE: INCOMING_WEBHOOK
```

---

## Resumen de Checklist

Antes de hacer merge de cualquier workflow, verificar que cumple con:

- [ ] Usa GitHub Actions
- [ ] El campo `name:` está en español y es descriptivo
- [ ] Incluye steps de lint, test y build (en ese orden)
- [ ] Node.js configurado en versión 20
- [ ] Los secrets usan el prefijo `CARVAJAL_`
- [ ] Incluye notificación a Slack con `if: failure()`
