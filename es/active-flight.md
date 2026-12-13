---
title: "Vuelo activo"
description: "Usa la página Vuelo activo para preparar, presentar, seguir y gestionar un vuelo reservado en FlyHub."
icon: "gauge"
sidebarTitle: "Vuelo activo"
---

La página Vuelo activo es donde gestionas el vuelo que estás a punto de volar o que estás siguiendo en este momento.

Usa esta página para revisar la ruta, presentar tu plan de vuelo, conectar la telemetría, leer el OFP, cambiar la aeronave antes del despacho, tomar notas, iniciar el seguimiento y terminar o abortar el vuelo.

<Frame>
  ![Página Vuelo activo](/images/Screenshot-2026-05-02-203247.png)
</Frame>

## Cuándo usar Vuelo activo

Abre Vuelo activo después de tener un vuelo reservado en Mis vuelos.

Puedes llegar a esta página desde:

- Mis vuelos.
- Una ruta de horario reservada.
- Una reserva de ruta histórica.
- Un vuelo manual.
- Una reserva VIP.
- Una etapa de un tour.

La página cambia según el tipo de vuelo, si ya se generó un OFP y si el seguimiento ya comenzó.

## Encabezado del vuelo

La parte superior de la página muestra la información principal del vuelo.

Puede incluir:

- Aerolínea u operador.
- Número de vuelo.
- Aeropuerto de salida.
- Aeropuerto de llegada.
- Tipo de aeronave.
- Matrícula de la aeronave, cuando esté disponible.
- Acciones de seguimiento actuales.

Usa esta sección para confirmar que abriste el vuelo correcto antes de empezar.

## Información de salida y llegada

Los paneles de salida y llegada muestran los datos clave del aeropuerto y del horario.

Puede incluir:

- Hora de salida en Zulu.
- Hora de llegada en Zulu.
- Terminal.
- Puerta de embarque.
- Aeropuerto de origen.
- Aeropuerto de destino.

Usa estos datos para configurar tu vuelo en el simulador, elegir el aeropuerto correcto y preparar la ruta.

Si FlyHub tiene información de terminal o puerta de embarque, la muestra aquí para que puedas iniciar y estacionar en el lugar correcto.

<Note>
No todos los vuelos tendrán información de terminal o puerta de embarque.
</Note>

## Herramientas externas de vuelo

La página Vuelo activo incluye botones rápidos para servicios externos de vuelo.

Según el vuelo, puedes ver botones para:

- FlightAware.
- VATSIM.
- IVAO.
- PilotEdge.

### FlightAware

Usa FlightAware cuando quieras consultar información de vuelo real para la ruta o el número de vuelo.

Esto sirve para comparar tiempos, contexto de la ruta o detalles operativos reales, cuando estén disponibles.

### VATSIM

Usa VATSIM para presentar o precargar el plan de vuelo para volar en línea en VATSIM.

Antes de presentarlo, revisa la aeronave, la ruta, el origen, el destino, el indicativo y las observaciones.

### IVAO

Usa IVAO para presentar o precargar el plan de vuelo en IVAO.

Revisa la ruta y los datos de la aeronave antes de enviarlo.

### PilotEdge

Usa PilotEdge si vuelas en PilotEdge y quieres presentar o preparar el vuelo para esa red.

<Warning>
Estos botones son atajos. Revisa siempre la información antes de enviar algo a una red en línea.
</Warning>

## Cambiar aeronave

La página Vuelo activo puede permitirte cambiar la aeronave de la reserva antes de que el vuelo se despache.

Usa Cambiar aeronave si:

- Reservaste una ruta con varias opciones de aeronave válidas.
- Seleccionaste la aeronave equivocada.
- Quieres volar otro tipo de aeronave compatible.
- Necesitas que coincida con la aeronave que tienes cargada en el simulador.

<Warning>
Los cambios de aeronave solo están disponibles antes de completar ciertos pasos.

Una vez que se generó o importó un OFP, FlyHub puede bloquear la aeronave porque la planificación de la ruta, los pesos, el combustible y los datos específicos de la aeronave ya están vinculados a ella.

Si necesitas cambiar de aeronave después de ese punto, puede que tengas que actualizar o volver a crear los datos de planificación del vuelo, según el tipo de vuelo.
</Warning>

## Conexión de telemetría

La sección Telemetría muestra si FlyHub está conectado a tu simulador.

