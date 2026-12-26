---
title: "Notas de la versión"
---

Únete a nuestro [servidor de Discord](https://link.seria.moe/hb-dc) para recibir notificaciones cuando se publiquen nuevas versiones.

## v2026.12.26

### Nuevas Funciones

- Petit Planet ya está disponible para todos. Ya no hace falta ser patrocinador para añadir cuentas de Petit Planet.
- (`/starmigo-market`) Se añadió un nuevo comando para ver los precios de tus cultivos y las existencias de tu tienda en Petit Planet, consultar las publicaciones de otros jugadores en los tablones del mercado verde y de la tienda, y comparar los precios de los cultivos entre los usuarios de Hoyo Buddy de tu servidor. Comparte tu código estelar para ver en qué planetas vender tus cultivos.
- (`/settings`) Se añadieron ajustes de Petit Planet para aportar datos del mercado (activado de forma predeterminada; tu nombre y tu UID nunca se muestran) y compartir tu código estelar (desactivado de forma predeterminada).
- (`/reminders`) Se añadieron recordatorios de Petit Planet para cuando haya existencias de objetos de tu lista de deseos de la tienda, un cultivo alcance tu precio objetivo, los cultivos estén a punto de cambiar o no hayas iniciado sesión en el juego ese día.
- (`/search`) Se añadió un interruptor de fortalecimiento de personaje a las habilidades, los rastros y los eidolones de los personajes fortalecidos de HSR. La versión fortalecida se muestra de forma predeterminada.
- (`/profile hsr`) Se añadieron datos de tarjetas de Ellen y Astra Yao.

### Mejoras

- (`/mimo`) Ahora se elige automáticamente tu cuenta de Genshin en cada temporada de Mimo Viajero, para que las tareas automáticas sigan funcionando sin tener que configurarlo en HoYoLAB. Si tienes cuentas en más de una región, elige una en los ajustes de Mimo Viajero de `/settings`.
- Los botones de ajustes de `/accounts`, `/check-in` y `/mimo` ahora abren directamente el menú de ajustes, y `/check-in` y `/mimo` tienen un nuevo botón para los ajustes de notificaciones.
- (`/redeem`, `/gacha-log import`) Se añadió un botón de ajustes para las cuentas compatibles con el canje automático de códigos o la importación automática de registros del gacha.
- (`/notes`) El botón de recordatorios ahora abre el menú completo de recordatorios, donde puedes cambiar de cuenta y de tipo de recordatorio.
- (`/notes`) Se eliminó la opción `user`.

### Corrección de errores

- (`/gacha-log view`) Se corrigió que las armas promocionales de Genshin con apóstrofo en su nombre en inglés, como Lápida del Lobo (Wolf's Gravestone), contaran como derrota en el 75/25.
- (`/gacha-log view`) Ya no se muestra el resultado del 50/50 en el Gachapón recopilatorio, porque no se puede determinar a partir del registro del gacha.
- (`/mimo`) Se corrigió que la compra automática de los patrocinadores a veces se perdiera el momento en que se reponen los objetos.
- (`/mimo`) Se corrigió un error de la compra automática al terminar el evento.
- (`/challenge`) Se corrigieron más errores al ver el historial de desafíos anteriores.
- (`/settings`) Se corrigió un error en el selector de personajes de la compañía automática cuando una página tiene pocos personajes.
- Se corrigió un error al usar los botones de un mensaje antiguo de un menú que ya ha cambiado. Ahora se te indica que vuelvas a usar el comando.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.20.0...v2026.12.26) en GitHub.

## v1.20.0

### Nuevas Funciones

- Se añadió compatibilidad con Petit Planet en `/check-in`, `/stats`, `/web-events`, `/redeem` y el canje automático de códigos. Por ahora, solo los patrocinadores pueden añadir cuentas de Petit Planet.
- (`/sponsor`) Se añadió el acceso anticipado a los juegos recién añadidos como ventaja de patrocinador.
- (`/challenge zzz`) Se añadieron tarjetas de Simulacro de aniquilación y Enigma del laberinto.
- (`/profile zzz`) Se añadieron datos de tarjetas de Dama del Albor, Kafka y Robin, además de los datos de tarjetas de sus atuendos y de M6.
- (`/profile zzz`) Se añadió arte animado de personajes para Dama del Albor, Kafka, Robin, Claret, Roxy, Severian y Phoenix.

### Mejoras

- Los menús ahora siguen funcionando después de que el bot se reinicie. Los menús que ya no están activos te indican que vuelvas a usar el comando.
- (`/settings`) Se rediseñaron los ajustes de Mimo Viajero: la compra automática ahora puede abarcar todos los objetos de moneda o solo el más caro, el sorteo automático puede configurarse para usar solo los puntos que la compra automática no necesite (patrocinadores) y los puntos mínimos a mantener ahora también se aplican a la compra automática.
- (`/settings`) Ahora se muestra la ventaja de patrocinador de compra instantánea al reponerse en los ajustes de Mimo Viajero.
- (`/accounts`) Cuando alguien que no es patrocinador alcanza el límite de cuentas e intenta añadir otra, ahora se muestran el límite y las ventajas de patrocinador, junto con un botón para volver a iniciar sesión y actualizar las cuentas existentes.
- (`/characters`) El botón de personajes por página ahora muestra el número actual.
- (`/build zzz`) Al cambiar de sección de builds, ahora se actualiza el mismo mensaje en lugar de enviar uno nuevo.
- (`/challenge genshin`) Se suavizó el tema claro de Conflagración Estigia.
- El canje automático de códigos ya no te envía mensajes directos sobre códigos exclusivos de otra región.
- Las tareas automáticas ya no se desactivan cuando HoYoLAB devuelve un error de red temporal; ahora se vuelven a intentar.

### Corrección de errores

- (`/profile zzz`) Se corrigieron errores al mostrar a Dama del Albor y se corrigió su probabilidad de crítico.
- (`/profile zzz`) Se corrigió un error con los jugadores que no tienen una foto de perfil configurada.
- (`/profile zzz`) Se corrigió que los nombres de los agentes a veces se mostraran como ID internos (como `Avatar_...`).
- (`/stats`) Se corrigió que el comando no se abriera en la cuenta seleccionada.
- (`/challenge`) Se corrigió que el interruptor Mostrar UID siempre empezara desactivado.
- (`/search`) Se corrigió que los resultados de armas, cartas de TCG, libros y conos de luz perdieran sus botones y menús después de interactuar con ellos.
- (`/search`) Se corrigió que el nivel máximo de habilidad de los personajes de HSR bajara después de introducir un nivel más bajo.
- (`/accounts`) Se corrigió que el menú de cuentas mostrara los apodos antiguos después de editar uno.
- (`/mimo`) Ahora el botón de sorteo se desactiva después de tu último sorteo.
- Se corrigió que el botón de página siguiente avanzara más allá de la última página.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.19.0...v1.20.0) en GitHub.

## v1.19.0

### Nuevas Funciones

- (`/diary`) Se añadió compatibilidad con Honkai: Star Rail.
- (`/diary`) Ahora se guardan los meses que has consultado, para que sigan disponibles aunque HoYoLAB deje de ofrecerlos (solo conserva los últimos 3 meses).
- (`/accompany`) Se añadió un resumen de todos los personajes donde puedes añadir o quitar personajes de la compañía automática. Se abre de forma predeterminada cuando no se elige ningún personaje.
- (`/accompany`) Se añadió un botón Leer artículos para conseguir puntos de compañía con la tarea diaria de lectura. La compañía automática de los patrocinadores ahora lee los artículos automáticamente.
- (`/profile hsr`) Ahora se muestran los Eidolones fortuitos en las tarjetas de personajes y de equipo.
- (`/profile hsr`) Se añadieron datos de tarjetas de Eón ★ Aha.
- (`/accounts`) Se añadió una opción para reenviar el correo de verificación al iniciar sesión con correo y contraseña.

