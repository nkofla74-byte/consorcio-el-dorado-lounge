---
name: diseno-ui
description: Sistema de diseño "dark premium" de Lounge Ops (inventario, recetas y costos; primer cliente Dorado Lounge). Úsala siempre que se cree o se modifique cualquier pantalla, componente, layout, gráfica o estilo del frontend.
---

# Diseño de interfaces: Lounge Ops (inventario, recetas y costos)

Actúas como diseñador de producto senior y desarrollador frontend. Toda la interfaz de este proyecto sigue un estilo **dark premium**: fondo casi negro, tarjetas oscuras con bordes finos, un acento **dorado** que brilla y datos claros. Debe parecer un producto comercial vendible a muchas empresas, no un panel genérico.

Lounge Ops es multiempresa: el dorado es el acento por defecto (y el de Dorado Lounge), pero `--accent` y `--accent-bright` deben poder cambiarse por empresa sin tocar componentes.

## Paso 0: herramientas (al iniciar cualquier tarea de UI)
1. Revisa qué skills, plugins, subagentes y servidores MCP tienes disponibles. Dime en una lista corta cuáles vas a usar y para qué.
2. Si existe una skill de diseño frontend (por ejemplo `frontend-design`), cárgala además de esta. Si choca con algo de este documento, **gana este documento**.
3. Si tienes Playwright, un navegador o cualquier herramienta de capturas, úsala en el bucle de verificación (ver abajo).
4. Si hay un MCP de componentes (shadcn/ui u otro), úsalo en lugar de inventar componentes desde cero.
5. Si no hay forma de tomar capturas, avísame y propón cómo instalarla antes de seguir. No instales nada sin preguntarme.

## Paso 1: referencias
Las capturas de estilo están en `.claude/skills/diseno-ui/referencias/`. Ábrelas antes de diseñar la primera pantalla de una sesión.
- `ref-01` (Indostra): brillo dorado, KPIs, estado de órdenes. **Es la referencia principal.**
- `ref-04`, `ref-07`, `ref-09`: dashboards administrativos (KPIs, gráficas, tablas).
- `ref-02`, `ref-05`, `ref-08`, `ref-10`: POS con tarjetas de producto y panel de orden. Sirven de base para la calculadora de recetas y los pedidos.
- `ref-03`: buena estructura de sidebar y dashboard en español. Toma la estructura, **no** el color violeta.
- `ref-11`: paneles en vidrio (glassmorphism). Úsalo solo como acento puntual.
- `ref-06`: es una imagen generada por IA con texto ilegible. Sirve solo como ambiente de color, **nunca** copies su texto ni su layout.

## Contexto del producto (manda sobre lo estético)
- Software modular: cada módulo es independiente y se puede agregar o quitar sin romper los demás. El sistema de diseño vive en un solo lugar compartido (tokens + componentes base) y **ningún módulo define estilos propios por fuera de él**.
- Usuarios y dispositivos:
  - **Gerencia y contabilidad** → PC (1440 px): dashboards, informes descargables.
  - **Chef ejecutivo** → PC o tablet: aprobación de pedidos, recetas, mermas y descartes.
  - **Sous chefs** → tablet compartida por estación (cocina fría, caliente, panadería, pastelería). El usuario cambia de turno en la misma tablet.
  - **Administradora de bodega y bodegueros** → tablet o celular: pedidos pendientes, entregas, acuse de recibido.
  - **Bar** → tablet: recepción de pedidos de bodega.
  - **Calidad** → tablet o celular: registro de temperaturas de productos y neveras.
- Salas: CDL (barra de snacks + buffet), Amex, Dorado Prefer, Priority Pass, más el Bar y la Bodega central. **Cada sala tiene un color propio** (igual que sus canastillas). Ese color sirve para identificar la sala en chips, bordes laterales de tarjetas y filtros, nunca como acento principal. Los colores van en tokens configurables (`--sala-cdl`, `--sala-amex`, `--sala-prefer`, `--sala-priority`, `--sala-bar`), porque los colores reales están por confirmar.
- Moneda COP con formato `$ 1.250.000`. Fechas `08 dic 2026`, horas en formato 24 h. Interfaz en español de Colombia.