Para el seguimiento en PC, aquí confirmas que FlyHub puede leer los datos del simulador.

Puedes ver un proveedor de telemetría como:

- SimConnect para Microsoft Flight Simulator.
- Telemetría del plugin de X-Plane para X-Plane.

El estado de la conexión puede mostrar si la telemetría está conectada o desconectada.

Si la telemetría está desconectada, usa el botón Conectar.

Antes de iniciar el seguimiento en línea, asegúrate de que:

- El simulador esté en ejecución.
- La aeronave correcta esté cargada.
- La aplicación de escritorio de FlyHub esté abierta.
- La conexión con el simulador funcione.
- El plugin de X-Plane esté instalado si usas X-Plane.
- SimConnect esté disponible si usas Microsoft Flight Simulator.

<Warning>
Si la telemetría no está conectada, FlyHub no puede seguir el vuelo en línea.
</Warning>

Para una explicación completa de las opciones de seguimiento, consulta [Métodos de seguimiento](/es/tracking-methods), [Seguimiento en línea](/es/online-tracking) y [Modo manual y sin conexión](/es/manual-mode).

## Anuncios de cabina

FlyHub Desktop puede reproducir anuncios de cabina automáticos durante un vuelo activo.

Usa el panel Anuncios de cabina en la barra lateral de Vuelo activo para elegir el dispositivo de audio, seleccionar o buscar paquetes de sonido, reproducir anuncios manualmente, forzar fases de anuncios, ajustar el comportamiento de los disparadores y activar la integración con GSX para MSFS.

Para la configuración, las reglas de las carpetas de paquetes personalizados, los nombres de archivo necesarios, el uso del overlay y cada ajuste de la barra lateral, consulta [Anuncios de cabina](/es/cabin-announcements).

## Plan operacional de vuelo

La sección OFP muestra el resumen de ruta del vuelo.

Usa el OFP para preparar el vuelo antes de la salida.

El OFP puede incluir:

- Resumen de la ruta.
- Planificación de combustible.
- Ruteo.
- Impactos del vuelo.
- Tiempos y pesos.
- Registro de vuelo.
- Información de viento.
- Análisis de pista.
- Clima del aeropuerto.
- Información de NOTAM.
- NOTAM de la compañía, cuando estén disponibles.

El OFP se genera a partir de los datos del vuelo y de la aeronave seleccionada.

Revísalo antes de iniciar el vuelo para entender la ruta, el combustible, la planificación de crucero y los tiempos previstos.

<Tip>
Si guardaste perfiles personalizados de aeronave en SimBrief para la aeronave activa, FlyHub te pregunta qué perfil usar antes de generar el OFP. Elige Predeterminado para usar el ICAO de aeronave normal, o elige un perfil guardado para usar ese ID interno de SimBrief.

Consulta [Perfiles personalizados de aeronave en SimBrief](/es/simbrief-custom-profiles) para la configuración.
</Tip>

## Actualizar OFP

Usa Actualizar OFP cuando necesites que FlyHub vuelva a generar el plan operacional de vuelo.

Esto es útil si:

- Falta el OFP.
- El OFP no se cargó.
- Cambiaste la información de planificación antes de que el OFP quedara bloqueado.
- Quieres regenerar el paquete de despacho.

Si la aeronave o la ruta ya están bloqueadas, algunos cambios pueden dejar de estar disponibles.

## Unidades del OFP

El OFP puede usar las unidades que hayas seleccionado.

Por ejemplo, el combustible y el peso pueden mostrarse en kilogramos o libras, según la configuración de unidades de SimBrief o FlyHub.

Puedes cambiar tus unidades predeterminadas de SimBrief en Ajustes.

## Índice del OFP

El índice de la izquierda te permite saltar rápidamente entre las secciones del OFP.

Úsalo cuando solo necesites una parte específica del briefing, como:

- Resumen y combustible.
- Ruteo.
- Tiempos y pesos.
- Registro de vuelo.
- Información de viento.
- Análisis de pista.
- Clima.
- NOTAM.

Esto es útil en OFP largos, cuando recorrer todo el paquete de despacho tomaría demasiado tiempo.

## Zoom del OFP

Los controles de zoom te permiten cambiar el tamaño del texto del OFP.

Úsalo si el OFP se ve demasiado pequeño o demasiado grande en tu pantalla.

