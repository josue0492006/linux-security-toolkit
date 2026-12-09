# NOC L1 Runbook — Linux Infrastructure (Ubuntu/Debian)

**Nivel:** NOC L1 / Junior  
**Objetivo:** practicar monitoreo, diagnóstico inicial, documentación y escalamiento de incidentes Linux.  
**Entorno recomendado:** una VM Ubuntu Server o Debian, o WSL2.  
**Regla principal:** observa primero, cambia después. No reinicies servicios, borres archivos ni modifiques firewall sin autorización.

---

## 1. Flujo de trabajo NOC L1

Para cada alerta sigue este orden:

1. **Identificar:** ¿qué equipo, servicio, IP y alerta están involucrados?
2. **Validar:** confirma que el problema existe; descarta una alerta aislada.
3. **Medir impacto:** servicio afectado, usuarios, alcance y hora de inicio.
4. **Diagnosticar:** ejecuta comprobaciones de solo lectura.
5. **Mitigar:** únicamente acciones autorizadas y documentadas.
6. **Verificar:** comprueba si el servicio se recuperó.
7. **Documentar y escalar:** registra evidencia, comandos y resultados.

### Plantilla rápida para registrar un incidente

```text
ID:
Fecha/hora y zona horaria:
Host / IP:
Servicio:
Alerta:
Impacto observado:
Síntomas:
Comprobaciones ejecutadas:
Resultados / evidencia:
Acciones realizadas:
Estado actual:
Escalado a:
Próxima actualización:
```

---

## 2. Comandos esenciales

### Identidad, sistema y uptime

```bash
hostname
hostname -I
date
uptime
who
uname -a
cat /etc/os-release
```

### CPU y procesos

```bash
top
ps aux --sort=-%cpu | head
ps aux --sort=-%mem | head
free -h
```

En `top`, pulsa `q` para salir. No mates procesos sin autorización.

### Memoria y swap

```bash
free -h
vmstat 1 5
grep -E 'MemTotal|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

### Disco e inodos

```bash
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
```

`df -h` muestra espacio; `df -i` muestra uso de inodos. No borres logs para liberar espacio sin aprobación.

### Servicios con systemd

```bash
systemctl --failed
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

Antes de reiniciar o recargar un servicio, valida su configuración cuando el servicio lo permita:

```bash
sudo nginx -t
```

Para otros servicios consulta su documentación: no todos aceptan `-t`.

### Logs

```bash
journalctl -p warning -n 50 --no-pager
journalctl -u nginx -n 50 --no-pager
journalctl -u nginx --since "30 minutes ago" --no-pager
journalctl -f
```

Pulsa `Ctrl+C` para salir de `journalctl -f`.

### Red, puertos y DNS

```bash
ip -br addr
ip route
ping -c 4 1.1.1.1
getent hosts example.com
ss -tulpn
ss -lntp
```

Si están instaladas las herramientas:

```bash
dig example.com
traceroute 1.1.1.1
nc -vz 127.0.0.1 80
```

Un ping fallido no demuestra por sí solo que un servidor esté caído: ICMP puede estar bloqueado.

### Procesos y archivos

```bash
ps -ef | grep '[n]ginx'
ls -lah /var/log
stat /ruta/al/archivo
namei -l /ruta/al/archivo
```

### Firewall UFW

```bash
sudo ufw status verbose
```

No habilites, deshabilites ni agregues reglas en producción sin autorización y una ventana de cambio aprobada.

---

## 3. Diagnóstico por tipo de alerta

### A. Servicio caído

```bash
systemctl status nginx --no-pager
journalctl -u nginx -n 80 --no-pager
sudo nginx -t
ss -lntp
```

Busca: configuración inválida, puerto ocupado, dependencia caída, permisos o falta de recursos.

**No hagas:** reiniciar repetidamente sin revisar logs ni validar la configuración.

### B. CPU alta

```bash
uptime
top
ps aux --sort=-%cpu | head -10
```

Registra proceso, porcentaje de CPU, duración y si afecta al servicio. Compara con la carga normal del host.

### C. Memoria alta

```bash
free -h
vmstat 1 5
ps aux --sort=-%mem | head -10
```

Distingue memoria usada de memoria disponible. Linux utiliza RAM libre como caché; no concluyas que existe una falla solo por ver poca memoria `free`.

### D. Disco lleno

```bash
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
```

