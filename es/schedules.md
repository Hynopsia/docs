---
title: "Horarios"
description: "Busca rutas oficiales actuales, reserva vuelos, genera itinerarios y sugiere rutas recientes que falten."
---

<iframe src="https://www.youtube.com/embed/2-IlgTrcdRw" title="Reproductor de video de YouTube" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

<iframe src="https://www.youtube.com/embed/JtnQWu_GHqM" title="Reproductor de video de YouTube" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

# Horarios

Horarios es la página principal de Vuelo Libre para las rutas oficiales actuales de las aerolíneas.

Úsala para buscar rutas manualmente, generar un itinerario y enviar rutas recientes que falten en los horarios para revisión.

Esta página es para el Modo Vuelo Libre. El Modo Carrera tiene su propio flujo de despacho.

## Modos

Horarios tiene dos modos:

| Modo | Úsalo cuando |
| --- | --- |
| Manual Bid | Quieres buscar rutas específicas y reservar un vuelo a la vez. |
| Weather Scout | Quieres que FlyHub encuentre rutas actuales según METAR en vivo, ventanas VFR, llegadas difíciles, escenarios y tarjetas de rutas ordenadas por clima. |
| Scheduler | Quieres que FlyHub genere un itinerario de varios tramos según tus filtros. |

Puedes cambiar entre Manual Bid, Weather Scout y Scheduler desde la parte superior de la página.

Para la guía completa de búsqueda por clima, consulta [Weather Scout](/es/weather-scout).

## Acceso gratuito y premium

Los usuarios gratuitos pueden reservar rutas de:

- Las cinco aerolíneas que rotan cada semana.
- Su única aerolínea mensual elegida.

Los usuarios premium pueden reservar de todas las aerolíneas oficiales activas de FlyHub.

Horarios solo usa aerolíneas de la lista oficial de FlyHub. Si quieres volar con una aerolínea que no está en la lista, usa [Vuelos manuales](/es/manual-flights) como usuario premium.

## Resumen de Manual Bid

<Frame>
  ![Screenshot 2026 05 02 202008](/images/Screenshot-2026-05-02-202008.png)
</Frame>

Manual Bid te permite buscar en la base de datos de horarios actual.

Úsalo cuando ya sabes qué quieres volar o cuando quieres explorar por aerolínea, aeronave, aeropuerto, distancia o tiempo de vuelo.

## Filtros de Manual Bid

### Aerolínea

Usa Aerolínea para seleccionar una o más compañías.

Los usuarios gratuitos solo pueden seleccionar aerolíneas disponibles por la rotación semanal o su elección mensual. Las aerolíneas bloqueadas pueden aparecer como no disponibles o mostrar un aviso premium.

Los usuarios premium pueden seleccionar cualquier aerolínea oficial activa.

### Tipo de aerolínea

Puedes reducir la lista de aerolíneas según el tipo de operación:

- Pasajeros.
- Carga.
- Pasajeros y carga.

Úsalo cuando quieras evitar operadores solo de carga o solo de pasajeros.

### Aeronave

Usa Aeronave para seleccionar los tipos de aeronave que quieres volar.

La lista de aeronaves se basa en las aerolíneas seleccionadas y en los datos de flota de horarios disponibles.

Si no seleccionas ninguna aeronave, FlyHub busca todos los tipos que coincidan con tus otros filtros.

### Coincidir con la aeronave

Coincidir con la aeronave filtra la lista de aerolíneas según las aeronaves que seleccionaste.

Úsalo cuando quieras que la lista solo muestre compañías que operan los tipos de aeronave elegidos.

Ejemplo: si seleccionas A320 y activas Coincidir con la aeronave, FlyHub oculta las aerolíneas que no tienen rutas A320 en los datos de horarios disponibles.

### Salida y llegada

Usa Salida y Llegada para buscar por aeropuerto.

Puedes escribir:

