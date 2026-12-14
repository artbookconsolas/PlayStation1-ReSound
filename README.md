# PlayStation 1 ReSound

**Reemplazo del DAC de audio de la PlayStation 1 basado en el PCM1781.** Documentación técnica para devolver el sonido a consolas con el DAC original averiado o degradado.

<p align="center">
  <img src="imagenes/chip-frente.jpg" alt="PCB ReSound montada" width="360">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/plataforma-PlayStation%201-c8102e?style=flat-square" alt="Plataforma: PlayStation 1">
  <img src="https://img.shields.io/badge/placas%20probadas-PU--18%20%7C%20PU--20-1f6feb?style=flat-square" alt="Placas probadas: PU-18 y PU-20">
  <img src="https://img.shields.io/badge/DAC-PCM1781-2ea44f?style=flat-square" alt="DAC: PCM1781">
</p>

Este repositorio reúne la documentación técnica de la **ReSound**, una placa que sustituye la función del DAC de audio original de la PlayStation 1 mediante un **PCM1781**. No es un reemplazo *drop-in*: se conecta con cables a puntos de la placa base.

El objetivo es doble: devolver el sonido a consolas con el DAC quemado y mejorar la etapa de audio de consolas cuyo DAC todavía funciona.

> [!WARNING]
> Instalar la ReSound implica abrir la consola, soldar sobre la placa y, en algunos casos, retirar el DAC original y cortar pistas. Trabaja siempre con la consola desconectada y realiza el montaje bajo tu propia responsabilidad.

---

## Tabla de contenidos

