Practicando en casa hice un muy pequeño ejemplo con matomo, ni cree una cuenta ni nada, por lo que habían cosas que me sonaban.
El backend es este: https://github.com/GuillermoAliaga/EA_Minimo2_Backend.git lo pongo en el .md porque no he cambiado nada.
La card esta en este mismo repo, cuando lo implemente al repo del proyecto añadiré la misma card.

IA: Gemini

Prompt: para crear el servicio matomo tengo que hacer las funciones sendtomatomo para eviarlo, trackPageView y trackevent para trackear el evento que quiera, me podrías ayudar con las funciones? (ya sabía que funciones tenía que hacer por el ejemplo que hice)
Solución: me ha ayudado a hacer y entender las funciones

Prompt: Como podría añadir un track a la creación de actividades, supongo que poniendo un trackevent pero ns dnd ponerlo
Solución: He llegado a la conclusión de que hay q ponerlo en await activityService.create ya que se crea ahí y de paso también lo he puesto al actualizar una actividad.

Prompt (pregunta): es normal que al iniciar sesión cuente como 4 acciones?
Solución (respuesta): Sí, se pude deber a varios factores pero el más probable viene dado por el StrictMode ya que en producción ejecuta los useEfect dos veces para detectar errores. Y mi useMatomoPageViews lo utiliza.

Prompt: matomo.service.ts:30 GET https://huddle-guillermo.matomo.cloud/matomo.php?idsite=1&rec=1&apiv=1&url=http%3A%2F%2Flocalhost%3A5173%2Flogin&action_name=Huddle&rand=1797958737498 net::ERR_FAILED 200 (OK) si llega porque sale el 200 OK y se puede ver en matomo pero no entiendo porque hay problema de cors. Este error ha surgido porque quería que los visitantes no fuesen anónimos y saber cuantos visitantes únicos he recibido.
Access to fetch at 'https://huddle-guillermo.matomo.cloud/matomo.php?idsite=1&rec=1&apiv=1&url=http%3A%2F%2Flocalhost%3A5173%2Flogin&action_name=Huddle&rand=1797958737498' from origin 'http://localhost:5173' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. Este error ha surgido porque quería que los visitantes no fuesen anónimos y saber cuantos visitantes únicos he recibido.

Solución: Tenía que añadir mode: no-cors en el fetch

Prompt: he visto que se pueden trackear búsquedas internas supongo q tengo que añadir en matomo.service una función por ejemplo tracksitesearch no? y en activitylist un useeffect?

Solución: me ha ayudado a hacerlo 

Prompt: he hecho todo y diría que esssta bien pero no aparece en búsquedas internas.
Soución: no aparecen pero en registro de visitas sí. El apartado búsquedas internas tarda en actualizarse.