### Mejoras

- (`/diary`) Ahora se muestran tus ingresos medios por día, y los meses se comparan según los ingresos diarios para que la comparación con el mes actual sea justa.
- (`/notes`) Ahora se muestra el Poder trazacaminos de reserva en el resumen de stamina.
- (`/accompany`) Se añadió una indicación de que los personajes de la compañía automática también se pueden elegir de una lista en `/settings`.

### Corrección de errores

- (`/accounts`) Se corrigió que el correo de verificación no llegara después de completar el captcha al iniciar sesión con correo y contraseña.
- (`/profile`) Se corrigieron errores al mostrar personajes y conos de luz recién lanzados cuyos datos aún no están disponibles, y se mejoró el aspecto de las tarjetas de HSR generadas con datos incompletos.
- Se corrigió que símbolos como la ★ del nombre de Eón ★ Aha se mostraran como cuadros en las tarjetas en algunos idiomas.
- (`/gacha-log view`) Se corrigió que un personaje estándar obtenido en el banner de personajes de Genshin contara como victoria en el 50/50 cuando había aparecido en un Gachapón recopilatorio.
- (`/gacha-log view`) Se corrigió que el arte de la tarjeta de resumen de HSR apareciera estirado.
- (`/build genshin`) Se corrigió un error con los personajes que aún no tienen builds; ahora se muestra el mensaje de que no se encontraron.
- (`/challenge`) Se corrigió un error al ver el historial de desafíos anteriores.
- (`/challenge`) Se corrigió un error al pulsar el botón de buffos después de cambiar a un desafío sin datos.
- (`/lb akasha`) Se corrigió un error al cambiar de página desde una página vacía.
- (`/settings`) Se corrigió un error al abrir los ajustes de Mimo Viajero con una cuenta de un juego no compatible seleccionada.
- (`/sponsor`) Se añadieron las Protogemas a la descripción de la ventaja de Mimo Viajero.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.18.0...v1.19.0) en GitHub.

## v1.18.0

### Nuevas Funciones

- (`/diary`) Se añadió un nuevo comando para ver tus ingresos mensuales de monedas en Genshin y ZZZ.
- (`/gacha-log view`) Se añadió una tarjeta de resumen que muestra tu último objeto de 5 estrellas con su arte, el número de tiradas y el resultado del 50/50, además de los 5 estrellas anteriores, el pity, las estadísticas y las clasificaciones globales.
- (`/notes`) Ahora se muestra un resumen de la stamina de todas tus cuentas cuando tienes más de una y no eliges ninguna.
- (`/characters zzz`) Se añadió un botón de Bangbú para ver tu tarjeta de Bangbú.
- (`/profile`) Se añadieron indicadores de tiradas de subestadísticas a las tarjetas de personajes y de equipo de Genshin y HSR, y las líneas de tiradas de ZZZ se reemplazaron por los mismos indicadores.
- (`/profile`) Se añadió un desglose opcional de subestadísticas debajo de las tarjetas de personajes, que muestra el total de cada subestadística en todo el equipamiento y cuántas tiradas recibió.
- (`/profile`) Se añadieron tarjetas de personajes animadas para la plantilla 2 de Genshin y las plantillas 3 y 4 de ZZZ.
- (`/profile`) Se añadieron tarjetas de equipo animadas para patrocinadores, que se activan en la nueva sección de configuración de tarjetas de equipo de `/card-settings`.
- (`/card-settings`) Los patrocinadores ahora pueden subir GIF, WEBP animados y MP4 como arte animado de personajes para las tarjetas de personajes y de equipo, con controles de zoom y posición.
- (`/settings`) Se añadió el ajuste Mostrar UID, que muestra tu UID completo en los resultados de los comandos, incluso cuando otras personas ven tus cuentas. Si está desactivado, se oculta una parte. También se puede activar o desactivar desde `/profile` y `/challenge`.
- (`/profile`) Ahora se muestra tu UID en las tarjetas de personajes de Hoyo Buddy cuando Mostrar UID está activado.
- (`/challenge genshin`) Ahora se muestra tu UID en las tarjetas de la Espiral del Abismo y del Teatro Fantasía.
- (`/accompany`) Los patrocinadores ahora pueden usar la compañía automática con hasta 10 personajes por cuenta.
- (`/reminders`) Se añadió un recordatorio del Templo Suibian de ZZZ que te avisa cuando la autogestión ha terminado o, en modo manual, cuando Aventura, Fabricación o Venta están inactivos.
- (`/reminders`) Se añadió un recordatorio antes del reinicio diario para las tareas de Mimo Viajero que no se pueden completar automáticamente.
- (`/mimo`) Las tareas y compras automáticas de Mimo Viajero de los patrocinadores ahora se ejecutan cada hora (gratis: cada 4-5 horas), y la compra automática consigue Jades Estelares, Película y Protogemas en cuanto se reponen.
- (`/settings`) Se añadió un ajuste exclusivo para patrocinadores que hace que el sorteo automático reserve puntos para los objetos de moneda cuando la compra automática está activada.
- (`/redeem`) Se añadió compatibilidad con Tears of Themis.

### Mejoras

- (`/sponsor`) Se cambió el nombre de `/supporter` a `/sponsor`, y ahora se incluyen las nuevas ventajas de arte animado y de Mimo Viajero, así como la forma de convertirse en patrocinador.
- Ahora se muestra un botón para ver las ventajas de patrocinador cuando alguien que no es patrocinador intenta usar una de ellas.
- (`/card-settings`) Las imágenes personalizadas ahora se suben directamente desde la ventana para añadir imágenes. Se eliminó el comando `/upload`.
- (`/profile`) El interruptor de tiradas de subestadísticas se trasladó de la configuración de tarjeta de cada personaje a la vista del perfil, junto a Mostrar UID, y ahora se aplica a todos los personajes y juegos. Las elecciones anteriores de cada personaje se restablecieron.
- (`/challenge genshin`) Se rediseñó la tarjeta de Conflagración Estigia y se añadió un tema claro.
- (`/profile zzz`) Ahora los agentes aparecen centrados en las imágenes de las tarjetas de equipo.
- (`/notes`) Se añadió paginación al selector de cuentas.
- (`/gacha-log view`) Los nombres de los objetos de Edén Miliastra ahora se muestran en tu idioma y con íconos en la aplicación web.
- (`/about`) Ahora se muestran los miembros del equipo, colaboradores, patrocinadores y autores de guías; el botón Registro de cambios pasó a llamarse Notas de la versión, y el comando siempre responde de forma privada.
- Se eliminó el comando `/changelog`.

### Corrección de errores