Es especialmente útil si usas monitores pequeños o pantallas de alta resolución.

## Bloc de notas

<Frame>
  ![Captura 2026 05 02 205343](/images/Screenshot-2026-05-02-205343.png)
</Frame>

El botón Bloc de notas abre un panel de notas del vuelo.

Usa el bloc de notas para escribir todo lo que quieras conservar durante el vuelo.

Ejemplos:

- Autorizaciones de ATC.
- Pista asignada.
- Cambios de SID o STAR.
- Altitud de crucero.
- Escalones de ascenso.
- Notas de combustible.
- Instrucciones de VATSIM, IVAO o PilotEdge.
- Recordatorios personales.
- Notas del briefing de aproximación.

El bloc de notas sirve para llevar notas operativas rápidas sin salir de la página Vuelo activo.

## Iniciar seguimiento

Usa Iniciar seguimiento cuando estés listo para comenzar el vuelo en FlyHub.

Antes de hacer clic en Iniciar seguimiento, comprueba que:

- El vuelo correcto esté abierto.
- La aeronave correcta esté seleccionada.
- El simulador esté en ejecución.
- La telemetría esté conectada si usas seguimiento en línea.
- El OFP esté listo si piensas usarlo.
- Estés en el aeropuerto de salida correcto.
- Estés listo para empezar el flujo del vuelo.

Una vez iniciado el seguimiento, FlyHub comienza a registrar el vuelo según el modo de seguimiento seleccionado.

En el seguimiento en línea, FlyHub registra los datos del simulador.

En el seguimiento manual o sin conexión, FlyHub sigue el flujo de registro manual.

## Durante el vuelo

Mientras el vuelo está activo, FlyHub puede seguir o mostrar el progreso del vuelo según el modo de seguimiento.

En el seguimiento en línea, FlyHub puede registrar:

- Posición.
- Altitud.
- Velocidad sobre el suelo.
- Velocidad vertical.
- Rumbo.
- Estado de la aeronave.
- Fases del vuelo.
- Despegue.
- Aterrizaje.
- Datos del toque en pista.
- Eventos de telemetría.
- Eventos relacionados con la puntuación.

Estos datos se usan después para el informe de vuelo, la entrada en la bitácora, la puntuación, la XP, los gráficos de telemetría y la revisión del mapa.

## Consola y modo manual sin conexión

Si vuelas en Xbox o PlayStation, o prefieres no usar telemetría, elige Sin conexión al iniciar el vuelo.

Los vuelos sin conexión usan la página Vuelo activo como un registro manual de misión.

Durante el vuelo, registra los check-ins necesarios a medida que avanza:

- Preflight.
- Pushback o preparación de la salida.
- Despegue.
- Puntos de control de la ruta requeridos.
- Aterrizaje.
- Estacionado o completado.

Después de guardar el check-in Estacionado, abre el informe final e introduce el resultado final del vuelo, la calidad del aterrizaje y cualquier incidencia.

Los vuelos sin conexión se registran y puntúan según tus check-ins y el informe final. La XP sin conexión se basa en la confianza, la verosimilitud, la puntualidad y las incidencias informadas.

## Finalizar vuelo

Cuando el vuelo esté completo, FlyHub guarda el resultado y crea una entrada en la bitácora.

<Tabs>
  <Tab title="Seguimiento en línea">
    <Steps>
      <Step title="Aterriza y rueda a la posición">
        Aterriza, rueda a la posición y termina tu flujo normal de apagado o llegada.
      </Step>
      <Step title="Cierra el vuelo">
        Usa la acción **Cerrar vuelo** o **Finalizar vuelo** cuando FlyHub te lo pida y luego confirma que terminaste.
      </Step>
      <Step title="FlyHub guarda el resultado">
        FlyHub calcula la puntuación, guarda la entrada en la bitácora y actualiza la XP.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Seguimiento sin conexión">
    <Steps>
      <Step title="Registra los check-ins">
        Registra los check-ins requeridos durante el vuelo y luego guarda el check-in de Estacionado o de vuelo completado.
      </Step>
      <Step title="Completa el informe final">
        Abre el informe final e introduce la calidad del aterrizaje y cualquier incidencia.
      </Step>
      <Step title="Revisa y envía">
        Revisa las advertencias de XP sin conexión o de verosimilitud que aparezcan y luego envía el informe final.
      </Step>
    </Steps>
  </Tab>
