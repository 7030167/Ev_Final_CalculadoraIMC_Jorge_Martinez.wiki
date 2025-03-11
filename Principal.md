# Welcome to the CalculadoraIMC_Jorge_Martinez wiki!

# 1. Acerca de

La Calculadora de IMC es una aplicación web que permite a los usuarios calcular su Índice de Masa Corporal (IMC) y hacer un seguimiento de su progreso a lo largo del tiempo. La aplicación está desarrollada en Java EE utilizando el patrón MVC e integra una base de datos MySQL.

## Características Principales:

-Registro único de usuarios.

-Validación de datos (edad mínima, rango de estatura, valores de masa corporal).

-Cálculo de IMC basado en la estatura almacenada en la base de datos.

-Persistencia de datos y consulta de historial.

-Interfaz mejorada con Bootstrap.

-Implementación de un servicio web REST para el cálculo del IMC.

# 2. Guías

## 2.1 Instalación y Configuración

### Prerrequisitos

-Java EE 8+

-GlassFish Server 5+

-MySQL 8+

-NetBeans o Eclipse

-Git

### Pasos de Instalación

-Clonar el repositorio:

-git clone https://github.com/usuario/calculadora-imc.git

### Configurar la base de datos:

-Crear la base de datos calculadora_imc.

-Ejecutar database/schema.sql para crear las tablas.

-Desplegar la aplicación en GlassFish:

-Configurar el JDBC Connection Pool y JDBC Resource.

-Implementar el .war generado en la carpeta target/.

### Ejecutar la aplicación:

Acceder desde el navegador a http://localhost:8080/calculadora-imc/.

## 2.2 Uso de la Aplicación

-Registro e inicio de sesión.

-Ingreso de la masa corporal en kg.

-Cálculo del IMC a partir de la estatura almacenada.

-Visualización del historial de cálculos.

# 3. Proyecto

## 3.1 Arquitectura del Sistema

La aplicación sigue una arquitectura basada en MVC (Modelo-Vista-Controlador):

### Vista (JSP: imc.jsp)

-Presenta el formulario para ingresar la masa corporal en kg.

-Envío de datos al IMCServlet mediante POST.

-Visualización del historial de cálculos desde el servicio REST.

### Controlador (Servlet: IMCServlet)

-Entrada del Usuario: Obtiene el nombre del usuario desde la sesión y la masa corporal desde el formulario.

-Validación: Redirige al inicio de sesión si faltan datos o no son válidos.

-Llamada al Servicio REST:

-Usa jakarta.ws.rs.client.Client para consumir el endpoint /api/imc/calcular.

-Envía parámetros con FORM_URLENCODED.

-Procesa la respuesta JSON y la convierte en un objeto IMC.

-Salida:

-Redirige a calcularIMC.jsp si el cálculo es exitoso.

-Muestra un mensaje de error en caso de fallo.

### Servicio REST (Clase: IMCService)

-Endpoint: POST /api/imc/calcular

-Validaciones:

-Si la masa corporal es ≤ 0, retorna un error 400.

-Cálculo:

-Recupera la estatura del usuario con UsuarioDAO.obtenerEstatura(nombreUsuario).

-Calcula el IMC con la fórmula;

IMC=Peso (kg) / Estatura (m)²

-Retorna el resultado en formato JSON.

### Modelo (Clases: IMC y UsuarioDAO)

### IMC:

-Almacena nombre, masa y resultado de IMC.

-Implementa la fórmula del IMC.

### UsuarioDAO:

-Métodos para registrar, autenticar y obtener la estatura de un usuario.

-Se conecta a MySQL vía JDBC (jdbc:mysql://localhost:3306/calculadora_imc).

## 5. Contribuciones

-Si deseas contribuir al proyecto, sigue estos pasos:

-Realiza un fork del repositorio.

-Crea una rama con la funcionalidad a mejorar:

-git checkout -b mejora/nueva-funcionalidad

-Realiza los cambios y confirma los commits.

-Envía un Pull Request detallando las mejoras realizadas.

## 6. Licencia

Este proyecto está bajo la licencia  GPLv2 con Classpath Exception, licencia Apache 2.0. Consulta el archivo LICENSE para más información.