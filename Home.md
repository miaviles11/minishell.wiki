# Desglose del Proyecto de Minishell  

Este documento detalla la estructura del proyecto de **Minishell**, dividiendo las funciones en diferentes módulos para facilitar la organización del trabajo en equipo.  

---

## 1️⃣ Análisis de la línea de comandos  
Este módulo se encarga de procesar y dividir la línea de comandos ingresada por el usuario en partes comprensibles para el sistema.  

- **Tokenización**: Separa la línea de comandos en tokens individuales para su posterior análisis.  
  - **Archivo:** `handle_args.c`  

- **Manejo de argumentos**: Procesa y valida los argumentos proporcionados por el usuario.  
  - **Archivo:** `utils_args.c`  

---

## 2️⃣ Ejecución de comandos  
Este módulo gestiona la ejecución de comandos, ya sean internos (built-in) o externos.  

- **Ejecución de comandos externos**: Usa `execve()` para ejecutar comandos del sistema.  
  - **Archivo:** `ft_execve.c`  

- **Ejecución de comandos built-in**: Implementa funciones personalizadas para comandos internos como:  
  - `cd`: Cambia el directorio actual. → `ft_cd.c`  
  - `echo`: Muestra texto en la terminal. → `ft_echo.c`  
  - `env`: Muestra las variables de entorno. → `ft_env.c`  
  - `exit`: Finaliza la shell. → `ft_exit.c`  
  - `export`: Modifica variables de entorno. → `ft_export.c`  
  - `pwd`: Muestra el directorio actual. → `ft_pwd.c`  
  - `unset`: Elimina variables de entorno. → `ft_unset.c`  

---

## 3️⃣ Gestión de errores  
Este módulo captura y gestiona errores que puedan ocurrir durante la ejecución de la shell.  

- **Manejo de errores**: Permite controlar fallos en la ejecución y mostrar mensajes adecuados.  
  - **Archivo:** `error_manager.c`  

---

## 4️⃣ Gestión de redirecciones  
Implementa la funcionalidad de redirección de entrada y salida mediante los operadores `<`, `>`, `>>` y `<<`.  

- **Archivos involucrados:**  
  - `redir_file.c` → Manejo de archivos de redirección.  
  - `redir_utils.c` → Funciones auxiliares para redirecciones.  
  - `redir.c` → Funcionalidad principal de redirección.  

---

## 5️⃣ Gestión de pipes  
Este módulo permite conectar la salida de un comando con la entrada de otro usando `|`.  

- **Implementación de pipes**  
  - **Archivo:** `pipes.c`  

---

## 6️⃣ Otros componentes importantes  

- **Inicialización**: Configuración inicial del entorno de la shell.  
  - **Archivo:** `init.c`  

- **Gestión de variables de entorno**: Manejo y modificación de variables de entorno.  
  - **Archivos:**  
    - `utils_env.c`  
    - `global.c`  

- **Manejo de señales**: Captura y manejo de señales del sistema (por ejemplo, `CTRL+C`, `CTRL+D`).  
  - **Archivo:** `signals.c`  

- **Utilidades**: Funciones auxiliares para varias tareas dentro de la shell.  
  - **Archivos:**  
    - `utils.c`  
    - `utils2.c`  
    - `utils_pipes.c`  

---

## 7️⃣ Archivos de configuración y compilación  

- **Makefile**: Contiene las reglas de compilación del proyecto.  
  - **Archivo:** `Makefile`  

- **Encabezados**: Definiciones y declaraciones comunes para todo el proyecto.  
  - **Archivo:** `minishell.h`  

---

Este desglose organiza las funciones del proyecto para facilitar la colaboración en equipo, permitiendo asignar tareas de forma clara y eficiente.



## Wikis

[WritingYourOwnShell.pdf](https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf)
