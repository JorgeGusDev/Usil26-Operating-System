# Laboratorio14: Security Auditing and Vulnerability Identification in Linux

**Curso:** Sistemas Operativos  
**Tema:** Seguridad y protección de sistemas operativos  
**Entorno:** Oracle VirtualBox, Kali Linux y Metasploitable 2   


## 1. Objetivo

Realizar una auditoría de seguridad utilizando Kali Linux y Metasploitable 2 para identificar, reproducir y analizar vulnerabilidades y configuraciones inseguras relacionadas con la gestión de memoria, el flujo de ejecución, servicios de red, kernel, usuarios, privilegios, procesos, mecanismos de autenticación, registros del sistema y reglas de firewall.

## 2. Descarga de las máquinas virtuales

Para desarrollar el laboratorio, descargar e instalar los siguientes recursos:

| Recurso | Descripción | Enlace de descarga |
|---|---|---|
| **Oracle VirtualBox** | Software de virtualización para ejecutar las máquinas virtuales. | [Descargar VirtualBox](https://www.virtualbox.org/wiki/Downloads) |
| **Kali Linux** | Sistema operativo utilizado como estación de auditoría. Seleccionar la imagen preconfigurada para VirtualBox. | [Descargar Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines) |
| **Metasploitable 2** | Máquina virtual Linux intencionalmente vulnerable para realizar auditorías de seguridad. | [Descargar Metasploitable 2](https://sourceforge.net/projects/metasploitable/files/Metasploitable2/) |

### Instrucciones de instalación

1. Instalar Oracle VirtualBox en el equipo.
2. Descargar Kali Linux para VirtualBox, descomprimir el archivo e incorporar la máquina virtual a VirtualBox.
3. Descargar Metasploitable 2 y descomprimir el archivo.
4. Crear una nueva máquina virtual Linux de 32 bits para Metasploitable 2, utilizando el disco virtual `.vmdk` incluido.
5. Configurar ambas máquinas con el mismo adaptador de red Host-only.
6. Iniciar ambas máquinas virtuales.

**Credenciales predeterminadas:**

| Máquina virtual | Usuario | Contraseña |
|---|---|---|
| Kali Linux (imagen oficial preconfigurada) | `kali` | `kali` |
| Metasploitable 2 | `msfadmin` | `msfadmin` |

> **Importante:** Metasploitable 2 contiene vulnerabilidades deliberadas. Debe ejecutarse exclusivamente en una red de laboratorio aislada, sin acceso directo a Internet ni a redes externas.

## 3. Configuración del entorno virtual

Se utilizarán dos máquinas virtuales en Oracle VirtualBox, conectadas mediante una red **Host-only** para mantener aislado el sistema vulnerable.

| Máquina virtual | Función | Adaptador 1 | Adaptador 2 |
|---|---|---|---|
| Kali Linux | Estación de auditoría | Host-only | Deshabilitado |
| Metasploitable 2 | Sistema objetivo | Host-only | Deshabilitado |

**Instrucciones:**

1. Apagar ambas máquinas virtuales.
2. Ingresar a VirtualBox → Configuración → Red.
3. Configurar el Adaptador 1 de ambas máquinas como **Host-only Adapter**.
4. Seleccionar exactamente el mismo adaptador Host-only en ambas máquinas.
5. Deshabilitar los demás adaptadores.
6. Iniciar Kali Linux y Metasploitable 2.

> **Importante:** Metasploitable 2 debe permanecer aislada de Internet y de redes externas. Todas las pruebas se realizarán exclusivamente dentro del laboratorio.

## 4. Actividades prácticas

Preparar previamente en Kali las herramientas `gcc`, `git`, `nmap`, `netcat`, `openssh-client`, `mariadb-client` y `dnsutils` si no están instaladas. Utilizar Internet únicamente en Kali para la preparación, nunca en Metasploitable.

Las actividades 1 a 3 se realizan en las consolas locales indicadas. Desde la actividad 5, mantener dos terminales en Kali: **Terminal 1 (Kali)** para pruebas externas y **Terminal 2 (SSH a Metasploitable)** para auditoría interna. Los comandos indicados para Metasploitable se ejecutan en la Terminal 2 a partir de ese momento.

### Actividad 1. Identificación y reproducción de una vulnerabilidad de Buffer Overflow

**En Kali Linux:**

Crear un programa en lenguaje C:

```bash
nano buffer.c
```

Introducir el siguiente código:

```c
#include <stdio.h>
#include <string.h>

#define BUFFER_SIZE 8

int main(int argc, char *argv[])
{
    int j = 0;
    char buffer[BUFFER_SIZE];
    int k = 0;

    if (argc < 2)
        return -1;

    strcpy(buffer, argv[1]);

    printf("K=%d, J=%d, buffer=%s\n", k, j, buffer);

    return 0;
}
```

**a. Detección del desbordamiento de memoria**

Compilar utilizando AddressSanitizer:

```bash
gcc -g -fsanitize=address buffer.c -o buffer
```

Ejecutar con una entrada válida:

```bash
./buffer HOLA
```

Ejecutar con una entrada que exceda la capacidad del búfer:

```bash
./buffer ABCDEFGHIJK
```

Identificar el error `stack-buffer-overflow`, la función responsable, la línea de código y la cantidad de bytes que se intenta escribir. El búfer tiene 8 bytes de capacidad y la cadena requiere 12 bytes, incluido el terminador `\0`.

**b. Verificación de la corrupción de memoria**

Compilar sin AddressSanitizer:

```bash
gcc buffer.c -o buffer
```

Ejecutar:

```bash
./buffer ABCDEFGHIJK
```

En el entorno de referencia se obtuvo:

```text
K=4934217, J=0, buffer=ABCDEFGHIJK
```

Analizar cómo el desbordamiento puede modificar otras variables del programa. El valor de `k` observado corresponde a los bytes de `I`, `J`, `K` y `\0` interpretados como un entero en arquitectura Little Endian. Los resultados pueden variar según el compilador y la distribución de memoria.

**c. Mitigación de la vulnerabilidad**

Reemplazar la instrucción vulnerable:

```c
strcpy(buffer, argv[1]);
```

Por:

```c
snprintf(buffer, sizeof(buffer), "%s", argv[1]);
```

Compilar y ejecutar nuevamente:

```bash
gcc -g -fsanitize=address buffer.c -o buffer
./buffer ABCDEFGHIJK
```

Resultado esperado:

```text
K=0, J=0, buffer=ABCDEFG
```

Verificar que no se produzca el desbordamiento y explicar por qué AddressSanitizer detecta la vulnerabilidad, pero no corrige el código fuente.

**Evidencia:** Código fuente, detección del Buffer Overflow mediante AddressSanitizer, resultados de la ejecución sin instrumentación, análisis de la corrupción de memoria y validación de la medida de mitigación.

### Actividad 2. Alteración de la ejecución mediante execvp()

**En Kali Linux:**

Crear un programa en lenguaje C:

```bash
nano shell.c
```

Introducir el siguiente código:

```c
#include <stdio.h>
#include <unistd.h>

void func(void)
{
    char *args[] = {"/bin/sh", NULL};
    execvp("/bin/sh", args);
    perror("execvp");
}

int main(void)
{
    printf("Ejecutando programa original\n");
    fflush(stdout);
    func();
    printf("Finalizando programa\n");
    return 0;
}
```

**a. Compilación y ejecución**

```bash
gcc shell.c -o shell
./shell
```

Verificar que se inicia una shell y ejecutar:

```bash
whoami
id
pwd
echo $$
```

Salir de la shell:

```bash
exit
```

**Evidencia:** Código fuente, compilación, ejecución de la shell, identificación del usuario y privilegios, y explicación del reemplazo de la imagen del proceso.

### Actividad 3. Identificación de procesos con consumo elevado de CPU

**En Metasploitable 2 (desde su consola local):**

```bash
ps aux --sort=-%cpu | head -10
```

Identificar los procesos con mayor consumo de CPU, sus usuarios propietarios, PID, porcentaje de memoria y comandos asociados. La salida incluye la cabecera y hasta nueve procesos.

**Evidencia:** Captura de los procesos ordenados por consumo de CPU y análisis de posibles anomalías y privilegios innecesarios.

### Actividad 4. Identificación de direcciones IP y conectividad

**En Metasploitable 2:**

```bash
ifconfig
```

**En Kali Linux:**

```bash
ip -br a
```

Comprobar la conectividad hacia Metasploitable 2:

```bash
ping -c 4 192.168.56.102
```

Registrar las direcciones IP de ambas máquinas y verificar la comunicación.

> La dirección `192.168.56.102` es la identificada en el entorno de referencia. Sustituirla si la máquina obtiene una dirección diferente.

**Evidencia:** Direcciones IP y conectividad entre las máquinas virtuales.

### Actividad 5. Acceso remoto mediante SSH

**En Kali Linux:**

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.56.102
```

**Credenciales del laboratorio:**

- Usuario: `msfadmin`
- Contraseña: `msfadmin`

Si el servidor requiere un algoritmo antiguo de intercambio de claves, utilizar:

```bash
ssh -o HostKeyAlgorithms=+ssh-rsa \
    -o KexAlgorithms=+diffie-hellman-group1-sha1 \
    msfadmin@192.168.56.102
```

Utilizar estas excepciones criptográficas únicamente para la máquina vulnerable del laboratorio.

Una vez conectado, verificar que el terminal muestre:

```text
msfadmin@metasploitable:~$
```

Mantener esta sesión SSH abierta en la Terminal 2. Abrir otra terminal de Kali (Terminal 1) para Nmap, Netcat, SCP y las demás comprobaciones externas.

**Evidencia:** Captura de la conexión SSH establecida.

### Actividad 6. Auditoría externa de servicios mediante Nmap

**En Kali Linux:**

```bash
nmap -sV 192.168.56.102
```

Identificar los puertos abiertos, los servicios activos y las versiones detectadas.

Registrar los principales servicios:

| Puerto | Servicio | Debilidad que debe investigarse |
|---|---|---|
| 21 | FTP (vsftpd 2.3.4) | Versión asociada a una distribución comprometida con puerta trasera |
| 22 | SSH | Algoritmos criptográficos heredados |
| 23 | Telnet | Comunicación sin cifrado |
| 139/445 | Samba | Posibles vulnerabilidades y exposición de recursos |
| 512–514 | r-services | Protocolos antiguos de acceso remoto |
| 1524 | bindshell | Posible shell remoto privilegiado expuesto |

**Evidencia:** Captura del escaneo y tabla de servicios identificados.

### Actividad 7. Verificación de servicios remotos inseguros

**En Kali Linux:**

```bash
nc -vz 192.168.56.102 23
```

```bash
nc -vz 192.168.56.102 1524
```

Comprobar la accesibilidad de los servicios Telnet y bindshell, sin establecer una sesión interactiva.

**Evidencia:** Resultados de las conexiones TCP y descripción de los riesgos asociados a los servicios expuestos.

### Actividad 8. Auditoría del kernel y sistema operativo

**En Metasploitable 2 mediante SSH:**

```bash
uname -a
```

```bash
cat /etc/issue
```

```bash
cat /proc/version
```

Identificar:

- Distribución y versión del sistema operativo.
- Versión del kernel Linux.
- Arquitectura del sistema.
- Antigüedad de los componentes.

Registrar las versiones y documentar los riesgos asociados a sistemas operativos obsoletos.

**Evidencia:** Información del kernel y distribución Linux.

### Actividad 9. Auditoría de usuarios y privilegios

**En Metasploitable 2:**

```bash
whoami
```

```bash
id msfadmin
```

```bash
groups msfadmin
```

```bash
sudo -l
```

Identificar los grupos administrativos y los privilegios efectivos del usuario.

En el entorno de referencia se identificaron grupos como:

| Grupo | Función | Riesgo potencial |
|---|---|---|
| admin | Administración del sistema | Privilegios elevados |
| adm | Acceso a determinados registros | Exposición de información |
| lpadmin | Administración de impresoras | Privilegios innecesarios |
| sambashare | Gestión de recursos compartidos | Acceso a recursos compartidos |

**Evidencia:** Grupos del usuario, permisos sudo y posibles desviaciones del principio de mínimo privilegio.


### Actividad 10. Auditoría de autenticación y registros

**En Metasploitable 2:**

```bash
sudo chage -l msfadmin
```

Consultar los parámetros generales de contraseñas:

```bash
grep -E 'PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE' /etc/login.defs
```

Revisar los últimos eventos de autenticación:

```bash
sudo tail -n 20 /var/log/auth.log
```

Consultar los accesos recientes:

```bash
last -n 10
```

Identificar políticas de caducidad de contraseñas, eventos de autenticación y mecanismos de trazabilidad.

**Evidencia:** Configuración de autenticación y registros del sistema operativo.


### Actividad 11. Auditoría de procesos y servicios del sistema

**En Metasploitable 2:**

```bash
ps aux
```

```bash
sudo netstat -tulnp
```

En Kali, el equivalente moderno es `sudo ss -tulnp`.

Identificar procesos activos, usuarios propietarios y puertos asociados. Algunos detalles pueden requerir privilegios administrativos.

Revisar los servicios configurados para iniciarse automáticamente:

```bash
ls /etc/init.d/
```

```bash
ls /etc/rc2.d/
```

Relacionar los procesos identificados con los servicios detectados previamente mediante Nmap.

**Evidencia:** Procesos activos, servicios de red y mecanismos de inicio automático.



### Actividad 12. Auditoría de seguridad mediante Lynis

**a. Preparar Lynis en Kali Linux**

Descargar el auditor antes de aislar Kali o habilitar temporalmente NAT únicamente en Kali, sin habilitar reenvío de tráfico hacia Metasploitable. Mantener Metasploitable en Host-only durante todo el laboratorio.

```bash
git clone https://github.com/CISOfy/lynis.git
```

Transferir el directorio desde Kali utilizando SCP compatible con el servidor antiguo:

```bash
scp -O -r -o HostKeyAlgorithms=+ssh-rsa lynis msfadmin@192.168.56.102:/home/msfadmin/
```

Si falla la negociación del intercambio de claves, añadir `-o KexAlgorithms=+diffie-hellman-group1-sha1` antes del directorio `lynis`. Utilizar estas excepciones exclusivamente en el laboratorio. Deshabilitar NAT en Kali una vez descargadas las herramientas.

**b. Ejecutar la auditoría en Metasploitable**

Utilizar la sesión SSH establecida en la Actividad 5 (Terminal 2):

```bash
cd ~/lynis
sudo ./lynis audit system
```

Si SSH requiere un intercambio de claves antiguo, utilizar la opción indicada en la Actividad 5. La versión de Lynis y la compatibilidad con Ubuntu 8.04 pueden afectar los resultados; registrar las pruebas omitidas o fallidas.

**c. Analizar los resultados**

| Indicador | Metasploitable (referencia) | Kali (referencia) |
|---|---:|---:|
| Hardening Index | 62 | 60 |
| Pruebas realizadas | 274 | 268 |
| Advertencias finales | 7 | 0 |
| Sugerencias | 55 | 47 |

Registrar los resultados propios. El índice no representa un porcentaje de seguridad ni garantiza ausencia de vulnerabilidades. Los resultados de referencia corresponden a versiones diferentes de Lynis y no son directamente equivalentes.

| Advertencia | Identificador | Riesgo y medida de hardening (completar) |
|---|---|---|
| Versión de BIND expuesta | NAME-4210 | |
| Servidor DNS no responde | NETW-2704 | |
| Menos de dos servidores DNS responden | NETW-2705 | |
| Información expuesta en banner SMTP | MAIL-8818 | |
| iptables sin reglas activas | FIRE-4512 | |
| postgresql.conf legible por otros usuarios | DBS-1828 | |
| start.conf legible por otros usuarios | DBS-1828 | |

Las advertencias DNS pueden deberse al aislamiento deliberado de la máquina y no constituyen por sí solas vulnerabilidades.

**d. Comprobar la exposición de la versión de BIND**

Desde Kali:

```bash
nmap -sV -p 53 192.168.56.102
dig @192.168.56.102 version.bind CHAOS TXT +short
```

Desde Metasploitable:

```bash
named -v
sudo ./lynis show details NAME-4210
```

Comparar la versión local con la información expuesta remotamente. BIND es una implementación del servicio DNS. Ocultar su versión no sustituye la actualización del software.

**Evidencia:** Auditoría, indicadores, matriz de advertencias y comprobación de BIND. Explicar por qué un índice superior no implica necesariamente mayor seguridad.

### Actividad 13. Análisis de logs y validación de vulnerabilidades

**a. Analizar registros en Metasploitable**

```bash
sudo grep -Ei 'warning|error|failed' /var/log/syslog
```

Identificar el mensaje de referencia:

```text
WARNING: mysql.user contains 1 root accounts without password!
```

Distinguir este hallazgo de errores de virtualización, resolución DNS o mensajes AJP que no demuestran por sí solos un ataque.

**b. Validar el acceso local**

```bash
mysql -u root
```

Dentro de MySQL:

```sql
SELECT User, Host, Password = '' AS SinPassword
FROM mysql.user
WHERE User = 'root';
```

Resultado de referencia:

```text
+------+------+-------------+
| User | Host | SinPassword |
+------+------+-------------+
| root | %    |           1 |
+------+------+-------------+
```

Interpretar `root`, `%` (cualquier host, sujeto a conectividad y otras restricciones) y `SinPassword = 1` (contraseña vacía). Salir con `exit;`.

**c. Validar el acceso remoto desde Kali**

```bash
mysql -h 192.168.56.102 -u root
```

Si aparece `ERROR 2026 (HY000): TLS/SSL error: wrong version number`, ejecutar:

```bash
mysql -h 192.168.56.102 -u root --skip-ssl
```

La excepción TLS se utiliza exclusivamente en la red aislada. El acceso remoto sin contraseña fue confirmado en el entorno de referencia.

**d. Verificar identidad, privilegios y alcance**

```sql
SELECT CURRENT_USER();
SHOW GRANTS;
SHOW DATABASES;
```

Registrar los resultados sin modificar datos. La cuenta root de MySQL no equivale necesariamente a root de Linux. Salir con `exit;`.

| Campo | Resultado de referencia |
|---|---|
| Hallazgo | Acceso remoto a MySQL sin contraseña |
| Servicio | MySQL 5.0.51a, TCP 3306 |
| Cuenta | root@% |
| Autenticación | Contraseña vacía |
| Acceso remoto | Confirmado |
| Referencia | CWE-306 (ausencia de autenticación para una función crítica) |
| Severidad | Potencialmente crítica, según los privilegios comprobados |
| Hardening | Contraseña robusta, restricción de hosts, mínimo privilegio, actualización y TLS |

**Evidencia:** Logs, acceso local, consulta de usuarios, acceso remoto y verificación de privilegios. Explicar cómo el análisis de logs complementa Lynis y Nmap.

### Actividad 14. Configuración y validación del firewall mediante iptables

**a. Auditar el firewall en Metasploitable**

```bash
sudo iptables -L -n -v
```

`-L` lista las reglas, `-n` evita resolver nombres y `-v` muestra detalles y contadores. Identificar las cadenas INPUT (tráfico local entrante), FORWARD (tráfico reenviado) y OUTPUT (tráfico local saliente). En el entorno de referencia las tres cadenas estaban vacías y tenían política ACCEPT. Relacionar con FIRE-4512 de Lynis.

**b. Comprobar la exposición de MySQL desde Kali**

```bash
nmap -p 3306 192.168.56.102
```

Resultado esperado: `3306/tcp open mysql`.

**c. Implementar una regla en Metasploitable**

```bash
sudo iptables -I INPUT -p tcp --dport 3306 -j DROP
```

| Parámetro | Función |
|---|---|
| `-I INPUT` | Inserta la regla al inicio de la cadena de entrada |
| `-p tcp` | Selecciona TCP |
| `--dport 3306` | Selecciona el puerto de destino |
| `-j DROP` | Descarta los paquetes coincidentes sin responder |

Diferenciar ACCEPT (permite), DROP (descarta silenciosamente) y REJECT (descarta y responde con un error).

**d. Validar desde Kali**

```bash
nmap -p 3306 192.168.56.102
```

Resultado esperado: `3306/tcp filtered mysql`.

Desde Metasploitable:

```bash
sudo iptables -L -n -v
```

Verificar la regla y los contadores `pkts` y `bytes` después del escaneo.

**e. Reevaluar mediante Lynis en Metasploitable**

```bash
cd ~/lynis
sudo ./lynis audit system
```

Comparar advertencias, sugerencias e índice con la Actividad 12. Verificar si desaparece FIRE-4512; no se garantiza que el índice aumente.

**f. Restaurar la configuración inicial**

```bash
sudo iptables -D INPUT -p tcp --dport 3306 -j DROP
```

Desde Kali:

```bash
nmap -p 3306 192.168.56.102
```

Comprobar que el servicio vuelve a estar disponible. La regla mitiga la exposición TCP, pero no corrige la contraseña vacía ni detiene MySQL. No hacer persistente la regla en este ejercicio.

**Evidencia:** Reglas iniciales, escaneo antes y después, regla y contadores, reevaluación Lynis y restauración. Explicar la diferencia entre mitigación y corrección de la vulnerabilidad.

## 5. Vulnerability Assessment and OS Hardening Statement

El estudiante deberá identificar **cinco vulnerabilidades, configuraciones inseguras o riesgos potenciales** de Metasploitable 2, sustentados en las evidencias obtenidas durante el laboratorio. Para cada hallazgo, deberá indicar el componente afectado, describir la debilidad identificada, analizar el riesgo de seguridad y proponer una medida de hardening que permita corregirla o mitigarla.


## 6. Entregables

Presentar un informe en formato PDF que contenga evidencias de todas las actividades, cuando corresponda.

