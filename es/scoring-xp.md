---
title: Puntuación y XP
description: Aprende cómo FlyHub puntúa los vuelos, aplica penalizaciones, otorga XP y clasifica a los pilotos en los modos de seguimiento en línea y sin conexión.
icon: "star"
sidebarTitle: "Puntuación y XP"
---

FlyHub usa la puntuación para medir qué tan seguro y realista fue un vuelo.

Hay dos resultados separados:

- **Puntuación del vuelo** es la puntuación de desempeño del vuelo, que se muestra sobre 10.
- **XP** es la experiencia obtenida por el vuelo, basada en las horas voladas, la puntuación final y cualquier modificador de XP.

Los vuelos en línea se puntúan a partir de la telemetría del simulador. Los vuelos sin conexión se puntúan a partir de tus registros de control, tu informe final, tu confianza, la plausibilidad y la puntualidad.

## Puntuación en línea y sin conexión

| Modo de seguimiento | Cómo se puntúa | Comportamiento del XP |
| :--- | :--- | :--- |
| Seguimiento en línea | FlyHub lee la telemetría del simulador durante el vuelo. Puede puntuar el aterrizaje, el uso de pista, los límites de despegue y aterrizaje de cada aeronave, el cumplimiento de peso y combustible del OFP, las restricciones de velocidad, la velocidad de rodaje, las luces, el tren de aterrizaje, el altímetro, la estabilidad de la aproximación, los rebotes, los accidentes y los eventos de telemetría. | Se obtiene el XP completo, a menos que las penalizaciones, la detección de accidentes, SimRate u otros modificadores lo reduzcan. |
| Modo manual y sin conexión | Completas el vuelo mediante los registros obligatorios y un informe final. FlyHub puntúa el vuelo según tus datos, la plausibilidad de la ruta, los tiempos y la confianza. | El XP sin conexión se reduce porque FlyHub no puede verificar la telemetría completa. La puntualidad y la confianza pueden mejorar el multiplicador sin conexión. |

## Qué significa la puntuación del vuelo

FlyHub empieza con el aterrizaje y luego ajusta la puntuación según el resto del vuelo.

La puntuación que aparece en la bitácora es la **puntuación final**, no solo la puntuación bruta de la toma de pista.

La puntuación final puede incluir:

