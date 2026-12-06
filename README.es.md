# ZTE 5G Router para Home Assistant

[![Sponsor en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Invítame a un café](https://img.shields.io/badge/%E2%98%95%20Inv%C3%ADtame%20a%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

[![HACS Custom](https://img.shields.io/badge/HACS-Personalizado-orange.svg)](https://hacs.xyz/)

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.11%2B-blue.svg)](https://www.home-assistant.io/)
[![Última versión](https://img.shields.io/github/v/release/Ebenhoeh80/zte-G5TS)](https://github.com/Ebenhoeh80/zte-G5TS/releases/latest)
[![Licencia: MIT](https://img.shields.io/badge/Licencia-MIT-blue.svg)](./LICENSE)

Una integración personalizada para Home Assistant que permite monitorizar y controlar routers ZTE 4G y 5G compatibles a través de su API web local.

Este repositorio se deriva del
[proyecto original de rosenrot00](https://github.com/rosenrot00/ha-zte-ng-router).

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**

## Contenido

- [Características](#características)
- [Compatibilidad](#compatibilidad)
- [Requisitos y acceso a la red](#requisitos-y-acceso-a-la-red)
- [Instalación](#instalación)
- [Configuración](#configuración)
- [Seguridad y privacidad](#seguridad-y-privacidad)
- [Diagnóstico y pruebas](#diagnóstico-y-pruebas)
- [Solución de problemas](#solución-de-problemas)
- [Ejemplos de automatización](#ejemplos-de-automatización)
- [Soporte](#soporte)
- [Créditos y licencia](#créditos-y-licencia)
- [Apoya el proyecto](#apoya-el-proyecto)

## Características

- Estado de la WAN, direcciones, tiempo de actividad, mediciones de señal 4G/5G, celda servidora e información de banda.
- Velocidades de subida y bajada, contadores de tráfico, límites de datos y estadísticas del router.
- Seguimiento opcional de dispositivos conectados por Wi-Fi y por LAN cableada.
- Controles del router para datos móviles, radios Wi-Fi, LED y reinicio.
- Bloqueo opcional de celda 4G/5G.
- Bandeja de entrada de SMS y envío en firmware compatible, además de un evento `zte_5g_router_sms_received` por cada mensaje nuevo recibido.
- Información de hardware, temperatura, firmware y GNSS cuando está disponible, además de botones para comprobar e iniciar actualizaciones de firmware en los modelos compatibles.
- Coordinadores de sondeo rápido y lento independientes. Los valores predeterminados son 5 y 60 segundos; ambos intervalos se pueden cambiar en las opciones de la integración.

Algunos controles y datos dependen del modelo de router y del firmware. No dé por hecho que todas las funciones indicadas estén disponibles en todos los dispositivos.

## Compatibilidad

La integración está pensada para las familias de routers ZTE que exponen API web UBUS o GoForm compatibles. Los modelos que se han indicado como compatibles incluyen:

- G5TS, G5TC, G5C, G5 Max y G5 Ultra
- MC801A, MC888 y MC889
- G51F y MC7510

La compatibilidad puede variar según la revisión de hardware, las personalizaciones del proveedor y la versión del firmware. La lista de modelos no garantiza que todas las entidades o controles estén soportados. Es una integración de la comunidad, no está afiliada a ZTE ni cuenta con su respaldo.

## Requisitos y acceso a la red

- Home Assistant 2024.11 o posterior.
- Un router ZTE con una API web local compatible y una contraseña de administrador.
- Acceso de red desde el **host de Home Assistant o la VM de Home Assistant** hasta el router. Una prueba desde un PC independiente no demuestra que Home Assistant pueda alcanzarlo.

Use HTTPS siempre que sea posible. En un router con certificado autofirmado, compruebe su huella SHA-256 a partir de una fuente de confianza e independiente, y configúrela en la integración. Si HTTPS no está disponible, HTTP requiere una autorización explícita; en ese caso, las credenciales y el tráfico de sesión se envían sin cifrar.

Algunos firmwares de ZTE solo permiten una sesión activa de WebUI. El sondeo puede cerrar una sesión del navegador; si eso ocurre, use el control **Pausar sondeo (5 min)** de la integración antes de abrir la WebUI del router.

## Instalación

### HACS

1. En Home Assistant, abra **HACS → Integraciones**.
2. Abra el menú y elija **Repositorios personalizados**.
3. Añada `https://github.com/Ebenhoeh80/zte-G5TS` con la categoría **Integración**.
4. Busque **ZTE 5G Router (G5TS fork)**, descárguela y reinicie Home Assistant.

### Funcionamiento junto con la integración original

Este proyecto comparte su código de protocolo con
[rosenrot00/ha-zte-ng-router](https://github.com/rosenrot00/ha-zte-ng-router)
(dominio `zte_ng_router`, listado como **ZTE NG Router** en el catálogo predeterminado de HACS).
Ambas se pueden instalar en paralelo, por ejemplo para compararlas o para cambiar de una a otra:

- Usan dominios distintos (`zte_5g_router` y `zte_ng_router`), por lo que archivos, entradas de configuración, dispositivos, entidades, eventos y diagnósticos están separados. No se comparte ni se sobrescribe nada.
- Las entidades no se migran entre ambas. Cada integración crea las suyas; tras cambiar, apunte las automatizaciones y los paneles a las otras entidades (o renombre los ID de entidad en **Ajustes → Dispositivos y servicios → Entidades**).
- **Use solo una a la vez.** Ambas hablan con el mismo router, que quizá solo permita un número limitado de sesiones web simultáneas; si las dos están activas, pueden cerrarse sesión mutuamente (no verificado). Para cambiar, abra **Ajustes → Dispositivos y servicios**, elija la entrada de ZTE, use el menú de tres puntos y **Desactive** una entrada y después **Active** la otra.

### Instalación manual

1. Descargue `zte_5g_router.zip` desde la [última versión en GitHub](https://github.com/Ebenhoeh80/zte-G5TS/releases/latest).
2. Extraiga su contenido en `<config>/custom_components/zte_5g_router/`. Ese directorio debe contener directamente `manifest.json` y los archivos Python de la integración.
3. Reinicie Home Assistant.

### Eliminar la integración

1. Vaya a **Ajustes → Dispositivos y servicios** y abra la entrada de ZTE 5G Router.
2. Elija **Eliminar** y confírmelo. Esto elimina la entrada, sus entidades y el dispositivo de Home Assistant; no se envía ningún dato al router.
3. Borre `<config>/custom_components/zte_5g_router/` y reinicie Home Assistant. El directorio no se elimina automáticamente.
4. Las entidades que haya desactivado o renombrado conservan sus personalizaciones en el registro de entidades. Elimínelas también allí si no piensa volver a instalar la integración.

## Configuración

1. Vaya a **Ajustes → Dispositivos y servicios → Añadir integración**.
2. Busque **ZTE 5G Router** y siga el formulario de configuración.
3. Introduzca la URL del router, la contraseña de administrador y las preferencias de sondeo.

Use el origen HTTPS del router, por ejemplo `https://<ROUTER-IP>`. Para un certificado autofirmado, introduzca su huella SHA-256 verificada (64 caracteres hexadecimales; se aceptan los dos puntos). Deje la huella vacía para usar la validación normal de la autoridad de certificación. No desactive la verificación TLS como solución alternativa.

Active **Permitir HTTP inseguro** solo cuando no se pueda usar HTTPS. Las credenciales y los datos de sesión quedarían expuestos a otros sistemas capaces de observar la red.

Los intervalos de sondeo predeterminados son 60 segundos (lento) y 5 segundos (rápido). El seguimiento de clientes de red es opcional y está desactivado por defecto.

La configuración comprueba la conexión: la integración inicia sesión en el router antes de crear la entrada, de modo que una contraseña incorrecta o un router inaccesible se notifica en el propio formulario y no solo después de la configuración. Si el router rechaza más tarde la contraseña guardada, Home Assistant pide volver a introducirla (reautenticación). Los cambios en las opciones se aplican de inmediato, sin recargar manualmente.

La entrada se identifica por la MAC WLAN propia del router, no por su dirección. Si el router recibe una IP nueva, use **Reconfigurar** en la entrada de la integración para actualizar la dirección o la contraseña sin perder los ID de entidad, las áreas ni las estadísticas a largo plazo. Reconfigurar rechaza una dirección que pertenezca a otro router; en ese caso, añada una nueva entrada de integración. Las entradas existentes identificadas por URL se migran automáticamente en la siguiente configuración.

## Seguridad y privacidad

- La integración se comunica localmente con el router; no requiere una cuenta en la nube.
- Home Assistant guarda la contraseña del router en la entrada de configuración.
- Prefiera HTTPS con un certificado verificado o una huella. HTTP y la verificación de certificados desactivada debilitan la seguridad de las credenciales y de la sesión.
- Los números de remitente y el texto de los mensajes no forman parte, a propósito, del estado ni de los atributos de ninguna entidad (el recorder los almacena y cualquier usuario puede leerlos). El sensor `Último SMS recibido` solo muestra la marca de tiempo del mensaje más reciente. Use en su lugar el evento `zte_5g_router_sms_received` (datos: `entry_id`, `name`, `id`, `number`, `date`, `text`) como disparador de automatización; los mensajes que ya estén en la bandeja al arrancar no se reproducen.
- No publique contraseñas, tokens de acceso, cookies, identificadores de sesión ni diagnósticos sin anonimizar.
- Los controles de actualización de firmware y de reinicio del router pueden cambiar el estado del dispositivo. Úselos solo cuando lo desee.

## Diagnóstico y pruebas

El repositorio incluye herramientas opcionales en [`tools/`](./tools/) para comprobar la conectividad, inspeccionar la disponibilidad de la API y probar el inicio de sesión. Están pensadas para desarrollo y solución de problemas, y no son necesarias para una instalación normal. Use un entorno de Python con `aiohttp` instalado y proporcione `ZTEPWD` mediante el entorno del proceso; nunca incluya la contraseña en un argumento de línea de comandos, en un archivo de código fuente ni en un informe. Para HTTPS autofirmado, proporcione `ZTE_TLS_FINGERPRINT` solo después de verificar la huella por un medio independiente.

La suite de pruebas contra un router real debe activarse de forma explícita:

```powershell
$env:RUN_REAL_ROUTER_TESTS = "1"
python -m unittest discover -s tests\integration -v
```

La prueba de la API de Home Assistant en `tools/ha_e2e.py` requiere `HA_URL` y `HA_TOKEN`; para crear una entrada también se necesita `ZTEPWD`. Use HTTPS para la API de Home Assistant siempre que sea posible. El script no reinicia Home Assistant a menos que se indiquen `--restart` y `HA_ALLOW_RESTART=1` a la vez.

## Ejemplos de automatización

Nuevo SMS recibido: notificación sin copiar el mensaje al recorder ni a una notificación (el propio evento incluye `entry_id`, `name`, `id`, `number`, `date` y `text`):

```yaml
alias: Router ZTE - nuevo SMS
triggers:
  - trigger: event
    event_type: zte_5g_router_sms_received
actions:
  - action: persistent_notification.create
    data:
      title: Nuevo SMS en el router ZTE
      message: Consulte la WebUI del router para leer el mensaje.
mode: single
```

Para automatizaciones basadas en sensores, busque el ID de entidad en **Ajustes → Dispositivos y servicios → Entidades**; los ID de los sensores contienen el nombre que eligió durante la configuración, así que cambian entre instalaciones. Evite usar mediciones del sondeo rápido (rendimiento, CPU/RAM) para estadísticas a largo plazo: están pensadas para la visualización en tiempo real.

## Solución de problemas

### Tiempo de espera agotado en `web_login_info`

1. Compruebe la URL del router y el esquema.
2. Pruebe el acceso al router desde el **host de Home Assistant o la VM de Home Assistant**, no solo desde una estación de trabajo o un hipervisor. Compruebe el puerto correspondiente: HTTP usa el 80 por defecto y HTTPS el 443.
3. Verifique el enrutamiento, las VLAN y las reglas del cortafuegos en ambos sentidos entre Home Assistant y el router.
4. En HTTPS, compruebe la validación del certificado y configure una huella verificada si el certificado es autofirmado.
5. Si el endpoint responde pero el inicio de sesión sigue fallando, recopile el error de la integración y el modelo y la versión de firmware del router. No incluya credenciales, cookies, tokens ni identificadores de sesión.

### Home Assistant no encuentra la integración

Confirme que los archivos están en `<config>/custom_components/zte_5g_router/` y que ese directorio contiene `manifest.json`. Reinicie Home Assistant después de instalar o actualizar.

## Soporte

Antes de [abrir un issue](https://github.com/Ebenhoeh80/zte-G5TS/issues), incluya si es posible:

- Modelo del router y versión de firmware.
- Versión de Home Assistant y tipo de instalación.
- Versión de la integración y descripción de la función afectada.
- Registros relevantes ya anonimizados e indicación de si el router es accesible desde el host de HA.

Nunca adjunte contraseñas, tokens, cookies, identificadores de sesión ni respuestas del router sin anonimizar.

## Créditos y licencia

Este proyecto se distribuye bajo la [licencia MIT](./LICENSE). El aviso original de copyright y licencia de rosenrot00 se conserva en `LICENSE`, junto con el copyright de las modificaciones (© 2026 Daniel Ebenhöh). La licencia MIT exige conservar ese aviso y la nota de permiso al redistribuir copias o partes sustanciales del software.

---

<a id="apoya-el-proyecto"></a>

## ❤️ Apoya el proyecto

<div align="center">

**Desarrollo y mantengo esta integración en mi tiempo libre y asumo los costes de funcionamiento de mi propio bolsillo.**

Si te ahorra tiempo o problemas, una pequeña propina voluntaria mantiene vivo el proyecto y motiva nuevas funciones.
Cada aportación, por pequeña que sea, se agradece enormemente. ¡Gracias! 🙏

El patrocinio es voluntario y no compra soporte, funciones ni tiempos de respuesta.

</div>

[![Sponsor en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