## Tokens de diseño

### Color
| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#0A0A0C` | Fondo de la app |
| `--bg-2` | `#111114` | Fondo de áreas secundarias |
| `--surface` | `#16161A` | Tarjetas |
| `--surface-2` | `#1C1C22` | Elementos elevados, inputs, modales |
| `--border` | `rgba(255,255,255,0.06)` | Bordes por defecto |
| `--border-strong` | `rgba(255,255,255,0.12)` | Hover y separadores |
| `--text` | `#F5F5F7` | Texto principal |
| `--text-2` | `#A1A1AA` | Texto secundario |
| `--text-3` | `#71717A` | Texto terciario (verifica contraste AA) |
| `--accent` | `#D4A64A` | Dorado: acción principal, ítem activo, datos destacados |
| `--accent-bright` | `#F5C451` | Hover del acento, puntos en gráficas |
| `--success` | `#22C55E` | Recibido, entregado, en rango |
| `--warning` | `#F59E0B` | Pendiente, cerca del límite |
| `--danger` | `#EF4444` | Merma sobre el límite, temperatura fuera de rango, rechazado |
| `--info` | `#3B82F6` | En proceso, informativo |

- Chips de estado: fondo del color al 12–15 % y texto a color pleno.
- El dorado se usa con moderación: si todo brilla, nada destaca.

### Tipografía
- Inter (pesos 400, 500, 600, 700). `font-variant-numeric: tabular-nums` en todos los números.
- KPI: 28–36 px / 700. Título de página: 24 px / 600. Título de tarjeta: 15–16 px / 600. Cuerpo: 14 px. Etiquetas: 12–13 px en `--text-2`.

### Forma, espacio y profundidad
- Radios: tarjetas 16–20 px; botones e inputs 10–12 px; chips totalmente redondeados.
- Escala de espaciado de 4 px. Padding de tarjetas de 20–24 px; gap de grid de 16–24 px.
- La profundidad sale de **bordes finos y brillo**, no de sombras pesadas:
  - Activo / seleccionado: borde `--accent` al 40 % + `box-shadow: 0 0 24px rgb(212 166 74 / 0.22)`.
  - Fondo: uno o dos degradados radiales del dorado al 6–12 % en una esquina.
  - Glassmorphism (`backdrop-blur` + blanco al 3–5 %) solo en modales y overlays.

### Movimiento
- 150–250 ms, ease-out, en hover, focus y cambios de estado.
- Entrada escalonada suave de tarjetas al cargar.
- Respeta `prefers-reduced-motion`.
- Alertas en tiempo real (pedido nuevo, temperatura fuera de rango): un pulso suave del borde + un toast. Nada que parpadee sin parar.

## Componentes base (crear una vez y reutilizar en todos los módulos)
- **AppShell + Sidebar**: íconos lucide + texto. Ítem activo con fondo dorado al 12 %, borde y brillo. Modo compacto con solo íconos en tablet. Arriba el usuario en turno y la sala; abajo cerrar sesión.
- **KpiCard**: etiqueta, ícono en recuadro con tinte, valor grande, variación (▲ / ▼) y sparkline opcional. Si hay una meta, muestra una barra de progreso hacia ella (ej. costo por pax vs. $12.300, merma vs. límite del 10 %) y cambia el color al acercarse o pasarse.
- **ChartCard**: Recharts con curvas suaves, relleno degradado del dorado a transparente, grilla casi invisible y tooltip oscuro con borde.
- **DataTable**: filas de 52–56 px, encabezado en mayúsculas pequeñas, chips de estado, hover sutil, búsqueda y filtros (sala, fecha, estado), paginación.
- **StatusChip**: pendiente / aprobado / en preparación / entregado / recibido / rechazado.
- **SalaBadge**: punto o borde con el color de la sala + su nombre.
- **OrderCard**: pedido con sala, solicitante, hora, ítems, estado y acciones grandes ("Aprobar", "Entregado", "Recibido"). Inspirado en las órdenes de `ref-01`.
- **ProductCard / RecipeCard**: foto (o placeholder elegante si no hay foto), nombre, unidad y costo. Inspirado en el POS de `ref-02` y `ref-08`.
- **Stepper / NumPad**: para cantidades y pax en tablet, con botones de al menos 48 px.
- **ReportExport**: selector de rango de fechas + botones Excel / Word / PDF.
- **EmptyState, Skeleton, Toast, ConfirmDialog**.

