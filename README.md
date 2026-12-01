# LogScope | Analizador de Logs

**Español** | [English](README_en.md)

Complemento (plugin) para ChatGPT que analiza registros de TI. LogScope interpreta logs de sistemas, servidores, redes y aplicaciones: identifica errores y advertencias, resume frecuencias, reconstruye cronologías y detecta patrones entre varios archivos.

Mantiene separadas la **evidencia**, la **interpretación** y las **hipótesis**, asigna **severidad** y **confianza** a sus conclusiones, y propone **pasos de diagnóstico seguros** para equipos de soporte de TI.

## Características

- Detección de errores y advertencias
- Resumen de frecuencias de eventos recurrentes
- Reconstrucción de cronologías
- Detección de patrones y correlación entre varios archivos
- Separación entre evidencia, interpretación e hipótesis
- Clasificación por severidad (crítica, alta, media, baja, informativa) y nivel de confianza (alto, medio, bajo)
- Recomendaciones de diagnóstico seguras y no destructivas
- Tres modalidades de respuesta: análisis rápido, análisis detallado e investigación específica

## Información del complemento

| Campo | Valor |
|---|---|
| Nombre | LogScope \| Analizador de Logs |
| Versión | 0.1.0 |
| Categoría | Developer Tools |
| Funcionalidades | Análisis de archivos, soporte técnico |
| Autor | Camilo Mesa |
| Licencia | MIT |

## Instalación

1. Descarga `logscope-plugin.zip` desde este repositorio (o desde la sección **Releases**, si está disponible).
2. Abre ChatGPT y entra a la sección de complementos de tu cuenta.
3. Instala el complemento desde el archivo ZIP con la opción disponible en tu cuenta.

> **Nota:** los complementos son una función reciente y los nombres de los menús pueden variar según la cuenta y la versión. Si no encuentras una opción para instalar desde un ZIP, verifica si tu plan o espacio de trabajo permite complementos personalizados.

## Uso

Abre un chat, selecciona **LogScope**, adjunta uno o más archivos de log y utiliza alguno de los prompts de ejemplo.

Para obtener mejores resultados, indica:

- El sistema, servicio o aplicación de origen
- El problema que investigas, si existe uno concreto
- La fecha y hora aproximadas del incidente
- El tipo de análisis que necesitas (rápido, detallado o investigación específica)

### Prompts de ejemplo

1. `Analiza estos registros e identifica los errores más importantes.`
2. `Busca patrones y eventos recurrentes en estos registros.`
3. `Investiga este código de error y recomienda pasos de diagnóstico.`

## Logs de ejemplo

La carpeta [`examples/`](examples/) contiene archivos de prueba ficticios, sin datos reales ni sensibles, junto con los resultados esperados para verificar el comportamiento de la herramienta:

- `apache_access.log` y `apache_error.log`: errores HTTP en un servidor Apache
- `auth.log`: intentos fallidos de autenticación en un servidor Linux

## Resultado esperado

Un informe típico de LogScope incluye:

1. **Resumen** de los archivos analizados y el período cubierto
2. **Hallazgos principales** con severidad y confianza
3. **Evidencia** (líneas originales del log o conteos)
4. **Interpretación** de lo que sugiere la evidencia
5. **Hipótesis** sobre posibles causas
6. **Pasos de diagnóstico recomendados**, seguros y no destructivos

## Privacidad

No cargues logs que contengan contraseñas, tokens, claves privadas, datos personales o información confidencial. Anonimiza los registros antes de analizarlos siempre que sea posible.

## Limitaciones

- Los resultados son generados por IA y deben verificarse antes de actuar sobre ellos.
- Las hipótesis no son causas raíz confirmadas.
- LogScope no accede a sistemas ni infraestructura: trabaja solo con los archivos que le proporcionas.
- Los archivos muy grandes pueden requerir dividirse o filtrarse previamente.
- Cualquier cambio sobre infraestructura requiere validación y autorización humana.

## Historial de versiones

- **0.1.0**: versión inicial.

## Licencia

Este proyecto está licenciado bajo la [Licencia MIT](LICENSE).

Copyright (c) 2026 Camilo Mesa
