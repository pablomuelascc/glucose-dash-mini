<p align="center"><img src="docs/img/icon.png" width="110" alt="Glucose Dash Mini"></p>

<h1 align="center">Glucose Dash Mini</h1>

<p align="center"><b>Solo tu glucosa, en tus pantallas de siempre.</b> Una app para Hammerhead Karoo con un único campo: la glucosa y su gráfica.<br>
<i>Just your glucose, on the screens you already use. A Hammerhead Karoo app with one data field: your glucose and its chart.</i></p>

<p align="center">
<a href="https://github.com/pablomuelascc/glucose-dash-mini/releases/latest/download/app-release.apk"><b>⬇ Descargar para Karoo / Download for Karoo</b></a> ·
<a href="#versiones">Versiones</a> ·
<a href="#garmin">¿Garmin Edge?</a> ·
<a href="#english">English</a>
</p>

<p align="center">
<img src="docs/img/karoo_mini.jpg" width="62%" alt="El campo Glucosa a pantalla entera: en rango y baja con el tema claro">
<img src="docs/img/karoo_mini_huecos.jpg" width="31%" alt="El campo Glucosa en un hueco de media página y en una fila">
</p>
<p align="center"><sub>Con datos de ejemplo. Izquierda: a página entera (en rango; baja con el tema claro). Derecha: en media página y en una fila.</sub></p>

> **No es un producto sanitario.** Enseña datos de tu propia cuenta del sensor solo como información.
> No tomes decisiones de tratamiento con ella; confírmalo siempre con tu sensor, glucómetro o la app oficial.

## ¿Para quién es?

Para quien quiere **ver la glucosa en su Karoo y nada más**. Instalas la app, eliges de dónde sale tu glucosa y pones el campo **Glucosa** en tu perfil,
junto a tu velocidad, altitud, potencia o lo que ya uses. No cambia nada más.

