# Servidor Concurrente TCP de Calificaciones IMDb

## A Knight of the Seven Kingdoms

**Universidad Central «Marta Abreu» de Las Villas (UCLV)**

- Asignatura: Programación de Sistemas.
- Carrera: Ciencias de la Computación.
- Curso escolar: 2026-2027.
- Proyecto: Tarea Integradora Final.
- Equipo: Grupo 9 (Team Cherry).

## 1. Integrantes

- Carlos de Jesús Espinosa Cabrera.
- Alvaro Sosa Bermudez.
- Osdani Loiret Broche Pérez.

## 2. Descripción del proyecto

El proyecto consiste en el desarrollo de un sistema de consulta de calificaciones IMDb de los episodios de la serie A Knight of the Seven Kingdoms, implementado en lenguaje C bajo una arquitectura cliente-servidor.

El servidor escucha conexiones TCP en el puerto 6666 y permite atender simultáneamente múltiples clientes mediante la creación de procesos hijos independientes. Cada cliente puede solicitar la información de un episodio utilizando su código identificador y recibir como respuesta el título, la puntuación IMDb y la cantidad de votos registrados.

La información de los episodios se encuentra almacenada en una estructura de datos constante, integrada en una biblioteca estática junto con las funciones auxiliares de comunicación y formato.

El desarrollo del sistema integra los principales contenidos estudiados en la asignatura: compilación independiente, bibliotecas estáticas, automatización mediante Makefile, gestión de procesos, comunicación interproceso, manejo de señales, programación de sockets y control de versiones.

## 3. Características principales

- Comunicación cliente-servidor mediante sockets TCP sobre IPv4.
- Atención concurrente de conexiones mediante fork().
- Comunicación entre procesos mediante tuberías sin nombre.
- Identificación de la dirección IP del cliente y del PID del proceso hijo.
- Consulta de episodios mediante una biblioteca estática.
- Validación de los códigos identificadores.
- Tratamiento de operaciones parciales de lectura y escritura.
- Gestión de interrupciones y errores de comunicación.
- Prevención de procesos zombis mediante SIGCHLD y waitpid().
- Configuración de SIGINT como señal ignorada, según los requisitos de la orientación.
- Finalización ordenada del proceso padre mediante SIGTERM.
- Compilación automatizada mediante GNU Make.
- Pruebas unitarias, de integración y de reproducibilidad.

## 4. Arquitectura del sistema

El sistema utiliza una arquitectura cliente-servidor concurrente basada en procesos.

El proceso padre es responsable de crear el socket de escucha, asociarlo al puerto 6666 y aceptar las conexiones entrantes.

Por cada conexión aceptada se crea una tubería sin nombre y un proceso hijo mediante fork(). Antes de atender la solicitud, el hijo comunica al padre la dirección IP del cliente a través de la tubería.

El padre recibe y valida dicha dirección, la muestra junto con el PID del hijo y continúa aceptando nuevas conexiones.

El proceso hijo recibe el código del episodio, valida su formato, consulta la biblioteca estática y devuelve al cliente la respuesta correspondiente. Una vez concluida la comunicación, libera los descriptores utilizados y finaliza su ejecución.

```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 45, "rankSpacing": 65}}}%%
flowchart TD

    P["Proceso padre<br/>Puerto TCP 6666"]

    H1["Proceso hijo 1"]
    H2["Proceso hijo 2"]
    HN["Proceso hijo N"]

    C1["Cliente TCP 1"]
    C2["Cliente TCP 2"]
    CN["Cliente TCP N"]

    P -->|"fork()"| H1
    P -->|"fork()"| H2
    P -->|"fork()"| HN

    H1 -.->|"IP"| P
    H2 -.->|"IP"| P
    HN -.->|"IP"| P

    H1 <-->|TCP| C1
    H2 <-->|TCP| C2
    HN <-->|TCP| CN

    subgraph B["Biblioteca estatica"]
        L["libmonitor.a"]
        M["monitor.o"]
        U["utils.o"]

        L --- M
        L --- U
    end

    H1 -.-> L
    H2 -.-> L
    HN -.-> L

    classDef padre fill:#1d4ed8,stroke:#1e40af,color:#ffffff
    classDef hijo fill:#0f766e,stroke:#115e59,color:#ffffff
    classDef cliente fill:#475569,stroke:#334155,color:#ffffff
    classDef biblioteca fill:#6d28d9,stroke:#5b21b6,color:#ffffff

    class P padre
    class H1,H2,HN hijo
    class C1,C2,CN cliente
    class L,M,U biblioteca
```

