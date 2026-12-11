# Controles y marcos

Los controles del [modelo de amenazas](modelo-de-amenazas.md) se agrupan según las funciones de **NIST CSF 2.0** (Govern, Identify, Protect, Detect, Respond, Recover) y se relacionan con categorías del **OWASP Top 10**.

## 1. Controles por función de NIST CSF 2.0

| Función | Categoría CSF 2.0 | Control en este diseño | Amenazas que cubre |
|---|---|---|---|
| **Govern** | GV.SC Gestión de riesgos de la cadena de suministro | Política de dependencias, inventario de software (SBOM), revisión de proveedores | T14 |
| **Govern** | GV.RR Roles y responsabilidades | Separación de funciones entre desarrollo, operaciones y administración de datos | T09, T11 |
| **Identify** | ID.RA Evaluación de riesgos | Modelo de amenazas en diseño y revisión ante cada cambio importante | Todas |
| **Identify** | ID.AM Gestión de activos | Inventario de componentes, datos sensibles y dependencias | T14, T10 |
| **Protect** | PR.AA Identidad, autenticación y control de acceso | MFA, tokens de vida corta, mínimo privilegio, validación de propiedad del recurso | T01, T03, T06, T09, T12 |
| **Protect** | PR.DS Seguridad de los datos | Cifrado en tránsito (TLS) y en reposo, llaves en KMS/HSM, minimización de datos en notificaciones | T07, T10, T15 |
| **Protect** | PR.PS Seguridad de plataformas y software | Consultas parametrizadas, validación de entradas, pruebas SAST/DAST, firma de la app, registro de eventos | T02, T05, T08, T13 |
| **Protect** | PR.IR Resiliencia de la infraestructura | Segmentación por zonas, rate limiting, protección DDoS, autoescalado | T04 |
| **Detect** | DE.CM Monitoreo continuo | SIEM con logs de todos los componentes, alertas de inicio de sesión anómalo y de actividad privilegiada | T01, T04, T11, T12, T13 |
| **Detect** | DE.AE Análisis de eventos adversos | Reglas de correlación y reglas antifraude para transferencias | T07, T01 |
| **Respond** | RS.MA Gestión de incidentes | Plan de respuesta a incidentes (se desarrolla en el proyecto de riesgos y continuidad) | Todas |
| **Recover** | RC.RP Ejecución del plan de recuperación | Backups cifrados y pruebas de restauración (se desarrolla en el proyecto de continuidad) | T10, T04 |

## 2. Relación con el OWASP Top 10

| Categoría OWASP (por nombre) | Amenazas relacionadas | Control principal |
|---|---|---|
| Control de acceso roto (Broken Access Control) | T06, T09 | Validar propiedad del recurso en cada petición; mínimo privilegio |
| Fallos criptográficos (Cryptographic Failures) | T10, T15 | Cifrado en reposo y tránsito; gestión de llaves en KMS/HSM |
| Inyección (Injection) | T05 | Consultas parametrizadas; validación de entradas |
| Diseño inseguro (Insecure Design) | T07, T08 | Modelo de amenazas en diseño; step-up MFA y límites |
| Fallos de identificación y autenticación | T01, T03, T12 | MFA, gestión segura de tokens, bloqueo progresivo |
| Fallos de integridad de software y datos | T02, T14 | Firma de la app, control de dependencias |
| Fallos de registro y monitoreo | T08, T13 | Logs centralizados e inmutables; alertas |

> Los nombres de categorías se usan sin numeración porque OWASP actualiza el Top 10 periódicamente y la numeración cambia entre versiones. Al citar una versión concreta, hay que indicarla.

## 3. Controles priorizados

Si solo se pudieran implementar cinco controles primero, serían:

1. **MFA obligatoria con step-up en transferencias** (T01, T07): reduce el mayor riesgo de toma de cuenta.
2. **Autorización por recurso en cada petición** (T06): evita ver o mover cuentas ajenas.
3. **Logs centralizados e inmutables en un SIEM separado** (T13, DE.CM): sin visibilidad no hay detección ni respuesta.
4. **Cifrado en reposo con llaves en KMS/HSM** (T10): limita el daño si hay fuga de datos.
5. **Gestión de dependencias** (T14): la cadena de suministro es un riesgo creciente.