Si quieres más (potencia, pulso y velocidad a todo color, botones de comida, paneles, la app del móvil), mira
[Glucose Dash](https://github.com/pablomuelascc/glucose-dash). Se pueden tener las dos instaladas a la vez.

## Qué hace

Un solo campo, **Glucosa**, que se adapta al hueco donde lo pongas:

- **En un hueco pequeño:** la glucosa en grande con su color, la flecha de tendencia y hace cuánto llegó la lectura.
- **En un hueco grande o a pantalla entera:** además, cuánto ha cambiado en 5 y en 15 minutos y la gráfica de las últimas 3 horas con tus límites.
- **Colores de siempre:** en rango verde, alta morada, muy alta de un morado más fuerte, baja naranja y muy baja roja.
- **Avisos en ruta** (se pueden apagar): pitido y aviso si estás baja o alta, si lo vas a estar en unos 20 minutos o si dejan de llegar lecturas 10 minutos.
- **La glucosa se guarda en la salida** (archivo FIT), para verla después en intervals.icu u otras webs que lean campos extra.
- mg/dL o mmol/L y tus propios límites. En español o inglés según el idioma del Karoo.

## De dónde saca la glucosa

| Fuente | Qué necesitas |
|---|---|
| **Nightscout / Gluroo** | La dirección de tu web (https://…) y el API secret o un token de lectura. |
| **LibreLinkUp** | El correo y la contraseña de tu cuenta de la app LibreLinkUp (la de seguidores), que siga al sensor. |
| **Dexcom Share** | Usuario y contraseña del dueño del sensor, con Compartir activado, y la región. |
| **xDrip+ / Juggluco** (móvil Android) | El Karoo conectado al punto de acceso del móvil. En xDrip+ activa *xDrip Web Service*; en Juggluco, *Servidor web*. |

El Karoo necesita internet (su SIM, WiFi o el móvil por la app Hammerhead Companion), salvo con xDrip+ / Juggluco.
LibreLinkUp y Dexcom Share son accesos no oficiales y solo de lectura.

> **En iPhone:** escribe el correo y la contraseña a mano. El autorrellenado a veces pone una contraseña guardada que no es la buena.

## Instalar

1. En el móvil, abre este enlace: **https://github.com/pablomuelascc/glucose-dash-mini/releases/latest/download/app-release.apk**
   y compártelo con la app **Hammerhead Companion** (o instálalo por USB con `adb install`). El Karoo lo instala solo.
2. En el Karoo, abre **Glucose Dash Mini**, elige tu fuente y rellena sus datos. Abajo verás «Última lectura…» cuando funcione.
3. En el Karoo: Perfiles → tu perfil → una página → toca un hueco → **Glucose Dash Mini** → **Glucosa**. Para ver la gráfica, dale un hueco grande o una página entera.
4. Sal a rodar. Las versiones nuevas te llegarán al Karoo como cualquier otra app.

## Privacidad

Sin cuentas ni servidores propios. Tus datos de acceso se guardan solo en tu Karoo y solo se envían a la fuente que elijas.

## Algo falla

Cuéntamelo por Instagram ([@pablomuelascc](https://www.instagram.com/pablomuelascc/)) o abre un [issue](https://github.com/pablomuelascc/glucose-dash-mini/issues), diciendo tu Karoo, tu fuente y qué ves.

<a name="versiones"></a>
## Versiones

| Versión | Fecha | Qué cambia |
|---|---|---|
| **1.0.6** | 26/12/2026 | La glucosa **alta sale en morado** y la muy alta en un morado más fuerte. Antes, la «muy alta» y la «baja» eran del mismo naranja. |
| **1.0.5** | 22/12/2026 | Botón **«Probar la conexión»** en los ajustes de glucosa: pide una lectura en ese momento y te dice si llega o, en palabras sencillas, qué falla. **LibreLinkUp** se adapta solo cuando Abbott pide una versión más nueva de su app. |
| **1.0.4** | 20/12/2026 | **LibreLinkUp arreglado.** Abbott empezó a rechazar las versiones antiguas de su app y la Mini enseñaba «LibreLinkUp: cierra sesión en su app y vuelve a entrar» aunque el correo y la contraseña estuvieran bien. Ahora entra como una versión actual de LibreLinkUp. |
| **1.0.3** | 14/12/2026 | Primera versión para Karoo: el campo **Glucosa** (número, flecha, cambio en 5 y 15 min y las últimas 3 horas), avisos de baja y alta en ruta, la glucosa guardada en el FIT y las cuatro fuentes. Se instala junto a la Glucose Dash completa. |

Las versiones anteriores a la 1.0.3 eran solo de la Mini para Garmin (abajo).

---

<a name="garmin"></a>
## ¿Tienes un Garmin Edge?

También hay **Glucose Dash Mini para Garmin Edge**, el mismo campo de glucosa en la [tienda Connect IQ](https://apps.garmin.com/apps/d549b62f-331e-4ca0-9734-3b75e14b643b).
Funciona en los Edge 520 Plus, 820, Explore, 530, 830, 1030 / Plus / Bontrager, 540, 550, 840, 850, 1040, 1050, 1060, Explore 2, Explore 3 / 3 Plus y MTB
(en los antiguos, hasta el 1030, la glucosa se actualiza cada 5 minutos). Va por la versión **1.1.0**.

<p align="center">
<img src="docs/img/mini_pantalla_2.jpg" width="31%" alt="Garmin: en un hueco grande">
<img src="docs/img/mini_pantalla_3.jpg" width="31%" alt="Garmin: en un hueco pequeño">
<img src="docs/img/mini_pantalla_1.jpg" width="31%" alt="Garmin: a pantalla entera">
</p>

Instalar en Garmin: instálala desde Connect IQ, ponle tu fuente en Garmin Connect → tu Edge → Connect IQ → Glucose Dash Mini → Ajustes,
y añade el campo en una pantalla de datos → Connect IQ → Glucose Dash Mini.

Versiones de la Mini para Garmin:

- **1.1.0** (24/12): arreglado que la salida llegara a la app del móvil con 0 km y 0 m de desnivel. Avisos con pitido de glucosa baja, muy baja y bajando (se quitan en los ajustes), también a pantalla completa si los activas en el Edge (Alertas del perfil de actividad; no existen en los 520 Plus, 820 y Explore). La glucosa alta sale en morado y la pantalla dice BAJA o ALTA con palabras. Si la última lectura es vieja, dice de cuándo es.
- **1.0.11** (23/12): LibreLinkUp en los Edge antiguos: el servicio que pide la glucosa ocupa menos memoria y caben cuentas con más datos. Funciona en un Edge 530 real.
- **1.0.8 a 1.0.10** (22 y 23/12): avisos de LibreLinkUp que dicen la causa de verdad y los primeros arreglos de memoria.
- **1.0.7** (22/12): en los Edge con Connect IQ 5 o más, la salida ya no se queda atascada de camino a la app del móvil si Garmin Connect no contesta, y lo que estaba esperando se envía al empezar cada actividad.
- **1.0.6** (19/12): LibreLinkUp arreglado (el mismo cambio que la 1.0.4 del Karoo).
- **1.0.5** (18/12): en los Edge con Connect IQ 5 o más, la salida va también a la app del móvil.
- **1.0.4** (17/12): mensajes claros cuando falla LibreLinkUp, Dexcom o Garmin Connect, y menos reintentos con una contraseña rechazada.
- **1.0.3** (13/12): el correo de LibreLinkUp acepta «+» y ya no da «Valor no válido» con el campo vacío.
- **1.0.2** (10/12): llega a los Edge antiguos (520 Plus, 820, Explore, 530, 830, 1030), con la glucosa cada 5 minutos.
- **1.0.1** (10/12): fondo automático, negro o blanco, y errores más claros. Deja fuera los Edge antiguos, que desde un campo no podían pedir la glucosa (vuelven en la 1.0.2).
- **1.0.0** (08/12): primera versión.

---

<a name="english"></a>
## English

**Just your glucose, on the screens you already use.** A Hammerhead Karoo app with one data field, **Glucose**, for riders who want their glucose on the Karoo
and nothing else. Put it on your profile next to speed, altitude, power or whatever you already use. Want more (food buttons, panels, the phone app)?
See [Glucose Dash](https://github.com/pablomuelascc/glucose-dash); both can be installed at the same time.

- **Small slot:** big glucose in its colour, trend arrow and how old the reading is.
- **Big slot or full page:** also the change over 5 and 15 minutes and a chart of the last 3 hours with your limits.
- **Ride alerts** (can be switched off): beep and pop-up when low or high, when it will be in about 20 minutes, or when readings stop for 10 minutes.
- **Saved in the ride** (FIT file). mg/dL or mmol/L, your own limits, Spanish or English following the Karoo.

**Sources:** Nightscout / Gluroo (URL and API secret or read token), LibreLinkUp (your LibreLinkUp app account, following the sensor),
Dexcom Share (sensor owner, Share on, region), or xDrip+ / Juggluco on an Android phone through its hotspot. LibreLinkUp and Dexcom Share are unofficial, read-only access.

**Install:**
1. On your phone open **https://github.com/pablomuelascc/glucose-dash-mini/releases/latest/download/app-release.apk** and share it to the **Hammerhead Companion** app (or `adb install`).
2. On the Karoo open **Glucose Dash Mini**, pick your source and fill it in; "Last reading…" shows when it works.
3. Profiles → your profile → a page → tap a slot → **Glucose Dash Mini** → **Glucose**. Give it a big slot or a whole page for the chart.
4. Ride. New versions reach your Karoo like any other app.

**Versions (Karoo):** **1.0.6** (26 Dec 2026): high glucose is purple and very high a stronger purple; before, very high and low had the same orange. **1.0.5** (22 Dec 2026): "Test connection" button in the glucose settings, and LibreLinkUp adapts by itself when Abbott asks for a newer version. **1.0.4** (20 Dec 2026): LibreLinkUp fixed, Abbott now rejects older app versions and the Mini showed "log out of LibreLinkUp and log in again" even with the right password. **1.0.3** (14 Dec 2026): first Karoo version.

**Garmin Edge?** The same glucose field is in the [Connect IQ store](https://apps.garmin.com/apps/d549b62f-331e-4ca0-9734-3b75e14b643b) as Glucose Dash Mini (version 1.1.0, 19 Edge models). New in 1.1.0 (24 Dec 2026): rides no longer reach the phone app with 0 km and 0 m of climbing; beeps for low, very low and falling glucose (you can turn them off), also over the full screen if you add the Connect IQ alert on the Edge (not on the 520 Plus, 820 and Explore); high glucose in purple, LOW or HIGH in words, and the age of an old reading. 1.0.11 (23 Dec 2026): LibreLinkUp accounts with more data fit in the older Edge units. 1.0.7 (22 Dec 2026): on Edge computers with Connect IQ 5 or later, rides no longer get stuck on their way to the phone app when Garmin Connect does not answer.

**Privacy:** no accounts or servers of ours. Your login details stay on your Karoo and only go to the source you pick.

**Not a medical device.** Do not use it for treatment decisions; always check your sensor, meter or official app.

Built on [Pangu Dash](https://github.com/mschache/pangu-dash) (Apache 2.0). Made by Pablo Muelas ([@pablomuelascc](https://www.instagram.com/pablomuelascc/)), cycling with type 1 diabetes · [pablomuelas.cc](https://pablomuelas.cc)
