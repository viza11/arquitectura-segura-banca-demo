# Riesgos residuales

Ningún diseño elimina todos los riesgos. Estos son los riesgos que **este diseño no cubre del todo** o cubre parcialmente, y qué se haría después.

| ID | Riesgo residual | Por qué sigue existiendo | Qué haría después |
|---|---|---|---|
| R01 | Ingeniería social contra clientes y empleados | Los controles técnicos no impiden que una persona sea engañada | Programa de concientización y alertas al cliente sobre estafas comunes |
| R02 | Dispositivo del cliente comprometido (por ejemplo, con malware) | El banco no controla el dispositivo del cliente | Detección de dispositivos con root o jailbreak y señales de riesgo en el inicio de sesión |
| R03 | Fraude con transacciones aparentemente legítimas | MFA correcta no siempre significa operación voluntaria | Analítica de comportamiento y reglas antifraude más avanzadas |
| R04 | Colusión interna | La separación de funciones reduce pero no elimina el riesgo | Revisiones periódicas de accesos y monitoreo de actividad privilegiada |
| R05 | Vulnerabilidades desconocidas en dependencias (zero-day) | No se pueden escanear fallos que aún no son públicos | Segmentación, monitoreo y plan de respuesta rápida |
| R06 | Proveedores externos con acceso a datos | Depende de controles de terceros | Evaluación de proveedores y cláusulas de seguridad en contratos |
| R07 | Falla de recuperación ante un incidente grave | Este proyecto no prueba los planes de recuperación | Se aborda en el proyecto de gestión de riesgos y continuidad |

## Aceptación del riesgo

Los riesgos residuales se registran para que alguien con autoridad los **acepte conscientemente**. En un caso real, cada riesgo tendría un responsable, una fecha de revisión y un criterio para decidir si se acepta, se mitiga o se transfiere.
