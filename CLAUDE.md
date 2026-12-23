# Salón Dorado · App de gestión

App web de gestión de **Salón Dorado** (salón de eventos familiar en Villa Urquiza, CABA). La usan los dos dueños: Juan y su papá.
Idioma de la interfaz y de las respuestas: **español rioplatense**. El usuario no es programador: explicarle los cambios en palabras simples.

## Arquitectura
- HTML + JavaScript puro, sin build ni npm. Archivos: `index.html`, `app.js` (toda la lógica), `styles.css`, `config.js` (datos de Firebase), `manifest.json`, íconos.
- Datos en **Firebase Firestore** (SDK 10 cargado por CDN desde gstatic dentro de `app.js`), login con **Firebase Auth** (email y clave).
- Publicada con **GitHub Pages** desde la rama `main` (raíz). Cada commit en `main` se publica solo en 1–2 minutos: https://jotasevi.github.io/salon-dorado/
- Colecciones: `clientes`, `eventos` (con `cuenta` = condiciones, pagos, ajustes y número final, y `extras` = líneas con sus pagos), `ipc` (id `AAAA-MM`, `valor` %), `extrasCat`, `egresos`, `config` (doc `general`).
- Si se agrega una colección nueva, hay que sumarla también a `COLS` en `app.js` y a la lista de las reglas de Firestore (que se editan en la consola de Firebase).
- Sin `config.js` configurado, la app abre en modo demostración con datos de ejemplo en localStorage. `window.SD` expone el estado para depurar desde la consola.
- Vistas por hash (`#/inicio`, `#/calendario/2027`, `#/evento/ID`, `#/imprimir/ID`…), en el objeto `VIEWS`. Toda edición se hace en modales (`modal()`); no usar alert/confirm nativos (usar `toast()` y `confirmar()`).

## Reglas del negocio (no cambiar sin que Juan lo pida)
- Se vende por **cubierto** (precio por invitado, todo incluido). **"Cubierto pago, cubierto congelado"**: cada pago guarda el valor del cubierto de ese momento.
- Cubiertos de un pago = parte entera de (monto + saldo a favor previo) / valor. El resto queda **a favor en pesos** y se suma al pago siguiente.
- El valor se ajusta **mensualmente por IPC, compuesto**. El ajuste del mes M usa el IPC del mes M-1 (se publica a mediados de M). El mes base no ajusta, los N meses siguientes (`mesesCongelado`, configurable por evento) tampoco, y después ajusta todos los meses. Se puede destildar un mes puntual (ese índice **se pierde**, no se acumula) o poner un % distinto para un cliente.
- Seña: 20 cubiertos por defecto. Se piden 30 cubiertos para pagar la semana del evento (configurable).
- Mínimos: 120 cubiertos los sábados y domingos, 100 los viernes y otros días, editables por evento (excepciones como 110). El mínimo se cuenta en cubiertos enteros.
- Número final: adultos y jóvenes de más de 10 años = 1 cubierto, niños de 4 a 10 = ½, menores de 4 no pagan. Se factura máx(mínimo, adultos + ½ niños). Si pagaron de más, queda a favor.
- Pagos en dólares: se anotan siempre en pesos (con una nota del tipo de cambio).
- IVA 21% opcional por evento, apagado por defecto; se registra con pagos de tipo IVA.
- No puede haber dos eventos el mismo día. Estados: reservado (rojo), pendiente con vencimiento (amarillo), cancelado (libera la fecha).
- Extras: catálogo con precio y costo. Al agregarlos a un evento se copian (se pueden editar para combos u obsequios). **El costo nunca se muestra en la impresión para el cliente.**
- Impresión del estado de cuenta: hoja en blanco con el logo, sin costos internos.
- **De quién es la plata**: los cubiertos y el catering (fondue, barra…) son de **Anibal** (el papá de Juan); los extras, de **Juan**. Cada extra (y cada ítem del catálogo) tiene `de: 'juan' | 'catering'` (`deExtra`; si falta, se adivina por el nombre con `RX_CATERING`, y si no, `juan`). El evento muestra los extras en dos tablas y el cuadro "¿De quién es la plata?"; Métricas separa cobrado cubiertos / catering / extras. El IVA va aparte.
- **Pago a cuenta del total de extras**: `e.pagosExtras = [{ id, fecha, monto, medio, medios?, nota, de }]`, sin elegir extra. `calcExtras` lo reparte entre los extras del mismo dueño en orden (`aCuenta` por línea) y devuelve `grupos.{juan,catering}` y `pendiente` (suma de saldos positivos por dueño). Todos los cobros de extras (por línea y a cuenta) salen de `cobrosExtras(e)`.

