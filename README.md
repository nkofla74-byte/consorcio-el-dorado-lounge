# consorcio-el-dorado-lounge
Controla cada gramo, de la bodega al plato. Plataforma multiempresa para alimentos y bebidas: inventario con trazabilidad total, recetas con costo real, pedidos internos con aprobación y doble confirmación, control de mermas y costo por pasajero. Funciona sin conexión y se integra con World Office, PLM y # Lounge Ops

### Controla cada gramo, de la bodega al plato.

En una operación de alimentos que no para, los faltantes se esconden en lo que nadie anota: el pedido que se
hizo por WhatsApp, la caja que llegó incompleta, la preparación que se botó sin registro, la factura que alguien
digitó a mano. **Lounge Ops convierte cada movimiento en un dato** y te dice, por sala y por pasajero, cuánto
cuesta realmente tu operación y dónde se está perdiendo.

---

## Lo que resuelve

| Antes | Con Lounge Ops |
|---|---|
| Pedidos verbales, en papel o por WhatsApp | Pedidos desde la tablet, aprobados por el chef desde su celular en un toque |
| "Yo lo entregué" / "Yo no lo recibí" | Doble confirmación: quién entregó, quién recibió, qué faltó y a qué hora |
| Facturas digitadas a mano en contabilidad | La factura entra por XML o foto y el sistema la lee, traduce y registra |
| Cada proveedor con un código distinto | Un código universal por producto; cada código de proveedor se asocia una sola vez |
| Inventario que nadie sabe cómo cambió | Kardex por ubicación, con cada movimiento firmado e inmutable |
| Mermas invisibles | Merma esperada, registrada y no explicada, separadas y con aprobación |
| Costo por pasajero estimado | Costo real por pax, por sala y por franja, con alerta al pasar la meta |

## Funcionalidades

**Inventario con trazabilidad total**
- Bodega central, subbodegas, estaciones de producción y puntos de servicio, cada uno con su kardex.
- El inventario solo cambia con movimientos: nadie puede editar un saldo para tapar un faltante.
- Conteos físicos ciegos con ajuste aprobado.

**Pedidos internos sin fricción**
- Flujo completo: pedido de sala → aprobación del chef → asignación en bodega → alistamiento en canastilla
  del color del día → entregado → recibido.
- Pedidos de barra de snacks enviados directo a la estación correcta según el producto.
- Alertas en tiempo real con sonido en la tablet de cada estación.

**Recetas con costo real**
- Recetas versionadas y de varios niveles (sub-recetas como pesto o hogao).
- Rendimiento por insumo: el sistema sabe cuánto sacar de bodega para obtener el peso neto.
- Calculadora por pax y pedidos automáticos a panadería.
- Producción con lote, vencimiento, etiqueta y puntos de control de temperatura.

**Costo y control**
- Costo por sala, por plato y por pasajero.
- Servicio por pedido (cada plato descuenta su receta) y servicio libre (buffet: costo real por pax).
- Módulo de calidad sanitaria alineado con la Resolución 2674 de 2013.

**Hecho para la operación real**
- Botones grandes, tarea principal en uno o dos toques, pensado para tablets compartidas en cocina.
- Funciona sin conexión: si se cae el Wi-Fi, la operación sigue y se sincroniza sola, sin duplicados.
- Turnos por estación con relevo automático: el chef sabe siempre quién está en cada puesto.

## Integraciones

| Sistema | Qué aporta |
|---|---|
| **World Office** | Recibe facturas de compra, traslados, salidas por centro de costo y ajustes (API o plantillas de importación) |
| **PLM** | Conteo de pasajeros por sala y franja para el costo por pax |
| **KDS con QR** | Platos pedidos y servidos que descuentan inventario por receta |
| **Factura electrónica (DIAN, UBL 2.1)** | Ingreso de mercancía sin digitar |

Arquitectura de conectores: cada integración se puede cambiar o agregar sin tocar las reglas del negocio.

## Seguridad y confiabilidad

- Multiempresa con aislamiento garantizado por la base de datos (Row Level Security).
- Diseñado bajo OWASP ASVS nivel 2: contraseñas con argon2id, doble factor en roles críticos, bitácora inmutable.
- Cero datos personales de pasajeros. Datos de trabajadores mínimos y con autorización (Ley 1581 de 2012).
- Respaldos con recuperación a un punto en el tiempo y pruebas de restauración.

## Tecnología

TypeScript · Node.js · Fastify · PostgreSQL · React · PWA · Vitest · Playwright · Docker

## Estado

En desarrollo. Cliente piloto: operación de salas VIP en aeropuerto. Hoja de ruta en `docs/plan/roadmap.md`.

---

Desarrollado por **jrx.dev** — Soluciones Integrales en Software.KDS.

