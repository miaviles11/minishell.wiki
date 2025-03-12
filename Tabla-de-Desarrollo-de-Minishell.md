# 📌 Tabla de Desarrollo de Minishell

| **Fase** | **Descripción** | **Archivos involucrados** |
|----------|----------------|---------------------------|
| **1️⃣ Configuración del entorno** | Configurar `Makefile`, incluir `Libft` y crear estructura de archivos. | `Makefile`, `libft/`, `include/minishell.h`, `src/main.c` |
| **2️⃣ Mostrar el Prompt y Tokenizar Comandos** | Implementar el **prompt** y dividir la entrada en **tokens** (`ls -l` → `["ls", "-l", NULL]`). | `src/main.c`, `src/parser/tokenizer.c`, `include/minishell.h`, `include/parser.h` |
| **3️⃣ Ejecutar Comandos Externos** | Implementar `fork()` y `execve()` para ejecutar comandos (`ls`, `echo`, etc.). | `src/executor/executor.c`, `src/executor/exec_external.c`, `include/executor.h` |
| **4️⃣ Implementar Built-ins** | Implementar `cd`, `pwd`, `echo`, `exit`, `env`, `export`, `unset`. | `src/builtins/cd.c`, `src/builtins/echo.c`, `src/builtins/env.c`, `src/builtins/export.c`, `src/builtins/unset.c`, `src/builtins/exit.c`, `include/builtins.h` |
| **5️⃣ Manejo de Variables de Entorno** | Implementar el manejo de variables (`$HOME`, `$USER`, etc.). | `src/env/env_utils.c`, `src/env/getenv.c`, `src/env/setenv.c`, `include/env.h` |
| **6️⃣ Manejo de Redirecciones** (`<`, `>`, `>>`, `<<`) | Implementar redirección de entrada y salida (`cat < input.txt`, `ls > output.txt`). | `src/redirections/redirections.c`, `src/redirections/heredoc.c`, `include/redirections.h` |
| **7️⃣ Manejo de Pipes (`|`)** | Implementar `pipe()` para conectar procesos (`ls | grep txt`). | `src/executor/executor.c`, `include/executor.h` |
| **8️⃣ Manejo de Señales** (`Ctrl+C`, `Ctrl+D`, `Ctrl+\`) | Implementar `SIGINT`, `SIGQUIT`, `SIGTSTP` para manejar interrupciones. | `src/signals/signals.c`, `include/signals.h` |
| **9️⃣ Implementar el Historial** | Guardar comandos anteriores con `readline()` y `add_history()`. | `src/main.c`, `include/minishell.h` |
| **🔟 Expansión de Variables (`$` y `$?`)** | Reemplazar variables (`echo $HOME` → `/home/user`). | `src/parser/parser.c`, `src/env/getenv.c`, `include/env.h` |
| **1️⃣1️⃣ Manejo de `&&` y `||` (Bonus)** | Implementar ejecución condicional (`ls && echo "Hecho"`). | `src/parser/parser.c`, `src/executor/executor.c` |
| **1️⃣2️⃣ Wildcards (`*`) (Bonus)** | Implementar `ls *.c` para listar archivos con ese patrón. | `src/parser/parser.c`, `include/parser.h` |
| **1️⃣3️⃣ Testing y Depuración** | Crear scripts de prueba y verificar errores (`valgrind`, `norminette`). | `tests/test_minishell.sh` |

---

## 📢 Recomendaciones
- **Sigue el orden de la tabla** → No intentes hacer pipes antes de redirecciones, ya que dependen de ellas.
- **Prueba cada módulo antes de seguir** → Usa `printf()` y ejecuta pequeños tests.
- **No dejes el manejo de memoria para el final** → Usa `valgrind` para evitar leaks.

---

🚀 **Con esta guía paso a paso, tu Minishell será un éxito. A programar!** 💻🔥