Las conexiones bidireccionales representan la comunicación TCP entre los clientes y los procesos hijos. Las flechas discontinuas dirigidas hacia el padre representan la transmisión de la dirección IP mediante tuberías sin nombre. Las conexiones con libmonitor.a representan dependencias funcionales, no comunicación entre procesos.

La biblioteca estática se encuentra enlazada con los ejecutables y no constituye un proceso independiente.

## 5. Estructura del proyecto

```text
.
├── .github/
│   └── workflows/
│       └── autograde.yaml
├── .classroom50.yaml
├── .gitignore
├── Makefile
├── README.md
├── monitor.h
├── monitor.c
├── utils.h
├── utils.c
├── server.c
├── client.c
├── tests/
│   ├── test_monitor.c
│   ├── test_utils.c
│   ├── test_server.py
│   └── test_integracion.py
└── screenshot/
```

### Responsabilidad de los archivos principales

| Archivo | Descripción |
| --- | --- |
| monitor.h | Interfaz pública del módulo de consulta de episodios. |
| monitor.c | Base de datos, validación y búsqueda de episodios. |
| utils.h | Interfaz pública de las utilidades de comunicación y formato. |
| utils.c | Operaciones completas de lectura, escritura, envío, recepción y formato. |
| server.c | Implementación del servidor TCP concurrente. |
| client.c | Implementación del cliente TCP. |
| Makefile | Automatización de la compilación, enlazado, pruebas y limpieza. |
| tests/ | Código fuente de las pruebas unitarias y de integración. |
| screenshot/ | Evidencias gráficas del funcionamiento del sistema. |

Durante la compilación se generan en la raíz del proyecto los archivos objeto, la biblioteca estática libmonitor.a y los ejecutables server y client.

Los archivos de configuración proporcionados por GitHub Classroom se conservan como parte de la estructura original del repositorio.

## 6. Base de datos de episodios

La base de datos se implementa mediante un arreglo estático y constante de estructuras Episodio, denominado bd_episodios.

Los valores utilizados corresponden a los establecidos en la orientación oficial del proyecto.

| Código | Episodio | Puntuación IMDb | Votos registrados |
| --- | --- | ---: | ---: |
| S01E01 | The Hedge Knight | 9.2 | 45120 |
| S01E02 | Hard Salt Beef | 8.8 | 38900 |
| S01E03 | The Squire | 9.5 | 52400 |
| S01E04 | Seven | 9.1 | 41200 |
| S01E05 | In the Name of the Mother | 9.7 | 68300 |
| S01E06 | The Morrow | 9.4 | 49800 |

El acceso a los registros se realiza mediante las funciones públicas del módulo monitor, evitando el acceso directo al arreglo desde otros módulos.

## 7. Requisitos del entorno

Para compilar y ejecutar el proyecto se requiere:

- Sistema operativo Linux o entorno compatible con las interfaces utilizadas.
- Compilador GCC con soporte para C11.
- GNU Make.
- GNU Ar.

Para ejecutar las pruebas complementarias y las comprobaciones de memoria se requiere:

- Python 3.
- Valgrind.

Git se utiliza para la gestión del código fuente y el control de versiones.

El proyecto fue desarrollado y probado en Ubuntu mediante Windows Subsystem for Linux 2 (WSL2).

No se requieren bibliotecas externas de terceros para compilar y ejecutar el servidor y el cliente.