- (`/profile`) Se corrigió que la imagen estática se viera detrás de las tarjetas animadas.
- (`/profile`) Se corrigió que algunas tarjetas animadas, como la de Yuzuha, se mostraran como tarjetas estáticas por ser demasiado grandes.
- (`/profile zzz`) Ahora se usa el atuendo predeterminado cuando el atuendo seleccionado no tiene datos de tarjeta, y el selector de skins elige Predeterminado cuando el atuendo actual no aparece en la lista.
- (`/profile zzz`) Se corrigió que el resaltado predeterminado de subestadísticas en los discos no coincidiera con las estadísticas del agente.
- (`/profile genshin`) Se corrigió que los nombres de artefactos y armas a veces se mostraran como números.
- (`/challenge hsr`) Se corrigió que las tarjetas de Pura ficción en modo Starward no se generaran y que los nombres de las fases mostraran la etiqueta del modo.
- (`/gacha-log view`) Se corrigió que la tasa de victorias del banner de armas de Genshin apareciera como 50/50 en lugar de 75/25.
- (`/mimo`) Se corrigió que la compra automática omitiera las Protogemas y se detuviera en objetos que no se pueden comprar.
- (`/notes`) Se corrigió que las notas de Honkai Impact 3rd no se cargaran.
- (`/notes`) Se corrigió que se mostraran cuentas privadas al ver las notas de otra persona.
- (`/characters`) Se corrigió un error al cambiar de página con el panel de filtros abierto.
- (`/build genshin`) Se corrigió un error cuando un personaje tiene builds con títulos idénticos.
- (`/settings`) Se corrigió un error al abrir los ajustes de compañía con una cuenta de Miyoushe seleccionada.
- Se corrigió que algunos enlaces de la documentación llevaran a páginas inexistentes.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.17.0...v1.18.0) en GitHub.

## v1.17.0

### Nuevas Funciones

- (`/supporter`) Se añadió un nuevo comando para ver las ventajas de patrocinador y tu estado de patrocinador.
- (`/reminders`) Se añadió un nuevo comando para gestionar todos los recordatorios en un solo lugar: notas en tiempo real, farmeo y eventos web.
- (`/profile`) Se añadieron tarjetas de personajes animadas para patrocinadores: plantilla 1 de ZZZ, plantillas 1 y 2 de HSR y plantilla 1 de Genshin (con el arte animado de las cartas de Invocación de los Sabios).
- (`/profile`) Se añadió un selector de skins de personajes en las plantillas que muestran al personaje con su atuendo.
- (`/card-settings`) Se añadió un interruptor de imagen animada para cada personaje, activado por defecto.
- (`/card-settings`) Se añadió una sección de configuración en masa para aplicar la plantilla, el tema oscuro y la opción de imagen animada del personaje actual a todos los personajes.
- (`/settings`) Se añadió la importación automática de registros del gacha para patrocinadores, que importa los registros nuevos de Genshin y ZZZ cada 6 horas. Las notificaciones de importaciones exitosas están desactivadas por defecto.
- (`/exploration`) Se añadieron Nod-Krai, Snezhnaya, Windrest Peak y Temple of Space, incluidos los niveles de los asentamientos.
- (`/profile zzz`) Se añadieron los datos de las tarjetas de Phoenix y Severian.

### Mejoras

- Quienes no son patrocinadores ahora pueden tener hasta 6 cuentas y 5 imágenes personalizadas por personaje, y generar 5 imágenes con IA al día (el límite se reinicia a las 00:00 UTC+8). Las cuentas e imágenes existentes se conservan.
- (`/settings`) Se trasladaron los recordatorios de notas en tiempo real a `/reminders`.
- (`/notes`) Se reemplazó el botón de Configuración por un botón de Recordatorios que abre los recordatorios de notas de la cuenta.
- (`/profile zzz`) Ahora se resaltan en los discos las subestadísticas de PV/ATQ/DEF tanto planas como porcentuales cuando se selecciona cualquiera de las dos.
- Los comandos con imágenes, como `/profile`, `/notes`, `/challenge`, `/characters` y `/exploration`, ahora se muestran con el nuevo diseño Components V2 de Discord.
- Las imágenes generadas ahora se exportan en WEBP en lugar de PNG.

### Corrección de errores

- (`/profile`) Se corrigió que las tarjetas redibujadas a veces mostraran la imagen anterior.
- (`/profile hsr`) Se corrigió que los íconos de los conos de luz y de los personajes no se cargaran.
- (`/accounts`) Se corrigió el reenvío del código de verificación por SMS para cuentas de Miyoushe.
- (`/settings`) Se corrigió que el error de cuenta no encontrada mostrara los juegos equivocados.
- Se corrigió que los recordatorios de notas en tiempo real a veces dejaran de funcionar hasta que se reiniciara el bot.
- Se corrigió que las notificaciones por mensaje directo de las tareas automáticas a veces llegaran con horas de retraso.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.24...v1.17.0) en GitHub.

## v1.16.24

### Nuevas Funciones

- (`/lunar-arcana`) Se añadió un nuevo comando para ver tu colección de cartas de Arcanos lunares del Teatro Fantasía, con el número de duplicados y una vista para explorar cada carta. No disponible para cuentas de Miyoushe.
- (`/gacha-log import`) Se añadió la importación con un clic para cuentas de HoYoLAB de Genshin, sin necesidad de URL.
- (`/farm`) Se añadió Snezhnaya.
- (`/profile zzz`) Se añadieron los datos de las tarjetas de personajes de ZZZ 3.2.
- (`/profile zzz`) Se añadió compatibilidad con la especialidad Armero, incluido el daño de laceración en las tarjetas de personajes Armero.
- (`/characters zzz`) Se añadió Armero al filtro de especialidades.
- (`/profile hsr`) Se añadieron los datos de la tarjeta de Perla.

### Mejoras

- (`/farm`) Se reemplazaron los botones de ciudades por un menú de selección.

### Corrección de errores

- (`/gacha-log import`) Se corrigió que los registros de ZZZ importados desde archivos UIGF sin datos de rareza se guardaran con una rareza inválida.
- (`/profile zzz`) Se corrigió que a veces faltaran las imágenes de los personajes recién lanzados.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.23...v1.16.24) en GitHub.

## v1.16.23

### Nuevas Funciones

- (`/search hsr`) Se añadió la categoría de Enemigos.
- (`/challenge hsr`) Se añadió el modo Starward a las tarjetas de Memoria del caos, Pura ficción y Espejismo apocalíptico.
- (`/challenge zzz`) Se añadió el modo Difícil a la tarjeta de Asalto mortífero.
- (`/gacha-log import`) Se añadió la importación con un clic para cuentas de HoYoLAB de ZZZ, sin necesidad de URL.
- (`/mimo`) Se añadió la vista del historial de puntos.
- (`/accounts`) Ahora se muestra el estado y la hora de la última ejecución de cada tarea automática para la cuenta seleccionada.
- (`/profile zzz`) Se añadieron los datos de la tarjeta de Sigrid.

### Mejoras

- (`/search`) Se dividió en los subcomandos `/search genshin` y `/search hsr`, reflejando el mismo comportamiento de `/profile`.
- (`/gacha-log import`) Ahora solo se obtienen los registros nuevos en lugar del historial completo en cada importación.
- (`/gacha-log view`) Ahora se mantienen actualizadas automáticamente las listas de objetos del banner permanente, para que las estadísticas de victorias del 50/50 sigan siendo precisas cuando los objetos limitados pasen al gachapón permanente.
- (`/challenge hsr`) Ahora se muestra el equipo de Starward incluso cuando no se completó la fase correspondiente.
- (`/challenge genshin stygian`) Se restauró la información de debilidades y resistencias de los enemigos.
- (`/accompany`) Ahora se muestra el interruptor de compañía automática en la vista del personaje.
- (`/notes`) Se eliminó la columna y el recordatorio de expediciones de HSR, ya que las expediciones ya no existen en el juego.
- Se detuvo la entrega de notificaciones en cola de tareas automáticas por mensaje directo después de desactivar su ajuste, y ahora se muestra la hora de la acción en cada notificación.
- Se combinan hasta 10 notificaciones de tareas automáticas en un solo mensaje directo y se descartan las exitosas que tengan más de 12 horas de antigüedad.

### Corrección de errores