Identifica filesystem, porcentaje, punto de montaje y directorios grandes. No borres archivos ni logs sin autorización.

### E. Sitio web no responde

```bash
systemctl status nginx --no-pager
ss -lntp
curl -I --max-time 5 http://127.0.0.1
getent hosts nombre-del-dominio
```

Si `curl` no está instalado, registra esa limitación. Compara acceso local y remoto si tienes autorización.

### F. Problema DNS

```bash
getent hosts example.com
cat /etc/resolv.conf
ip route
ping -c 3 1.1.1.1
```

Si la IP responde pero el nombre no resuelve, puede ser DNS; valida desde más de un equipo antes de concluir.

### G. Puerto no disponible

```bash
ss -lntp
nc -vz 127.0.0.1 5432
systemctl status nombre-del-servicio --no-pager
```

Confirma que el puerto esperado esté escuchando y que la prueba se haga desde el host correcto.

### H. SSH no conecta

```bash
systemctl status ssh --no-pager
ss -lntp | grep ':22'
sudo ufw status verbose
journalctl -u ssh -n 50 --no-pager
```

En algunas distribuciones el servicio puede llamarse `sshd`. No abras SSH a Internet ni cambies reglas de firewall como prueba.

---

## 4. Laboratorio: 12 escenarios prácticos

**Cómo practicar:** lee solo el síntoma, escribe tu hipótesis, ejecuta las comprobaciones y documenta el resultado. Después compara tu diagnóstico con la guía.

### Escenario 1 — Nginx aparece como caído

**Alerta:** `HTTP service unavailable`  
**Objetivo:** determinar estado del servicio y causa probable.

Comandos:
```bash
systemctl status nginx --no-pager
journalctl -u nginx -n 50 --no-pager
sudo nginx -t
ss -lntp
```

**Debes entregar:** estado, error exacto de log, resultado de validación y siguiente paso recomendado. No reinicies antes de validar.

### Escenario 2 — CPU al 95%

**Alerta:** CPU > 90% durante 10 minutos.  
**Objetivo:** encontrar los procesos que más CPU consumen.

```bash
uptime
top
ps aux --sort=-%cpu | head -10
```

**Debes entregar:** proceso principal, CPU observada, duración conocida e impacto. Escala si es un proceso desconocido o persistente.

### Escenario 3 — RAM al 98%

**Alerta:** memoria usada > 95%.  
**Objetivo:** comprobar memoria disponible, swap y procesos principales.

```bash
free -h
vmstat 1 5
ps aux --sort=-%mem | head -10
```

**Debes entregar:** RAM total/disponible, swap, proceso principal y si hay señales de presión de memoria.

### Escenario 4 — Disco raíz al 92%

**Alerta:** `/` supera el umbral de capacidad.  
**Objetivo:** localizar el filesystem y directorios que más ocupan.

```bash
df -h
df -i
du -xhd1 /var 2>/dev/null | sort -h
```

**Debes entregar:** filesystem afectado, uso, directorio sospechoso y escalamiento. No borres nada.

### Escenario 5 — DNS no resuelve

**Alerta:** usuarios reportan que el dominio no abre.  
**Objetivo:** separar conectividad IP de resolución DNS.

```bash
ping -c 3 1.1.1.1
getent hosts example.com
cat /etc/resolv.conf
ip route
```

**Debes entregar:** qué prueba funciona, cuál falla y tu hipótesis. Recuerda que ICMP puede estar filtrado.

### Escenario 6 — Puerto 80 sin escucha

**Alerta:** monitor reporta puerto HTTP cerrado.  
**Objetivo:** revisar escucha y servicio.

```bash
ss -lntp
systemctl status nginx --no-pager
journalctl -u nginx -n 50 --no-pager
```

**Debes entregar:** si hay proceso escuchando, puerto esperado y error encontrado.

### Escenario 7 — Error 502 Bad Gateway

**Alerta:** Nginx responde 502.  
**Objetivo:** revisar proxy y backend sin asumir que Nginx está caído.

```bash
systemctl status nginx --no-pager
journalctl -u nginx -n 50 --no-pager
ss -lntp
```

**Debes entregar:** estado de Nginx, puerto del backend esperado (si está documentado), evidencia y escalamiento al equipo responsable del backend.

### Escenario 8 — SSH no disponible