## 8. Compilación

Desde la raíz del repositorio, ejecutar:

```bash
make all
```

También puede utilizarse:

```bash
make
```

El proceso de compilación genera los siguientes archivos:

- monitor.o
- utils.o
- server.o
- client.o
- libmonitor.a
- server
- client

La biblioteca estática se construye mediante:

```bash
ar rcs libmonitor.a monitor.o utils.o
```

Su contenido puede comprobarse con:

```bash
ar t libmonitor.a
```

### Objetivos disponibles del Makefile

| Comando | Descripción |
| --- | --- |
| make all | Compila la biblioteca y los ejecutables principales. |
| make clean | Elimina los archivos objeto, la biblioteca estática, los ejecutables principales y los ejecutables de las pruebas unitarias. |
| make test | Ejecuta las pruebas unitarias y el Smoke Test. |
| make smoke-test | Compila el servidor si es necesario y ejecuta su prueba automática. |
| make integration-test | Ejecuta las pruebas integrales del sistema. |
| make rebuild | Realiza una limpieza y reconstrucción completa. |

La compilación utiliza las opciones -std=c11, -Wall, -Wextra, -Wpedantic, -Werror y -g.

El Makefile establece explícitamente las dependencias entre los archivos fuente y sus cabeceras, permitiendo realizar compilaciones incrementales y paralelas.

## 9. Ejecución del sistema

### 9.1. Iniciar el servidor

Desde una primera terminal:

```bash
./server
```

El servidor quedará escuchando conexiones TCP en el puerto 6666.

La salida tendrá una forma similar a la siguiente, donde el PID depende de cada ejecución:

```text
Servidor TCP escuchando en el puerto 6666. PID: 25000
```

### 9.2. Ejecutar el cliente

Desde una segunda terminal pueden utilizarse diferentes modalidades de ejecución.

Modo interactivo:

```bash
./client
```

El programa solicitará el código del episodio.

Consulta mediante argumentos:

```bash
./client S01E05
```

Consulta indicando explícitamente la dirección IPv4 del servidor:

```bash
./client 127.0.0.1 S01E05
```

Mostrar las instrucciones de utilización:

```bash
./client --help
```

### 9.3. Ejemplo de respuesta

Para el episodio S01E05, el cliente muestra:

```text
========================================
     IMDb - MONITOR DE EPISODIOS
========================================
Codigo:     S01E05
Titulo:     In the Name of the Mother
Puntuacion: 9.7/10
Votos:      68300
========================================
```

Simultáneamente, el proceso padre del servidor muestra la dirección IP del cliente y el PID del proceso hijo correspondiente.

### 9.4. Consultas concurrentes

Para iniciar varios clientes sin esperar la finalización individual de cada uno:

```bash
./client S01E01 &
./client S01E03 &
./client S01E05 &
./client S01E06 &
wait
```

Cada conexión es atendida mediante un proceso hijo independiente. El orden de presentación de las respuestas puede variar debido a la ejecución concurrente.

### 9.5. Finalización del servidor

El servidor ignora la señal SIGINT generada mediante CTRL+C, según lo establecido en la orientación.

Para finalizar ordenadamente el proceso padre, una vez concluidas las consultas, se utiliza:

```bash
kill -TERM PID_DEL_SERVIDOR
```

Debe sustituirse PID_DEL_SERVIDOR por el identificador mostrado al iniciar el servidor.

El proceso padre sale de su ciclo de aceptación, cierra explícitamente el socket de escucha y muestra:

```text
Servidor finalizado correctamente.
```

## 10. Protocolo de comunicación

La comunicación se realiza mediante TCP y utiliza una solicitud de longitud fija y una respuesta textual de longitud variable.

### Solicitud

El cliente transmite exactamente seis bytes correspondientes al código identificador del episodio.

El formato establecido es SddEdd, donde cada carácter d representa un dígito decimal.

Por ejemplo:

```text
S01E05
```