- (`/gacha-log view`) Se corrigió un error por el cual los rangos S de ZZZ obtenidos durante su propio banner promocional se contaban como derrotas en el 50/50.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.22...v1.16.23) en GitHub.

## v1.16.22

### Nuevas Funciones

* (`/accompany`) Se añadió un nuevo comando para ver los personajes de compañía de HoYoLAB, configurar el tuyo y habilitar el check-in automático.
* (`/settings`) Se añadieron nuevos ajustes relacionados con la función de check-in automático de compañía.
* (`/profile genshin`) Se añadieron las tarjetas estilo Enka para Genshin Impact.
* (`/profile hsr`) Se añadieron los datos de las tarjetas para los nuevos personajes de HSR, incluyendo a Himeko SP.
* (`/profile zzz`) Se añadieron los datos de las tarjetas para los personajes de ZZZ 3.1.
* (`/profile zzz`) Se añadió soporte para el elemento Lumiflujo.
* (`/card-settings`) Se habilitó el interruptor para mostrar las tiradas de subestadísticas en las tarjetas estilo Enka de Genshin y HSR.

### Mejoras

* (`/card-settings`) Se rediseñaron los ajustes de imagen y se fusionaron con los ajustes de la tarjeta; se eliminó el botón independiente de ajustes de imagen en `/profile`.
* (`/card-settings`) Se permitieron los ajustes de imagen personalizados en todas las plantillas, con una advertencia cuando la plantilla seleccionada no es compatible con ellos.
* (`/card-settings`) Ahora se muestran vistas previas del arte oficial basadas en el arte real de la tarjeta.
* (`/card-settings`) Se eliminó el soporte de Pixiv para imágenes personalizadas, ya que el servicio del que dependía dejó de funcionar.
* (`/profile genshin`) Se eliminó la plantilla hattvr; los ajustes existentes se migraron a la plantilla estilo Enka.
* Se mejoró la velocidad y confiabilidad del autocompletado de personajes para los comandos de Genshin y HSR.

### Corrección de errores

* (`/profile`) Se corrigió la preselección del Viajero cuando se pasa como parámetro.
* (`/profile zzz`) Se corrigió un error en los Amplificadores que no tienen una subestadística.
* (`/profile zzz`) Se corrigió el ID incorrecto de la skin de Velina.
* (`/card-settings`) Se corrigió un cuelgue causado por la colisión de los ID de personajes entre los juegos.
* (`/card-settings`) Se corrigió un error por el cual el selector de imágenes no se abría en la página de la imagen actual.
* (`/characters zzz`) Se corrigió un cuelgue que ocurría cuando había más de 25 opciones en el filtro de facciones.
* (`/characters genshin`) Se corrigió un error al enviar una selección de filtros vacía.
* (`/challenge`) Ahora se muestra el historial cuando la fase actual no tiene datos.
* (`/challenge genshin`) Se corrigió un error por el cual la sección de información de daño de la Espiral del Abismo desaparecía cuando algunos rangos no tenían datos.
* (`/events`) Se corrigió un error que ocurría cuando la recompensa de un evento tenía una rareza desconocida.
* (`/search`) Se corrigió un error de autocompletado en los objetos de la beta.
* Se corrigió un error por el cual los enlaces de la documentación se abrían en un idioma equivocado.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.21...v1.16.22) en GitHub.

## v1.16.21

### Nuevas Funciones

* (`/profile hsr`) Se añadieron los datos de las tarjetas para los personajes de HSR 4.3.
* (`/profile zzz`) Se añadieron los datos de las tarjetas para los personajes de ZZZ 3.0.
* (`/profile`) Se añadieron las tarjetas estilo Enka para HSR y ZZZ.
* (`/profile zzz`) Se añadió soporte para el elemento Viento.
* (`/characters zzz`) Ahora se muestran los niveles del Amplificador y de las habilidades.

### Mejoras

* (`/profile`) Se aceleró el renderizado de las tarjetas al guardar en caché las imágenes redimensionadas.
* (`/characters`) Se guardaron en caché las páginas renderizadas para una navegación más rápida.
* (`/events`) Ahora se muestra un mensaje claro de "función no compatible" para los juegos que no tienen calendario de eventos.
* (`/notes`) Ahora se muestra el texto del recordatorio en las notificaciones *push* de dispositivos móviles.

### Corrección de errores

* (`/challenge hsr`) Se mejoró el manejo de datos incompletos de pisos en Espejismo apocalíptico, Memoria del caos y Pura ficción para que no generen error.
* (`/profile`) Se corrigió un error en Genshin Impact donde la estadística de bono de daño se asignaba incorrectamente a Anemo por defecto.
* (`/profile`) Se corrigieron los errores en las tarjetas de Genshin Impact causados por la falta de estadísticas y datos de arte de las skins.
* (`/profile zzz`) Se corrigieron las posiciones de las imágenes para los personajes de la plantilla 2 de ZZZ 3.0.
* (`/card-settings`) Se corrigió un error de validación al configurar al Viajero de Genshin.
* (`/search`) Se corrigió un error al abrir las páginas de Citas o Historias en personajes que no tienen datos.
* (`/redeem`) Se mejoró el manejo de errores al canjear códigos.
* Se corrigió un error por el cual la desactivación de notificaciones no surtía efecto, lo que podía causar que te llegaran mensajes directos no deseados de canje automático.
* Ahora se usa el idioma de tu cliente de Discord por defecto cuando no tienes configurado ningún idioma en los ajustes.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.20...v1.16.21) en GitHub.

## v1.16.20

### Novedades

* (`/profile zzz`) Se añadieron los datos de las tarjetas para los personajes de ZZZ 2.8.
* (`/profile zzz`) Se añadieron los datos de la tarjeta para la skin de Miyabi.

### Mejoras

* (`/profile hsr`) Se mejoró la lógica de visualización de estadísticas en las tarjetas de builds, incluyendo las estadísticas de aumento de daño de Exultación.

### Corrección de errores

* (`/profile zzz`) Se corrigió la falta de imágenes del Cine mental en los nuevos personajes de ZZZ.
* (`/profile`) Se mantuvo el orden de los personajes pasados como parámetros.
* (`/gacha-log`) Se añadió una imagen provisional para los íconos faltantes de los objetos del gacha.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.19...v1.16.20) en GitHub.

## v1.16.19

### Nuevas Funciones

- (`/challenge hsr anomaly`) Ahora se obtienen los 3 registros más recientes.
- (`/mimo`) Se añadió soporte para completar las tareas de video de Genshin.
- (`/notes`) Se añadió la opción de ZZZ Cloud Global a los botones para abrir el juego.
- (`/profile hsr`) Ahora se muestra la Vía del Trazacaminos en lugar del elemento.

### Mejoras

- (`/profile`) Se añadió soporte para los nuevos personajes de HSR  y el Trazacaminos de la Exultación.
- (`/challenge zzz shiyu`) Se ocultó el texto del tiempo de superación en los diseños de tarjeta más recientes.

### Corrección de errores

- (`/challenge hsr anomaly`) Se corrigió la posición del ícono para los bloques de personajes vacíos.
- (`/profile zzz`) Se corrigieron las posiciones incorrectas de las imágenes o la falta de imágenes en las skins de Aria y Nangong Yu.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.18...v1.16.19) en GitHub.

## v1.16.18

### Novedades

- (`/profile`) Se añadió soporte para los nuevos personajes de ZZZ 2.7 y HSR 4.1.

### Corrección de errores

