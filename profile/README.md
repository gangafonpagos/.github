<h1 align="center">Gangafon</h1>

<p align="center">
  <strong>Validación de pagos para Venezuela.</strong><br>
  Cobra con QR o con nuestra API, y cada pago queda confirmado al instante: sin capturas y sin revisar el banco a mano.
</p>

<p align="center">
  <a href="https://gangafon.com">gangafon.com</a> ·
  <a href="https://www.instagram.com/gangafonpagos/">@gangafonpagos</a> ·
  <a href="mailto:soporte@gangafon.com">soporte@gangafon.com</a>
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black">
  <img alt="Google Cloud" src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white">
  <img alt="Telegram" src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white">
</p>

---

## El problema

En Venezuela cobrar es fácil; saber si de verdad te pagaron, no. El cliente enseña una captura del
Pago Móvil, el cajero abre el banco en su teléfono para buscarlo, el aviso del Zelle llega a un correo
que nadie está mirando y, en la hora de más clientes, una captura editada pasa como buena. Cada método
tiene su app y su forma de confirmar, y al final del día alguien cuadra todo a mano.

No es descuido del comercio: es que no tiene una herramienta que lo haga por él.

## Lo que hacemos

Gangafon reúne todos los métodos de pago en una sola caja. El comercio cobra con un QR fijo en el
mostrador, con un enlace o desde su tienda en línea con nuestra API. El cliente paga sin salir de la
página, y el pago se confirma con la fuente (el banco, Binance o el aviso firmado del banco en Zelle),
nunca con una captura. El comercio lo ve en su caja en vivo y le llega el aviso a su Telegram.

Gangafon no se queda con el dinero del comercio: en bolívares y en Zelle le llega directo a su cuenta,
y en Binance se le reenvía apenas se confirma.

## La plataforma

Todo lo que aparece aquí ya está construido; estamos en las pruebas finales antes de abrir.

| Grupo | Qué hace |
| --- | --- |
| **Cobrar** | **Página de pago** con un QR fijo e imprimible para el mostrador · **Pago Móvil, Débito Inmediato, USDT a bolívares, Zelle y Binance Pay** · El cliente escribe el monto en **bolívares, dólares o euros**, con la tasa oficial del día · **API y SDK** para tiendas en línea, con un **modo de prueba** completo |
| **Verificar** | Cada pago se **confirma con la fuente**, nunca con una captura · En **Zelle**, leemos el aviso del banco, comprobamos su firma y lo juntamos con su pago · **Caja en vivo** con sonido: el cajero sabe en segundos si el cliente se puede ir |
| **Avisar** | **Telegram** con cada pago recibido o rechazado y un **resumen del día** · **Webhooks firmados** para el sistema del comercio · **Factura mensual** de comisiones, con su PDF |
| **Organizar** | **Equipo** con roles (dueño, administrador, contador, cajero) y permisos por persona · Cada persona ve solo los pagos que le tocan · **Varios comercios** en una misma cuenta · Historial con búsqueda y filtros |
| **Proteger** | **Verificación en dos pasos** para todos, también con Face ID o huella · Datos sensibles **cifrados** · **Registro** de cada acción del equipo · El navegador del cliente **nunca** ve una clave secreta |

## Cómo trabajamos

1. **Nunca una captura.** Un pago está verificado cuando lo confirma quien movió el dinero, no cuando
   alguien enseña una imagen.
2. **El dinero es del comercio.** Le llega directo o se le reenvía al confirmarse; nunca lo retenemos.
3. **Una comisión clara.** Una tarifa por pago, con el IVA incluido, y una sola factura al mes.
4. **Hecho para el mostrador.** Pensado para el cajero con fila y para el teléfono: lo importante se
   entiende de un vistazo.
5. **Lo mínimo del cliente.** Del cliente se muestra solo lo necesario para reconocer el pago, como los
   últimos cuatro números de su teléfono o de su cédula.
6. **Las cuentas cuadran.** Cada movimiento queda en un libro contable que solo agrega filas, y cada
   cifra se puede rastrear hasta su pago.

## Para desarrolladores

Una API REST con su especificación OpenAPI, webhooks firmados al estilo de Stripe y SDK para Node,
React y Python. Un cobro se crea con un solo `curl`, sin instalar nada. La documentación y los SDK se
publican con el lanzamiento.

## Nuestros repositorios

El desarrollo ocurre en repositorios privados: manejamos el dinero y los datos de los comercios y de
sus clientes. Este perfil es el punto público de contacto.

¿Tienes un comercio, una tienda en línea o te interesa lo que hacemos?
Visita **[gangafon.com](https://gangafon.com)**, escríbenos a
**[soporte@gangafon.com](mailto:soporte@gangafon.com)** o síguenos en
**[Instagram](https://www.instagram.com/gangafonpagos/)**.

---

<p align="center"><sub>Gangafon · Validación de pagos para Venezuela</sub></p>