No se transmite el terminador nulo ni el salto de línea.

El servidor reserva una posición adicional en memoria para incorporar localmente el terminador nulo y utilizar el código como una cadena válida del lenguaje C.

### Respuesta

Cuando el episodio existe, el servidor devuelve una representación textual de sus cuatro campos.

Ante solicitudes incorrectas, puede devolver los siguientes mensajes:

```text
ERROR: codigo incompleto.
ERROR: formato de codigo invalido.
ERROR: episodio no encontrado.
```

La respuesta se recibe hasta detectar el final del flujo TCP.

El sistema no presupone que una única operación de lectura o escritura transfiera todos los bytes solicitados.

### Códigos de salida

El cliente devuelve cero cuando la comunicación se completa correctamente, incluso si el servidor informa que el episodio solicitado no existe.

Devuelve un código distinto de cero ante errores locales de validación, conexión o comunicación.

## 11. Decisiones de diseño

### 11.1. Modularidad y biblioteca estática

Se separaron las operaciones de consulta y comunicación en los módulos monitor y utils.

Ambos módulos se compilan independientemente y sus archivos objeto se empaquetan en libmonitor.a.

Esta organización facilita la reutilización del código, la separación de responsabilidades, las pruebas unitarias y el mantenimiento del sistema.

### 11.2. Representación de la base de datos

Se utiliza un arreglo estático y constante de estructuras Episodio debido a la cantidad reducida y fija de registros establecidos en la orientación.

La búsqueda se realiza secuencialmente mediante la comparación de los códigos identificadores.

Su complejidad temporal es O(n) en el peor caso y su complejidad espacial auxiliar es O(1).

La solución no requiere asignación dinámica de memoria para almacenar los episodios.

### 11.3. Concurrencia mediante procesos

Se utiliza fork() para generar un proceso hijo por cada conexión aceptada.

El padre conserva el socket de escucha y delega la atención de los clientes en los procesos hijos.

Como la base de datos es constante y no existen operaciones de modificación sobre ella, no se requieren mecanismos de exclusión mutua para proteger sus registros.

### 11.4. Comunicación interproceso

Se crea una tubería independiente para cada conexión antes de ejecutar fork().

El proceso hijo transmite la dirección IP del cliente y cierra el extremo de escritura antes de atender la solicitud.

El padre recibe la dirección, verifica su correspondencia con la conexión aceptada e imprime la IP y el PID del hijo.

La utilización de una tubería por conexión permite mantener una correspondencia directa entre cada notificación y su proceso hijo.

### 11.5. Manejo de señales

Las señales se configuran mediante sigaction().

| Señal | Tratamiento |
| --- | --- |
| SIGINT | Se ignora, según los requisitos del proyecto. |
| SIGCHLD | Permite recolectar los procesos hijos finalizados. |
| SIGPIPE | Se ignora en el servidor para gestionar errores de escritura. |
| SIGTERM | Solicita la finalización ordenada del proceso padre. |

La recolección de procesos hijos se realiza mediante waitpid(-1, NULL, WNOHANG), evitando bloquear el proceso padre.

El manejador de SIGCHLD conserva el valor de errno y recolecta todos los hijos finalizados disponibles.

Durante la ejecución del Smoke Test, SIGCHLD conserva su comportamiento predeterminado y la recolección del proceso hijo se realiza explícitamente mediante waitpid(), permitiendo comprobar su estado de finalización.

### 11.6. Finalización ordenada

El proceso padre utiliza un indicador de tipo volatile sig_atomic_t para comunicar la solicitud de finalización recibida mediante SIGTERM.

El socket de escucha se configura en modo no bloqueante mediante fcntl() y se supervisa utilizando poll(), con un intervalo de espera limitado.

Esto permite abandonar el ciclo principal y liberar explícitamente el socket de escucha cuando se solicita finalizar el servidor.

Los procesos hijos restablecen el comportamiento predeterminado de SIGTERM, puesto que el manejador de finalización ordenada está destinado al proceso padre.

