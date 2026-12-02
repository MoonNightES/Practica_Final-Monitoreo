**Video de demostración (YouTube): [Laboratorio M2 - Emmanuel Rodriguez, 20250798](https://youtu.be/3x4dwhqNT2I)**

# Laboratorio M2: Protección de un servidor web publicado

**Estudiante:** Emmanuel Orlando Rodriguez nunez  
**Matrícula:** 20250798  
**Entorno:** GNS3, FortiGate FortiOS 7.0.9, router Cisco R1, Kali Linux y Ubuntu con DVWA.

## Propósito

Publicar únicamente el servicio HTTP de DVWA a través de una IP virtual del FortiGate y demostrar la protección de la aplicación con WAF, IPS con cuarentena y una política DoS. La red «externa» de este laboratorio es simulada dentro de GNS3.

## Topología

![Topología del laboratorio con nombre, matrícula, conexiones e IP](graficos/topologia_m2_Emmanuel_20250798.svg)

Conexiones en GNS3: Kali `e0` ↔ R1 `f0/0`; R1 `g1/0` ↔ FortiGate `port2`; FortiGate `port3` ↔ Ubuntu `e0`; Cloud1 `eth1` ↔ FortiGate `port1` para administración.

![Conexiones reales en GNS3](graficos/conexiones_gns3.png)

Los dos gráficos anteriores también están disponibles por separado en [`graficos/`](graficos/): un diagrama vectorial con direcciones e interfaces y la captura de las conexiones en GNS3.

## Direccionamiento

| Equipo | Interfaz en GNS3 / sistema | Dirección | Puerta de enlace o función |
| --- | --- | --- | --- |
| Kali Linux | `e0` / `eth0` | `10.98.10.10/24` | `10.98.10.1` |
| R1-20250798 | `f0/0` | `10.98.10.1/24` | Red del atacante |
| R1-20250798 | `g1/0` | `10.98.20.1/30` | Hacia FortiGate `port2` |
| FG-Emmanuel-20250798 | `port1` | `192.168.23.159/24` observado por DHCP | Administración mediante Cloud1 |
| FG-Emmanuel-20250798 | `port2` | `10.98.20.2/30` | WAN; ruta predeterminada vía `10.98.20.1` |
| FG-Emmanuel-20250798 | `port3` | `10.98.30.1/24` | DMZ del servidor |
| Ubuntu con DVWA | `e0` / `ens33` | `10.98.30.10/24` | `10.98.30.1` |
| IP virtual HTTP | FortiGate `port2` | `10.98.20.2:80/TCP` | Redirige a `10.98.30.10:80/TCP` |

### Conectividad base

Las interfaces de R1 y FortiGate están activas. R1 alcanza `10.98.20.2`; Ubuntu alcanza `10.98.30.1`; Kali alcanza la IP virtual y recibe HTTP.

![Interfaces de FortiGate](imagenes/13_fortigate_interfaces_guardadas.png)

![Conectividad de R1 a FortiGate](imagenes/16_r1_ping_fortigate_exitoso.png)

![Conectividad de Ubuntu a FortiGate](imagenes/20_servidor_ip_ping_fortigate.png)

## Port forwarding: publicación exclusiva de HTTP

La IP virtual `VIP_DVWA_80` hace port forwarding solamente de `10.98.20.2:80/TCP` a `10.98.30.10:80/TCP`. La política `PUBLICAR_DVWA_HTTP` permite ese servicio de `port2` a `port3`, con NAT de origen desactivado y registro de sesiones. Esta publicación se verificó desde Kali, fuera de la DMZ, usando la dirección externa `10.98.20.2`.

![IP virtual con port forwarding TCP 80](imagenes/04_fortigate_vip.png)

La respuesta `HTTP/1.1 200 OK` a `curl -I http://10.98.20.2/dvwa/login.php` demuestra que la petición llega al servidor publicado mediante la VIP.

![Respuesta HTTP 200 del servidor publicado](imagenes/21_kali_vip_http_200.png)

El escaneo de 103 puertos desde Kali encontró `80/tcp open`; los otros 102 aparecieron como `filtered`.

![Nmap encuentra solo el puerto 80 abierto](imagenes/23_kali_nmap_solo_80.png)

## WAF: inyección SQL y XSS

El perfil `WAF_DVWA` tiene activadas con acción **Block** las firmas de SQL Injection y Cross Site Scripting, incluidas sus variantes Extended. La política HTTP utiliza inspección **Proxy-based** y registra todos los eventos.

![Perfil WAF con firmas SQLi y XSS](imagenes/06_fortigate_waf_perfil.png)

Los registros siguientes muestran tráfico de `10.98.10.10` hacia `10.98.30.10:80`, perfil `WAF_DVWA` y acción `blocked`.

![Registro WAF: SQL Injection Extended bloqueada](imagenes/27_fortigate_waf_sqli_log.png)

![Registro WAF: Cross Site Scripting bloqueado](imagenes/26_fortigate_waf_xss_log.png)

## IPS: detección, bloqueo y cuarentena

La firma personalizada `LAB_DVWA_CMDI` reconoce el patrón de prueba `ip=127.0.0.1%3Bid` en una petición HTTP. Está incluida en el sensor `IPS_DVWA` con acción **Quarantine** durante cinco minutos, aplicado a `PUBLICAR_DVWA_HTTP`.

![Firma IPS personalizada](imagenes/08_fortigate_ips_firma_formulario.png)

![Acción de cuarentena configurada en el sensor IPS](imagenes/10_fortigate_ips_sensor_quarantine_formulario.png)

El registro IPS muestra `LAB_DVWA_CMDI` y acción `dropped`. Kali recibe la página de bloqueo. El monitor del FortiGate muestra `10.98.10.10` como **Banned IP**, fuente **IPS** y tiempo restante de cuarentena.

![Registro de la firma IPS y bloqueo](imagenes/30_fortigate_ips_firma_dropped_log.png)

![Página de bloqueo vista en Kali](imagenes/31_kali_ips_pagina_bloqueo.png)

![IP del atacante en cuarentena](imagenes/32_fortigate_ips_cuarentena_ip.png)

## Política DoS: SYN flood y escaneo de puertos

La política `PROTEGER_DVWA_DOS` se aplica al tráfico entrante por `port2`. `tcp_port_scan` está en **Block**, umbral **20**, con registro; `tcp_syn_flood` está en **Block**, umbral **80**, con registro. Los registros muestran `clear_session`, `21 > threshold 20` para el escaneo y `81 > threshold 80` para el SYN flood.

![Política DoS con ambas anomalías](imagenes/12_fortigate_dos_formulario.png)

![Registro DoS de tcp_port_scan](imagenes/28_fortigate_dos_port_scan_log.png)

![Registro DoS de tcp_syn_flood](imagenes/29_fortigate_dos_syn_flood_log.png)

## Configuraciones y documentación técnica

- [Configuración de R1](configuraciones/R1-20250798.cfg): configuración aportada por el estudiante a partir de `show running-config`, con el formato normalizado para lectura.
- [Configuración de FortiGate](configuraciones/FG-Emmanuel-20250798.conf): secciones reales del respaldo GUI de FortiOS 7.0.9 que corresponden a este laboratorio. Se omitieron valores predeterminados, contraseñas, certificados y claves privadas para publicar el archivo de forma legible.
- [Documentación técnica en PDF](documentacion/Laboratorio_M2_Emmanuel_20250798.pdf): diseño, direccionamiento, configuración, resultados, comandos utilizados por equipo y explicación del propósito de cada bloque; incluye las decisiones tomadas en la GUI de FortiGate.

Las capturas de pantalla que sustentan cada requisito se encuentran en [`imagenes/`](imagenes/). El diagrama vectorial y la captura de la topología están en [`graficos/`](graficos/).
