 **Versión en Español** |  **English Version** 👇

---

# Pastelería Mil Sabores - Plataforma E-Commerce (React + Java Backend)

Aplicación web completa compuesta por un **Frontend** desarrollado en **React** y un **Backend** en **Java**, comunicados a través de una **API REST** y conectados a una base de datos local gestionada mediante **XAMPP**.

---

## Requisitos Previos

* **XAMPP** (con soporte para Apache, Tomcat y MySQL).
* **Java JDK** y un IDE compatible (IntelliJ IDEA, Eclipse, VS Code, etc.) para ejecutar el backend.
* **Node.js** y **npm** instalados para ejecutar el frontend.

---

## Guía de Ejecución Local

Para levantar correctamente el proyecto y conectar ambos servicios, sigue estos pasos en orden:

### 1. Iniciar Servicios en XAMPP
1. Abre el panel de control de **XAMPP**.
2. Haz clic en **Start** en los siguientes módulos:
   * **Apache**
   * **Tomcat**
   * **MySQL**

### 2. Ejecutar el Backend (Java)
1. Abre la carpeta del proyecto **Backend** en tu editor de código.
2. Busca y ejecuta el archivo principal **`BackendApplication.java`**.
3. Espera a que el servidor inicie correctamente para que la API quede disponible.

### 3. Ejecutar el Frontend (React)
1. Abre una terminal y dirígete a la carpeta del proyecto **Frontend**:

        cd frontend

2. Instala las dependencias y ejecuta el proyecto con los siguientes comandos:

        npm install
        npm run dev

3. La terminal mostrará el enlace de acceso local (por ejemplo, `http://localhost:5173` o `http://localhost:3000`). Ábrelo en tu navegador para interactuar con la página web conectada a la API.

---

🇬🇧 **English Version** 👇

# Pastelería Mil Sabores - E-Commerce Platform (React + Java Backend)

Complete web application built with a **React Frontend** and a **Java Backend**, communicating through a **REST API** and connected to a local database managed via **XAMPP**.

---

## Prerequisites

* **XAMPP** (with Apache, Tomcat, and MySQL support).
* **Java JDK** and a compatible IDE (IntelliJ IDEA, Eclipse, VS Code, etc.) to run the backend.
* **Node.js** and **npm** installed to run the frontend.

---

## Local Setup & Execution Guide

To properly launch the project and connect both services, follow these steps in order:

### 1. Start Services in XAMPP
1. Open the **XAMPP** Control Panel.
2. Click **Start** on the following modules:
   * **Apache**
   * **Tomcat**
   * **MySQL**

### 2. Run the Backend (Java)
1. Open the **Backend** project folder in your code editor.
2. Locate and run the main file **`BackendApplication.java`**.
3. Wait for the server to start up so the API endpoints become active.

### 3. Run the Frontend (React)
1. Open a terminal and navigate to the **Frontend** project folder:

        cd frontend

2. Install the dependencies and run the project with the following commands:

        npm install
        npm run dev

3. The terminal will display the local URL (e.g., `http://localhost:5173` or `http://localhost:3000`). Open it in your browser to access the web application connected to the API.