- (`/characters zzz`) Se corrigió un problema de rendimiento al cargar muchos personajes.
- (`/events hsr`) Se corrigió un error por el cual "Arbitraje atípico" mostraba un nombre incorrecto en el menú desplegable.
- (`/card-settings`) Se corrigió un error de consulta no válida para ZZZ.
- (`/notes`) Se corrigió un error al cambiar de cuenta en la interfaz de usuario.
- (`/search`) Se corrigió un error al buscar libros en HSR.
- (`/profile zzz`) Se corrigió un error donde la imagen de Aria aparecía de forma incorrecta en las tarjetas de equipo.
- (`/profile zzz`) Se corrigió la falta de datos en la tarjeta para la skin de Pan Yinhu.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.17...v1.16.18) en GitHub.

## v1.16.17a

### Mejoras

- Actualización del mensaje de consejos "¿Sabías que...?" - 1 de abril de 2026

## v1.16.17

### Nuevas Funciones

- (`/profile hsr`) Se añadió soporte para los nuevos personajes de Honkai: Star Rail 4.0, incluyendo la nueva Vía de la Exultación.
- (`/challenge zzz shiyu`) Se añadió soporte para la Defensa Shiyu v2.
- (`/profile zzz`) Se añadieron datos de tarjetas para los personajes de la 2.6 de Zenless.

### Corrección de Errores

- (`/challenge zzz shiyu`) Se corrigieron problemas de renderizado de tarjetas y se añadió manejo de errores al obtener datos de Defensa Shiyu.
- (`/characters hsr`) Se corrigió el filtro que fallaba cuando faltaban los recuentos de personajes por vía.
- (`/events zzz`) Se corrigió el análisis del objeto de arma.
- (`/profile hsr`) Se corrigió el formato del porcentaje de clasificación para las builds de mayor rango.
- (`/notes`) Se corrigió la falta del intervalo de recordatorio de stamina para Honkai Impact 3rd.
- Se corrigieron los problemas de saltos de línea en la localización de zh-CN y otros idiomas.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.16...v1.16.17) en GitHub.

## v1.16.16

### Nuevas Funciones

- (`/profile zzz`) En Zenless se añadieron mas datos para las tarjetas de personajes de la 2.5, incluyendo la skin de Jane Doe.
- (`/profile hsr`) Se añadió soporte inicial para la vía de la Exultación.
- (`/gacha-log`) Se añadió soporte para los nuevos tipos de banner de Zenless (solo oficiales).
- (`/build zzz`) Se muestrará el autor de la guía y la fecha de última actualización en el resumen.

### Mejoras

- (`/build zzz`) Se mejoró el espaciado y legibilidad de las secciones de la guía.

### Corrección de Errores

- (`/gacha-log upload`) Se corrigió que la importación de UIGF v4.1 no funcionara.
- (`/notes`) Se permite establecer el tiempo de notificación de las notas en "0 horas antes" (es decir, notificar en el momento exacto).
- (`/mimo`) Se deshabilitó el sorteo automático para el Mimo Viajero de Genshin.
- (`/mimo`) Se maneja el error -510001 al obtener las tareas del Mimo Viajero de Genshin.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.15...v1.16.16) en GitHub.

## v1.16.15

### Nuevas funciones

- (`/build zzz`) Se añadió un comando para mostrar builds de personajes para ZZZ.
- (`/profile hsr`) Se añadieron datos de la tarjeta de La Dalia.
- (`/mimo`) Se volvió a habilitar el soporte de Mimo Viajero para Genshin Impact.
- (`/mimo`) Se añadió soporte para nuevos tipos de tareas de Mimo Viajero en Genshin Impact.
- Se mejoró la detección de fuentes para manejar mejor árabe y otros scripts no latinos.

### Mejoras

- (`/profile hsr`) Se mejoró el color de la tarjeta de La Dalia.
- Se implementaron actualizaciones sin tiempo de inactividad - el bot ya no se desconectará durante las actualizaciones de código.

### Corrección de errores

- (`/profile genshin`) Se corrigió KeyError al convertir personajes de Genshin Impact desde HoYoLAB.
- (`/gacha-log view`) Se corrigieron los íconos de objetos faltantes para registros de gacha de HSR y ZZZ.
- (`/gacha-log view`) Se corrigieron problemas de interfaz en dispositivos con pantallas pequeñas.
- Se corrigió que los interruptores de alternancia no devolvieran correctamente `False` para opciones deshabilitadas.
- Se corrigieron varios problemas internos de implementación y programación.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.14...v1.16.15) en GitHub.

## v1.16.14

### Nuevas Funciones

- (`/profile`) Se agregó soporte para nuevos personajes de ZZZ.
- (`/exploration`) Se agregaron nuevas regiones.
- (`/events`) Se agregó soporte para ZZZ.

### Mejoras

- (`/characters`) Ahora los personajes se ordenan por nivel de forma predeterminada.
- (`/characters`) Agregado un brillo sutil según la rareza del personaje en las tarjetas.
- (`/about`) Se usan URLs de protocolo de Discord para los enlaces de usuario.
- Agregados botones de configuración ficticios para guiar a los usuarios a usar `/settings`.

### Correcciones de Errores

- (`/challenge genshin`) Se corrigió el desbordamiento de texto en las tarjetas de Conflagración estigia y Teatro Fantasía.
- (`/challenge genshin theater`) Se corrigió que los Desafíos de Arcana no aparecían cuando el idioma estaba en vietnamita.
- (`/challenge hsr anomaly`) Se corrigió el desbordamiento de texto en el nombre de la temporada.
- (`/settings`) Se corrigió que no se podían seleccionar cuentas para la configuración de Mimo Viajero.
- (`/settings`) Se corrigió que las cuentas de TOT podían acceder a la configuración de recordatorios.
- (`/profile hsr`) Se corrigió las posiciones de los "trace" en las tarjetas de construcción.
- (`/profile hsr`) Se corrigió iconos de estadísticas faltantes para ciertos personajes.
- (`/search`, `/profile zzz`) Se corrigió los personajes faltantes en el autocompletado, como Ellen y Soldier 11.
- (`/settings`) Se corrigió la configuración incorrecta que se cambiaba al hacer clic en los interruptores de notificaciones de canje.
- (`/profile zzz`) Se corrigió la imagen de Rina no estaba centrada en las tarjetas de equipo.
- Cambiado el carácter de enmascarado de UID de '*' a 'x' para evitar problemas con markdown.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.13...v1.16.14) en GitHub.

## v1.16.13

### Nuevas Funciones

- (`/profile`) Se agregó soporte para nuevos personajes de HSR y ZZZ.
- (`/challenge genshin theater`) Se agregó soporte para los Desafíos de Lunar Arcanum.
- (`/profile hsr`) Se agregaron estadísticas de "cono de luz" para personajes de HoYoLAB/Miyoushe.
- (`/challenge hsr anomaly`) Se agregó soporte para Arbitraje atípico.
- (`/profile genshin`) Se agregó soporte para Manekin y Manekina.
- (`/gacha-log`) Se agregó soporte para Edén Miliastra.
- (`/settings`) Interfaz de comando de configuración completamente renovada.

### Mejoras

- (`/gacha-log view`) Se ha mejorado el rendimiento del visor de registro del gachapon.
- Se ha mejorado el rendimiento del login diario, auto canje y auto Mimo Viajero.
- Se han hecho mejoras generales en el rendimiento del bot.

### Correcciones de Errores

Demasiados para listar aquí, ver el registro de cambios más abajo.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.12...v1.16.13) en GitHub.

## v1.16.12

**Nota:** Esta versión desactiva *Mimo Viajero* para *Genshin Impact* debido a su eliminación de HoYoLAB.  
La función volverá a habilitarse cuando esté disponible nuevamente.

### Nuevas Funciones

