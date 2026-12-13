# Arquitectura segura de una app de banca móvil (caso ficticio)

Diseño de seguridad de **"Vbank"**, una aplicación bancaria **ficticia**, que muestra cómo integrar la seguridad desde la fase de diseño: zonas de confianza, modelo de amenazas (STRIDE), controles propuestos y su relación con **NIST CSF 2.0** y el **OWASP Top 10**.

> **Aviso:** este es un ejercicio de portafolio. El sistema, los componentes y los datos son inventados. No contiene información de ninguna empresa real.

**Autor:** Victor Orlando Archaga Zavala · [LinkedIn](https://www.linkedin.com/in/victor-zavala-980a92293)

---

## 1. Contexto

Un banco ficticio lanza una app móvil y web para que sus clientes consulten saldos, hagan transferencias entre cuentas y reciban notificaciones. La app se conecta con un core bancario simulado. El objetivo del ejercicio es responder: **¿cómo diseñaría la seguridad de este sistema antes de construirlo?**

### Datos sensibles que se protegen
- Credenciales y factores de autenticación de los clientes.
- Saldos, movimientos y datos personales.
- Instrucciones de transferencia (monto, cuenta origen y destino).
- Registros de auditoría y llaves de cifrado.

### Alcance
- Arquitectura lógica por zonas de confianza.
- Modelo de amenazas por componente (STRIDE).
- Controles de seguridad propuestos y su mapeo a marcos.
- Riesgos residuales: lo que el diseño no cubre.

### Fuera de alcance
- Implementación del código de la aplicación.
- Pruebas de penetración reales.
- Cumplimiento regulatorio específico de un país.

## 2. Arquitectura por zonas de confianza

```mermaid
flowchart LR
  subgraph Z0["Zona 0 - Internet (no confiable)"]
    U["Cliente: app movil o web"]
  end
  subgraph Z1["Zona 1 - DMZ"]
    WAF["WAF y proteccion DDoS"]
    GW["API Gateway"]
  end
  subgraph Z2["Zona 2 - Aplicaciones"]
    IDP["Servicio de identidad y MFA"]
    ACC["Servicio de cuentas"]
    TRX["Servicio de transferencias"]
    NOT["Servicio de notificaciones"]
  end
  subgraph Z3["Zona 3 - Datos"]
    DB[("Base de datos cifrada")]
    KMS["Gestor de llaves o HSM"]
    CORE["Core bancario simulado"]
  end
  subgraph Z4["Zona 4 - Seguridad y operaciones"]
    SIEM["SIEM: logs centralizados"]
    SOC["Monitoreo y respuesta"]
  end
  U -->|"TLS 1.2 o superior"| WAF
  WAF --> GW
  GW --> IDP
  GW --> ACC
  GW --> TRX
  TRX --> NOT
  ACC --> DB
  TRX --> DB
  TRX -->|"mTLS"| CORE
  DB --- KMS
  WAF -.-> SIEM
  GW -.-> SIEM
  IDP -.-> SIEM
  ACC -.-> SIEM
  TRX -.-> SIEM
  SIEM --> SOC
```

### Principios de diseño aplicados
1. **Defensa en profundidad:** ninguna capa depende de una sola protección.
2. **Mínimo privilegio:** cada servicio accede solo a lo que necesita.
3. **Segmentación:** la zona de datos solo recibe tráfico desde la zona de aplicaciones.
4. **Seguridad desde el diseño:** las amenazas se analizan antes de programar.
5. **Visibilidad:** todos los componentes envían logs a un SIEM separado.

## 3. Documentos

| Documento | Contenido |
|---|---|
| [Modelo de amenazas](docs/modelo-de-amenazas.md) | 16 amenazas STRIDE con probabilidad, impacto y control |
| [Controles y marcos](docs/controles-y-marcos.md) | Controles agrupados por función de NIST CSF 2.0 y categorías OWASP |
| [Riesgos residuales](docs/riesgos-residuales.md) | Lo que queda sin cubrir y qué haría después |

## 4. Escala de riesgo usada

Probabilidad (P) e impacto (I) se califican de 1 a 3. **Riesgo = P × I.**

| Resultado | Nivel |
|---|---|
| 1 a 2 | Bajo |
| 3 a 4 | Medio |
| 6 a 9 | Alto |

## 5. Referencias

- NIST Cybersecurity Framework 2.0 (2024).
- OWASP Top 10 y OWASP Threat Modeling Cheat Sheet.
- Modelo STRIDE de Microsoft para análisis de amenazas.

## 6. Siguiente proyecto

Este diseño se reutiliza en [gestión de riesgos y continuidad](https://github.com/viza11/gestion-riesgos-continuidad-ciber): registro de riesgos, análisis de impacto (BIA) y plan de respuesta a incidentes del mismo sistema.