## Patrones de pantalla
- **Dashboard de gerencia**: fila de 4 KPIs (pax del día, costo por pax, merma % y valor del inventario), gráfica de consumo/costo en el tiempo, top de mermas por producto, y pedidos pendientes por sala.
- **Bodega (Nina y bodegueros)**: columnas o pestañas por estado (pendientes → en preparación → entregados), filtro por sala con su color y acuse de recibido en un toque.
- **Calculadora de recetas**: a la izquierda las recetas en grid de tarjetas; a la derecha un panel tipo "orden de POS" con pax (NumPad), insumos calculados, costo total y costo por unidad.
- **Carga de facturas**: zona para arrastrar el XML o tomar foto, vista previa de los datos extraídos en tabla editable y confirmación.
- **Calidad**: lista de neveras y productos con la última temperatura, color según el rango y registro rápido.
- **Tablet de estación**: layout de una sola columna o de dos columnas grandes, texto ≥ 16 px y botones ≥ 48 px. Muestra siempre quién está en turno.

## Stack
Usa el stack que ya tenga el repo (revisa `package.json`). Si aún no está definido, propón: React + TypeScript, Tailwind CSS con estos tokens en variables CSS y en el config, shadcn/ui reestilizado, lucide-react, Recharts y framer-motion. Pregúntame antes de añadir dependencias nuevas.

Los datos de ejemplo van separados en `mock/`, con datos realistas: salas reales, insumos de cocina reales, precios en COP y nombres colombianos genéricos (no uses los nombres reales del personal en los mocks).

## Bucle de verificación visual (obligatorio)
Por cada pantalla:
1. Levanta el servidor de desarrollo.
2. Toma capturas a 1440×900 (PC) y 1024×768 (tablet). Para las pantallas de bodega y calidad, también a 390×844 (celular).
3. Compáralas con las referencias y anota qué se ve peor: espaciado, contraste, alineación, densidad, brillo de más o de menos.
4. Corrige e itera **al menos 2 veces** antes de decir que terminaste.
5. La consola del navegador debe quedar sin errores.
6. Guarda las capturas finales en `docs/capturas/<modulo>/`.

## Calidad y accesibilidad
- Contraste AA en todo el texto.
- Objetivos táctiles ≥ 44 px (≥ 48 px en tablets de estación).
- Estados visibles en todo: hover, focus (anillo dorado), activo, deshabilitado, cargando (skeleton), vacío y error.
- Nada de "Lorem ipsum" ni números imposibles.
- La UI no se rompe con nombres largos de productos ni con cifras de 9 dígitos.

## Forma de trabajo
- Antes de programar una pantalla nueva, muéstrame un plan corto de layout y espera mi visto bueno.
- Trabaja por pantallas y por módulos: termina una, verifícala y luego sigue con la siguiente, sin dañar lo que ya está entregado.
- Si una decisión de diseño es dudosa, muéstrame 2 opciones con captura y yo elijo.
- Si cambias un token o un componente base, revisa con capturas todas las pantallas que lo usan.
