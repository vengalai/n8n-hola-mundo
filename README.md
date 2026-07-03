# Instalación de n8n y Primer Workflow "Hola Mundo"

## Integrante

- Santiago Morantes

---

# Método de instalación utilizado

**Instalación Local utilizando Node.js y npm.**

---

# Objetivo

Instalar correctamente n8n.

---

# Requisitos previos

Antes de iniciar la instalación fue necesario contar con:

- Windows 10
- Node.js v22 LTS
- npm
- Conexión a Internet

---

# Versiones utilizadas

| Software | Versión |
|----------|----------|
| Node.js | 22.x LTS |
| npm | 11.16.0 |
| n8n | 1.97.1 |

---

# Proceso de instalación

## 1. Verificación de Node.js

Se verificó la instalación ejecutando:

node -v
npm -v

### Evidencia

![Instalación inicial](img/01-instalacion-node-n8n.webp)

## 2. Problemas 

Al instalar inicialmente n8n

### Evidencia

![Error isolated-vm](img/02-error-isolated-vm.png)

### Evidencia

![Error LangChain](img/03-error-langchain.png)


## 3. Ejecución

Se inició n8n mediante:

```bash
n8n
```

El sistema inició correctamente y abrió automáticamente el editor web en:

```
http://localhost:5678
```
### Evidencia

![Registro de usuario](img/04-registro-n8n.webp)

se ingreso coreectamente

### Evidencia

![Dashboard principal](img/05-dashboard.webp)

Se creó un workflow.

### Workflow vacío

![Workflow vacío](img/06-workflow-vacio.webp)

se configuro el set.
### Configuración

![Configuración del nodo](img/07-configuracion-set.webp)

el nodo genera el mensaje.

### Resultado

![Resultado del nodo](img/08-resultado-set.webp)

### Workflow completo

![Workflow final](img/09-workflow-final.webp)
---

# Problemas encontrados

Durante la instalación se presentaron varios inconvenientes.

## Problema 1

Al instalar inicialmente n8n utilizando Node.js 24 aparecieron errores relacionados con:

- isolated-vm
- Visual Studio Build Tools

### Solución

Se cambió la versión de Node.js.

---

## Problema 2

Posteriormente aparecieron errores relacionados con:

```
Package subpath './utils/uuid'
```

y

```
Command "start" not found
```

### Solución

Se eliminó la instalación anterior de n8n, se limpió la caché de npm y se reinstaló una versión estable.

---

## Problema 3

Después de instalar n8n correctamente apareció el mensaje:

```
Your Node.js version 24.18.0 is currently not supported
```

### Solución

Se instaló Node.js 22 LTS, versión compatible con n8n 1.97.1.

Finalmente la aplicación inició correctamente.

---

# Workflow "Hola Mundo"

Se creó un workflow sencillo compuesto por dos nodos.

## Nodo 1 — Manual Trigger

Este nodo inicia manualmente la ejecución del workflow cuando el usuario presiona el botón **Execute Workflow**.

## Nodo 2 — Edit Fields (Set)

Este nodo genera una salida con el siguiente mensaje:

```
Hola mundo desde n8n
```

Este mensaje confirma que el flujo fue ejecutado correctamente.

---

# Explicación de los nodos

## Manual Trigger

Permite iniciar manualmente la ejecución del flujo.

## Edit Fields (Set)

Crea un nuevo campo llamado **Mensaje** cuyo valor es:

```
Hola mundo desde n8n
```

Este nodo se utiliza para construir información que posteriormente puede enviarse a otros servicios o sistemas.

---

# Reflexión técnica

## ¿Qué fue lo más difícil de la instalación?

Lo más complejo fue resolver las incompatibilidades entre algunas versiones de Node.js y n8n, además de identificar los errores generados por dependencias durante la instalación.

---

## ¿Qué ventajas tiene n8n?

- Automatiza procesos repetitivos.
- Posee una interfaz gráfica intuitiva.
- Permite integrar múltiples servicios.
- Reduce tiempo en tareas manuales.
- Es de código abierto.

---

## ¿Qué diferencia encontraron entre Docker y la instalación local?

La instalación local es más sencilla para comenzar a aprender y desarrollar pequeños proyectos. Docker ofrece un entorno más aislado y estable, siendo una mejor alternativa para ambientes de producción.

---

## ¿Para qué casos reales usarían automatización?

- Envío automático de correos.
- Integración entre aplicaciones.
- Procesamiento de formularios.
- Generación de reportes.
- Notificaciones automáticas.
- Sincronización de bases de datos.

---

## ¿Qué les gustaría automatizar en el futuro?

Me gustaría automatizar procesos relacionados con inteligencia artificial, asistentes virtuales, gestión automática de información y conexión entre diferentes plataformas web.

---

# Conclusión

La actividad permitió comprender el funcionamiento básico de n8n, aprender el proceso de instalación local, solucionar problemas de compatibilidad entre versiones de Node.js y crear un primer workflow funcional de automatización. Además, se adquirieron conocimientos sobre la estructura de los flujos de trabajo y el potencial de la automatización para optimizar tareas repetitivas.