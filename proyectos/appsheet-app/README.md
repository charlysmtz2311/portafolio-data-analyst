# 📱 Sistema de Gestión de Comercio en Vía Pública y Recaudación Mensual

![AppSheet](https://img.shields.io/badge/Plataforma-Google%20AppSheet-4285F4?logo=google&logoColor=white)
![Base de datos](https://img.shields.io/badge/Datos-AppSheet%20Database-34A853)
![Tipo](https://img.shields.io/badge/Tipo-No--Code%20%2F%20Low--Code-orange)
![Plataforma](https://img.shields.io/badge/Acceso-M%C3%B3vil%20%7C%20Web-lightgrey)
![Estado](https://img.shields.io/badge/Estado-En%20desarrollo-yellow)

Aplicación móvil y web, desarrollada a la medida con **Google AppSheet**, para digitalizar el **padrón de comerciantes en vía pública**, registrar la recaudación mensual directamente en campo y consultar en cualquier momento **quién ha pagado, hasta qué periodo y quién tiene adeudo**.

> Proyecto de análisis y diseño de sistemas aplicado a un caso real de administración pública local: del control en papel y de memoria a un modelo de datos relacional con trazabilidad.

---

## 📑 Contenido

1. [Contexto y problema](#-contexto-y-problema)
2. [Solución](#-solución)
3. [Funcionalidades](#-funcionalidades)
4. [Capturas de la aplicación](#-capturas-de-la-aplicación)
5. [Arquitectura y modelo de datos](#-arquitectura-y-modelo-de-datos)
6. [Reglas de negocio](#-reglas-de-negocio)
7. [Lógica clave (expresiones AppSheet)](#-lógica-clave-expresiones-appsheet)
8. [Seguridad y privacidad](#-seguridad-y-privacidad)
9. [Decisiones de diseño](#-decisiones-de-diseño)
10. [Roadmap](#-roadmap)
11. [Autor](#-autor)

---

## 🎯 Contexto y problema

La recaudación del comercio en vía pública se llevaba mediante una hoja de cálculo y el **último recibo** que conservaba cada comerciante. Esto generaba:

- **Sin fuente única de verdad:** no había un registro consolidado de quién debía, ni de qué mes.
- **Dependencia de la memoria del recaudador:** al cambiar de personal se perdía el control de a quién cobrar.
- **Sin trazabilidad:** no existía historial formal de pagos ni de incidencias en campo.
- **Reportes manuales:** el reporte semanal (lunes a domingo) se armaba a mano.

**Escala:** ~150 puntos de venta distribuidos en dos sectores operativos.

## ✅ Solución

Una aplicación móvil conectada a un **modelo relacional** (padrón ↔ historial de cobros ↔ incidencias) que:

- Registra cada cobro en el momento, con **fecha, folio de recibo y usuario que lo elaboró** (automáticos).
- Calcula el **estatus de cada comerciante** (cobrado / por cobrar / baja) a partir del historial, sin captura manual.
- Muestra a cada recaudador **a quién le toca cobrar** y **dónde está** (mapa con GPS).
- Reduce errores de captura con **listas controladas (Enum), referencias (Ref), campos calculados e IDs automáticos**.

---

## ⚙️ Funcionalidades

| Módulo | Descripción |
|---|---|
| **Padrón de comerciantes** | Alta y consulta de comerciantes: giro, sector, domicilio, colonia, horario, metros lineales, días laborados, tipo de cobro y ubicación GPS. ID consecutivo automático (`Merc-0001`). |
| **Registro de cobros** | Acción de un toque (`LINKTOFORM`) desde el comerciante: abre el formulario con ID, monto, mes y año **prellenados**. Registra fecha, folio y usuario (`USEREMAIL()`). |
| **Control de periodos** | Cada cobro genera una clave de periodo `AAAAMM`. De ahí se derivan el último periodo pagado, la leyenda "Pagado hasta [mes año]" y el estatus del mes. |
| **Vistas operativas** | *Por Cobrar* y *Cobrados* (basadas en *slices*), *Padrón General*, *Ubicaciones* (mapa) y *Dashboard General*. |
| **Geolocalización** | Coordenadas `LatLong` por punto de venta para ubicarlo en campo y planear rutas. |
| **Incidencias** | Reporte ligado al comerciante, con vistas de *abiertas* y *resueltas*. |
| **Reporte semanal** | Columna virtual `Semana_Cobro` que agrupa los cobros por semana (lunes a domingo). |
| **Control de usuarios** | Tabla `Usuarios` (Email, Nombre, Rol, Activo) para definir quién puede entrar a la app. |

---

## 🖼️ Capturas de la aplicación

### 1. Vista general del panel en campo
<img width="1435" height="656" alt="Vista general del panel de la aplicación" src="https://github.com/user-attachments/assets/11e71798-517c-4ca0-a498-5d7f286caa69" />

### 2. Formulario de registro y control de pagos
<img width="1435" height="655" alt="Formulario de registro de cobro" src="https://github.com/user-attachments/assets/e011d87c-8283-410e-b6f1-ab646d1d2ea0" />
<img width="820" height="702" alt="Captura de Pantalla 2026-11-29 a la(s) 21 09 21" src="https://github.com/user-attachments/assets/2226765d-74f8-4a22-8151-d94992005e24" />
<img width="825" height="702" alt="Captura de Pantalla 2026-11-29 a la(s) 21 09 54" src="https://github.com/user-attachments/assets/b4c01c2f-28df-4113-ac66-9ed9427d69c6" />

### 3. Ubicaciones de los comerciantes
<img width="1437" height="660" alt="Captura de Pantalla 2026-11-29 a la(s) 21 11 17" src="https://github.com/user-attachments/assets/cf53b7dd-dcbc-40ca-a251-98e486ecdf4e" />


### 4. Dashboard de métricas de cobros e incidencias
<img width="1434" height="657" alt="Captura de Pantalla 2026-11-29 a la(s) 21 11 44" src="https://github.com/user-attachments/assets/930c83ca-7ba9-414e-bffb-60f33edccc5a" />


---

## 🧱 Arquitectura y modelo de datos

**Plataforma:** Google AppSheet · **Persistencia:** AppSheet Database (modelo relacional nativo, con tipos de dato, llaves y referencias).

```mermaid
erDiagram
    PADRON_COMERCIANTES ||--o{ HISTORIAL_COBROS : "registra"
    PADRON_COMERCIANTES ||--o{ INCIDENCIAS : "reporta"
    USUARIOS ||--o{ HISTORIAL_COBROS : "elabora"

    PADRON_COMERCIANTES {
        text ID_Comerciante PK
        text Nombre_Completo
        text Giro
        text Sector
        text Colonia
        decimal Metros_Lineales
        number Dias_Laborados
        enum Tipo_Cobro
        decimal Monto_Total_Pagar
        latlong Ubicacion_GPS
        enum Estatus_Comerciante
        number Ultimo_Periodo_Pagado "virtual AAAAMM"
        text Estatus_Cobro_Mes "virtual"
    }
    HISTORIAL_COBROS {
        text ID_Cobro PK
        text Folio_Recibo
        date Fecha
        ref ID_Comerciante FK
        text Mes_Cobrado
        number Ano_Cobrado
        enum Estado_Cobro
        decimal Monto
        number Periodo_Clave "AAAAMM"
        text Elaboro "USEREMAIL()"
    }
    INCIDENCIAS {
        text ID_Incidencia PK
        ref ID_Comerciante FK
    }
    USUARIOS {
        text Email PK
        text Nombre
        text Rol
        yesno Activo
    }
```

### Tablas

| Tabla | Rol en el modelo | Llave |
|---|---|---|
| `Padron Comerciantes` | Catálogo maestro (1) | `ID_Comerciante` |
| `Historial Cobros` | Registro histórico de pagos (N), ligado al padrón por `Ref` | `ID_Cobro` |
| `Incidencias` | Novedades operativas por comerciante (N) | `ID_Incidencia` |
| `Usuarios` | Control de acceso y roles | `Email` |
| `Menu` | Navegación de la aplicación | — |

### Principio de diseño: el historial no se sobrescribe
Los pagos viven **solo** en `Historial Cobros`. El padrón **no guarda el estado de pago a mano**: el último periodo pagado y el estatus del mes son **columnas virtuales calculadas** a partir del historial. Así no hay dos lugares que puedan contradecirse y el histórico es auditable.

---

## 📐 Reglas de negocio

- **Monto mensual** = `Metros lineales × Días laborados × Tarifa` (la tarifa depende de `Tipo_Cobro`: *Normal* o *Temporada*).
- **Cobro mensual completo:** no se manejan pagos parciales. Si el mes no se paga completo, no se emite recibo y no se registra como pagado.
- **Meses atrasados:** se cobran a la misma tarifa vigente.
- **Estatus del comerciante:** `Activo` (localizado, se le cobra mes con mes) o `Baja` (no localizado o sin posibilidad de cobro). Los comerciantes en `Baja` no aparecen en *Por Cobrar*.
- **Periodo:** cada pago se identifica con `AAAAMM` (por ejemplo, `202611`), lo que permite comparar y ordenar periodos con operadores numéricos.
- **Estado del cobro:** `Pagado` o `No pago`. Solo `Pagado` cuenta para el avance del comerciante.

---

## 🧠 Lógica clave (expresiones AppSheet)

**Último periodo pagado** (columna virtual en el padrón):
```
MAX(
  SELECT(
    Historial Cobros[Periodo Clave],
    AND(
      [ID Comerciante] = [_THISROW].[ID Comerciante],
      [Estado Cobro] = "Pagado"
    )
  )
)
```

**Estatus del mes** (columna virtual en el padrón, versión simplificada):
```
IFS(
  [Estatus Comerciante] <> "Activo", "Baja",
  [Ultimo_Periodo_Pagado] >= VALUE(TEXT(TODAY(), "YYYYMM")), "Comerciante Cobrado",
  TRUE, "Por Cobrar"
)
```

**Usuario que elabora el cobro** (valor inicial de `Elaboro`):
```
USEREMAIL()
```

**Acción de cobro con formulario prellenado:** acción `Registrar Cobro` (tipo *App: go to another view within this app*) con `LINKTOFORM()` hacia el formulario de `Historial Cobros`, enviando ID del comerciante, monto, mes y año.

---

## 🔐 Seguridad y privacidad

- Acceso restringido a usuarios registrados y activos en la tabla `Usuarios`.
- Autenticación mediante cuenta de Google.
- Trazabilidad: cada cobro guarda fecha y usuario que lo elaboró.
- **Este repositorio no contiene datos reales** de comerciantes: las capturas y ejemplos están anonimizados.

---

## 🧭 Decisiones de diseño

| Decisión | Razón |
|---|---|
| **AppSheet Database en lugar de Google Sheets** | Mejor desempeño de sincronización y escritura desde el celular, tipos de dato y referencias nativas entre tablas. |
| **Estatus calculado, no capturado** | Evita inconsistencias entre el padrón y el historial. |
| **Clave de periodo `AAAAMM` numérica** | Permite comparar periodos con `>=`, `MAX()` y ordenar sin convertir fechas. |
| **Sin pagos parciales** | Refleja la operación real (recibo por mes completo) y simplifica el cálculo de adeudos. |
| **Acciones con `LINKTOFORM`** | Menos toques y menos errores en campo: el formulario ya abre con los datos del comerciante. |

---

## 🗺️ Roadmap

- [ ] Validación para impedir registrar dos veces el mismo periodo pagado de un comerciante.
- [ ] Prellenar en el formulario el **mes que realmente se debe** (siguiente al último pagado), no el mes actual.
- [ ] Regularización de adeudos históricos y definición del mes de arranque.
- [ ] `Periodo_Inicio` automático a partir del primer cobro registrado en la app.
- [ ] Tabla de tarifas por año (ajuste anual de Tesorería) para no recalcular montos históricos.
- [ ] Reporte semanal exportable (lunes a domingo).
- [ ] Asignación de comerciantes por recaudador, con filtros de seguridad por fila.
- [ ] Mejora visual de la interfaz (iconografía, colores por estatus).

---

## 👤 Autor

**Ing. Carlos Solís Martínez**
Ingeniero en Energías Renovables · Análisis de datos y automatización de procesos administrativos
[Perfil de GitHub](https://github.com/charlysmtz2311)

---
*Proyecto con fines de demostración y portafolio. Los datos mostrados son de prueba o están anonimizados.*
