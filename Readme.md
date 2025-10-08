# 💻 Asistente de Soporte Técnico – Copilot Studio

Este proyecto consiste en la creación de un **agente de soporte técnico interno** desarrollado en [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/).  
El agente fue diseñado para **ayudar a los empleados en la resolución de problemas comunes de TI**, como recuperación de contraseñas, errores de conexión o instalación de programas, manteniendo una comunicación clara y profesional.

---

## 🌱 Concepto y Propósito

El objetivo principal del agente es **servir como punto de ayuda inicial** para los empleados que presentan inconvenientes técnicos.  
No reemplaza a los profesionales de TI, sino que **orienta, guía y canaliza los casos según su nivel de complejidad**.

**Funciones principales:**
- Brindar asistencia básica para temas como contraseñas, accesos o conectividad.
- Explicar los procedimientos de reporte de incidentes.
- Enviar enlaces o recursos útiles según la solicitud del usuario.
- Reforzar las políticas de la empresa sobre uso de equipos y software.

---

## 🧠 Estructura y Configuración del Agente

### 1. Creación y Configuración Inicial

El agente fue creado en Copilot Studio con el nombre **"Asistente de Soporte Técnico"**, idioma principal **español**, y con la orquestación de IA generativa habilada para mejorar la comprensión de las solicitudes.

**Pantalla de configuración inicial:**

![Instrucciones](images/2.png)

**Descripción del agente:**
> Asistente virtual que brinda soporte técnico básico a empleados, ayudando a resolver problemas comunes de acceso, software, red y herramientas corporativas, y guiando en el reporte de incidentes o solicitudes de soporte técnico, sin reemplazar al área de TI.

---

### 2. Pautas y Límites del Agente

Se definieron **instrucciones de comportamiento** que garantizan la coherencia y la seguridad en las respuestas:


![Instrucciones parte 2](images/3.png)

**Resumen de las pautas:**
- No realizar acciones que comprometan la seguridad o configuración de los sistemas.  
- Mantener un tono profesional y empático.  
- Priorizar la resolución de problemas simples y derivar los casos complejos.  
- Respetar la confidencialidad de la información.  
- Evitar tecnicismos innecesarios y responder solo en español.

---

## 💬 Tema Principal: Restablecer Contraseña

El tema **"Restablecer Contraseña"** fue desarrollado para guiar a los empleados en el proceso de recuperación de acceso a su cuenta corporativa.

El flujo del tema incluye:
- **Un mensaje informativo** con los pasos para restablecer la contraseña.  
- **Una pregunta condicional**, que permite al usuario solicitar el enlace directo al portal de recuperación.  
- **Un manejo de respuesta** según la elección del usuario (si/no).

**Vista del flujo de conversación:**

![Flujo Restablecer Contraseña](images/7.png)

---

## ⚙️ Acción y Flujo del Agente

Para ampliar las capacidades del asistente, se diseñó un **flujo tipo “Agent Tool”**, que permite responder y ejecutar acciones dentro del tema.

El flujo fue creado y activado con la siguiente configuración:

![Flujo del Agente](images/6.png)

**Descripción del flujo:**
> When an agent calls the flow and send back a response.

---

## 📑 Base de Conocimiento: *soporte.txt*

El agente se complementa con una base de conocimiento llamada **`soporte.txt`**, donde se especifican las políticas y procedimientos del área de TI:

**Contenido del archivo:**
- Horario de atención: lunes a viernes (8:00 a.m. a 6:00 p.m.)  
- Canal de contacto: portal de soporte o Teams para casos urgentes  
- Mantenimiento preventivo: cada tres meses  
- No se permiten programas personales en los equipos corporativos  

El agente fue configurado para **responder exclusivamente según el contenido del archivo**, sin buscar información externa.

---

## 🧩 Tecnologías y Herramientas Utilizadas

| Herramienta | Descripción |
|--------------|-------------|
| **Microsoft Copilot Studio** | Creación, configuración y entrenamiento del agente. |
| **Power Automate (Flujos)** | Ejecución de acciones automáticas dentro del agente. |
| **Archivo TXT** | Fuente de conocimiento para respuestas basadas en políticas de TI. |

---

## 🚀 Resultados y Prueba del Agente

Una vez configurado, el agente fue capaz de:
- Responder preguntas comunes sobre temas de acceso y soporte.  
- Guiar al usuario paso a paso en la recuperación de contraseña.  
- Mostrar enlaces útiles según la respuesta del usuario.  
- Mantener una comunicación clara, empática y profesional.

**Ejemplo de interacción esperada:**