### 11.7. Robustez de la comunicación

Las funciones auxiliares controlan las operaciones parciales de entrada y salida, reintentan las llamadas interrumpidas mediante EINTR y verifican los argumentos recibidos.

Se utilizan tiempos de espera de 30 segundos por operación bloqueante de comunicación para reducir el bloqueo provocado por clientes inactivos.

Los mensajes se construyen mediante snprintf(), comprobando la capacidad disponible y evitando el envío de respuestas truncadas.

El envío mediante sockets utiliza MSG_NOSIGNAL para prevenir la terminación inesperada por SIGPIPE.

### 11.8. Gestión de recursos

Cada proceso cierra los descriptores que no necesita después de fork().

El padre libera el socket conectado y los extremos de la tubería que utiliza para cada notificación.

El hijo cierra el socket de escucha heredado, los extremos correspondientes de la tubería y el socket del cliente después de completar la comunicación.

La finalización de los hijos se realiza mediante _exit(), evitando ejecutar nuevamente las rutinas de finalización heredadas del proceso padre.

## 12. Pruebas y verificación

### 12.1. Pruebas unitarias

Ejecutar:

```bash
make test
```

Las pruebas unitarias comprueban:

- Integridad de los seis registros oficiales.
- Validación de códigos existentes, inexistentes e incorrectos.
- Tratamiento de punteros nulos.
- Lectura y escritura mediante tuberías.
- Comunicación mediante sockets conectados.
- Recepción de solicitudes completas e incompletas.
- Gestión de desconexiones.
- Formato de respuestas y control de capacidad.
- Tratamiento de errores de entrada y salida.

### 12.2. Smoke Test

El servidor admite la bandera de prueba automática:

```bash
./server --test-run
```

Esta modalidad utiliza un puerto TCP temporal sobre la interfaz local para evitar conflictos con el servidor normal.

La prueba comprueba la base de datos, el establecimiento de una conexión TCP real, la creación del proceso hijo, la comunicación mediante tubería, la respuesta del servidor y la liberación de los recursos utilizados.

Al concluir satisfactoriamente muestra:

```text
Smoke test: OK
```

El código de salida esperado es cero.

La compilación y ejecución automática de esta prueba pueden realizarse conjuntamente mediante:

```bash
make smoke-test
```

La compilación es responsabilidad del Makefile, mientras que el ejecutable realiza la verificación funcional.

### 12.3. Pruebas de integración del servidor

Con el servidor ejecutándose en el puerto 6666:

```bash
python3 tests/test_server.py
```

Estas pruebas verifican los seis episodios, las solicitudes incorrectas, la recepción fragmentada de datos y la atención concurrente de conexiones independientes.

### 12.4. Pruebas integrales del sistema

Con el puerto 6666 libre:

```bash
make integration-test
```

El programa de pruebas inicia automáticamente el servidor y utiliza los ejecutables reales para comprobar el funcionamiento conjunto del sistema.

Se verifican las modalidades de ejecución del cliente, la comunicación IPC previa a la consulta, la concurrencia, la atención de doce consultas concurrentes, la supervivencia ante SIGINT, la ausencia de hijos pendientes y el tratamiento de la conexión cuando el servidor no está disponible.

El programa de pruebas finaliza automáticamente el servidor al concluir la ejecución.

### 12.5. Verificación de memoria y descriptores

Se utilizó Valgrind para analizar las pruebas unitarias, el servidor y el cliente.

Para generar previamente los ejecutables principales y los correspondientes a las pruebas unitarias, se ejecuta:
```bash
make test
```

A continuación, pueden realizarse las siguientes comprobaciones mediante Valgrind:

```bash
valgrind --leak-check=full --track-fds=yes \
    --error-exitcode=1 ./tests/test_monitor
```

```bash
valgrind --leak-check=full --track-fds=yes \
    --error-exitcode=1 ./tests/test_utils
```

