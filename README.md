<div align="center">

<img src="docs/assets/logo.svg" width="180" alt="OpSiem Logo"/>

# OpSiem

### SIEM / XDR Open Source para PYMES colombianas

[![Licencia](https://img.shields.io/badge/Licencia-Propietaria-red?style=flat-square)](LICENSE.txt)
[![Wazuh](https://img.shields.io/badge/Wazuh-4.14.4-blue?style=flat-square)](https://wazuh.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.35-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Grafana](https://img.shields.io/badge/Grafana-latest-F46800?style=flat-square&logo=grafana&logoColor=white)](https://grafana.com)
[![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-yellow?style=flat-square)]()
[![Colombia](https://img.shields.io/badge/Hecho%20en-Colombia-yellow?style=flat-square)]()

---

**Seguridad empresarial real. Precios accesibles. En español.**

[Ver capacidades](#-capacidades) • [Dispositivos compatibles](#-dispositivos-compatibles) • [Contacto](#-contacto)

</div>

---

## Que es OpSiem?

**OpSiem** es una plataforma de seguridad gestionada (SIEM/XDR) construida sobre tecnologia open source, disenada especificamente para PYMES colombianas que necesitan proteccion empresarial real sin los costos de soluciones como Fortinet o Sophos.

Detecta amenazas en tiempo real, responde automaticamente y explica cada alerta en espanol para que cualquier persona en tu empresa entienda que esta pasando y que se hizo al respecto.

---

## Capacidades

### Deteccion y respuesta
- Monitoreo continuo 24/7 de toda la infraestructura
- Deteccion de ataques de fuerza bruta, malware y ransomware
- Deteccion de accesos no autorizados y movimiento lateral
- Respuesta automatica — bloqueo de amenazas en menos de 30 segundos
- Monitoreo de integridad de archivos criticos del sistema

### Inteligencia y analisis
- Analisis de amenazas con IA — alertas explicadas en espanol
- Correlacion de eventos de multiples fuentes
- Threat hunting y deteccion de vulnerabilidades
- Mapeo con framework MITRE ATT&CK

### Cumplimiento normativo
- Ley 1581 de 2012 — Proteccion de datos Colombia
- PCI DSS — Seguridad para pagos con tarjeta
- ISO 27001 — Sistema de gestion de seguridad
- NIST 800-53 — Marco de ciberseguridad

### Automatizacion
- Tickets automaticos ante incidentes
- Notificaciones por email y Telegram
- Reportes ejecutivos semanales en PDF
- Onboarding automatico de nuevos clientes
- Bloqueo automatico en routers y firewalls

### Dashboards por perfil

| Perfil | Acceso | Ve |
|---|---|---|
| Gerente | Dashboard ejecutivo | Resumen semanal, cumplimiento, tendencias |
| Tecnico | Wazuh Dashboard | Alertas tiempo real, agentes, vulnerabilidades |
| Administrador | Acceso completo | Todos los clientes, configuracion global |

---

## Dispositivos Compatibles

OpSiem se integra con los equipos que tu empresa ya tiene sin reemplazar infraestructura existente.

### Seguridad de red

| Dispositivo | Integracion |
|---|---|
| MikroTik (todas las series) | Syslog + API RouterOS — bloqueo automatico |
| Fortinet Fortigate | Syslog + FortiAPI — respuesta activa |
| OPNsense / pfSense | Syslog + Suricata IDS/IPS |
| Huawei eKit | Syslog |

### Conectividad

| Dispositivo | Integracion |
|---|---|
| Aruba Instant On AP | Syslog + Aruba Central API |
| Aruba Switch 1930 | SNMP + Syslog |

### Endpoints y servidores

| Dispositivo | Integracion |
|---|---|
| Windows 10/11/Server | Agente Wazuh nativo |
| Linux (Ubuntu, CentOS, RHEL) | Agente Wazuh nativo |
| macOS | Agente Wazuh nativo |
| Bitdefender GravityZone | API REST |

### Nube y contenedores

| Plataforma | Integracion |
|---|---|
| Docker / Kubernetes | Agente + API nativa |
| Amazon Web Services | API CloudTrail |
| Google Cloud Platform | API nativa |
| Microsoft Azure | API nativa |
| Office 365 | Microsoft Graph API |

---

## Automatizacion e IA

### Flujo de respuesta automatica

```
Ataque detectado en menos de 5 segundos
        |
Wazuh analiza y clasifica la amenaza
        |
Respuesta automatica simultanea:
  - IP bloqueada en el router/firewall
  - Ticket creado en sistema de soporte
  - Email al administrador de la empresa
  - Notificacion Telegram al tecnico
        |
IA explica en espanol que ocurrio
y que acciones se tomaron
```

### Inteligencia Artificial local
Las alertas son analizadas por un modelo de IA que corre en el propio servidor sin enviar datos a terceros. Genera explicaciones en lenguaje natural en espanol, indica la severidad, el posible origen del ataque y recomienda las acciones a tomar.

### Reportes ejecutivos automaticos
Cada lunes a las 8am el gerente de cada empresa recibe un PDF con el estado de seguridad de la semana sin necesidad de pedirlo.

---

## Seguridad de la plataforma

```
Internet -> Firewall + WAF
         -> VPN WireGuard (solo administracion)
         -> SSL/TLS + dominio propio
         -> 2FA obligatorio en todas las interfaces
         -> RBAC — cada empresa ve solo sus datos
         -> Agentes autenticados con certificado
         -> Logs de auditoria completos
```

Ninguna interfaz es accesible sin autenticacion. Toda la comunicacion viaja cifrada. Cada empresa tiene aislamiento completo de datos.

---

## Stack Tecnologico

Toda la plataforma esta construida sobre software open source sin costos de licencia.

| Componente | Tecnologia | Funcion |
|---|---|---|
| SIEM/XDR | Wazuh 4.14 | Deteccion y respuesta |
| Base de datos | OpenSearch | Almacenamiento de logs |
| Orquestacion | Kubernetes | Alta disponibilidad |
| Monitoreo | Grafana + Prometheus | Dashboards y metricas |
| Automatizacion | n8n | Flujos de respuesta |
| Inteligencia Artificial | Ollama + Llama3 | Analisis en espanol |
| VPN | WireGuard | Administracion segura |
| Backup | Velero + MinIO | Respaldo automatico |

---

## Por que OpSiem?

| | OpSiem | Fortinet FortiSIEM | Sophos XDR |
|---|---|---|---|
| Precio mensual | Desde $50.000 COP | Desde $4.000.000 COP | Desde $2.500.000 COP |
| Soporte | Espanol colombiano | Ingles | Ingles |
| Explicaciones IA | En espanol | No incluido | Limitado |
| Integra equipos existentes | Si | Parcial | Parcial |
| Sin contrato forzado | Si | Contrato anual | Contrato anual |
| Datos en Colombia | Si (IFX Networks) | No garantizado | No garantizado |
| Cumplimiento Ley 1581 | Si, documentado | No especifico | No especifico |

---

## Casos de uso

**PYME con MikroTik y Windows:**
Detecta intentos de acceso remoto, bloquea automaticamente las IPs atacantes en el router MikroTik y notifica al gerente en menos de 1 minuto.

**Empresa con Fortigate y sucursales:**
Consolida los logs de seguridad de todas las sucursales en un solo panel, correlaciona eventos entre sedes y genera un reporte ejecutivo semanal por sucursal.

**Negocio con red WiFi de visitantes:**
Separa el trafico por VLAN con reglas de filtrado web diferentes para cada grupo. Los visitantes tienen internet basico sin consumir el ancho de banda de la empresa.

---

## Contacto

Interesado en proteger tu empresa?

**ServinformaticaTobon — Cali, Valle del Cauca, Colombia**

- Email: pablobrooky@gmail.com
- GitHub: github.com/brookysz

---

<div align="center">

**OpSiem** — Seguridad real para empresas reales.

*Copyright 2026 Pablo Alejandro Sanchez Giraldo — Cali, Colombia*
*Todos los derechos reservados.*

</div>