- (`/profile`) Se agregó compatibilidad con nuevos personajes de HSR y ZZZ.  
- (`/gacha-log import`) Se utiliza nuestro [script propio](https://github.com/studiobutter/gacha-stuff) para importar registros de gacha.  
- (`/challenge zzz shiyu`) Se reemplazó el tiempo más rápido por el tiempo total de completado.  
- (`/challenge genshin stygian`) Se agregó información sobre debilidades y resistencias de enemigos.  
- Se agregó compatibilidad con la zona Nod-Krai.

### Mejoras

- (`/profile`) Se mejoró el manejo de errores para solicitudes a la API de Enka Network.  
- (`/profile`) Se agregó manejo de errores para solicitudes a la API de builds de Enka Network.  
- (`/profile`) Se agregó manejo de errores para APIs de generación de tarjetas de terceros.  
- (`/accounts`) Se mejoró el manejo de errores de la API OAuth2 de Discord.  
- (`/notes`) Se añadieron descripciones para los diferentes campos en la ventana de configuración de recordatorios.  
- Debido a un bug de Discord, las imágenes en formato WEBP no se pueden copiar, por lo que ahora se envían infografías en formato PNG.

### Corrección de Errores

- (`/gacha-log view`) Se corrigió que los personajes de *Invitación Estelar Personalizado* no se contaban como pérdidas de 50/50.  
- (`/gacha-log view`) Se corrigió la rareza incorrecta para algunos objetos de ZZZ.  
- (`/search`) Se corrigió que algunos personajes no lanzados de ZZZ aparecían en el autocompletado.  
- (`/challenge zzz shiyu`) Se manejan correctamente los casos en que no hay tiempo total de completado.  
- (`/upload`) Se corrigieron problemas al subir imágenes.  
- (`/challenge genshin stygian`) Se corrigió el desbordamiento de texto para algunos enemigos.  
- (`/challenge zzz assault`) Se corrigieron problemas para acceder a íconos de *bangboos* en desafíos anteriores.  
- (`/gacha-log view`) Se maneja correctamente la entrada de tipos de banner inválidos.  
- (`/challenge`) Se corrigieron problemas con el menú desplegable de fases cuando hay más de 25 fases.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.11...v1.16.12) en GitHub.

## v1.16.11

### Nuevas Funciones

- (`/search`) Se agregó al Trazacaminos de hielo.  
- (`/accounts`) Se añadió identificador de dispositivo para inicios de sesión con correo , lo que permite ver el dispositivo de Hoyo Buddy en el centro de cuentas de Hoyoverse.  

### Corrección de Errores

- (`/profile zzz`) Se actualizó **enka.py** para coincidir con el nuevo formato de la API.  
- (`/profile`) Se corrigió el error que hacía que los resultados de Enka siempre se mostraran en inglés.  
- (`/exploration`) Se corrigió el desbordamiento de texto en el nivel de tribu.  
- Se corrigió el problemas de traducción con la configuración regional **en-GB**.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.10...v1.16.11) en GitHub.

## v1.16.10

### Nuevas Funciones

- (`/profile hsr`) Soporte para nuevos personajes: Hysilens y Céridra.
- (`/gacha-log upload`) Se mostrará un error cuando la cuenta del juego y el juego importado sean diferentes.

### Mejoras

- (`/gacha-log import`) Mejorado el rendimiento de importación.
- Se almacenará en caché los datos de uso frecuente como configuraciones y ajustes de tarjetas para mejorar el rendimiento.
- Se difuminará 5 dígitos del UID en lugar de 3.

### Corrección de Errores

- (`/profile zzz`) Se corrigió las imágenes faltantes de las skins para las tarjetas del equipo.
- (`/profile zzz`) Se corrigió los datos faltantes para la skin de verano de Alice.
- (`/profile zzz`) Se corrigió un error causado por los datos de las skins.
- (`/profile zzz`) Se corrigió que a veces no se mostraban las configuraciones de Enka Network.
- (`/search`) Se corrigió que el contenido no publicado apareciera en el autocompletado de búsqueda normal.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.9...v1.16.10) en GitHub.

## v1.16.9

### Nuevas Funciones

- (`/profile zzz`) Se agregó compatibilidad con Enka Network.
- (`/about`) Se añadieron más enlaces al comando.
- Se añadieron los comandos `/changelog`, `/invite` y `/help`.
- Se agregó soporte de documentación en chino simplificado y español.
- Se añadió una [página de estado](https://status.seria.moe/?category=Hoyo%20Buddy) para verificar el estado del bot.

### Mejoras

- (`/settings`) Este comando ahora responde con mensajes efímeros (visibles solo para ti).

### Correcciones de Errores

- (`/accounts`) Se corrigieron problemas de inicio de sesión en cuentas.
- (`/gacha-log manage`) Se corrigió la rareza incorrecta de objetos al exportar desde ZZZ.
- (`/gacha-log view`) Se corrigió el nombre de los objetos que aparecían como "???" en personajes y conos de luz del banner de colaboración de HSR.
- (`/profile genshin`) Se solucionó el problema donde no se mostraba el embed del jugador cuando la fuente de datos era HoYoLAB.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.8...v1.16.9) en GitHub.

## v1.16.8

### Nuevas funciones

- (`/challenge zzz shiyu`) Se agregó el tiempo de finalización.
- (`/challenge hsr`) Se ocultaron los registros rápidos.
- (`/challenge hsr`) Se añadió la opción "Mostrar UID".
- (`/gacha-log`) Soporte para banners de colaboración en HSR.
- (`/profile zzz`) Se añadieron los nuevos personajes: Alice y Yuzuha.
- (`/profile zzz`) Se añadió soporte para skins de agentes.
- El bot ya no se desconectará durante las actualizaciones de código.

### Mejoras

- (`/profile hsr`) Se mejoró la posición del texto en la plantilla 2.
- (`/events`) Mejor contraste de colores en el modo claro.
- (`/gacha-log view`) Se actualiza el enlace de la app web al cambiar el tipo de banner.
- (`/search`) La historia de personajes de HSR ahora se muestra de forma más clara.
- Mejora en el rendimiento de generación de imágenes mediante mejor caché.
- Las imágenes ahora se guardan como WebP en lugar de PNG para reducir el tamaño del archivo.

### Corrección de errores

- (`/redeem`) Se corrigió un error que no contaba los códigos en minúsculas como canjeados.
- (`/characters genshin`) Se corrigió la posición del texto.
- (`/characters genshin`) Se corrigieron estilos inconsistentes en imágenes de algunos personajes.
- (`/profile hsr`) Se corrigieron problemas de fuente en los nombres de los conos de luz en la plantilla 2.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.7...v1.16.8) en GitHub.

## v1.16.7

### Nuevas funciones

- Se añadió soporte para idioma árabe.
- (`/challenge genshin`) Se añadió la generación de tarjetas de Conflagración estigia.
- (`/profile zzz`) Se añadió acrónimo para "Acumulación automática de adrenalina" en la plantilla 4.

### Mejoras

- (`/accounts`) Se muestra una página mientras se cargan las cuentas.
- (`/accounts`) Se actualizó la URL del archivo APK para inicios de sesión en Miyoushe.
- (`/accounts`) Se añadió un campo de entrada para el AAID al agregar cuentas de Miyoushe.
- Generación de imágenes más rápida usando múltiples núcleos del CPU.
- Posiciones de texto más precisas en las imágenes.

### Corrección de errores

- (`/profile zzz`) Se corrigió la posición de la imagen de Yixuan en la plantilla 1.
- (`/profile zzz`) Se corrigió la traducción del atributo PEN en la plantilla 4.
- (`/search`) Se deshabilitó la categoría del Abismo Espiral.
- (`/search`) Se corrigió la falta de opciones de autocompletado para la categoría de discos de impulso.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.6...v1.16.7) en GitHub.

