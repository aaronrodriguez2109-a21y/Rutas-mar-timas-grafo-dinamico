# Rutas-mar-timas-grafo-dinamico

# 🚢 Proyecto: Rutas Marítimas con Evitación de Tormentas (Grafo Dinámico)

Este repositorio contiene la *documentación, arquitectura e instrucciones de configuración* para el proyecto de navegación marítima y evasión de tormentas desarrollado en *Java (Swing)* sobre *NetBeans IDE*.

> 📌 *Nota de entrega:* El código fuente completo y los archivos del proyecto .zip fueron adjuntados a través de la plataforma universitaria UNEGVIRTUAL para su correspondiente evaluación.

---

## 🛠️ Requisitos del Sistema

Para compilar y ejecutar el proyecto descargado desde la plataforma, asegúrate de contar con los siguientes componentes en tu equipo:

* *Java Development Kit (JDK):* Versión 11 o superior.
* *IDE de Desarrollo:* NetBeans IDE (Versión 12.0 o superior recomendada).
* *Sistema Operativo:* Windows, macOS o Linux.

---

## ⚙️ Guía de Instalación y Configuración Paso a Paso

Sigue estas instrucciones para abrir y ejecutar el proyecto entregado:

### Paso 1: Descomprimir el Proyecto
1. Descarga el archivo del proyecto (.zip o .rar) proporcionado en la plataforma de la asignatura.
2. Extrae el contenido en una carpeta local de tu preferencia (por ejemplo: C:\ProyectosNetBeans\RutasMaritimas).

---

### Paso 2: Abrir el Proyecto en NetBeans IDE
1. Inicia *NetBeans IDE*.
2. Ve al menú superior y selecciona *File* y luego *Open Project...* (o presiona el atajo Ctrl + Shift + O).
3. Navega hasta la carpeta extraída en el Paso 1.
4. Selecciona el directorio principal del proyecto (reconocible por el icono de la taza de café Java) y haz clic en *Open Project*.

---

### Paso 3: Configurar el Entorno (JDK)
1. Haz clic derecho sobre el nombre del proyecto en el panel izquierdo (Projects) y selecciona *Properties*.
2. En la categoría *Libraries, verifica que la opción **Java Platform* apunte a una versión de *JDK 11* o superior.
3. Haz clic en *OK* para aplicar las configuraciones.

---

### Paso 4: Compilación y Ejecución
1. En el panel izquierdo de NetBeans, haz clic derecho sobre el proyecto y selecciona *Clean and Build* (o presiona Shift + F11) para compilar todas las clases .java.
2. Presiona la tecla *F6* o haz clic en el botón de reproducción verde (*Run Project* ▶️).
3. Si el IDE solicita seleccionar la clase de entrada (Main Class), selecciona vista.Main y haz clic en *Select Main Class* para iniciar la aplicación.

   ## 📂 Estructura del Proyecto

```text
src/
├── model/                  # Entidades del dominio, Grafo, Dijkstra y Hilo Climático
├── vista/                  # Interfaz gráfica (JFrame) y renderizado 2D (JPanel)
└── controlador/            # Mediador entre la interfaz y el modelo