- Descuento por la toma de pista (según la fuerza G del aterrizaje, consulta [Puntuación de aterrizaje](#puntuación-de-aterrizaje)).
- Análisis de alineación con la pista y de la zona de toma.
- Penalizaciones operacionales.
- Penalizaciones de aproximación y aterrizaje.
- Detección de accidentes o de trampas.
- Compensación por condiciones difíciles cuando el vuelo fue más complicado de lo normal.

La puntuación final se limita al rango normal de 0 a 10. Un accidente grave o la detección de trampas puede hacer que la puntuación sea 0.

## Fórmula de XP

FlyHub calcula el XP base a partir de las horas que realmente volaste y tu puntuación final. La misma fórmula se usa en Vuelo Libre, Modo Carrera y Mundo de AV.

```text
Hours = time in the air, capped at (Distance NM / 250) + 0.5
XP    = (270 + 345 x Hours^0.75) x (Final Score / 9)^2
```

Ejemplo:

```text
1000 NM flight, 2 h 20 min in the air, 9.5 final score

(270 + 345 x 2.33^0.75) x (9.5 / 9)^2 = 1027 XP
```

- **Cuentan las horas reales, no la distancia.** Volar más rápido o usar aceleración del tiempo no otorga XP adicional. El límite por distancia solo evita que las esperas o los circuitos de espera sumen horas.
- **Los vuelos largos pagan más, con rendimientos decrecientes.** Un vuelo de 12 horas otorga unas cuatro veces más XP que uno de 1 hora, no doce veces más.
- **La puntuación multiplica el XP.** Un 9 es la puntuación de referencia:

| Puntuación final | 10 | 9.5 | 9 | 8 | 7 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Multiplicador de XP | x1.23 | x1.11 | x1.00 | x0.79 | x0.60 | x0.31 |

El XP se guarda con cada vuelo cuando se completa. Los vuelos completados antes de que se introdujera esta fórmula conservan el XP que obtuvieron.

## Modificadores de XP

El XP puede cambiar después de calcular el XP base.

| Modificador | Qué hace |
| :--- | :--- |
| Vuelo en línea sin penalizaciones de XP | Usa el XP base completo. |
| Vuelo sin conexión | Aplica un multiplicador sin conexión según la confianza, la plausibilidad, la calidad del informe y la puntualidad. |
| SimRate o compresión de tiempo | Reduce el XP cuando el vuelo se completa mucho más rápido que el tiempo en el aire planificado. |
| Bonificación de red VATSIM o IVAO | Suma una bonificación de +10 % de XP cuando FlyHub puede verificar que al menos el 80 % del vuelo se voló en línea con la cuenta de la red correspondiente. |
| Accidente | Otorga 0 XP por el vuelo. |
| Detección de trampas | Puede forzar la puntuación y el XP a 0. |

## Puntuación de aterrizaje

En los vuelos en línea, FlyHub evalúa el impacto del aterrizaje principalmente mediante la **fuerza G de la toma de pista**.

La velocidad vertical todavía aparece en el informe del vuelo, pero la fuerza G es una mejor medida de lo que la aeronave realmente sintió al tocar la pista. Una toma puede verse suave en pies por minuto, pero aun así ser fuerte por la actitud de la aeronave, un rebote, cambios en la velocidad de descenso, la pendiente de la pista o la compresión del tren de aterrizaje.

Cada vuelo empieza con **10.00**. La fuerza G de la toma define la puntuación de aterrizaje, y luego se resta cualquier otra penalización. En el informe del vuelo, los puntos perdidos en la toma aparecen como su propia tarjeta **Toma de pista** en Ajustes de puntuación, junto a tarjetas como Ajuste del altímetro o Precisión del aterrizaje. Las tarjetas se ordenan por cuántos puntos costaron. Cada una explica qué pasó, muestra los valores clave, da un consejo para la próxima vez y guarda los datos brutos en **Datos técnicos**.

| Banda de toma | Fuerza G de la toma | Descuento |
| :--- | :--- | :--- |
| Butter (demasiado suave) | Menos de 1.05 G | De 0 a 0.50, aumenta cuanto más suave sea la toma. Llega a 0.50 con 0.85 G o menos. Consulta [Por qué se penalizan los aterrizajes Butter](#por-qué-se-penalizan-los-aterrizajes-butter). |
| Excelente | De 1.05 G a 1.40 G | Ninguno. Es el rango objetivo. |
| Buena | De 1.40 G a 1.70 G | De 0 a 1.00, aumenta con la fuerza G. |
| Firme | De 1.70 G a 2.00 G | De 1.00 a 1.30. |
| Dura | De 2.00 G a 2.20 G | De 1.30 a 1.60. |
| Muy dura | De 2.20 G a 2.50 G | De 1.60 a 2.00. |
| Severa | De 2.50 G a 3.00 G | 3.00. |
| Estructural | Más de 3.00 G | La puntuación de aterrizaje baja a 0. |

La puntuación de aterrizaje se redondea a un decimal. Por ejemplo, una toma "engrasada" de 1.00 G está en la banda Butter y pierde 0.10, así que el vuelo empieza en 9.90 antes de cualquier otra penalización.

Cuando se detectan condiciones difíciles en la toma, la banda Excelente se amplía hasta 1.50 G y la banda Buena hasta 1.80 G. Consulta [Compensación por condiciones difíciles](#compensación-por-condiciones-difíciles).

### Motor y al aire

Si haces un motor y al aire después de tocar la pista, FlyHub puntúa solo tu aterrizaje final. La toma de la que te elevaste no cuenta.

La excepción es un accidente. Si la toma anterior ya cumplía las condiciones de accidente, sigue siendo el aterrizaje puntuado aunque te eleves y vuelvas a aterrizar. Consulta [Detección de accidentes](#detección-de-accidentes).

FlyHub también comprueba si la toma fue utilizable y segura. Una toma suave no es automáticamente perfecta si provoca un flotamiento largo, una mala colocación en la pista, riesgo de salirse al final de la pista o un control direccional débil.

## Por qué se penalizan los aterrizajes Butter

En la comunidad de simulación, un aterrizaje "butter" (una toma tan suave que casi no se siente) suele considerarse la meta. Los pilotos de aerolíneas reales no vuelan así. Buscan una **toma firme y positiva** en el lugar correcto de la pista, y el entrenamiento de las aerolíneas considera que un flare largo y flotante es un error. FlyHub puntúa los aterrizajes como lo haría una aerolínea, así que una toma por debajo de **1.05 G** nunca obtiene un 10 completo.

### Qué sale mal con un aterrizaje Butter

<AccordionGroup>
  <Accordion title="Consumes pista mientras flotas">
    Una toma muy suave normalmente significa que mantienes el flare y la aeronave flota justo sobre la pista. A velocidades típicas de aproximación de un avión comercial, recorres unos 70 m (230 ft) cada segundo. Unos pocos segundos de flotación pueden llevar la toma cientos de metros más allá de la zona de toma. Las distancias de aterrizaje publicadas asumen un flare y una toma normales, así que cada metro que flotas sale de tu margen de seguridad. Las salidas de pista y los excesos de carrera están entre los tipos de accidentes de aviones comerciales más comunes, y los aterrizajes largos y flotados son una causa bien conocida.
  </Accordion>
  <Accordion title='La aeronave tarda en "saber" que aterrizó'>
    Los spoilers de tierra, los frenos automáticos y el empuje inverso dependen de que la aeronave detecte que está en tierra (sensores de peso sobre las ruedas y aceleración de las ruedas). Una toma apenas perceptible puede retrasar esa detección. Hasta que se desplieguen los spoilers, las alas siguen generando sustentación, así que las ruedas soportan menos peso, la frenada es más débil y la aeronave tiene más probabilidades de deslizarse o rebotar.
  </Accordion>
  <Accordion title="Menos agarre en pistas mojadas o contaminadas">
    En una pista mojada, una toma positiva empuja los neumáticos a través de la película de agua para que agarren el pavimento. Una toma suave deja que los neumáticos floten sobre el agua, lo que aumenta el riesgo de hidroplaneo. Los manuales de entrenamiento de los fabricantes de aeronaves recomiendan específicamente una toma firme en pistas mojadas y contaminadas.
  </Accordion>
  <Accordion title="Peor control con viento cruzado y ráfagas">
    Flotar con viento cruzado da más tiempo al viento para empujar la aeronave lateralmente o desviarla de la línea central. Poner las ruedas firmemente en el suelo permite que los neumáticos y la dirección de la rueda de morro asuman el control direccional.
  </Accordion>
  <Accordion title="Más riesgo de tailstrike y de rebotes">
    Alargar el flare significa levantar más el morro mientras la velocidad se pierde. Eso aumenta el riesgo de un golpe de cola, y una toma tardía y suave con las alas todavía sustentando a menudo se convierte en un rebote.
  </Accordion>
  <Accordion title="Un aterrizaje firme no es un aterrizaje duro">
    Los aviones comerciales están diseñados para soportar tomas positivas normales en cada vuelo. Una toma firme está muy dentro de los límites de diseño de la aeronave y no la daña. Las inspecciones estructurales solo entran en juego con impactos mucho mayores, que FlyHub puntúa en las bandas Severa y Estructural.
  </Accordion>
</AccordionGroup>

Los pasajeros sí disfrutan de un aterrizaje suave, y FlyHub no castiga las tomas suaves pero positivas: todo lo que va de 1.05 G a 1.40 G obtiene un 10 completo. Lo que no premia es perseguir el número más suave posible a costa de la pista, la frenada y el control.

### Cómo FlyHub lo puntúa

- Por debajo de **1.05 G**, la toma está en la banda **Butter**. El descuento empieza en 0 y aumenta a medida que la toma es más suave, hasta **0.50** con **0.85 G** o menos.
- Como la puntuación de aterrizaje se redondea a un decimal, una toma justo por debajo de 1.05 G todavía puede redondearse a 10.00. Alrededor de 1.00 G cuesta 0.10.
- El descuento aparece en el informe del vuelo como **Toma de pista (Butter)**, con un enlace a esta sección.
- Flotar normalmente cuesta más que la fila de la toma sola. Si tocaste más allá de la zona de toma, se aplica además la penalización por aterrizaje largo de [puntuación de pista](#puntuación-de-pista).
- Las condiciones difíciles amplían las bandas superiores, pero el límite inferior de 1.05 G se mantiene igual.

### Cómo aterrizar en el rango objetivo

<Tip>
- Vuela una aproximación estable y apunta a los marcadores de la zona de toma, no a la toma más suave.
- Usa el flare para detener el descenso, no para evitar que la aeronave toque la pista. Una vez fijada la actitud, deja que la aeronave se asiente en la pista.
- No mantengas la aeronave fuera de la pista para perder los últimos pies por minuto.
- En pistas mojadas, pistas cortas o con viento cruzado y ráfagas, planifica una toma deliberadamente firme.
</Tip>

## Puntuación de pista

FlyHub revisa el comportamiento en pista durante el despegue y el aterrizaje cuando la telemetría tiene datos suficientes.

### Revisiones de pista en el aterrizaje

FlyHub puede puntuar:

- Si aterrizaste en la superficie correcta de la pista o cerca de ella.
- Si la aeronave estaba alineada con la línea central de la pista.
- Si la toma ocurrió dentro de una zona de toma razonable.
- Si el aterrizaje fue corto, largo o más allá de la zona de toma segura.
- Si la aeronave salió de los bordes de la pista durante la carrera de aterrizaje.
- Si la aeronave se excedió en la pista.
- Si las condiciones difíciles, como el viento cruzado, afectaron el aterrizaje.

Aterrizar sobre la línea central y tocar en una zona razonable ayuda a proteger la puntuación. Tocar muy adentro de la pista, aterrizar descentrado, salirte del pavimento o excederte en la pista puede generar penalizaciones aunque la fuerza G de la toma haya sido baja.

Microsoft Flight Simulator a menudo informa que una pista termina exactamente en sus umbrales, sin el sobrecarril pavimentado más allá de ellos. Cuando los datos reales de la pista muestran más de 150 m de pavimento más allá de los umbrales, FlyHub usa ese pavimento para la comprobación de exceso de carrera. Una carrera normal sobre ese pavimento no cuenta como exceso.

### Revisiones de pista en el despegue

FlyHub también puede revisar la carrera de despegue.

Puede detectar:

- Alineación del despegue con la pista.
- Si la aeronave estaba demasiado lejos de la línea central.
- Si la aeronave se levantó fuera de la superficie de la pista.
- Si la aeronave salió de la pista durante el despegue.
- Comportamiento de exceso de carrera en el despegue.
- Condiciones difíciles durante la carrera de despegue.

Estas revisiones están pensadas para detectar un uso inseguro de la pista, no para castigar correcciones pequeñas normales.

## Límites de despegue y aterrizaje por aeronave

Cuando FlyHub puede hacer coincidir el título de la aeronave del simulador con un perfil de aeronave publicado, aplica los límites de esa aeronave. Esto hace que las revisiones sean más realistas que usar un único límite genérico para todos los aviones.

La identificación de la aeronave usa la información de aeronave que informa el simulador.

<Note>
Si FlyHub no puede identificar la aeronave con seguridad, se omiten estos controles adicionales específicos de la aeronave. Tu vuelo no se penaliza por un límite que FlyHub no puede verificar.
</Note>

### Configuración de flaps

FlyHub revisa la posición de flaps usada en el despegue y el aterrizaje cuando un perfil incluye el rango de flaps aplicable.

El informe del vuelo usa estos nombres de penalización:

| Penalización en el informe | Qué significa |
| :--- | :--- |
| Configuración de flaps en el despegue | La posición de flaps en el despegue estaba fuera del rango publicado de la aeronave para despegue. |
| Configuración de flaps en el aterrizaje | La posición de flaps en el aterrizaje estaba fuera del rango publicado de la aeronave para aterrizaje. |

FlyHub convierte el control de flaps del simulador en una posición normalizada antes de compararla con el perfil de la aeronave. Así se pueden comparar de forma coherente distintos ejes de flaps y sistemas de posiciones. Un perfil de aeronave ausente o sin coincidencia no genera una penalización por flaps incorrectos.

### Configuración de aterrizaje por debajo de 1,000 pies

En los perfiles de aeronave que usan la revisión de configuración de aterrizaje, el tren de aterrizaje debe estar extendido y la configuración de flaps requerida para el aterrizaje debe estar completa y estable a **1,000 pies AGL** en la aproximación final.

Si la configuración está incompleta por debajo de ese punto de control, el informe puede mostrar **Configuración de aterrizaje tardía**. La revisión está asociada al intento de aterrizaje que realmente se completó. Un motor y al aire te da otro intento de aterrizaje en lugar de arrastrar permanentemente un intento anterior hasta el aterrizaje final.

### Actitud de cabeceo y alabeo

FlyHub tiene en cuenta la pendiente de la pista al evaluar la actitud de cabeceo de la aeronave. Cuando hay una elevación de pista confiable, el cabeceo se interpreta en relación con la pista en lugar de tratar una pista en subida o en bajada como si fuera plana. Si no hay geometría de pista confiable, FlyHub no inventa una pendiente y usa los datos de actitud de la aeronave disponibles.

Las penalizaciones de actitud específicas de la aeronave usan los siguientes nombres en el informe:

| Penalización en el informe | Qué significa |
| :--- | :--- |
| Golpe de cola en el despegue | El cabeceo en el despegue superó el límite de separación de cola del perfil de la aeronave. |
| Golpe de cola en el aterrizaje | El cabeceo en la toma superó el límite de separación de cola del perfil de la aeronave. |
| Golpe de ala o góndola en el despegue | El alabeo en el despegue superó el límite de separación del suelo del perfil de la aeronave. Según el avión, esto representa una punta de ala, una góndola de motor u otra pieza similar montada baja. |
| Golpe de ala o góndola en el aterrizaje | El alabeo en la toma superó el límite de separación del suelo del perfil de la aeronave. |

Estas revisiones se evalúan en la transición de despegue o aterrizaje, no de forma continua como una nueva penalización cada segundo. Cada revisión fallida aparece una vez en el informe y tiene un marcador correspondiente en el mapa.

### Límites de viento de cola y viento cruzado

FlyHub calcula la componente del viento a lo largo de la pista y a través de la pista en el despegue y el aterrizaje. Compara esas componentes con el perfil de aeronave correspondiente.

| Penalización en el informe | Qué significa |
| :--- | :--- |
| Límite de viento de cola en el despegue | La componente de viento de cola en el despegue superó el límite publicado de la aeronave. |
| Límite de viento de cola en el aterrizaje | La componente de viento de cola en el aterrizaje superó el límite publicado de la aeronave. |
| Límite de viento cruzado en el despegue | La componente de viento cruzado en el despegue superó el límite publicado de la aeronave. |
| Límite de viento cruzado en el aterrizaje | La componente de viento cruzado en el aterrizaje superó el límite publicado de la aeronave. |

El viento de frente no se trata como viento de cola. El viento cruzado se mide como la componente a través de la pista, así que importan tanto la dirección de la que viene el viento como la dirección de la pista. El informe del vuelo muestra el viento y los valores de componentes usados para la decisión.

## Puntuación de cumplimiento operacional

Los vuelos con seguimiento en línea también pueden revisarse según límites y procedimientos operacionales.

Algunas revisiones operacionales usan solo la telemetría del simulador. Otras necesitan un OFP de SimBrief porque FlyHub debe conocer los límites planificados, el combustible o la hora programada de ese vuelo.

El cumplimiento operacional puede afectar la puntuación final del vuelo. El informe del vuelo muestra el nombre de la penalización, la cantidad descontada y los valores de telemetría que FlyHub usó para la decisión.

### Cuándo se necesitan los datos del OFP

FlyHub solo puede aplicar penalizaciones basadas en el OFP cuando los datos necesarios de SimBrief están presentes y FlyHub puede leer las unidades de forma segura.

El OFP puede estar en kilogramos o en libras. FlyHub convierte los valores del OFP para que coincidan con la telemetría del simulador antes de compararlos.

<Note>
Si a FlyHub le falta un campo requerido del OFP, las unidades del OFP no están claras o la muestra de telemetría no está disponible, FlyHub omite esa penalización específica en lugar de adivinar.
</Note>

Las revisiones basadas en el OFP incluyen:

- Peso máximo sin combustible.
- Peso máximo al despegue.
- Peso máximo al aterrizaje.
- Diferencia de combustible en el despegue.
- Reservas de combustible insuficientes.
- Puntualidad de salida en la Carrera.

Las revisiones solo con telemetría incluyen:

- Velocidad de rodaje.

### Peso máximo sin combustible

La revisión de peso máximo sin combustible comprueba si el peso sin combustible de la aeronave superó el máximo permitido por el OFP de SimBrief.

FlyHub revisa esto durante el vuelo cuando hay telemetría en línea disponible.

La revisión usa:

- El límite máximo de peso sin combustible del OFP.
- El peso sin combustible de la aeronave que reporta la telemetría.
- Si el peso sin combustible directo no está disponible, FlyHub puede calcularlo a partir del peso total menos el peso del combustible cuando esos valores están disponibles.

El informe del vuelo puede mostrar:

- El peso máximo sin combustible observado en la telemetría.
- El límite de peso sin combustible del OFP.
- Cuánto se superó el límite.
- Cuándo se vio la muestra máxima.
- Cuándo se detectó por primera vez el exceso.

Las pequeñas diferencias por redondeo se ignoran. FlyHub usa una tolerancia antes de aplicar la penalización.

### Peso máximo al despegue

La revisión de peso máximo al despegue comprueba si la aeronave era demasiado pesada para despegar según el OFP de SimBrief.

FlyHub revisa esto antes del despegue y durante la fase de despegue. No vuelve a puntuar el peso al despegue más tarde en crucero.

Cuando SimBrief proporciona un peso máximo estructural al despegue, FlyHub usa el valor estructural. Si no hay un valor estructural disponible, FlyHub usa el peso máximo al despegue normal del OFP.

El informe del vuelo puede mostrar:

- El peso máximo al despegue que FlyHub observó.
- El peso máximo al despegue del OFP usado para la comparación.
- La cantidad por encima del límite.
- La hora UTC del valor máximo muestreado.
- La hora UTC en que se activó por primera vez el exceso.

### Peso máximo al aterrizaje

La revisión de peso máximo al aterrizaje comprueba si la aeronave era demasiado pesada al aterrizar.

FlyHub solo toma muestras del peso al aterrizaje después de que hay evidencia de toma o de rodaje de llegada. No aplica una penalización por peso máximo al aterrizaje solo porque la aeronave sea pesada mientras todavía está en el aire en la aproximación final.

El peso al aterrizaje puede muestrearse cuando:

- El vuelo ya despegó.
- La aeronave aterrizó, está en tierra o en rodaje de llegada.
- Hay telemetría del peso total de la aeronave disponible.

Cuando SimBrief proporciona un valor estructural de peso al aterrizaje o de peso máximo al aterrizaje, FlyHub lo usa primero. Si no hay un valor estructural disponible, FlyHub usa el peso máximo al aterrizaje normal del OFP.

El informe del vuelo puede mostrar:

- El peso máximo al aterrizaje que FlyHub observó después de la evidencia de aterrizaje.
- El peso máximo al aterrizaje del OFP usado para la comparación.
- La cantidad por encima del límite.
- La hora UTC del valor máximo muestreado.
- La hora UTC en que se activó por primera vez el exceso.

### Diferencia de combustible en el despegue

La diferencia de combustible en el despegue comprueba si la aeronave despegó con menos combustible del planificado por el OFP.

FlyHub captura el combustible de despegue en la primera evidencia de despegue, ascenso o vuelo.

La revisión usa el peso del combustible de la aeronave que reporta la telemetría y lo compara con el mejor valor disponible de combustible de despegue del OFP.

FlyHub busca el valor del OFP en este orden:

1. Combustible mínimo de despegue.
2. Combustible planificado de despegue.
3. Combustible planificado en plataforma menos combustible de rodaje.

<Note>
La penalización es por cargar de menos. FlyHub no penaliza a un piloto por cargar más que el combustible mínimo o planificado de despegue.
</Note>

El informe del vuelo puede mostrar:

- El combustible real en el despegue.
- El combustible de despegue requerido por el OFP.
- La fuente del OFP usada para el requisito.
- El déficit de combustible.
- La hora UTC en que se capturó el combustible de despegue.

Las pequeñas diferencias por redondeo y unidades se ignoran antes de aplicar una penalización.

### Reservas de combustible insuficientes

La revisión de reservas de combustible insuficientes comprueba si el vuelo aterrizó con suficiente combustible de reserva.

FlyHub captura el combustible de aterrizaje solo después de que la aeronave haya aterrizado, esté en tierra o en rodaje de llegada. Usa los datos de peso de combustible del simulador.

La revisión compara el combustible al aterrizar con el requisito de reserva disponible más estricto:

- Al menos el 90 % de la reserva final de combustible del OFP.
- Al menos 25 minutos de combustible, cuando el tiempo de reserva del OFP está disponible.

Si la reserva final del OFP está disponible pero el tiempo de reserva no, FlyHub todavía puede revisar el requisito del 90 % de la reserva final. Si faltan los datos de reserva necesarios, esta penalización se omite.

Ejemplo:

```text
OFP final reserve: 1003 kg
90% reserve requirement: 903 kg
Landing fuel: 700 kg

Result: insufficient fuel reserves
```

<Warning>
Las reservas de combustible insuficientes se tratan como un problema grave de gestión de combustible. Cuando aplica, descuenta 2.00 puntos de la puntuación del vuelo.
</Warning>

El informe del vuelo puede mostrar:

- Combustible al aterrizar.
- Combustible requerido al aterrizar.
- Reserva final de combustible del OFP.
- Minutos de reserva estimados restantes.
- El requisito de reserva que no se cumplió.

### Velocidad de rodaje

FlyHub revisa la velocidad de rodaje durante el rodaje de salida y el de llegada.

La revisión usa la velocidad sobre el suelo mientras la aeronave está en tierra.

La protección de la puntuación de rodaje de salida se mantiene alrededor de la carrera de despegue. Si la aeronave está claramente acelerando para despegar, FlyHub deja de tratar esa velocidad como velocidad de rodaje mientras el detector de fase pasa de rodaje de salida a despegue. Si un despegue se rechaza y la aeronave vuelve al rodaje de salida, se reanuda la supervisión normal de la velocidad de rodaje.

La puntuación del rodaje de llegada no empieza inmediatamente en la toma ni durante la carrera de aterrizaje a alta velocidad. Después del aterrizaje, FlyHub espera a que la aeronave haya reducido la velocidad a la de rodaje al menos una vez antes de poder puntuar la velocidad de rodaje de llegada. Así se evita que la velocidad normal de la carrera de aterrizaje y de la salida de pista se tome como rodaje.

La infracción empieza cuando:

- La aeronave está en rodaje de salida antes de la carrera de despegue, o en rodaje de llegada después de que haya ocurrido la desaceleración posterior al aterrizaje.
- La aeronave está en tierra.
- La velocidad sobre el suelo es superior a 32 nudos.

La infracción termina cuando:

- La aeronave sale del rodaje de salida o de llegada.
- La aeronave ya no está en tierra.
- La velocidad sobre el suelo baja a 28 nudos o menos.

El límite de rodaje puntuado es de 30 nudos. El umbral de inicio de 32 nudos y el umbral de parada de 28 nudos se usan como histéresis para evitar falsas activaciones por fluctuaciones breves de velocidad.

FlyHub requiere al menos 5 segundos por encima del umbral de activación antes de que la penalización por velocidad de rodaje se registre.

El informe del vuelo puede mostrar:

- La velocidad máxima sobre el suelo observada durante la infracción de rodaje.
- Tiempo de infracción en el rodaje de salida.
- Tiempo de infracción en el rodaje de llegada.
- Tiempo de infracción cobrable después del periodo de gracia.
- La hora UTC en que empezó por primera vez la infracción.

### Puntualidad de salida en la Carrera

Los vuelos del Modo Carrera pueden puntuarse por puntualidad en la salida.

FlyHub compara la hora OUT planificada del OFP de SimBrief con la salida real detectada por FlyHub.

Esta revisión siempre usa la hora UTC real. No usa el reloj del simulador, porque los pilotos pueden volar intencionalmente con una hora del día diferente en el simulador.

La hora planificada viene de la hora OUT programada del OFP de SimBrief cuando está disponible. Si no lo está, FlyHub puede usar la hora OUT estimada del OFP.

La salida real se captura cuando FlyHub detecta que el vuelo sale de la puerta o empieza el movimiento de salida, como el empuje hacia atrás, el rodaje de salida, el despegue, el ascenso o un movimiento en tierra con motores en marcha.

Las salidas tienen una ventana de gracia de 15 minutos a cada lado de la hora OUT del OFP.

Si sales más de 15 minutos antes o después de la hora OUT del OFP, FlyHub puntúa solo los minutos completos que superen esa tolerancia a 0.05 puntos por minuto.

La penalización por puntualidad en la salida tiene un máximo de 2.50 puntos.

Ejemplo:

<CodeGroup>
```text A tiempo
Planned OUT: 1930Z
Actual departure: 1944Z
Deviation: 14 minutes
Scored minutes: 0 minutes
Penalty: 0.00 points
```

```text Tarde
Planned OUT: 1930Z
Actual departure: 1946Z
Late departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```

```text Temprano
Planned OUT: 1930Z
Actual departure: 1914Z
Early departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```
</CodeGroup>

El informe del vuelo puede mostrar:

- La hora OUT planificada en UTC.
- La hora real de salida en UTC.
- Si la salida fue temprana o tardía.
- Total de minutos fuera del horario.
- Minutos puntuados después de la ventana de gracia de 15 minutos.
- Penalización por minuto.
- Penalización máxima por puntualidad en la salida.

<Info>
Esta penalización es solo del Modo Carrera. No se aplica al seguimiento normal de Vuelo Libre.
</Info>

### Marcadores de eventos operacionales

Las penalizaciones operacionales pueden crear marcadores de evento en el mapa de la bitácora.

Los marcadores están pensados para mostrar el primer punto en el que se registró una penalización. No se crean repetidamente en cada muestra de telemetría.

FlyHub puede crear estos tipos de marcadores operacionales:

| Marcador | Cuándo aparece |
| :--- | :--- |
| Exceso de peso | Primer exceso confirmado de peso sin combustible, de peso al despegue o de peso al aterrizaje. |
| Combustible en el despegue | Primer déficit confirmado de combustible en el despegue. |
| Velocidad de rodaje | Primera infracción confirmada de velocidad de rodaje después del periodo de gracia. |
| Reserva de combustible | Punto de aterrizaje o de rodaje de llegada donde se confirma que las reservas son insuficientes. |
| Hora de salida | Punto de salida de la Carrera donde la hora OUT planificada y la salida real difieren lo suficiente como para generar una penalización. |
| Límite de la aeronave | Primera infracción confirmada de flaps, configuración, golpe de cola, golpe de ala o góndola, viento de cola o viento cruzado. |

En las penalizaciones de peso, el marcador muestra cuándo se registró por primera vez el exceso. El informe final del vuelo puede mostrar el valor máximo de telemetría que realmente se puntuó. Pueden ser diferentes si la aeronave se volvió todavía más pesada después del primer disparo.

Cada tipo de marcador operacional se emite solo una vez por regla aplicable en un vuelo. Por ejemplo, un vuelo puede tener un marcador de peso máximo sin combustible, uno de peso máximo al despegue y uno de peso máximo al aterrizaje, pero no creará un marcador nuevo cada segundo mientras esté sobrepeso.

## Puntuación de luces

FlyHub revisa los procedimientos comunes de luces de la aeronave durante el seguimiento en línea.

| Luz | Comportamiento esperado |
| :--- | :--- |
| Baliza | Debe estar encendida mientras los motores están en marcha y durante el empuje hacia atrás. |
| Estroboscópica | Debe estar encendida mientras está en vuelo y durante las operaciones en pista. |
| Luces de navegación | Deben estar encendidas durante las operaciones de la aeronave. |

Si una luz requerida está apagada durante un periodo supervisado, FlyHub registra la duración de la infracción y aplica una penalización. Las infracciones más largas suelen ser peores que los errores breves.

## Puntuación del tren de aterrizaje

El procedimiento del tren de aterrizaje se puntúa durante los vuelos en línea cuando hay datos del tren disponibles.

FlyHub puede penalizar:

- Retraer el tren de aterrizaje demasiado tarde después del despegue.
- Volar con el tren extendido por encima de los límites seguros cuando se detecta una sobrevelocidad del tren.
- Aterrizar con el tren arriba.

Las penalizaciones del tren aparecen en el informe del vuelo cuando FlyHub detecta el problema.

## Puntuación del altímetro

FlyHub revisa el altímetro durante el seguimiento en línea para confirmar que la aeronave usa un ajuste de presión razonable.

La revisión normalmente se hace alrededor de:

- El despegue.
- La toma final.

FlyHub compara el ajuste del altímetro de la aeronave con la mejor fuente de presión ambiental disponible. Puede incluir el clima del simulador y los datos METAR de VATSIM cuando están disponibles.

La tolerancia normal es de unos **2 hPa**, o unas **0.059 inHg**.

Si el altímetro está fuera de tolerancia durante la ventana supervisada, FlyHub puede aplicar una penalización por altímetro. El informe del vuelo puede mostrar la presión ajustada, la presión esperada, la fuente usada y la desviación.

## Puntuación de aproximación estable

FlyHub supervisa la aproximación final, sobre todo por debajo de unos 1000 pies AGL.

Las penalizaciones por aproximación inestable pueden activarse por problemas sostenidos como:

- Velocidad vertical excesiva.
- Alabeo excesivo.
- Cabeceo excesivo.
- Desviación de velocidad.
- Inestabilidad repetida o grave cerca del aterrizaje.

Una corrección pequeña y única no debe tratarse igual que una aproximación inestable sostenida. FlyHub busca inestabilidad significativa en la parte supervisada de la aproximación.

## Aeronaves ligeras

Las aeronaves ligeras se vuelan de forma distinta a los aviones de línea, así que tienen sus propias reglas. Se aplican en Vuelo Libre, Modo Carrera y Aerolíneas virtuales a tipos ligeros como el C172, PA28, SR22, DA40, DA42, DA62, Bonanza, Baron, TBM, King Air 350 y PC-6.

| Regla | Aeronaves ligeras | Aviones de línea |
| --- | --- | --- |
| Aproximación estable | Supervisada desde 500 pies sobre la pista. | Supervisada desde 1,000 pies. |
| Mejor toma de contacto | En cualquier punto desde los números de la pista hasta el primer tercio de la pista, hasta unos 450 m dentro. | Alrededor de las marcas de la zona de toma de contacto. |
| Aterrizaje largo | Solo pasada la mitad de la pista, o con menos de 450 m de pista restante, lo que ocurra primero. | Pasada la zona de toma de contacto. |

En una pista corta, una aeronave ligera nunca se juzga con más rigor que un avión de línea.

## Puntuación de rebotes

FlyHub puede detectar rebotes en el aterrizaje cuando la telemetría muestra que la aeronave toca la pista, vuelve a elevarse y vuelve a tocarla.

Las penalizaciones por rebote dependen de cuántos rebotes se detectaron y de la gravedad de la secuencia de aterrizaje. Un rebote puede reducir la puntuación final aunque la primera toma haya parecido aceptable.

## Detección de accidentes

<Warning>
La detección de accidentes fuerza la puntuación del vuelo y el XP a 0.
</Warning>

FlyHub puede tratar un vuelo como accidente cuando el aterrizaje o los datos del vuelo muestran un comportamiento inseguro grave, como:

- Impacto extremadamente duro.
- Velocidad de descenso extrema en la toma.
- Alabeo superior a 20° en el contacto con el suelo.
- Cabeceo superior a +20° o inferior a -3° en el contacto con el suelo. Un cabeceo inferior a -3° se informa como **Aterrizaje con el tren de morro primero**.
- Velocidad vertical positiva en el contacto con el suelo.
- Actitud grave de la aeronave en la toma.
- Señales de accidente del simulador.
- Otra telemetría que indique que la aeronave no completó un vuelo seguro.

Si se detecta un accidente, el informe del vuelo mostrará el resultado del accidente en lugar de tratar el vuelo como un aterrizaje normal con puntuación baja.

## Trampas y telemetría no válida

FlyHub puede detectar telemetría que no es físicamente plausible.

Algunos ejemplos son:

- Comportamiento de slew.
- Teletransporte.
- Saltos grandes de posición que no pueden volarse normalmente.
- Manipulación de la telemetría que hace imposible la ruta.

La detección de trampas puede forzar la puntuación a 0 y quitar el XP del vuelo.

## Compensación por condiciones difíciles

Algunos vuelos son más difíciles que otros. FlyHub registra las condiciones presentes en la toma y aplica una indulgencia limitada en el aterrizaje cuando se detecta cualquiera de estas condiciones:

- Una componente de viento cruzado de 10 nudos o más.
- Una componente de viento de frente de 15 nudos o más.
- Una pista mojada, con charcos, nevada o helada que reporta el simulador, cuando ese simulador proporciona datos de la superficie de la pista.
- Una ventana activa de cizalladura de viento.

En condiciones normales, la tolerancia completa de la línea central es de 4 metros. En condiciones difíciles aumenta a 8 metros. Las bandas de puntuación de aterrizaje también se vuelven un poco más indulgentes: un aterrizaje sigue en el rango excelente hasta 1.50 g en lugar de 1.40 g, y en el rango bueno hasta 1.80 g en lugar de 1.70 g. La fuerza G de la toma medida no cambia; solo se ajusta la banda de puntuación.

La penalización por línea central se calcula solo más allá de la tolerancia aplicable y tiene un máximo. Una ventana activa de cizalladura de viento suprime por completo la penalización por precisión de la línea central. Los datos del simulador que faltan no generan una activación de condiciones difíciles.

En el informe del vuelo, un banner de condiciones indica con palabras sencillas lo que hizo más difícil el aterrizaje, como viento cruzado, cizalladura o pista resbaladiza. Cuando se aplicó la indulgencia, dice **Puntuación más flexible** y muestra la tolerancia de línea central más amplia, la toma más firme permitida y los puntos ahorrados. Si tu aterrizaje fue limpio de todos modos, indica que no hizo falta ayuda. Los datos brutos de viento, superficie de pista y activadores están en **Datos técnicos**.

<Note>
Esto no borra el vuelo inseguro. Las salidas de pista, los excesos de carrera, los golpes de la aeronave, los accidentes y las infracciones de los límites de viento de la aeronave siguen evaluándose normalmente.
</Note>

## Revisión de la puntuación en línea

Después de un vuelo en línea, abre la entrada del vuelo desde tu bitácora para revisar la puntuación.

Puedes revisar:

- Puntuación final.
- Puntuación original del aterrizaje.
- XP obtenido.
- Fuerza G de la toma.
- Velocidad vertical de la toma.
- Penalizaciones y bonificaciones.
- Análisis de pista en el despegue y el aterrizaje.
- Marcadores de eventos.
- Gráficas de telemetría.
- Trayectoria de vuelo registrada.

Consulta [Perfil y bitácora](/es/profile-logbook) para saber cómo abrir una entrada de vuelo.

## Puntuación sin conexión

El Modo manual y sin conexión es para pilotos de consola, configuraciones de simulador sin telemetría o usuarios que eligen no registrar datos del simulador en vivo.

Los vuelos sin conexión no se puntúan igual que los vuelos con telemetría en línea, porque FlyHub no puede verificar directamente la trayectoria completa del vuelo, el estado de la aeronave, las luces, el tren, el altímetro, la fuerza G ni la alineación con la pista.

En su lugar, la puntuación sin conexión usa:

- Registros obligatorios durante el vuelo.
- Puntos de control obligatorios de la ruta cuando el tipo de vuelo los incluye.
- Datos del informe final.
- Calidad del aterrizaje que elige el usuario.
- Problemas reportados, como aproximación inestable u otros inconvenientes.
- Tiempo de vuelo y plausibilidad de la ruta.
- Puntualidad.
- Puntuación de confianza.

### Los registros sin conexión importan

Los vuelos sin conexión no se ingresan solo al final.

Se espera que avances en el vuelo dentro de FlyHub y completes los registros obligatorios mientras vuelas. Según el vuelo, esto puede incluir:

- Preparación previa al vuelo.
- Empuje hacia atrás o preparación de salida.
- Despegue.
- Puntos de control en ruta.
- Aterrizaje.
- Estacionado o completado.

Los registros faltantes, los tiempos poco realistas o saltarse el flujo esperado pueden reducir la confianza y el XP.

### Informe final sin conexión

Al final de un vuelo sin conexión, FlyHub pide la información del informe que necesita para puntuar el vuelo.

Puede incluir:

- Tiempo real de vuelo.
- Calidad del aterrizaje.
- Problemas operacionales.
- Cualquier información de apoyo que pida el flujo del vuelo.

<Warning>
El informe debe coincidir con lo que realmente pasó. Ingresar un informe perfecto para cada vuelo no protegerá automáticamente la puntuación si los tiempos, los puntos de control o la plausibilidad de la ruta no tienen sentido.
</Warning>

### Multiplicador de XP sin conexión

Los vuelos sin conexión usan un multiplicador de XP reducido por equidad.

El multiplicador se ve afectado por:

- Tu puntuación de confianza sin conexión.
- Si los registros se completaron correctamente.
- Si el tiempo de vuelo es plausible.
- Si el progreso de la ruta tiene sentido.
- Puntualidad.
- Calidad del informe.

Los vuelos sin conexión con mayor confianza pueden obtener más XP que los de menor confianza, pero el XP sin conexión sigue limitado por debajo de un vuelo en línea totalmente verificado.

Consulta [Modo manual y sin conexión](/es/manual-mode) para la guía paso a paso del seguimiento sin conexión.

## Compresión de tiempo y SimRate

FlyHub puede reducir el XP cuando un vuelo se completa mucho más rápido de lo esperado.

En los vuelos en línea con datos de plan suficientes, FlyHub compara:

- Tiempo planificado en el aire.
- Tiempo real en el aire.

Si el tiempo real en el aire es demasiado corto, FlyHub trata el vuelo como comprimido en el tiempo y reduce el XP. Cuanto mayor sea la compresión de tiempo, mayor será la reducción.

Esta revisión busca mantener el XP justo entre los pilotos que vuelan la ruta normalmente y los que aceleran el vuelo.

## Bonificación de red

FlyHub puede otorgar una bonificación de +10 % de XP por vuelos verificados de VATSIM o IVAO.

Para recibir la bonificación:

- Agrega tu CID de VATSIM o tu VID de IVAO en Ajustes.
- Vuela en línea en esa red.
- Asegúrate de que FlyHub pueda relacionar tu cuenta de la red con el vuelo.
- Mantente conectado al menos el 80 % del vuelo.

Si el ID de la red falta, es incorrecto o no estuviste en línea durante el tiempo suficiente del vuelo, es posible que la bonificación no se aplique.

## Rangos

El XP aumenta tu rango de piloto de Vuelo Libre.

| Rango | XP necesario |
| :--- | :--- |
| Cadete | 0 |
| Primer oficial junior | 2,500 |
| Primer oficial | 7,500 |
| Primer oficial senior | 17,500 |
| Comandante junior | 35,000 |
| Comandante | 65,000 |
| Comandante senior | 115,000 |
| Comandante instructor | 190,000 |
| Piloto jefe | 300,000 |
| Comandante de flota | 475,000 |
| Leyenda | 750,000+ |

Los rangos se muestran en tu perfil y también pueden afectar insignias, la visualización del perfil y el estado dentro de la comunidad.

## Errores comunes en la puntuación

Estas son las razones más comunes por las que un vuelo puntúa más bajo de lo esperado:

- Aterrizar suave pero demasiado lejos en la pista.
- Flotar para perseguir una toma suave.
- Tocar descentrado.
- Salirse de la pista durante la carrera.
- Olvidar la baliza, la estroboscópica o las luces de navegación.
- Dejar el tren abajo demasiado tiempo después del despegue.
- Salir con un peso de la aeronave por encima de los límites del OFP.
- Despegar con menos combustible del que requería el OFP.
- Aterrizar por debajo de la reserva de combustible requerida por el OFP.
- Rodar demasiado rápido en el rodaje de salida o de llegada.
- Salir temprano o tarde en el Modo Carrera.
- Volar una aproximación inestable por debajo de 1000 pies AGL.
- Rebotar el aterrizaje.
- Poner un altímetro incorrecto.
- Usar SimRate o completar la ruta de forma poco realista y muy rápida.
- Omitir registros sin conexión.
- Ingresar datos del informe sin conexión que no coinciden con la ruta o los tiempos.

<Tip>
La mejor forma de mejorar tu puntuación es volar el procedimiento completo de forma limpia: planifica el vuelo, usa el modo de seguimiento correcto, vuela estable, gestiona los sistemas de la aeronave, aterriza en la zona de toma, mantente en la pista y revisa el informe del vuelo después.
</Tip>

## Relacionado

<CardGroup cols={2}>
  <Card title="Tu perfil y bitácora" icon="book-open" href="/es/profile-logbook">
    Abre un vuelo y revisa su informe.
  </Card>
  <Card title="Modo manual y sin conexión" icon="clipboard-check" href="/es/manual-mode">
    Seguimiento sin conexión y check-ins paso a paso.
  </Card>
  <Card title="Clasificación" icon="trophy" href="/es/leaderboard">
    Mira cómo se clasifican tu XP y tus puntuaciones.
  </Card>
  <Card title="OFP de SimBrief" icon="file-text" href="/es/simbrief-ofp-generation">
    Genera el OFP que se usa para los controles de peso y combustible.
  </Card>
</CardGroup>