**Alerta:** no se puede acceder por SSH.  
**Objetivo:** revisar servicio, puerto y firewall en el host, si tienes acceso alternativo autorizado.

```bash
systemctl status ssh --no-pager
ss -lntp
sudo ufw status verbose
journalctl -u ssh -n 50 --no-pager
```

**Debes entregar:** servicio activo/inactivo, puerto en escucha y evidencia. No cambies reglas.

### Escenario 9 — Permiso denegado

**Alerta:** una aplicación no puede leer un archivo.  
**Objetivo:** revisar permisos y ruta completa.

```bash
ls -l /ruta/al/archivo
namei -l /ruta/al/archivo
id usuario_app
```

**Debes entregar:** propietario, grupo, permisos y componente de la ruta que bloquea el acceso. No uses `chmod 777` como solución.

### Escenario 10 — Servicio falla después de un cambio

**Alerta:** aplicación dejó de iniciar después de una modificación.  
**Objetivo:** obtener evidencia y validar configuración.

```bash
systemctl status nombre-servicio --no-pager
journalctl -u nombre-servicio -n 80 --no-pager
```

Si existe un comando oficial de validación, ejecútalo antes de proponer reload/restart. Registra hora del cambio y quién lo realizó, si se conoce.

### Escenario 11 — Pérdida de conectividad

**Alerta:** host no llega a un destino interno.  
**Objetivo:** revisar IP, ruta y resolución.

```bash
ip -br addr
ip route
getent hosts nombre-interno
ping -c 4 IP_DESTINO
```

**Debes entregar:** interfaz/IP, ruta por defecto, destino probado y resultados. Escala con origen, destino y hora.

### Escenario 12 — Muchos errores en logs

**Alerta:** aumento de errores en una aplicación.  
**Objetivo:** identificar unidad, ventana temporal y patrón.

```bash
journalctl -p err --since "1 hour ago" --no-pager
journalctl -u nombre-servicio --since "1 hour ago" --no-pager
```

**Debes entregar:** mensajes representativos, frecuencia aproximada, hora inicial y servicio afectado. No compartas secretos ni datos personales en el ticket.

---

## 5. Simulación de turno NOC

Realiza esta práctica como si estuvieras trabajando:

1. Recibes una alerta con host, servicio, hora y umbral.
2. Confirmas el estado con dos comprobaciones independientes.
3. Reúnes logs y métricas.
4. Determinas impacto y prioridad según el procedimiento de tu equipo.
5. Decides: resolver dentro de tu autorización o escalar.
6. Redactas un ticket breve y claro.
7. Haces una verificación final y dejas el estado actualizado.

### Ejemplo de ticket

```text
Título: [ALERTA] Nginx no responde en servidor web-01

Host: web-01
Servicio: nginx
Hora: 2026-12-09 16:00 (UTC-7)
Impacto: el endpoint HTTP no responde desde la comprobación local.
Validaciones:
- systemctl status nginx: failed
- nginx -t: configuración inválida (registrar mensaje exacto)
- journalctl: error relacionado con la configuración

Acción L1:
- No se realizó reinicio.
- Se conservaron evidencias y se escaló al equipo Linux.

Estado: Escalado / pendiente de resolución.
```

---

## 6. Comandos que requieren cuidado

No ejecutes estos comandos en sistemas reales sin autorización explícita, ventana de cambio y plan de reversión:

```bash
sudo systemctl restart ...
sudo systemctl stop ...
sudo reboot
sudo ufw disable
sudo ufw allow ...
sudo rm -rf ...
sudo chmod -R ...
sudo chown -R ...
sudo kill -9 ...
```

En el laboratorio puedes practicar cambios controlados en una VM desechable, tomando snapshots antes de empezar.

---

## 7. Checklist de competencia L1

- [ ] Identifico host, IP, servicio y hora de una alerta.
- [ ] Consulto estado de servicios con `systemctl`.
- [ ] Busco errores con `journalctl`.
- [ ] Reviso CPU, RAM y swap.
- [ ] Reviso espacio e inodos.
- [ ] Verifico puertos con `ss`.
- [ ] Compruebo DNS y rutas.
- [ ] Interpreto permisos Linux.
- [ ] Distingo diagnóstico de remediación.
- [ ] Documento evidencia y escalo con claridad.

**Meta de práctica:** completar los 12 escenarios y redactar un ticket para cada uno. Repite los que no puedas resolver sin consultar la guía.
