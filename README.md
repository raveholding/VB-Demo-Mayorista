# Mayorista Demo · Sistema VB

Demo de evaluación de **Vincular Business** para **mayoristas que venden sólo a comercios**, con datos de ejemplo. Cada venta es mayorista (precio por unidad y por presentación: display, fardo, pallet) y necesita un cliente con CUIT; no hay canal minorista ni consumidor final. Se compila desde el repositorio AlmacenRAVE (`fuente/build.py kini` con `DEMO_ID=vb-demo-mayorista`).

Abrir: https://raveholding.github.io/VB-Demo-Mayorista/#acceso · usuario ADMIN, PIN 1234.

## V27.46 · cobros, legales de la web y venta fraccionada (30/11/2026)
- **Vender fraccionado:** en Vender, cada renglón tiene «✂️ Fraccionar»: ¼, ½, ¾, otra fracción, por importe ($) o unidades sueltas del envase (cigarrillos, huevos, caramelos); el precio y el stock se descuentan en proporción.
- **Aviso de transferencias:** cuando una venta o cobro entra por transferencia o QR, el sistema confirma **por voz** y con **notificación** que la plata ya impactó (botón «💸 Cobros» con el historial, voz y notificaciones activables y «Simular transferencia»). En la demo la acreditación es simulada; en el sistema del cliente se conecta con su cuenta de Mercado Pago u otra billetera.
- **Pie de la web:** razón social, CUIT, condición frente al IVA, domicilio y contacto, con el **QR de Data Fiscal (F. 960/D de ARCA)** y el **botón de arrepentimiento** (Res. 424/2020): sin registrarse, entrega un código de identificación al instante y el pedido aparece en «💸 Cobros → Arrepentimientos». Los datos fiscales son de ejemplo.
- Módulo común en `tools/vb_comercio.js` con la configuración `tools/vb_comercio_cfg.js`; se aplica con `python3 tools/vb_comercio.py index.html` (incluido en el armado).
