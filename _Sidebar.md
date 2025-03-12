minishell/
│── include/               # Cabeceras del proyecto
│   ├── minishell.h        # Header principal
│   ├── builtins.h         # Funciones built-in (cd, echo, exit, etc.)
│   ├── executor.h         # Ejecución de comandos
│   ├── parser.h           # Análisis de la línea de comandos
│   ├── signals.h          # Manejo de señales
│   ├── redirections.h     # Manejo de redirecciones (<, >, >>, <<)
│   ├── env.h              # Manejo de variables de entorno
│
│── src/                   # Código fuente
│   ├── builtins/          # Implementación de built-ins
│   │   ├── cd.c
│   │   ├── echo.c
│   │   ├── env.c
│   │   ├── exit.c
│   │   ├── export.c
│   │   ├── pwd.c
│   │   ├── unset.c
│   │
│   ├── executor/          # Ejecución de procesos
│   │   ├── executor.c
│   │   ├── exec_builtin.c
│   │   ├── exec_external.c
│   │
│   ├── parser/            # Análisis y tokenización
│   │   ├── parser.c
│   │   ├── tokenizer.c
│   │   ├── syntax_check.c
│   │
│   ├── signals/           # Manejo de señales (Ctrl+C, Ctrl+D, etc.)
│   │   ├── signals.c
│   │
│   ├── redirections/      # Manejo de redirecciones
│   │   ├── redirections.c
│   │   ├── heredoc.c
│   │
│   ├── env/               # Variables de entorno
│   │   ├── env_utils.c
│   │   ├── getenv.c
│   │   ├── setenv.c
│   │
│   ├── main.c             # Entrada principal del programa
│
│── libft/                 # Librería Libft incluida
│   ├── src/
│   │   ├── ft_strlen.c
│   │   ├── ft_strcpy.c
│   │   ├── ft_split.c
│   │   ├── ft_strdup.c
│   │   ├── ft_atoi.c
│   │   ├── ft_strncmp.c
│   │   ├── ft_memset.c
│   │   ├── ...
│   ├── include/
│   │   ├── libft.h
│   ├── Makefile           # Makefile de la Libft
│
│── tests/                 # Casos de prueba
│   ├── test_minishell.sh  # Script de pruebas automáticas
│
│── Makefile               # Compilación del proyecto
│── README.md              # Explicación del proyecto
