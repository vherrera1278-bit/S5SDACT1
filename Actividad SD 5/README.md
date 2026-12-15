# 🎨 UI Kit — Sistema de Rescate y Adopción

Sistema de Control de Rescate y Adopción de animales.

## 📋 Requisitos cumplidos (Actividad #5)

- ✅ Variables CSS en `:root` para paleta corporativa y tokens de diseño.
- ✅ `box-sizing: border-box` aplicado globalmente.
- ✅ Componentes: botones, formularios, cards y badges.
- ✅ Estados `:hover` y `:focus` accesibles.
- ✅ Código comentado y organizado por secciones.
- ✅ Diseño adaptable (responsive) con Grid y Flexbox.

## 📁 Estructura del proyecto

```
/
├── index.html        → Página principal + demo del UI Kit
├── reportar.html     → Formulario de reporte de rescate
├── rescates.html     → Listado de rescates registrados
├── style.css         → Design System (todos los componentes)
└── README.md         → Esta guía de uso
```

## 🎨 Paleta de colores

| Variable | Color | Uso |
|---|---|---|
| `--color-primario` | `#2e7d32` | Marca principal (verde) |
| `--color-primario-oscuro` | `#1b5e20` | Hover / énfasis |
| `--color-primario-claro` | `#a5d6a7` | Fondos suaves |
| `--color-secundario` | `#1565c0` | Acciones secundarias (azul) |
| `--color-exito` | `#43a047` | Confirmaciones |
| `--color-error` | `#d32f2f` | Peligro / eliminar |
| `--color-advertencia` | `#f9a825` | Alertas |
| `--color-fondo` | `#f4f6f8` | Fondo general |
| `--color-superficie` | `#ffffff` | Tarjetas y contenedores |
| `--color-texto` | `#212121` | Texto principal |
| `--color-texto-suave` | `#616161` | Texto secundario |
| `--color-borde` | `#cfd8dc` | Bordes de inputs |

## 🔤 Tipografía y tokens

| Variable | Valor | Uso |
|---|---|---|
| `--fuente-base` | `"Segoe UI", Roboto, ...` | Fuente global |
| `--tamano-base` | `1rem` (16px) | Tamaño base |
| `--linea-base` | `1.6` | Interlineado |
| `--espacio-xs` … `--espacio-xl` | `0.25rem` … `2rem` | Escala de espaciado |
| `--radio-sm/md/lg` | `4px / 8px / 14px` | Bordes redondeados |
| `--sombra-sm/md/lg` | Sombras progresivas | Profundidad |
| `--transicion` | `0.25s ease-in-out` | Animaciones |

## 🧩 Componentes disponibles

### 1. Botones

Cuatro variantes con estados `:hover`, `:focus-visible` y `:active`.

```html
<button class="btn btn--primario">Primario</button>
<button class="btn btn--secundario">Secundario</button>
<button class="btn btn--peligro">Peligro</button>
<button class="btn btn--fantasma">Fantasma</button>
```

| Clase | Apariencia |
|---|---|
| `.btn--primario` | Fondo verde |
| `.btn--secundario` | Fondo azul |
| `.btn--peligro` | Fondo rojo |
| `.btn--fantasma` | Borde verde, fondo transparente |

### 2. Formularios

Campos con borde gris que cambia a verde con halo al recibir foco.

```html
<div class="campo">
  <label for="nombre">Nombre completo</label>
  <input class="input" type="text" id="nombre" placeholder="Escribe...">
</div>

<div class="campo">
  <label for="especie">Especie</label>
  <select class="select" id="especie">
    <option>--Seleccione--</option>
  </select>
</div>

<div class="campo">
  <label for="desc">Descripción</label>
  <textarea class="textarea" id="desc"></textarea>
</div>
```

| Clase | Uso |
|---|---|
| `.campo` | Contenedor label + control |
| `.input` | Campo de texto / email / tel / date |
| `.select` | Lista desplegable |
| `.textarea` | Área de texto (resize vertical) |
| `.fieldset` | Agrupador con leyenda estilizada |
| `.obligatorio` | Marca roja para campos requeridos |

### 3. Tarjetas (Cards)

Contenedores con sombra, esquinas redondeadas y borde superior verde.

```html
<article class="card">
  <h3 class="card__titulo">Canela</h3>
  <div class="card__meta">
    <span class="badge badge--baja">Urgencia baja</span>
    <span class="badge badge--info">En adopción</span>
  </div>
  <p class="card__texto">Perro · Latacunga · Rescatada el 01/10/2026</p>
</article>
```

