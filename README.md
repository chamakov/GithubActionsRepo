# 🚀 GitHub Actions Tricks & Best Practices

¡Bienvenido a mi repositorio de trucos, mejoras y buenas prácticas para GitHub Actions!

## 📋 Descripción

Este repositorio es una colección de técnicas y estrategias para optimizar workflows de GitHub Actions. Aquí encontrarás ejemplos prácticos y reales que te ayudarán a:

- ⚡ Reducir tiempos de ejecución en tus pipelines de CI/CD
- 💰 Ahorrar minutos de GitHub Actions (y dinero)
- 🔧 Implementar mejores prácticas en tus workflows
- 📚 Aprender trucos avanzados para mejorar tu flujo de trabajo

---

## 🛠️ Workflows Actuales

### 🚀 Optimized CI Pipeline

**Archivo:** [`.github/workflows/mejora-tiempos-de-ejecución.yaml`](.github/workflows/mejora-tiempos-de-ejecución.yaml)

Este workflow demuestra varias técnicas de optimización aplicadas en conjunto para crear un pipeline eficiente.

#### 📝 Descripción

Pipeline de CI optimizado que implementa múltiples estrategias para reducir tiempos de ejecución y costos. El workflow realiza validación, linting, testing y deployment con las mejores prácticas aplicadas.

#### ⚙️ Triggers

- **Push:** Se ejecuta en commits a la rama `main` (excepto archivos `.md` y carpeta `docs/`)
- **Pull Request:** Se ejecuta en PRs hacia `main` (excepto archivos `.md` y carpeta `docs/`)

#### 🎯 Trucos Implementados

##### 1️⃣ **Concurrency Groups**
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```
**Beneficio:** Si realizas un nuevo commit mientras el workflow anterior se está ejecutando, GitHub cancela automáticamente la ejecución antigua, ahorrando minutos innecesarios.

##### 2️⃣ **Caching Nativo de Node.js**
```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```
**Beneficio:** Cachea automáticamente `node_modules` usando el método moderno integrado en `actions/setup-node@v4`, evitando descargas repetidas de dependencias.

##### 3️⃣ **Path Filters**
```yaml
on:
  push:
    paths-ignore:
      - '**.md'
      - 'docs/**'
```
**Beneficio:** Evita ejecutar el workflow cuando solo cambian archivos de documentación, ahorrando recursos en cambios que no afectan el código.

##### 4️⃣ **Reusable Workflows**
```yaml
deploy-production:
  uses: ./.github/workflows/deploy-template.yml
  with:
    environment: production
  secrets: inherit
```
**Beneficio:** Permite centralizar lógicas complejas en workflows reutilizables que pueden compartirse entre múltiples repositorios.

##### 5️⃣ **Fail Fast con Linting**
```yaml
- name: Lint Code
  run: npm run lint
```
**Beneficio:** Ejecuta el linting antes de las pruebas. Si el código está mal formateado, falla rápidamente sin gastar tiempo en build y tests.

#### 📊 Jobs

##### `validate-and-test`
- **Plataforma:** `ubuntu-latest`
- **Pasos:**
  1. Checkout del código
  2. Configuración de Node.js 20 con caché
  3. Instalación de dependencias con `npm ci` (más rápido que `npm install`)
  4. Linting del código
  5. Ejecución de tests

##### `deploy-production`
- **Dependencias:** Requiere que `validate-and-test` complete exitosamente
- **Condición:** Solo se ejecuta en la rama `main`
- **Acción:** Llama a un workflow reutilizable de deployment

---

## 📚 Conceptos Clave

### ¿Por qué `npm ci` en lugar de `npm install`?
- `npm ci` es más rápido y determinista
- Diseñado específicamente para entornos de CI/CD
- Elimina `node_modules` antes de instalar, garantizando consistencia

### ¿Cuándo usar Concurrency Groups?
- Ideal para workflows de CI en PRs activos
- Perfecto cuando los desarrolladores hacen push frecuentes
- Evita ejecutar múltiples builds de la misma rama simultáneamente

### ¿Qué es un Reusable Workflow?
- Workflows que pueden ser llamados desde otros workflows
- Permiten la reutilización de código entre repositorios
- Facilitan el mantenimiento centralizado de lógicas complejas

---

## 🚀 Próximas Mejoras

Este repositorio estará en constante evolución. Algunas ideas para futuras incorporaciones:

- [ ] Matrix strategies para testing en múltiples versiones
- [ ] Artifact caching avanzado
- [ ] Conditional job execution
- [ ] Self-hosted runners optimization
- [ ] Docker layer caching
- [ ] Parallel job execution
- [ ] Environment-specific deployments

---

## 📖 Recursos Adicionales

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Actions Best Practices](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)
- [Workflow Syntax Reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

---

## �‍💻 Autor

**Juan Francisco Ortega Aguilar**

Este repositorio es creado y mantenido por mí como una forma de compartir conocimientos y mejores prácticas con la comunidad de desarrolladores.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conecta_conmigo-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-francisco-ortega-aguilar-044099148/)

¿Tienes preguntas, sugerencias o simplemente quieres conectar? ¡No dudes en contactarme por LinkedIn!

---

## �📄 Licencia

Este repositorio es de código abierto y está disponible para que cualquiera aprenda y mejore sus workflows de GitHub Actions.

---

⭐ Si este repositorio te resulta útil, ¡no olvides darle una estrella!
