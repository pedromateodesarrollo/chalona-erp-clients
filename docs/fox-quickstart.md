# Quickstart — Cliente Fox (Visual FoxPro)

## Audiencia

Esta guía es para un **integrador** que quiere conectar su ERP en VFP con
la facturación electrónica de Chalona. Tú no hospedas nada — Chalona ya
corre el server-ecf y publica el motor. Tu ERP solo necesita el loader.

Si querés hospedar tu propio motor (forkear el patrón hot-reload para tu
producto), saltá al final: [Self-hosting (avanzado)](#self-hosting-avanzado).

## Pre-requisitos

- Visual FoxPro 9 instalado en la máquina del cliente
- Acceso de red al server-ecf (`https://ecf-service.vicortiz.com/` por defecto)
- Credenciales DGII (RNC, usuario, clave del portal de Chalona)

**No necesitás Postgres.** El motor vive en la BD de Chalona; tu ERP solo
hace HTTP contra el server-ecf.

## Concepto

```
[VFP cliente]  --HTTP-->  [server-ecf (Dart)]  --SQL-->  [Postgres Chalona]
chalona-ecf-loader.prg   ecf-service.vicortiz.com    data.fox_cliente_script
```

Solo un archivo vive en el ERP del cliente:

| Archivo | Qué hace |
|---|---|
| `chalona-ecf-loader.prg` | Mini-loader estático. La primera llamada (y cada vez que hay versión nueva) hace `MSXML2.XMLHTTP` POST a `https://<servidor>/fox_cliente_script`, recibe el motor `chalona-ecf.prg` en JSON, lo compila a `.fxp` único, hace `SET PROCEDURE TO ... ADDITIVE`, instancia `goChalonaEcf`. |

El motor (`chalona-ecf.prg`) **no** se distribuye con el cliente — se baja
del server-ecf en cada arranque y se actualiza en caliente cuando Chalona
publica una versión nueva.

## 1. Instalar el loader

Copia `chalona-ecf-loader.prg` desde este repo a la instalación VFP del
cliente y registralo **una sola vez** al arrancar el ERP (o compilalo dentro
del `.exe`):

```foxpro
SET PROCEDURE TO chalona-ecf-loader.prg ADDITIVE
```

El loader es una biblioteca de funciones (`chalonaSetConfig`,
`chalonaEnviaEcf`, …), no un programa: `DO chalona-ecf-loader.prg` no deja
ninguna disponible. `ADDITIVE` conserva las bibliotecas que tu ERP ya tenga
registradas.

## 2. Configurar (si tu ERP no usa `osis`)

ERPs sobre Vicortiz tienen un objeto público `osis` con `servidor_ecf`,
`usuario_sync`, `pass_sync`, `portal_dgii`, `dgii_multimoneda`. El loader
los lee automáticamente.

Si tu ERP no tiene `osis`, llamá `chalonaSetConfig(loCfg)` después del
`SET PROCEDURE` y antes de la primera invocación:

```foxpro
LOCAL loCfg
loCfg = CREATEOBJECT("Empty")
ADDPROPERTY(loCfg, "servidor_ecf", "https://ecf-service.vicortiz.com/")
ADDPROPERTY(loCfg, "usuario_sync", "tu_usuario@dominio.com")
ADDPROPERTY(loCfg, "pass_sync",    "tu_clave")
ADDPROPERTY(loCfg, "portal_dgii",  "testecf")  && testecf|ecf
ADDPROPERTY(loCfg, "dgii_multimoneda", "T")    && opcional
chalonaSetConfig(loCfg)
```

## 3. Usar

Con el loader ya registrado (paso 1):

```foxpro
* Enviar un comprobante por su control en dbo.imtr / dbo.gastos
loResp = chalonaEnviaEcf("ABC1234")

IF loResp.ok
  ? "OK encf:", goChalonaEcf.curChalMae.encf
ELSE
  ? "Error:", loResp.message
ENDIF

* Sincronizar estados pendientes con DGII
loResp = chalonaSincronizaEstados()

* Descargar documentos por rango de fechas
loResp = chalonaDescargaDocumentosEcf("2026-01-01", "2026-01-31")

* PDF (representación impresa) de un comprobante ya Aceptado o Aceptado Condicional
loResp = chalonaConsultaApi("ecf_documento_pdf", '{"encf":"E310000000123"}')
IF loResp.ok
  STRTOFILE(STRCONV(loResp.data.pdf_b64, 14), "C:\facturas\" + loResp.data.nombre)
ENDIF
```

`ecf_documento_pdf` acepta `encf` o `control`; si el comprobante todavía no
está aceptado responde `err.ecf_documento_pdf.no_aceptado`. Detalle en
[protocolo-http.md — Bajar el PDF](protocolo-http.md#bajar-el-pdf-representación-impresa).

Eso es todo. El loader detecta versiones nuevas del motor automáticamente
en cada llamada.

### e-CF que te mandan tus suplidores

Además de emitir, tu empresa **recibe**: los suplidores electrónicos depositan
sus facturas en tu servicio web y el servidor las acusa solo, sin que tu ERP
haga nada. Lo que sí decide el ERP es la **conformidad** — si aceptás o rechazás
comercialmente lo que te llegó.

Por defecto la conformidad es **automática**: lo que llega bien se aprueba solo.
Si preferís revisarlo antes, activás la aprobación manual:

```foxpro
* Consultar cómo está hoy
loResp = chalonaAutorizacionManual()
? loResp.data.autorizacion_manual        && .F. = automático

* Pasar a manual
loResp = chalonaAutorizacionManual(.T.)
```

Con la manual activa, listás lo que espera decisión y respondés:

```foxpro
* Solo lo pendiente de decidir
loResp = chalonaRecibidosListar(.T.)

* loResp.data.result → id, emisor, emisor_nombre, tipo, numero, fecha, total,
*                      aprobacion_estado (null = por decidir, 1 = ok, 2 = rechazado)

* Dar conformidad
loResp = chalonaRecibidoAprobar(41)

* O rechazar (el motivo es obligatorio y le llega al suplidor)
loResp = chalonaRecibidoRechazar(41, "Mercancía no recibida")

* El XML original firmado por el suplidor, si lo querés archivar
loResp = chalonaRecibidoXml(41)
```

> `data.enviada_a_dgii = .F.` **no es un fallo**: la decisión ya quedó guardada
> y el servidor reintenta el envío solo. No repitas la llamada.

Para que tus suplidores puedan mandarte algo, tu URL de recepción tiene que
estar registrada en el directorio de contribuyentes electrónicos de DGII. Ese
trámite se hace en el portal de Impuestos Internos.

## 4. ERP con tablas distintas (DBF, otro esquema)

El motor Fox incluye lógica SQL Server estándar (`dbo.imtr` / `dbo.gastos`
/ `dbo.imtrd` / `dbo.empresa` / `dbo.suplidor` / `dbo.clientes` /
`dbo.fiscal` / `dbo.mercs`). Si tu ERP no encaja con esa estructura, usás
la **capa de cursores**: tu código llena cursores VFP con shape rígido y
el motor lee/reescribe ahí.

```foxpro
* (loader ya registrado con SET PROCEDURE, paso 1)

* 1. Motor crea TODOS los cursores con shape rigido y vacios.
goChalonaEcf.CrearCursores()

* 2. Llena cursores con tus datos (de DBF, SQL Server custom, lo que sea).
*    Schema documentado en SCHEMA-CURSORES.md.
INSERT INTO curChalMae (fiscal, encf, control, fecha, valor, ...) VALUES (...)
INSERT INTO curChalDet (precio, cantidad, descrip, ...) VALUES (...)
INSERT INTO curChalEmp (rnc, nombre, direccion, iprecio) VALUES (...)
INSERT INTO curChalCli (extranjero_flag, rnc, nombre) VALUES (...)
* (curChalRef solo para NC/ND, curChalSup solo para gastos sin RNC, etc.)

* 3. Motor lee cursores, envia a DGII y REESCRIBE curChalMae con respuesta
*    (encf, estado, codigo_seguridad, fecha_firma, timbre, ...).
loResp = goChalonaEcf.EnviarDesdeCursores(lcCtrl)

* 4. Tu codigo lee curChalMae y persiste donde quieras (otra DBF, SQL, etc.).
SELECT curChalMae
GO TOP
* curChalMae.encf, curChalMae.estado, curChalMae.codigo_seguridad ...
```

Ver `fox/SCHEMA-CURSORES.md` para el contrato exacto de cada cursor
(columnas, tipos, largos). El shape es **petrificado** — Chalona nunca
rompe compatibilidad.

Para sync masivo de estados pendientes:

```foxpro
goChalonaEcf.CrearCursores()
* Llenar curChalonaEncfEnProceso con (control, encf, es_gastos) por cada pendiente
INSERT INTO curChalonaEncfEnProceso (control, encf, es_gastos) VALUES (...)
* Motor consulta DGII en lotes y reescribe el cursor con estado actualizado
loResp = goChalonaEcf.SincronizarDesdeCursor()
* Recorrer curChalonaEncfEnProceso y persistir
```

Ver `fox/examples/alberto-ecf-cliente.prg` — cliente completo de ejemplo
sobre DBF (no SQL Server) usando esta capa.

## Documentación de integración

[`chalona-ecf-integracion.html`](../fox/chalona-ecf-integracion.html)
tiene la referencia completa de la API: funciones, parámetros, errores.

Si tu ERP no va a usar el loader y prefiere llamar al server-ecf por HTTP
directo, la guía es [`protocolo-http.md`](protocolo-http.md).

## Gotchas VFP

- ⛔ **No usar `RETURN` dentro de bloques `TRY/CATCH`**: VFP no lo permite
  (error 2060). Usar un flag (`lcSalir = .T.`) y un `IF` después del `ENDTRY`.
- Los `.fxp` cacheados por VFP no se invalidan automáticamente. El loader
  resuelve esto generando nombres únicos por versión.
- En producción, los `.fxp` viejos quedan en disco. Limpiar periódicamente.

## Estructura del repo

```
fox/
├── chalona-ecf-loader.prg           # ← copiar al ERP del cliente
├── chalona-ecf.prg                  # motor (servido via HTTP por Chalona)
├── chalona-ecf-integracion.html     # docs API completa
├── SCHEMA-CURSORES.md               # contrato petrificado de cursores
├── publicar.sh                      # publisher (solo si self-hosting)
└── examples/
    ├── alberto-ecf-cliente.prg      # cliente sobre DBF (capa cursores)
    ├── ecf.prg                      # ejemplo simple SQL Server
    ├── cncfe_basedata.prg           # helpers ejemplo
    └── cncfe_document.prg           # helpers ejemplo
```

---

## Self-hosting (avanzado)

Solo si querés correr tu propio server-ecf y publicar tu propio motor
Fox (forkear el patrón). Caso típico: NO necesario para integradores.

### Pre-requisitos extra

- Postgres (mismo schema que server-ecf usa)
- `psql` y `python3` en el PATH

### 1. Aplicar schema

```bash
psql -h localhost -U postgres -d midb -f sql/schema.sql
```

### 2. Publicar tu primera versión

```bash
cd fox
PG_HOST=localhost PG_DB=midb PG_USER=postgres PG_PASS=secret \
  ./publicar.sh
```

Sin args = `entorno='test'`. Para producción: `./publicar.sh --produccion`.

### 3. Hot-reload

Modificá `chalona-ecf.prg`. Republicá con `./publicar.sh`. La próxima
llamada de tus clientes detecta la versión nueva y la activa.
