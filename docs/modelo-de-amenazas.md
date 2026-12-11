# Modelo de amenazas (STRIDE)

STRIDE clasifica las amenazas en seis categorías: **S**poofing (suplantación), **T**ampering (alteración), **R**epudiation (repudio), **I**nformation disclosure (divulgación de información), **D**enial of service (denegación de servicio) y **E**levation of privilege (elevación de privilegios).

**Escala:** P = probabilidad (1 a 3), I = impacto (1 a 3), Riesgo = P × I. Bajo: 1-2 · Medio: 3-4 · Alto: 6-9.

## Amenazas identificadas

| ID | Componente | STRIDE | Amenaza | P | I | Riesgo | Control propuesto |
|---|---|---|---|---|---|---|---|
| T01 | Cliente | S | Robo de credenciales por phishing o credential stuffing y toma de la cuenta | 3 | 3 | 9 Alto | MFA obligatoria, bloqueo progresivo, alerta de inicio de sesión desde dispositivo nuevo |
| T02 | Cliente | T | App falsa o reempaquetada que roba datos | 2 | 2 | 4 Medio | Firma de la app, verificación de integridad del dispositivo, certificate pinning |
| T03 | API Gateway | S / E | Uso de tokens robados o que no expiran | 2 | 3 | 6 Alto | Tokens de vida corta, rotación de refresh tokens, validación de firma y audiencia, revocación |
| T04 | WAF y Gateway | D | Saturación del servicio con tráfico malicioso | 3 | 2 | 6 Alto | Rate limiting, protección DDoS, WAF, autoescalado |
| T05 | Servicios de API | T | Inyección SQL u otras inyecciones por entradas no validadas | 2 | 3 | 6 Alto | Consultas parametrizadas, validación de entradas, WAF, pruebas SAST/DAST |
| T06 | Servicio de cuentas | I | Acceso a cuentas ajenas manipulando identificadores (control de acceso roto) | 3 | 3 | 9 Alto | Validar propiedad del recurso en cada petición, identificadores no predecibles, pruebas de autorización |
| T07 | Servicio de transferencias | T | Alteración de monto o destino antes de procesar | 2 | 3 | 6 Alto | Validación en servidor, confirmación con MFA (step-up) en operaciones sensibles, límites y reglas antifraude |
| T08 | Servicio de transferencias | R | El cliente niega haber hecho una transferencia | 2 | 2 | 4 Medio | Registro de transacciones con sello de tiempo, confirmación con MFA, logs protegidos |
| T09 | Servicio de transferencias | E | Cuenta de servicio o empleado con permisos excesivos | 2 | 3 | 6 Alto | Mínimo privilegio, separación de funciones, revisión periódica de accesos |
| T10 | Base de datos | I | Exposición de datos por backups o acceso directo | 2 | 3 | 6 Alto | Cifrado en reposo, llaves en KMS/HSM, acceso solo desde la zona de aplicaciones, backups cifrados |
| T11 | Base de datos | T | Modificación indebida de datos por un administrador | 1 | 3 | 3 Medio | Separación de funciones, auditoría de actividad privilegiada, alertas por cambios masivos |
| T12 | Servicio de identidad | D | Bloqueo masivo de cuentas legítimas abusando de los intentos fallidos | 2 | 2 | 4 Medio | Bloqueo temporal progresivo, CAPTCHA, alertas por volumen anómalo |
| T13 | Logs y SIEM | T / R | Un atacante borra o altera los registros para ocultar su actividad | 2 | 3 | 6 Alto | Envío en tiempo real a un SIEM separado, almacenamiento inmutable, acceso restringido |
| T14 | Cadena de suministro | T | Dependencia o librería comprometida | 2 | 3 | 6 Alto | Escaneo de dependencias, archivos lock, inventario de software (SBOM), revisión de actualizaciones |
| T15 | Servicio de notificaciones | I | Datos sensibles expuestos en SMS o correo | 2 | 2 | 4 Medio | Minimizar el contenido, enmascarar datos, no enviar saldos completos |
| T16 | Integración con el core | S / T | Suplantación o alteración de la comunicación entre servicios | 1 | 3 | 3 Medio | mTLS entre servicios, listas de IP permitidas, rotación de credenciales |

## Resumen

- **Riesgos altos (6 a 9):** T01, T03, T04, T05, T06, T07, T09, T10, T13, T14.
- **Riesgos medios (3 a 4):** T02, T08, T11, T12, T15, T16.
- **Prioridad de atención:** T01 (toma de cuenta) y T06 (acceso a cuentas ajenas), ambos con riesgo 9, porque combinan alta probabilidad e impacto directo en el cliente.

## Cómo leer este análisis

Este modelo es un **primer análisis de diseño**. Las probabilidades e impactos son estimaciones razonadas, no mediciones. En un sistema real se revisarían con el negocio, con datos de incidentes y después de cada cambio importante de arquitectura.