- [Resumen rápido](#resumen-rápido)
- [Marco teórico](#marco-teórico)
  - [La cadena de audio de la PS1](#la-cadena-de-audio-de-la-ps1)
  - [Por qué falla el DAC](#por-qué-falla-el-dac)
  - [Síntomas](#síntomas)
  - [Diagnóstico: el riel de +5 V](#diagnóstico-el-riel-de-5-v)
- [La solución: ReSound](#la-solución-resound)
- [Cómo funciona](#cómo-funciona)
- [Compatibilidad](#compatibilidad)
- [Pinout y conexiones](#pinout-y-conexiones)
  - [PU-18 (AK4309AVM)](#pu-18-ak4309avm)
  - [PU-20 (AK4309BM)](#pu-20-ak4309bm)
  - [Conexionado](#conexionado)
- [Instalación](#instalación)
  - [Caso A: DAC quemado](#caso-a-dac-quemado)
  - [Caso B: DAC bueno (mejora)](#caso-b-dac-bueno-mejora)
  - [Paso a paso](#paso-a-paso)
  - [Pruebas](#pruebas)
- [Problemas conocidos](#problemas-conocidos)
- [Fotos](#fotos)
- [Estado del proyecto](#estado-del-proyecto)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Créditos](#créditos)
- [Aviso](#aviso)

---

## Resumen rápido

| Dato | Detalle |
| :--- | :--- |
| **Consola objetivo** | PlayStation 1 (probada en PU-18 y PU-20) |
| **DAC original** | AK4309AVM (PU-18) · AK4309BM (PU-20) |
| **DAC de reemplazo** | PCM1781 de Texas Instruments |
| **Señales** | SCK, BCK, DATA y LRCK |
| **Salidas** | L y R |
| **Alimentación** | 5 V y GND de la consola |
| **Montaje** | Cableado a puntos de la placa base |
| **Firmware** | No |

### Lo que incluye este proyecto

- Marco teórico y diagnóstico del fallo del DAC.
- Pinout de las revisiones PU-18 y PU-20.
- Guía de instalación para DAC quemado y para DAC en buen estado.
- Fotos del prototipo y de dos instalaciones reales.

### Lo que no incluye

- Archivos de fabricación.
- BOM.
- Esquemático.
- Archivos de diseño del PCB.

### Estructura del repositorio

```text
.
├── README.md
├── CHANGELOG.md
├── imagenes/
│   ├── chip-frente.jpg
│   ├── chip-reverso.jpg
│   ├── chip-detalle.jpg
│   ├── instalacion-pu-18.jpg
│   └── instalacion-pu-20.jpg
└── Esquemas/
    ├── PU-18.jpg
    └── PU-20.jpg
```

---

## Marco teórico

### La cadena de audio de la PS1

El audio de la PlayStation 1 nace en la **SPU** (*Sound Processing Unit*), que genera la música, los efectos y el audio de los CD en formato digital. Esa información sale hacia el DAC como una señal serie acompañada de relojes:

| Señal | Función |
| :--- | :--- |
| **SCK** | Reloj del sistema |
| **BCK** | Reloj de bit |
| **LRCK** | Reloj de palabra; marca el cambio entre canal izquierdo y derecho |
| **DATA** | Datos de audio en serie |

El DAC original convierte esa señal digital en audio analógico estéreo. Sus salidas **L** y **R** llegan a la etapa de salida y, finalmente, al conector **MultiAV** de la consola.

### Por qué falla el DAC

Con los años, el DAC queda sometido a calor, ciclos térmicos y al propio envejecimiento de los materiales. Cuando falla, no siempre lo hace de forma limpia:

- Puede perder la salida de audio por completo.
- Puede degradar la señal y introducir distorsión.
- Puede quedarse en corto y arrastrar el riel de **+5 V**.

Este último caso es el más engañoso, porque el DAC comparte alimentación con otras partes de la consola. Un DAC en corto no solo deja a la consola sin sonido: puede tumbar el riel de 5 V y provocar que la consola **no dé video**, que **dé video pero sin audio** o que el audio salga distorsionado.

### Síntomas

| Síntoma | Qué puede indicar |
| :--- | :--- |
| La consola no da video | Un DAC en corto arrastrando el riel de +5 V |
| Da video pero no hay sonido | El DAC no está entregando audio |
| Audio distorsionado | DAC degradado o alimentación incorrecta |
| Un canal muerto | Fallo en una de las salidas del DAC |

> [!NOTE]
> Ninguno de estos síntomas es exclusivo del DAC. La medición del riel de +5 V es la que orienta el diagnóstico.

### Diagnóstico: el riel de +5 V

La prueba rápida que suele delatar un DAC quemado es medir el riel de **+5 V** con la consola encendida.

**Dónde medir:** en un punto de 5 V de la placa, usando masa de la consola como referencia. Un lugar práctico es el pad de alimentación del DAC original o un condensador de desacoplo cercano al riel de 5 V. Comprueba primero que estás midiendo el riel correcto (debe dar unos 5 V en una consola sana).

| Medición | Interpretación |
| :---: | :--- |
| **≈ 5 V** | El riel no está siendo arrastrado por un corto, aunque el DAC puede estar degradado |
| **≈ 2.5 V** | Hay algo arrastrando el riel; el DAC es el principal sospechoso |

Si el riel está en unos 2.5 V, revisa también la temperatura del DAC: si está muy caliente —hasta quemar al tacto— refuerza la sospecha.

> [!TIP]
> La confirmación definitiva es retirar el DAC y volver a medir. Si el riel recupera los 5 V, el DAC estaba en corto.

> [!NOTE]
> Un riel bajo también puede deberse a otro componente en corto. La medición orienta el diagnóstico, pero no sustituye una revisión cuidadosa de la placa.

---

## La solución: ReSound

La ReSound sustituye la función del DAC original con un **PCM1781**. No se suelda en el footprint del AK4309: se conecta mediante cableado a los puntos de la placa base.

El montaje depende del estado del DAC original:

| Estado del DAC | Qué hacer |
| :--- | :--- |
| **Quemado** (riel bajo, muy caliente) | Retirarlo e instalar la ReSound |
| **Bueno** (mejora) | Se puede dejar montado; hay que retirar las resistencias marcadas y, opcionalmente, cortar la SCK que va al DAC original para dejarlo inactivo |

En ambos casos hay que retirar las **resistencias marcadas** en el diagrama. Es obligatorio: aíslan el camino de audio del DAC original. Guárdalas si quieres poder revertir el mod.

> [!NOTE]
> La PCB original de la PS1 no trae una referencia serigrafiada para esas resistencias (no hay un `Rxx` que buscar). Están señaladas por posición en las fotos de [`Esquemas/`](Esquemas/): guíate por el diagrama, no por la serigrafía. No se documentan aquí sus valores.

La ReSound no lleva firmware: es un circuito de conversión basado en el PCM1781.

### Interfaz y nivel de salida

La ReSound recibe las mismas señales que alimentaban al DAC original (**SCK, BCK, DATA, LRCK**), por eso puede conectarse a los puntos de la placa que llevan esas señales. El PCM1781 está configurado por hardware para trabajar con la interfaz de la PS1, sin firmware ni ajustes por software.

La etapa de salida también cambia respecto al AK4309 original. Por eso el montaje no es solo “poner otro DAC”: además de cablear las señales, hay que retirar las resistencias marcadas para adaptar el camino de señal. El nivel de volumen puede no ser idéntico al de un AK4309 en buen estado; si queda bajo/alto o aparece ruido, revisa soldaduras y masa antes de asumir que es una falla de la placa.

---

## Cómo funciona

El DAC original recibe cuatro señales de la SPU. La ReSound toma esas mismas señales y entrega las salidas analógicas L y R:

| Pin del DAC original | Señal | Función |
| :---: | :---: | :--- |
| **6** | SCK | Reloj del sistema |
| **8** | BCK | Reloj de bit |
| **9** | DATA | Datos de audio en serie |
| **10** | LRCK | Reloj de palabra (izquierda/derecha) |

> [!IMPORTANT]
> El pinout usado aquí es el mismo en **AK4309AVM** (PU-18) y **AK4309BM** (PU-20); lo que cambia es el encapsulado. Referencia: [datasheet del AK4309BM (Asahi Kasei/AKM)](https://www.alldatasheet.com/datasheet-pdf/view/54935/AKM/AK4309.html). Para el AK4309AVM no se localizó una hoja de datos pública, pero el mapeo de señales se comprobó contra el pinout del CXD de la placa, que es el mismo en PU-18 y PU-20.

---

## Compatibilidad

| Modelo | Placa | DAC original | Estado |
| :--- | :---: | :---: | :--- |
| SCPH-100X | PU-7 | Por confirmar | ⚪ Sin verificar |
| SCPH-3000 | PU-7 o PU-8 | Por confirmar | ⚪ Sin verificar |
| SCPH-3500 | PU-8 | Por confirmar | ⚪ Sin verificar |
| SCPH-5000 | PU-8 | Por confirmar | ⚪ Sin verificar |
| SCPH-550X | PU-18 | AK4309AVM | ✅ Probado |
| SCPH-700X | PU-20 | AK4309BM | ✅ Probado |
| SCPH-750X | PU-22 | Por confirmar | ⚪ Sin verificar |
| SCPH-900X | PU-23 | Por confirmar | ⚪ Sin verificar |
| SCPH-10X | PM-41 o PM-41(2) | Por confirmar | ⚪ Sin verificar |

La «X» indica la variante regional del modelo (por ejemplo, SCPH-5502). No se ha confirmado aquí la equivalencia entre nomenclaturas como SCPH-100X y SCPH-10X: verifica siempre la revisión real de la placa. La revisión aparece serigrafiada en la propia PCB (por ejemplo, `PU-18` o `PU-20`).

Si has probado la ReSound en otra revisión, abre un issue indicando modelo, placa, síntomas originales y resultado.

---

## Pinout y conexiones

### PU-18 (AK4309AVM)

<p align="center">
  <img src="Esquemas/PU-18.jpg" alt="Pinout del DAC en la placa PU-18" width="720">
</p>

### PU-20 (AK4309BM)

<p align="center">
  <img src="Esquemas/PU-20.jpg" alt="Pinout del DAC en la placa PU-20" width="720">
</p>

### Conexionado

| Señal | Pin del DAC original (referencia) | Función |
| :---: | :---: | :--- |
| **SCK** | 6 | Reloj del sistema |
| **BCK** | 8 | Reloj de bit |
| **DATA** | 9 | Datos de audio |
| **LRCK** | 10 | Selección de canal (izq./der.) |

El número de pin identifica la señal en el DAC original. **No significa que haya que soldar sobre el propio pin del chip**: toma cada señal en la pista o pad por donde llega esa señal al pin correspondiente, del **lado de la fuente** (SPU/CXD), como se ve en los diagramas y en las fotos de instalación.

- **Caso A (DAC retirado):** puedes usar el pad/vía que queda del lado de la fuente, comprobando continuidad hasta el origen de la señal.
- **Caso B (DAC montado):** suelda en el lado de la fuente y, si vas a cortar SCK para aislar el DAC original, haz el corte entre tu toma y el pin 6 del AK4309.

Además, la placa necesita **5 V** y **GND**: toma ambos de un punto estable del riel de la consola (por ejemplo, los pads de alimentación del DAC original o un punto de 5 V ya verificado con multímetro).

Las salidas **L** y **R** se sueldan a los puntos de audio indicados en el diagrama, o directamente a los pines de audio del conector **MultiAV**.

> [!TIP]
> Mantén los cables lo más cortos posible. SCK y BCK son señales de reloj: conviene usar cable fino, recorridos directos y, si el montaje queda lejos, acompañar las señales con masa o rutear SCK junto a GND. En instalaciones ruidosas puede ayudar una resistencia serie pequeña (por ejemplo, 22–100 Ω) cerca del origen de SCK.

(Son las mismas resistencias marcadas en los diagramas; retíralas antes de energizar la consola y guárdalas por si quieres revertir el mod.)

> [!CAUTION]
> Antes de energizar, comprueba con el multímetro que no haya cortos entre 5 V, GND, SCK, BCK, DATA, LRCK, L y R.

---

## Instalación

> [!CAUTION]
> Desconecta la consola de la corriente y espera unos minutos antes de intervenirla. Usa una punta fina, flux y estaño de calidad: los pads del DAC son pequeños.

### Caso A: DAC quemado

Síntomas típicos: la consola no da video, da video pero sin sonido, o el audio sale distorsionado. El riel de +5 V suele estar en torno a 2.5 V y el DAC está muy caliente.

1. **Confirma el diagnóstico** midiendo el riel de +5 V y revisando la temperatura del DAC.
2. **Retira el DAC original**: AK4309AVM en PU-18, AK4309BM en PU-20.
3. **Retira las resistencias marcadas** en el diagrama (ver [La solución](#la-solución-resound)).
4. **Limpia los pads** y comprueba que no hay puentes ni pistas levantadas.
5. **Verifica el riel**: enciende la consola sin el DAC (con los pads libres de cortos) y comprueba que vuelve a ≈ 5 V y que hay video. Así confirmas que el DAC era el problema.
6. **Cablea la ReSound** a las señales, alimentación y salidas L/R.

> [!TIP]
> Si al retirar el DAC el riel sigue bajo, el corto está en otro punto. No instales la ReSound hasta localizarlo.

### Caso B: DAC bueno (mejora)

Si el DAC funciona y solo buscas mejorar la etapa de audio, se puede dejar montado.

1. **Deja el DAC original** en la placa.
2. **Retira las resistencias marcadas** en el diagrama (ver [La solución](#la-solución-resound)).
3. **Cablea la ReSound** tomando SCK, BCK, DATA y LRCK desde el lado de la fuente (el lado que viene de la SPU/CXD), no desde el lado de salida analógica del DAC.
4. **Opcional:** corta la pista de **SCK** entre la toma de la ReSound y el pin 6 del AK4309 para dejar al DAC original inactivo. Sin SCK, el AK4309 no convierte audio (queda mudo) y deja de consumir por esa actividad. Haz este corte solo después de haber tomado la señal para la ReSound; la ReSound debe quedar conectada al lado de la fuente.

> [!WARNING]
> No cortes la señal SCK antes de derivarla a la ReSound. El corte va entre la toma de la ReSound y el pin 6 del DAC original, para dejar al AK4309 sin reloj sin privar de reloj a la ReSound. Si cortas del lado equivocado, la ReSound tampoco recibirá SCK.

### Paso a paso

1. Identifica la revisión de la placa (`PU-18`, `PU-20`…) y localiza el DAC.
2. Diagnostica el riel de +5 V y decide si el DAC se retira o se deja.
3. Retira las resistencias marcadas en el diagrama (ver [La solución](#la-solución-resound)).
4. Suelda SCK, BCK, DATA y LRCK.
5. Suelda 5 V y GND.
6. Suelda L y R a los puntos de audio o al MultiAV.
7. Revisa continuidad y cortos con el multímetro.
8. Enciende la consola y prueba el audio antes de cerrarla.
9. Fija la ReSound con cinta de kapton o termorretráctil para que no se mueva.

### Pruebas

- Usa un juego o un CD de audio con sonido claro y conocido.
- Comprueba los dos canales por separado.
- Escucha si hay zumbido, ruido o distorsión.
- Si no hay audio, revisa primero SCK, BCK, DATA, LRCK, 5 V y GND.
- Si falla un solo canal, revisa la salida L o R y su masa.

| Problema | Qué revisar |
| :--- | :--- |
| Sin audio | SCK, BCK, DATA, LRCK, 5 V y GND |
| Un canal muerto | Salida L o R y masa |
| Ruido o zumbido | Cables largos, masa y ubicación de la placa |
| Audio distorsionado | Alimentación y soldaduras de las señales |

---

## Problemas conocidos

| Síntoma | Cuándo ocurre | Estado |
| :--- | :--- | :--- |
| **POP** en los parlantes | Al encender la consola | Limitación conocida de V1; sin otros problemas reportados |

Al prender la PS1 con la ReSound instalada se escucha un **pop** breve en los parlantes. Después del arranque el audio funciona con normalidad y, hasta ahora, no se ha reportado ningún otro problema.

### Causa probable

La hipótesis actual es un transitorio de arranque: al energizarse la consola, la alimentación y las referencias del DAC se estabilizan antes de que la salida quede en un estado silencioso controlado. Todavía **no está confirmado** si el origen exacto es la rampa de referencia/salida (VCOM) del PCM1781, la secuencia de alimentación o la interacción con la etapa de salida.

Para confirmarlo hace falta medir L/R en el arranque con osciloscopio y observar al mismo tiempo 5 V, las señales digitales y el estado de mute/reset.

### Mitigación prevista

Para una revisión V2 se contempla un retardo RC sobre el control de **MUTE** del PCM1781, de forma que la salida permanezca silenciada hasta que la alimentación y la referencia estén estables. Esta mitigación está planteada, pero no implementada ni validada en esta versión.

### Qué hacer

- Si solo suena el *pop* en el arranque y después el audio es normal, no se ha observado que requiera intervención.
- Si el chasquido va acompañado de ruido continuo, distorsión o pérdida de audio, revisa las [pruebas](#pruebas), las soldaduras y la longitud/ruteo de los cables de señal.

Si detectas otro comportamiento, abre un issue indicando modelo, revisión de placa, el momento exacto en que ocurre y, si puedes, una captura o medición del arranque.

---

## Fotos

### La placa

| Frente | Reverso |
| :---: | :---: |
| ![ReSound, cara superior](imagenes/chip-frente.jpg) | ![ReSound, cara inferior](imagenes/chip-reverso.jpg) |

<p align="center">
  <img src="imagenes/chip-detalle.jpg" alt="Detalle del montaje de la ReSound" width="640">
  <br>
  <sub>Detalle del montaje.</sub>
</p>

### Instalaciones

| SCPH-550X (PU-18) | SCPH-700X (PU-20) |
| :---: | :---: |
| ![Instalación en PU-18](imagenes/instalacion-pu-18.jpg) | ![Instalación en PU-20](imagenes/instalacion-pu-20.jpg) |

---

## Estado del proyecto

| Etapa | Estado |
| :--- | :--- |
| Diseño del PCB | ✅ |
| Prototipo montado | ✅ |
| Pruebas en consola | ✅ PU-18 y PU-20 |

---

## Preguntas frecuentes

### ¿Funciona en cualquier PS1?

Está probada en SCPH-550X (PU-18) y SCPH-700X (PU-20). El resto de modelos de la tabla aparecen como **sin verificar**: no hay pruebas confirmadas todavía. Antes de instalar, identifica la revisión real de la placa. Consulta la [tabla de compatibilidad](#compatibilidad).

### ¿Puedo dejar el DAC original montado?

Sí, si está en buen estado. En ese caso hay que retirar las resistencias marcadas. También puedes cortar la pista de SCK que va al DAC original (después de derivarla a la ReSound): sin ese reloj el AK4309 queda inactivo, no entrega audio y deja de consumir por esa actividad.

### ¿Y si el DAC está quemado?

Hay que retirarlo. Si el riel de +5 V está en torno a 2.5 V y el chip está muy caliente, es el principal sospechoso.

### ¿Necesito firmware?

No. La ReSound es un circuito de conversión basado en el PCM1781, sin firmware.

### ¿Puedo soldar L y R directamente al MultiAV?

Sí. También puedes soldarlas a los puntos de audio indicados en el diagrama.

### ¿Suena un POP al encender la consola?

Sí. Es una limitación conocida de la V1: se oye un chasquido breve al encender y luego el audio queda normal. La causa exacta todavía no está confirmada; la mitigación prevista para V2 es un retardo RC en MUTE. Consulta [Problemas conocidos](#problemas-conocidos).

---

## Créditos

- A la comunidad de modding de PlayStation 1 por la documentación técnica compartida sobre la cadena de audio y los puntos de la placa.
- A Texas Instruments, por la hoja de datos del PCM1781.

---

## Aviso

Este es un proyecto personal de documentación técnica, **no afiliado a Sony**. «PlayStation» es una marca registrada de Sony Interactive Entertainment.

La instalación implica modificar hardware original y conlleva riesgos. Verifica siempre la revisión de la placa, mide antes de soldar y trabaja con la consola desconectada. El autor no se hace responsable de daños derivados de una instalación incorrecta.

Este repositorio no incluye archivos de fabricación, BOM ni esquemático, y no tiene una licencia asociada: se publica únicamente como documentación de instalación.