</Tabs>

Una vez guardado el vuelo, puedes abrir la entrada desde tu bitácora para revisar:

- Puntuación.
- XP.
- Datos del aterrizaje.
- Penalizaciones.
- Telemetría.
- Trayectoria en el mapa.
- Marcadores de eventos.
- Detalles del vuelo.

## Abortar vuelo

Usa Abortar vuelo solo cuando necesites cancelar el vuelo activo.

Esto es útil si:

- Iniciaste el vuelo equivocado.
- Seleccionaste la reserva equivocada.
- Necesitas parar antes de la salida.
- Ya no quieres continuar el vuelo.

<Warning>
Abortar un vuelo no es lo mismo que finalizarlo. Finaliza el vuelo solo cuando de verdad lo hayas completado.
</Warning>

## Recuperar vuelo tras un CTD

Si tu simulador se cae o se cierra durante el vuelo:

<Steps>
  <Step title="Vuelve a abrir FlyHub">
    Vuelve a abrir FlyHub lo antes posible.
  </Step>
  <Step title="Haz clic en Recuperar vuelo">
    En el Panel o en Mis vuelos, busca el botón **Recuperar vuelo** y haz clic para abrir la recuperación. FlyHub restaura la última posición y estado conocidos del vuelo cuando hay una instantánea de recuperación disponible.
  </Step>
  <Step title="Iguala el simulador">
    Carga la misma aeronave en el simulador. Ajusta el combustible y la carga de pago lo más parecido posible a los valores que muestra FlyHub.
  </Step>
  <Step title="Aparece y continúa">
    Aparece en la posición restaurada, o lo más cerca que permita tu simulador. Continúa el vuelo y termínalo normalmente.
  </Step>
</Steps>

<Warning>
La recuperación solo aparece cuando FlyHub tuvo suficiente telemetría para guardar una instantánea de recuperación. Las instantáneas de recuperación caducan después de 6 horas.
</Warning>

<Info>
El tiempo en que el simulador no estuvo en ejecución no cuenta como tiempo de vuelo. Cualquier tramo de más de 5 minutos sin telemetría, como el tiempo entre la caída y tu recuperación, se excluye del tiempo de bloque registrado. Después de una restauración, la puntuación se pausa brevemente mientras estabilizas la aeronave.
</Info>

Para el proceso completo de recuperación paso a paso, consulta [Asistente de recuperación](/es/recovery-wizard).

## Overlay en la aplicación de escritorio

Cuando lo actives en Ajustes, el overlay del simulador puede aparecer dentro de la ventana del simulador.

El overlay puede mostrar:

- Estado del seguimiento.
- Retroalimentación del aterrizaje.
- Datos del toque en pista.
- Aviso de Cerrar vuelo después de la llegada.

Usa el overlay si quieres terminar el vuelo sin salir de la ventana del simulador.

Consulta [Overlay del simulador](/es/simulator-overlay) para la guía de configuración.

## Errores comunes

- Iniciar el seguimiento antes de conectar el simulador.
- Olvidar comprobar la aeronave seleccionada.
- Generar un OFP antes de cambiar la aeronave.
- Presentar un plan en VATSIM, IVAO o PilotEdge sin revisar el plan precargado.
- Ignorar la información de combustible y de ruta del OFP.
- Olvidar usar el bloc de notas para los cambios de ATC.
- Abortar cuando querías finalizar.
- Finalizar cuando el vuelo no se completó realmente.
- Cerrar el simulador antes de cerrar el vuelo en FlyHub.
- Saltarse los check-ins sin conexión en el modo sin conexión.

## Relacionado

<CardGroup cols={2}>
  <Card title="Mis vuelos" icon="list-checks" href="/es/my-flights">
    Tu cola de reservas e Iniciar vuelo.
  </Card>
  <Card title="Puntuación y XP" icon="star" href="/es/scoring-xp">
    Cómo se puntúa tu vuelo terminado.
  </Card>
  <Card title="Asistente de recuperación" icon="rotate-ccw" href="/es/recovery-wizard">
    El proceso completo de recuperación después de un cierre inesperado.
  </Card>
  <Card title="Generar un OFP de SimBrief" icon="file-text" href="/es/simbrief-ofp-generation">
    Genera y actualiza tu OFP.
  </Card>
</CardGroup>