## v1.16.6

### Nuevas funciones

- (`/profile zzz`) Se añadieron datos de tarjetas de los nuevos personajes de ZZZ 2.0.
- (`/profile zzz`) Se añadió soporte para agentes de Ruptura y el atributo Fuerza Bruta.
- (`/gacha-log import`) Manejo de excepciones con authkey.
- Se añadió aviso descartable por aniversario.

### Mejoras

- (`/profile zzz`) Se eliminaron los espacios en los nombres de agentes de fondo.

### Corrección de errores

- (`/characters genshin`) Soporte para personajes sin elemento.
- (`/challenge genshin theater`) Manejo de IDs de personajes no válidos.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.5...v1.16.6) en GitHub.

## v1.16.5

### Nuevas Funciones

- (`/profile hsr`) Añadidos los datos de las nuevas tarjetas de personajes de la v3.3.
- (`/profile hsr`) Soporte para personajes del camino Remembrance usando plantillas StarRailCard.
- (`/profile`) Manejo del error de tiempo de espera en la API de Enka Network.
- (`/search`) Habilitada la categoría de contenido no lanzado.

### Corrección de Errores

- (`/redeem`) Eliminado el parámetro 'user' del comando.
- (`/mimo`) Eliminado el desenfoque de UID en los mensajes automáticos de tareas de mimo.
- (`/upload`) Manejo de archivos de imagen demasiado grandes.
- (`/search`) Corregida la fórmula de cálculo incorrecta para estadísticas de personajes y conos de luz.
- (`/accounts`) Corregida la opción de 'siguiente página' que no funcionaba cuando el usuario tenía más de 25 cuentas.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.4...v1.16.5) en GitHub.

## v1.16.4

### Nuevas Funciones

- (`/profile genshin`) Soporte para viajero sin elemento.
- Añadidas fuentes en hindi.

### Mejoras

- (`/profile`) Eliminada la caché de datos de personajes.
- Añadidas restricciones a los filtros de registro del Gacha.

### Corrección de Errores

- (`/events`) Corregido el problema de no encontrar anuncios de banners.
- (`/challenge genshin theater`) Corregido que no se mostraban los datos del Imaginarium Theater.
- (`/profile`) Corregidos problemas de compatibilidad con builds de Enka Network.
- (`/mimo`) Corregido que usuarios de Miyoushe pudieran acceder al comando.
- (`/notes`) Ignorar errores de mantenimiento del juego al hacer chequeos de notas en tiempo real.
- (`/lb view`) Eliminada la tabla de logros de Honkai Impact 3rd.
- (`/farm reminder`) Corregido que los nombres de los objetos aparecieran como "...".

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.3...v1.16.4) en GitHub.

## v1.16.3

### Nuevas Funciones

- (`/profile zzz`) Añadidos los datos de las tarjetas de Vivian y Hugo.
- Añadida traducción al portugués (Brasil).
- Añadida traducción al japonés.

### Mejoras

- (`/profile zzz`) Ajustadas las posiciones de imagen de algunos personajes.
- (`/profile zzz`) Mejoradas las capas de imagen para las plantillas de las tarjetas.

### Corrección de Errores

- (`/notes`) Corregido que el notificador del transformador paramétrico no funcionara.
- (`/gacha-log upload`) Corregida la rareza incorrecta de algunos objetos al importar métodos de ZZZ.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.2...v1.16.3) en GitHub.

## v1.16.2

### Nuevas Funciones

- (`/profile hsr`) Añadidos los datos de tarjetas de Castorice y Anaxa.

### Corrección de Errores

- (`/profile zzz`) Corregida la posición de la imagen de Pulchra en la plantilla de carta 2.
- (`/build genshin`) Corregido que los emojis de posición de artefactos no se mostraran correctamente en apps de usuario.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.1...v1.16.2) en GitHub.

## v1.16.1

### Nuevas Funciones

- (`/gacha-log upload`) Añadido soporte para importar desde [Starward](https://github.com/Scighost/Starward) para ZZZ.
- (`/redeem`) Añadidas configuraciones de notificaciones.
- (`/accounts`) Añadidas instrucciones para obtener aaid al agregar cuentas de Miyoushe.
- Añadido botón "Ocultar UI" para comandos con muchos botones.

### Mejoras

- (`/search`) Eliminada la categoría de "contenido no lanzado", ver [este mensaje](https://discord.com/channels/1000727526194298910/1042428379120545873/1346411349999357973) para saber por qué.
- (`/characters`) Permitir seleccionar nada en los filtros.
- Mejorado el rendimiento de tareas automáticas.

### Corrección de Errores

Varios arreglos de errores, ver el registro de cambios más abajo para más detalles.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.16.0...v1.16.1) en GitHub.

## v1.16.0

### Nuevas Funciones

- (`/profile`) Añadidas vistas previas de plantillas en la configuración de tarjetas.
- (`/profile`) Mostrar disponibilidad de imagen personalizada en el menú de plantillas de tarjetas.
- (`/notes`) Aumentado el límite de poder trazacamino a 300.
- (`/notes`) Añadidos botones para abrir el juego.
- (`/search zzz`) Añadido selector de nivel de habilidad central.
- (`/gacha-log import`) Comparar el UID de los registros importados con el UID de la cuenta destino.
- Configuración automática del idioma del usuario nuevo según el idioma de su cliente de Discord.

### Mejoras

- (`/redeem`) Mejorada la experiencia de usuario al corregir la falta de respuesta al canjear un código ya canjeado.
- (`/gacha-log`) El parámetro de cuenta ahora es obligatorio para evitar confusiones.
- Mostrar mejores mensajes de error para "Permisos faltantes" y "Mensaje bloqueado por AutoMod".
- Textos simplificados en el proceso de configuración de cuentas.

### Corrección de Errores

Varios arreglos y mejoras.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.7...v1.16.0) en GitHub.

## v1.15.7

### Nuevas Funciones

- (`/web-events`) Añadido nuevo comando para ver eventos web en curso y configurar notificaciones.
- (`/notes`) Añadidos notificaciones de comisión de recompensas y puntos semanales de Ridu para ZZZ.
- (`/about`) Añadido botón de changelog.

### Mejoras

- (`/gacha-log view`) Mejorado el rendimiento de la página de gacha log corrigiendo problemas de caché.
- (`/about`) Eliminados los últimos cambios de git.
- (`/mimo`) Ordenar los objetos de la tienda de Mimo Viajero de más caro a más barato en la compra automática.
- Mejorada la localización para otros idiomas.

### Corrección de Errores

- (`/characters genshin`) Corregido KeyError causado por viajeros sin elemento.
- (`/characters genshin`) Corregido nivel de talento incorrecto para Kamisato Ayaka.
- (`/stats`) Corregido error "Record card not found for ..." para ZZZ.
- (`/build genshin`) Corregido error "No block lists to draw".
- (`/gacha-log view`) Corregido porcentaje incorrecto de 50/50.
- (`/gacha-log view`) Corregido error de validación 422 en la web app.
- (`/gacha-log view`) Manejo de tamaño de entrada inválido.
- (`/gacha-log import`) Manejo de tipos de banner inválidos al importar registros de gacha.
- (`/gacha-log import`) Corregida importación UIGF.
- (`/mimo`) Confirmar estado de finalización de tareas antes de enviar notificaciones.
- (`/mimo`) Añadidos intervalos de espera entre tareas para evitar límites de tasa.
- (`/mimo`) Eliminar etiquetas HTML de los nombres de tareas.
- (`/mimo`) Corregido error después de comprar un objeto.
- (`/profile`) Corregida la mezcla de configuraciones de las tarjetas de diferentes juegos.
- (`/profile genshin`) Corregidos talentos extra en tarjetas de equipo.
- (`/profile genshin`) Corregido error de validación con Mavuika.
- (`/search`) Corregido selector de refinamiento de W-engine que no actualizaba el valor seleccionado.
- (`/notes`) Corregido error de validación para Honkai Impact 3rd.
- (`/challenge zzz assault`) Corregido que los iconos de buff no se mostraran.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.6...v1.15.7) en GitHub.

