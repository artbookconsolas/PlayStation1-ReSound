# Changelog

## [0.4.0] - 2026-12-14

### Añadido

- Sección de problemas conocidos: chasquido (*pop*) en los parlantes al encender la consola.
- Entrada en las preguntas frecuentes sobre el *pop* de arranque.

### Cambiado

- Aclarado dónde tomar las señales: referencia por pin del DAC original, pero soldando del lado de la fuente (SPU/CXD), con advertencia explícita para el caso de cortar SCK en el Caso B.
- Diagnóstico de 5 V con punto de medición sugerido.
- Recomendaciones de cableado para SCK/BCK (longitud corta, masa acompañando, resistencia serie cerca del origen si hace falta).
- Documentada la limitación del *pop* en V1 como hipótesis de transitorio de arranque y la mitigación prevista para V2 (retardo RC en MUTE).
- Unificado el criterio de resistencias: su retiro es obligatorio en ambos casos; se deben guardar para revertir el mod.
- Unificado el criterio de SCK en Caso B: cortar SCK deja al AK4309 inactivo (sin audio y sin consumo por esa actividad).

### Eliminado

- Referencias a política/liberación de Gerbers.
- Nota ambigua sobre usar dos DAC en simultáneo.
- PU-8 del badge de placas probadas; modelos no probados pasan a estado "sin verificar".

### Corregido

- Compatibilidad aclarada: solo PU-18 y PU-20 figuran como probadas.
- Referencia de pinout respaldada con datasheet del AK4309BM y verificación del AK4309AVM por el pinout del CXD en PU-18/PU-20.
- Avisos de resistencias consolidados: una explicación en "La solución" y recordatorios en los pasos.

## [0.3.0] - 2026-12-13

### Cambiado

- README reestructurado siguiendo el estilo de los repos de Artbook Consolas: badges, resumen rápido, marco teórico y secciones de instalación.
- Añadido el marco teórico del fallo del DAC y el diagnóstico por riel de +5 V.
- Añadidos los pinouts de PU-18 (AK4309AVM) y PU-20 (AK4309BM).
- Documentados los dos escenarios de instalación: DAC quemado y DAC en buen estado.
- Aclarado que las resistencias a retirar se localizan por el diagrama, ya que la PCB de la PS1 no las identifica con una referencia.
- Fotos y esquemas reorganizados en `imagenes/` y `Esquemas/`.

### Eliminado

- Carpeta `docs/` y documentos auxiliares, integrados en el README.

## [0.2.0] - 2026-12-13

### Añadido

- Fotos del chip montado y de su instalación en SCPH-550X (PU-18) y SCPH-700X (PU-20), optimizadas para el repositorio.
- Detalles técnicos: DAC PCM1781 y conexión por cableado a puntos de la placa.
- Tabla de compatibilidad inicial.

### Cambiado

- README reorientado a la documentación de instalación.
- Eliminadas las referencias a BOM, esquemático y compra.

## [0.1.0] - 2026-12-13

### Añadido

- Estructura inicial del repositorio.
- README con la misión del proyecto y la política de liberación de Gerbers.
- Documentación base: instalación, compatibilidad, FAQ y hardware.
- Carpeta de fotos preparada.