## Al hacer cambios
- Mantener todo sin dependencias ni paso de build.
- Probar la lógica en modo demo antes de subir. No romper los datos existentes en Firestore: los campos nuevos tienen que tener un valor por defecto.
- Commits chicos y con mensaje en español.

## Personal (mozos y camareras)
- Sección "Personal" del menú. Se guarda en la colección `config` (así no hay que cambiar las reglas de Firestore): `config/personal` → `{ lista: [{ id, nombre, rol, tel, activo, tipo }] }` y `config/turnos-AAAA-MM` → `{ dias: { 'AAAA-MM-DD': [ids que vienen] }, no: { 'AAAA-MM-DD': [ids que no pueden] } }`.
- `tipo`: `fijo` (por defecto, siempre en la grilla) o `refuerzo` (aparece en la grilla solo si está anotado esa semana; si no, en la lista de abajo). Cada casillero rota Sí → No puede → vacío. Solo "Sí" cuenta para convocados y días trabajados.
- Hoja para imprimir la semana: `#/personalhoja/AAAA-MM-DD` (lunes), en `HOJAS`.
- Horario de ingreso al salón por día: `config/turnos-AAAA-MM` → `ingreso: { 'AAAA-MM-DD': 'HH:MM' }` (`ingresoDia` / `guardarIngreso`). Se carga debajo de cada día en la grilla, sale en la hoja impresa (fila "Ingreso"; si está vacío, queda una línea para completar a mano), en "Copiar lista" y en el mensaje de "Convocar".
- Cobros (privado): tarifas por categoría en `config/personal` → `tarifas: { salon, cocina, dj, iluminador, guardarropas, banos, limpieza }` (por jornada; `CATS_PAGO`). Cada persona cobra la de su categoría (según `rol`, ver `catDeRol`) + la de sus `tareasExtra`; si tiene `tarifa` propia, se usa esa (`porJornada`). El panel "Cobros" muestra la semana elegida (días con "Sí" × por jornada) con casilla "Pagado" en `config/turnos-AAAA-MM` (del lunes) → `pagadoSem: { lunes: { idPersona: fecha } }`, y abajo el total del mes. (El viejo `pagado` mensual ya no se usa.) Los montos arrancan ocultos (botón Mostrar, recordado en localStorage `sd-ver-cobros`). **Nunca mostrar la tarifa en la hoja impresa ni en "Copiar lista".**

## PDF de las hojas (estado de cuenta, hoja de servicio, timing, contrato)
- Cada hoja tiene dos botones: "Imprimir" (`imprimirHoja()`, que usa un iframe aparte porque Safari se traba) y "Descargar PDF" (`descargarPDF()`).
- El PDF se genera sin librerías (`hojaAPdf` + `MiniPDF`): copia la `.print-doc` con 800 px de ancho fuera de pantalla, mide cada palabra, fondo, borde e imagen, y lo dibuja en un A4 con Helvetica/Times. Es todo sincrónico, para que en el celular `navigator.share` abra el menú de compartir (Archivos, WhatsApp). En la compu, descarga.
- Estado de cuenta: por defecto NO muestra el saldo en pesos de los cubiertos ni el valor del cubierto de hoy (opción "Saldo en pesos"). Solo dice: "La semana del evento se abonan los últimos N cubiertos".

## Otros
- Modos de color: claro, oscuro y grafito (`TEMAS` en `app.js`). Grafito usa `data-theme="dark"` + `data-estilo="grafito"`; sus estilos están al final de `styles.css`. Las hojas impresas y los PDF siempre salen en blanco.
- `sw.js` (service worker): pide siempre la última versión al servidor y, sin internet, abre la última guardada. Solo toca archivos del mismo sitio (no Firebase).
- Respaldo: `descargarRespaldo()` guarda la fecha en `config/general` → `ultimoRespaldo`; Inicio avisa si pasaron más de 30 días.
- Personal → "Convocar": abre WhatsApp por persona con el mensaje armado (`msjConvocatoria`), sin la tarifa.
- Métricas: además de caja y facturación, ocupación por mes (sábados / vie, dom y feriados) y ranking de extras.
- Portal del cliente: cada evento puede tener `portal` (token al azar). La app de los dueños guarda en la colección `portal/{token}` una copia en HTML del estado de cuenta y del timing tal como se imprimen (`snapshotPortal`, sin costos) y la actualiza sola (`syncPortales`). El cliente entra a `#/p/{token}` sin login (`renderPortal`, siempre en modo claro). Regla en Firebase: `portal` → get libre, list no, write solo dueños (ver `firestore.rules`). `portal` NO está en `COLS` (no se escucha).