## v1.15.6

### Nuevas Funciones

- (`/mimo`) Añadido soporte para el Mimo Viajero de Genshin (evento ya finalizado al momento de escribir esto).
- (`/mimo`) Añadida función de sorteo automático de premios.
- (`/challenge zzz`) Añadido soporte para el modo Deadly Assault.
- (`/profile hsr`) Añadida plantilla 2.
- (`/notes`) Añadida información de comisión de recompensas y puntos semanales de Ridu para ZZZ.

### Mejoras

- (`/check-in`) Reducción de solicitudes duplicadas a la API de check-in.

### Corrección de Errores

- (`/mimo`) Corregido que se enviaran notificaciones cuando no se completaban tareas ni se reclamaban puntos.
- (`/mimo`) Corregido cómo se determinan los objetos valiosos.
- (`/mimo`) Manejo del error -510001.
- (`/mimo`) Corregido que algunos objetos valiosos se contaran como decoraciones en HSR.
- (`/mimo`) Deshabilitado el botón de sorteo cuando se alcanza el límite.
- (`/challenge zzz`) Corregidos iconos de bangboo incorrectos en las tarjetas.
- (`/events`) Corregido progreso incorrecto en el Abismo Espiral.
- (`/gacha-log view`) Corregido número incorrecto de tiradas desde la última rareza.
- Corregida la lógica de creación de carpetas de imágenes estáticas.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.5...v1.15.6) en GitHub.

## v1.15.5

### Nuevas Funciones

- (`/mimo`) Finalización automática de tareas que requieren comentar en una publicación.
- (`/mimo`) Finalización automática de tareas que requieren seguir un tema.
- (`/mimo`) Añadida función de sorteo.
- (`/mimo`) Añadidas configuraciones de notificaciones.
- (`/profile zzz`) Añadida configuración de imagen para usar artes de Cinema 3 en las tarjetas de builds.
- (`/profile zzz`) Añadidos datos de tarjetas de Harumasa y Miyabi.
- (`/search`) Ocultar la categoría de "contenido no lanzado" en ciertos servidores.

### Mejoras

- (`/mimo`) Mostrar progreso de tareas para ciertas tareas.
- (`/mimo`) Mostrar nombres de tareas completadas en la notificación.
- (`/mimo`) Mejorado el rendimiento de tareas automáticas.
- (`/challenge zzz shiyu`) Actualizado el diseño de las tarjetas.
- (`/challenge zzz shiyu`) Evitar obtener datos de agentes dos veces.
- Mostrar enlace de invitación al servidor de Discord en los pies de los mensajes de error.
- Quitar estado de carga de objetos al ocurrir un error.
- Añadidas etiquetas de encendido/apagado a los botones de alternancia.
- Mejorada la lógica de solicitudes proxy a la API.
- Mejorada la lógica de manejo de errores en tareas automáticas.

### Corrección de Errores

- (`/mimo`) Añadido intervalo de espera después de canjear un código de premio de mimo.
- (`/mimo`) Corregidas tareas faltantes en la lista de tareas.
- (`/mimo`) Corregidas tareas de comentarios que no se completaban.
- (`/mimo`) Corregido que se enviaran notificaciones cuando no se completaban tareas.
- (`/mimo`) Solo mostrar cuentas de HoYoLAB en el autocompletado de cuentas.
- (`/mimo`) Corregido `QuerySetError` en tareas automáticas.
- (`/mimo`) Corregido que los comentarios de publicaciones no se eliminaran.
- (`/mimo`) Manejo de casos donde Traveling Mimo no está disponible para un juego.
- (`/profile zzz`) Corregido que no se añadieran resaltados los substats en la carta.
- (`/profile zzz`) Corregido que los agentes se identificaran como en caché cuando no lo estaban.
- (`/characters zzz`) Corregido conteo total de agentes incorrecto.
- (`/gacha-log upload`) Corregidos problemas con importaciones de zzz.rng.moe.
- (`/redeem`) Corregido que cuentas de Miyoushe aparecieran en el autocompletado.
- (`/build genshin`) Manejo de tasas de uso faltantes para algunos personajes.
- (`/events`) Corregido que futuros warps de HSR no se mostraran como "no disponible aún".
- Adaptado a nuevas claves de ZenlessData.
- Corregidos problemas con la API de Hakushin.
- Captura de excepciones generales en el método `dm_user`.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.4...v1.15.5) en GitHub.

## v1.15.4

### Nuevas Funciones

- (`/build genshin`) Mostrar información sobre sinergias de personajes.
- (`/mimo`) Añadido nuevo comando para gestionar el Mimo Viajero.

### Mejoras

- (`/build genshin`) Mejorados los diseños de las tarjetas.
- (`/notes`) Usar la API de calendario de eventos para revisar eventos de planar fissure.

### Corrección de Errores

- (`/build genshin`) Corregidos algunos problemas de UI.
- (`/events`) Corregidos problemas que hacían inaccesible el comando.
- (`/gacha-log upload`) Corregido `ValidationError` con datos UIGF.
- (`/gacha-log upload`) Corregido `KeyError` con versiones UIGF anteriores a la 3.0.
- (`/search`) Corregidas opciones duplicadas en autocompletado.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.3...v1.15.4) en GitHub.

## v1.15.3

El código defectuoso en versiones anteriores causó que algunos usuarios vieran el error de "demasiadas solicitudes" al iniciar sesión, por favor revisa
[este artículo](/es/too-many-requests/) para más información.

### Nuevas Funciones

- (`/profile zzz`) Añadido selector para elegir substats a resaltar.
- (`/profile hsr`) Añadidos datos de tarjetas de Fugue y Sunday.

### Mejoras

- (`/redeem`) Enlaces de canje de código ahora se muestran con el código mismo.
- (`/challenge genshin theater`, `/challenge genshin abyss`) Mostrar el elemento del viajero en las tarjetas.
- (`/accounts`) Mostrar mensaje de error personalizado para el error de "demasiadas solicitudes".

### Corrección de Errores

- Corregido que los comandos no se tradujeran a otros idiomas.
- Corregido que los modales que expiraban no se cerraran correctamente.
- Corregida la lógica de reintentos y manejo de errores de la API.
- Corregido `ValueError` en algunos comandos.
- Corregido tiempo de espera de los modales demasiado corto.
- Manejo de `KeyError` en el endpoint de redirección del servidor web.
- (`/profile`) Manejo de `EnkaAPIError` al obtener datos de Enka Network API.
- (`/profile`) Manejo de errores de gateway timeout de Enka Network API.
- (`/profile`) Corregido `BadRequestError` al generar imágenes AI.
- (`/upload`) Corregido `BadRequestError` al subir imágenes.

### Registro de cambios

Consulta la [lista completa de cambios](https://github.com/seriaati/hoyo-buddy/compare/v1.15.2...v1.15.3) en GitHub.

## v1.15.2 y anteriores

Las notas de la versión anteriores se publicaron en el canal #updates de nuestro [servidor de Discord](https://link.seria.moe/hb-dc).