- Un código ICAO completo, como `KJFK`.
- Un prefijo parcial, como `KJ`, para ver aeropuertos que empiezan con ese prefijo.

Usa el botón de intercambio para cambiar salida y llegada.

### Rango de distancia

Rango de distancia filtra las rutas por millas náuticas.

Úsalo para encontrar:

- Vuelos cortos.
- Rutas de medio alcance.
- Rutas de largo alcance.

### Tiempo de vuelo

Tiempo de vuelo filtra por duración estimada.

Úsalo cuando sepas cuánto tiempo tienes para volar.

Cuando hay filtros de aeronave seleccionados, FlyHub también revisa las estimaciones de tiempo de vuelo específicas de cada aeronave, si están disponibles.

## Manual Bid paso a paso

1. Abre Horarios.
2. Elige Manual Bid.
3. Selecciona los filtros de aerolínea, aeronave, salida, llegada, distancia o tiempo de vuelo.
4. Haz clic en Buscar rutas.
5. Revisa los resultados de rutas.
6. Haz clic en Reservar en la ruta que quieras.
7. Si la ruta tiene varios tipos de aeronave, elige la que vas a volar.
8. Confirma la reserva.
9. Abre Mis vuelos cuando estés listo para empezar.

## Resultados de rutas

Los resultados de rutas pueden mostrar:

- Aerolínea.
- Número de vuelo.
- Origen.
- Destino.
- Distancia.
- Tiempo de vuelo estimado.
- Opciones de aeronave.
- Acción de reservar.

Si una ruta tiene más de una opción de aeronave, FlyHub te pide que elijas una antes de reservar.

## Resumen de Scheduler

<Frame>
  ![Screenshot 2026 05 02 202110](/images/Screenshot-2026-05-02-202110.png)
</Frame>

Scheduler genera un itinerario de varios tramos según tus reglas.

Úsalo cuando quieras que FlyHub arme un viaje completo en lugar de buscar una ruta a la vez.

## Configuración de Scheduler

### Número de tramos

Elige cuántos vuelos quieres en el itinerario.

Cada tramo generado se convierte en una reserva cuando guardas el itinerario.

### Tipo de ruta

| Tipo | Qué hace |
| --- | --- |
| Aleatorio | Arma un conjunto de rutas válidas según tus filtros. |
| Continuo | Arma una cadena en la que cada tramo continúa desde el aeropuerto de llegada anterior cuando es posible. |
| Ida y vuelta | Arma pares basados en un hub que regresan al mismo hub. |

### Aeropuertos de inicio y fin

Para el enrutamiento Continuo, puedes escribir un aeropuerto de inicio y un aeropuerto de fin.

Úsalos cuando quieras que el itinerario empiece o termine en un lugar específico.

### Hub de ida y vuelta

Para el enrutamiento de Ida y vuelta, escribe el aeropuerto hub.

Los itinerarios de ida y vuelta necesitan un número par de tramos, porque cada tramo de ida necesita un tramo de regreso.

### Evitar duplicados de ida y vuelta

Esta opción evita pares de vuelta duplicados al generar itinerarios que no son de ida y vuelta.

Ejemplo: si FlyHub ya usó `KJFK -> KBOS`, intenta no usar también `KBOS -> KJFK` en el mismo itinerario.

### Aerolínea y aeronave

Selecciona aerolíneas y aeronaves antes de generar.

Scheduler necesita al menos una aerolínea elegible. Los filtros de aeronave limitan las rutas generadas a los tipos que coinciden.

### Distancia y tiempo de vuelo

Distancia y Tiempo de vuelo funcionan igual que los filtros de Manual Bid, pero se aplican a cada tramo generado.

### Reglas de aeropuertos

<Frame>
  ![Image](/images/image.png)
</Frame>

Las reglas de aeropuertos te permiten controlar qué aeropuertos puede usar el generador.

Puedes:

- Incluir aeropuertos obligatorios.
- Excluir aeropuertos.
- Guardar preajustes.
- Cargar preajustes más tarde.
- Usar reglas de preferencia de escenarios.