## Plano de mesas
- Por evento: `#/plano/ID` (editor) y `#/planohoja/ID` (hoja para imprimir/PDF, en `HOJAS`). Se guarda en `e.plano = { items: [{ id, t, x, y, r, n, nom, pers }] }` (sin plano = no tiene el campo).
- Tipos (`MESA_T`): `red` redonda máx 12, `rect` 2 rectangulares juntas máx 16, `ppal` principal (se arma para 7, 9 o 13; más de 13 = caso especial, de espalda a la pista), `pista`. Lienzo de 920 × 1300; `x`, `y` = centro; `r` = giro en grados.
- Modelos que vienen con la app (`MODELOS_FIJOS`): `PLANO_BASE` ("Plano 10 y 8 mix", copiado del PDF) y `PLANO_18` ("Plano 18 redondas", el mismo con las rectangulares cambiadas por redondas). Se pueden borrar (se ocultan en `config/planos.ocultos` y se recuperan desde Cargar modelo). Los modelos que guardan los dueños van en `config/planos` → `{ lista: [{ id, nombre, items }] }`. El botón "Borrar plano" (arriba en el editor) saca todas las mesas del evento; se puede deshacer. "Vaciar plano" (`mesaVacia`) deja las mesas en su lugar pero sin número, nombres, personas, invitados ni menús; también se puede deshacer.
- Las mesas arrancan **sin número** (`n: ''`, la principal `P`): al cargar un modelo, agregar, duplicar o separar no se numera. El número lo pone el cliente desde su link (o los dueños en el editor; el botón "Numerar" sigue disponible). Sin número se muestran como "Mesa sin número" (`etiquetaMesa`). Avisa si hay números repetidos (`numerosRepetidos`).
- Se dibuja en SVG (`planoSVG`); en la hoja impresa va como imagen para que el PDF propio lo tome. Deshacer solo en memoria (`PLANO_UNDO`).
- Invitados por mesa: `item.inv = [{ id, nombre, edad: adulto|joven|nino (4 a 10)|bebe (menor de 4)|"", menu: "" (común) o tipo especial }]` (`invBloque` / `invHandlers`, mismos en el editor y en el portal). Al guardar (`conInv`) se recalcula `item.esp` desde `inv` y `pers` sube si hay más invitados anotados. Mesas viejas sin `inv` se leen desde `esp` (`invDe`). Lista de todos por orden alfabético con buscador (`invListaHTML`, pestaña "Invitados A‑Z" en el editor y en el portal) y en la hoja impresa (opciones: dibujo, mesas, menús especiales, invitados A‑Z; "Imprimir solo la lista" en la pestaña A‑Z usa `PLANO_SOLO_INV`). En el dibujo, debajo de las personas: "N ad. · N jóv.".
- Menús especiales por mesa: `item.esp = [{ id, nombre, tipo }]` (nombre y apellido + tipo de `listas.especiales`). En el dibujo, círculo azul con la cantidad; la hoja del plano y la hoja de servicio (`orden`) listan quién come qué y en qué mesa (`espDelPlano`). Se compara con lo cargado en "Bebida y menús especiales".
- Capacidad máxima del salón: `config/general.capacidad` (210 por defecto, editable en Configuración → Valores por defecto). Avisa en el plano, en el portal y en el número final.
- Plano en el portal del cliente: `e.plano.cliente` = `no` (por defecto) | `ver` | `editar`. `snapshotPortal` agrega `plano` (modo `editar` solo hasta el día anterior al evento). El cliente completa el número de cada mesa, quiénes, cuántos y menús especiales (no mueve mesas) y se guarda en la colección **`portalPlano/{token}`** → `{ items: [{ id, n, nom, pers, esp, inv }], actualizado }` (si un doc viejo no trae `n`, se respeta el número que ya tenía) (regla en `firestore.rules`: get y create/update libres con forma controlada, list no). La app de los dueños la escucha (`vigilarPlanosCliente`) y la pasa al evento (`mezclarPlanoCliente`, guarda `e.plano.clienteAct`). `portalPlano` NO está en `COLS`.
- Mesas: `rect` = 1 rectangular (máx 8) y `cuad` = cuadrada, 2 rectangulares juntas (máx 16). Hay 10 rectangulares en total (`config/general.mesasRect`): `rectUsadas` = rect + 2 × cuad; no deja agregar/duplicar/juntar de más y avisa si un plano se pasa.
- Calendario → "Ocultar años": `config/general.aniosOcultos` = lista de años que no se ven en las pestañas del calendario (no borra nada; no afecta Eventos, IPC ni Métricas). Si el año actual está oculto, el calendario abre en el siguiente visible (`anioInicial`).
