# 🤖 Sistema Inteligente de Procesamiento de Documentos e Integración OCR / Excel

![Estado del Proyecto](https://img.shields.io/badge/Estado-En_Desarrollo-blue)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows_|_Web_|_Móvil-brightgreen)
![Versión](https://img.shields.io/badge/Versión-1.0.0-orange)

Sistema integral impulsado por **Inteligencia Artificial** desarrollado para **DEETI (Integradores de Tecnología)** por **Soluciones Tecnológicas del Sureste**. Su objetivo principal es la recepción, análisis visual, extracción de caracteres (OCR), validación de parámetros, control de estados y sincronización automatizada de datos hacia archivos Excel (`.xlsx`) y bases de datos centralizadas.

---

## 🚀 Características Principales

### 👁️ 1. Análisis OCR y Reconocimiento de Imágenes/PDFs
* **Lectura Inteligente:** Procesa imágenes (PNG, JPG, etc.) y documentos PDF.
* **Extracción Automática:** Utiliza un motor de IA/OCR avanzado para leer campos y estructuras de texto.
* **Validación de Calidad:**
  * ✅ **Aprobado:** El documento cumple con las especificaciones y pasa a la base de datos.
  * ❌ **Rechazado:** El documento se invalida y el sistema requiere la re-subida del archivo con las características correctas.

### 📧 2. Alertas y Notificaciones por Correo
* Notificación automática por correo electrónico al administrador (o correos configurados) en caso de que falten datos o requerimientos en la documentación.

### 🔄 3. Gestión de Estados y Flujo de Trabajo
* Control dinámico del ciclo de vida del documento mediante estados:
  * `Pendiente` ➔ `Listo` ➔ `Confirmado` ➔ `Completado`

### 📊 4. Integración y Edición Dinámica de Excel (.XLSX)
* Conexión directa con libros de Excel en línea o de forma local.
* Capacidad de abrir, leer, editar, insertar datos extraídos y actualizar información en tiempo real.

---

## 💻 Arquitectura y Modalidades de Despliegue

El sistema opera bajo una arquitectura híbrida para máxima disponibilidad:

1. **📱 Plataforma Web en la Nube (24/7):**
   * Alojado en servidor dedicado con disponibilidad continua.
   * Acceso remoto y multiplataforma optimizado para PC, Tablets y Móviles (iOS / Android).

2. **🖥️ Aplicación de Escritorio:**
   * Empaquetada con **Electron + Apache Cordova**.
   * Compatible con **Windows 7 en adelante**, brindando un ejecutable local independiente.

---

## 🛠️ Protocolos de Mantenimiento y Servidor

El mantenimiento preventivo del sistema está incluido y optimizado para evitar interrupciones en la operación:

* **Ejecución Programada:** Trabajos de mantenimiento realizados exclusivamente en **horas de bajo tráfico/uso**.
* **Integridad de Datos:** Monitoreo constante para evitar la corrupción de archivos en la Base de Datos.
* **Diagnóstico de Anomalías:** Detección de archivos con peso excesivo, nombres desproporcionados o formatos no compatibles.
* **Liberación de Recursos:** Optimización continua del consumo de **CPU, Memoria RAM y GPU** en el servidor.

---

## 📅 Cronograma de Entregas y Enlace Demo

* **🚀 Versión Demo:** 14 de Agosto de 2026
  * **Enlace de acceso a la Demo:** [Ver Demo en Vivo](https://solucionestecnologicas.page.gd/solucionestecnologicasdelsureste/techsureste/)
* **🏁 Entrega de Versión Completa:** 28 de Agosto de 2026 *(2 semanas posteriores a la entrega demo)*.

---

## 📄 Garantía y Soporte de Actualizaciones

* **Garantía por Caídas/Red:** El soporte técnico por fallas externas, infraestructura o conectividad **no genera costo adicional**.
* **Soporte de Actualizaciones (3 Meses):** Cobertura total sin costo extra para la implementación de nuevas funciones y actualizaciones durante los primeros 3 meses.
* *Posterior a los 3 meses, las nuevas actualizaciones se cotizarán según sus requerimientos.*

---

## 👤 Contacto y Créditos

* **Desarrollado por:** Soluciones Tecnológicas del Sureste
* **CEO / Líder Técnico:** José Manuel Laines Hernández
* **Teléfono:** 934 126 6283
* **Correo:** laineshernandezjosemanuel@gmail.com
* **Ubicación:** Emiliano Zapata, Tabasco, México
* **Cliente:** DEETI (Integradores de Tecnología) - Eduardo Avendaño