| Clase | Uso |
|---|---|
| `.card` | Contenedor principal (hover: se eleva) |
| `.card__titulo` | Título interno |
| `.card__texto` | Párrafo descriptivo |
| `.card__meta` | Fila de badges |
| `.grid-cards` | Grid responsive `auto-fill minmax(260px, 1fr)` |

### 4. Badges / Alertas

Etiquetas tipo píldora para urgencia o estado.

```html
<span class="badge badge--alta">Alta</span>
<span class="badge badge--media">Media</span>
<span class="badge badge--baja">Baja</span>
<span class="badge badge--info">Info</span>
<span class="badge badge--neutro">Neutro</span>
```

| Clase | Color | Uso sugerido |
|---|---|---|
| `.badge--alta` | Rojo | Urgencia alta / crítica |
| `.badge--media` | Amarillo | Urgencia media / regular |
| `.badge--baja` | Verde | Urgencia baja / buena |
| `.badge--info` | Azul | Estado informativo |
| `.badge--neutro` | Gris | Estado neutro |

### 5. Tabla

Tabla con cabecera verde, filas cebra y hover resaltado.

```html
<table class="tabla">
  <caption>Registro de rescates</caption>
  <thead>
    <tr><th>ID</th><th>Nombre</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">001</th><td>Canela</td></tr>
  </tbody>
  <tfoot>
    <tr><th colspan="1">Total:</th><td>3</td></tr>
  </tfoot>
</table>
```

### 6. Layout

| Clase | Función |
|---|---|
| `.contenedor` | Ancho máximo 1100px, centrado |
| `.seccion` | Bloque blanco con sombra y padding |
| `.layout-principal` | Grid 1 col → 2 cols (≥900px) |
| `.encabezado` | Cabecera con degradado verde |
| `.nav-principal` | Menú horizontal con enlace activo |
| `.pie` | Footer centrado |

### 7. Utilidades

| Clase | Efecto |
|---|---|
| `.mt-md` | `margin-top: 1rem` |
| `.mb-md` | `margin-bottom: 1rem` |
| `.texto-centro` | Centra texto |
| `.acciones` | Fila flex con gap para botones |

## 📱 Adaptabilidad (Responsive)

- `.grid-cards` usa `grid-template-columns: repeat(auto-fill, minmax(260px, 1fr))` → se adapta automáticamente al ancho.
- `.layout-principal` pasa de **1 columna** a **2 columnas** en pantallas ≥ 900px.
- Tipografía fluida con `clamp()` en el `h1` del encabezado: `clamp(1.3rem, 2.5vw, 2rem)`.
- La navegación usa `flex-wrap: wrap` para saltar de línea en móvil.

## ♿ Accesibilidad

- Uso de `:focus-visible` con contorno visible (`outline: 3px solid`).
- Contraste de colores adecuado para WCAG AA.
- `aria-current="page"` en el enlace activo de navegación.
- `<fieldset>` y `<legend>` para agrupar campos relacionados.
- `aria-label="Menú principal"` en `<nav>`.
- `scope="col"` y `scope="row"` en tablas.
- Atributos `required`, `minlength`, `pattern` en formularios.

## 🚀 Cómo usar esta librería en un nuevo HTML

1. Enlaza el CSS en el `<head>`:

   ```html
   <link rel="stylesheet" href="style.css">
   ```

2. Copia la estructura base del encabezado:

   ```html
   <header class="encabezado">
     <div class="contenedor">
       <h1>Mi página</h1>
       <nav class="nav-principal" aria-label="Menú principal">
         <ul>
           <li><a href="index.html" aria-current="page">Inicio</a></li>
         </ul>
       </nav>
     </div>
   </header>
   ```

3. Envuelve el contenido en `<main class="contenedor">` y usa `.seccion` para cada bloque.

4. Reutiliza las clases `.btn`, `.input`, `.card`, `.badge`, `.tabla` según necesites.

## ✅ Verificación visual rápida

Al abrir `index.html` debes ver:

1. Cabecera con **degradado verde** y navegación horizontal.
2. Enlace activo **subrayado** con fondo semitransparente.
3. Sección "Guía visual de componentes" con:
   - 4 botones de colores distintos.
   - Campos con foco verde.
   - 3 tarjetas elevándose al pasar el mouse.
   - 5 badges de colores.
4. Tabla (en `rescates.html`) con cabecera verde y filas cebra.
5. En pantallas pequeñas, todo se apila en **una sola columna**.

## 👤 Autor

Proyecto desarrollado para la ** Desarrollo de una Librería de Componentes UI (Design System)**  
Unidad 3: Estilo de un documento web y diseño adaptable.

© 2026 Sistema de Rescate y Adopción.