Las reglas de aeropuertos y las preferencias de escenarios usan la misma lista de aeropuertos con escenario que se explica en [Escáner de escenarios](/es/scenery-scanner).

Los aeropuertos incluidos le indican a FlyHub que intente incluirlos en el itinerario.

Los aeropuertos excluidos le indican a FlyHub que no los use.

Un aeropuerto no puede estar incluido y excluido al mismo tiempo.

### Preferencia de escenarios

Si usas el [Escáner de escenarios](/es/scenery-scanner), Scheduler puede usar los aeropuertos con escenario que escaneaste y los que agregaste manualmente.

Las opciones incluyen:

- Desactivado: no se filtra por escenarios.
- Preferir: FlyHub prefiere aeropuertos para los que tienes escenario.
- Solo: FlyHub usa solo aeropuertos de tu lista de escenarios cuando es posible.

También puedes elegir qué fuentes de escenarios cuentan, como MSFS, X-Plane o entradas manuales. Consulta el [Escáner de escenarios](/es/scenery-scanner) para ver el tutorial de configuración.

## Scheduler paso a paso

1. Abre Horarios.
2. Elige Scheduler.
3. Selecciona el número de tramos.
4. Elige Aleatorio, Continuo o Ida y vuelta.
5. Define el aeropuerto de inicio, de fin o el hub si lo necesitas.
6. Elige las aerolíneas.
7. Elige los tipos de aeronave si quieres limitar la flota.
8. Define los rangos de distancia y tiempo de vuelo.
9. Agrega reglas de aeropuertos si lo necesitas.
10. Elige las preferencias de escenarios si lo necesitas.
11. Haz clic en Generar itinerario.
12. Revisa los tramos generados en el mapa y en la lista.
13. Selecciona la aeronave de cualquier tramo que todavía necesite una.
14. Haz clic en Guardar en Mis vuelos.

## Guardar un itinerario

Cuando guardas un itinerario, FlyHub agrega todos los tramos generados a Mis vuelos.

Cada tramo se convierte en una reserva próxima. Después puedes programarlos en el Calendario o iniciarlos en orden desde Mis vuelos.

## Sugerir una ruta

<Frame>
  ![Screenshot 2026 05 02 202218](/images/Screenshot-2026-05-02-202218.png)
</Frame>

Usa Sugerir una ruta solo para rutas oficiales actuales de los horarios.

Envía una sugerencia de Horarios cuando:

- La ruta se operó en los últimos 2 meses.
- La aerolínea ya forma parte de la lista oficial de FlyHub.
- La ruta no aparece en la actualización de datos más reciente.

No uses sugerencias de Horarios para rutas más antiguas.

Las rutas antiguas van en [Rutas históricas](/es/historical-routes).

No envíes sugerencias de Horarios para aerolíneas que no forman parte de la lista oficial de FlyHub. Los usuarios premium que quieran volar con una aerolínea que no está en la lista deben usar [Vuelos manuales](/es/manual-flights).

## Sugerir una ruta paso a paso

1. Haz clic en Sugerir una ruta.
2. Escribe el ICAO de la aerolínea.
3. Escribe el número de vuelo.
4. Escribe el ICAO de origen.
5. Escribe el ICAO de destino.
6. Escribe el tipo o los tipos de aeronave.
7. Agrega un enlace de respaldo si tienes uno.
8. Envía la sugerencia.

Los administradores revisan las sugerencias antes de que aparezcan en FlyHub.

## Errores comunes

- Sugerir una ruta antigua en Horarios en lugar de Rutas históricas.
- Sugerir una ruta de una aerolínea que no está en la lista oficial de FlyHub.
- Olvidar seleccionar la aeronave antes de guardar un itinerario generado.
- Usar Ida y vuelta con un número impar de tramos.
- Excluir el mismo aeropuerto que escribiste como salida, llegada o hub.
