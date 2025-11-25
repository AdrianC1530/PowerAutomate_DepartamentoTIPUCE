# Gestión de Laboratorios - Power Automate ⚡

Este es un sistema automatizado para la gestión y orquestación de los laboratorios del Departamento TI PUCE, construido sobre la plataforma de Microsoft Power Automate. Optimiza procesos administrativos integrándose directamente con bases de datos en Excel.

## ✨ Características

- **Automatización de Procesos**: Ejecución de tareas repetitivas de gestión de laboratorios sin intervención manual constante.
- **Integración con Excel**: Lectura y escritura de datos en tiempo real sobre el archivo maestro de laboratorios.
- **Flujo Robusto**: Manejo de excepciones y lógica condicional para asegurar la integridad de los datos.
- **Reportes Visuales**: Generación de evidencia de ejecución.

## 🛠️ Tecnologías Utilizadas

- **Plataforma**: Microsoft Power Automate.
- **Base de Datos**: Microsoft Excel (Formato `.xlsx`).
- **Control de Versiones**: Git & GitHub.

## ⚙️ Instalación y Configuración

Sigue estos pasos para implementar el flujo en tu entorno:

1.  **Clonar el repositorio**:
    ```bash
    git clone https://github.com/AdrianC1530/PowerAutomate_DepartamentoTIPUCE.git
    ```

2.  **Importar el Flujo**:
    - Abre Power Automate.
    - Importa el archivo `LabManagerFlow_20251125135405.zip` incluido en este repositorio.

3.  **Configurar la Base de Datos**:
    - Ubica el archivo `DB_Laboratorios_Produccion.xlsx` en una ruta local conocida o en OneDrive/SharePoint.
    - **Importante**: Abre el flujo importado en modo edición y actualiza las acciones de Excel para que apunten a la nueva ruta donde guardaste el archivo `.xlsx`.

4.  **Ejecutar**:
    - Realiza una prueba de ejecución para validar la conexión y el funcionamiento correcto.

## 📸 Capturas de Pantalla

Visualización del funcionamiento y estructura del flujo:

| Vista General | Detalle del Flujo |
|:---:|:---:|
| ![Vista General](Captura%20de%20pantalla%202025-11-25%20085620.png) | ![Detalle](Captura%20de%20pantalla%202025-11-25%20085655.png) |

**Ejecución en Progreso:**

![Ejecución](Captura%20de%20pantalla%202025-11-25%20090856.png)

## 📂 Estructura del Proyecto

- `LabManagerFlow_20251125135405.zip`: **Core**. El paquete exportado del flujo de automatización.
- `DB_Laboratorios_Produccion.xlsx`: **Data**. Archivo maestro que contiene la información de los laboratorios.
- `Captura de pantalla...`: **Evidencia**. Imágenes de referencia del funcionamiento.

---
Desarrollado con ❤️ para el Departamento TI PUCE.