```bash
valgrind --leak-check=full --track-fds=yes \
    --error-exitcode=1 ./server --test-run
```

También se verificó el servidor durante su funcionamiento normal, generando informes independientes para el padre y los procesos hijos.

Después de incorporar la finalización ordenada mediante SIGTERM, los informes analizados mostraron cero errores, cero bytes de memoria sin liberar y ausencia de descriptores no heredados abiertos al finalizar.

### 12.6. Reproducibilidad

Se creó una copia independiente del repositorio remoto en un directorio temporal para comprobar que los archivos versionados eran suficientes para construir y ejecutar el sistema.

Desde dicha copia se realizaron satisfactoriamente la compilación, las pruebas unitarias, el Smoke Test y las pruebas integrales.

### 12.7. Resultados obtenidos

| Comprobación | Resultado |
| --- | --- |
| Compilación estricta | Satisfactoria |
| Consulta de los seis episodios | Satisfactoria |
| Pruebas unitarias | Superadas |
| Smoke Test | Superado |
| Comunicación IPC | Verificada |
| Atención concurrente | Verificada |
| Recepción fragmentada | Verificada |
| Tratamiento de SIGINT | Verificado |
| Recolección de procesos hijos | Verificada |
| Finalización ordenada del padre | Verificada |
| Análisis de memoria y recursos | Satisfactorio en los escenarios probados |
| Pruebas integrales | Superadas |
| Construcción desde un clon limpio | Satisfactoria |

## 13. Evidencias de funcionamiento

Las siguientes capturas muestran diferentes escenarios de compilación, ejecución y verificación del sistema.

### Compilación y prueba automática

![Compilación y Smoke Test](screenshot/01_compilacion_smoke_test.png)

### Comunicación cliente-servidor

![Consulta de episodios mediante TCP](screenshot/02_cliente_servidor.png)

### Concurrencia y manejo de señales

![Pruebas de concurrencia y señales](screenshot/03_concurrencia_senales.png)

### Pruebas integrales

![Resultados de las pruebas integrales](screenshot/04_pruebas_integrales.png)

### Verificación de memoria y recursos

Análisis mediante Valgrind del proceso padre y del proceso hijo durante la ejecución del Smoke Test.

![Resultados de Valgrind](screenshot/05_valgrind.png)

### Reproducibilidad del proyecto

![Pruebas desde un clon limpio](screenshot/06_reproducibilidad.png)

## 14. Alcance y limitaciones

El sistema se desarrolló de acuerdo con el alcance académico de la tarea integradora.

La base de datos contiene los seis registros proporcionados en la orientación oficial. No se establece una conexión externa con IMDb ni se actualizan automáticamente las calificaciones.

La comunicación utiliza exclusivamente IPv4 y cada conexión procesa una solicitud.

Los tiempos de espera se aplican a las operaciones individuales de comunicación y no constituyen un límite absoluto para la duración de una conexión.

El servidor utiliza un modelo de proceso por conexión y no establece un límite propio de procesos hijos simultáneos.

La finalización ordenada del padre se ha diseñado y probado una vez concluidas las consultas. No se implementa un mecanismo coordinado de apagado de todos los hijos que pudieran permanecer activos.

Estas decisiones permiten mantener una implementación acorde con los objetivos docentes del proyecto sin incorporar mecanismos ajenos a su alcance.

## 15. Control de versiones

El desarrollo del proyecto se realizó mediante Git y el repositorio proporcionado por GitHub Classroom.

Se utilizó la rama develop para implementar y verificar progresivamente los componentes del sistema.

La implementación del cliente se incorporó mediante una rama independiente, feature/client, conservando el historial de su contribución.

Los commits documentan la incorporación de los módulos, el servidor concurrente, el cliente TCP, la automatización de la compilación y las pruebas del sistema.

La rama main se reserva para la integración de la versión destinada a la entrega final.

---

Proyecto Final de Programación de Sistemas.

Universidad Central «Marta Abreu» de Las Villas.

Curso 2026-2027. Grupo 9.