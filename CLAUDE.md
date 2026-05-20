# CLAUDE.md — Hotel y Cabañas Brisas de Oro

## ⚠️ INSTRUCCIÓN CRÍTICA — LEER ANTES DE CUALQUIER ACCIÓN

**AL INICIAR ESTA SESIÓN: SOLO LEER ESTE ARCHIVO. NO HACER NADA MÁS.**

Esperá instrucciones explícitas del usuario antes de ejecutar cualquier comando,
modificar cualquier archivo o hacer cualquier cambio.

---

## 🚫 RESTRICCIÓN ABSOLUTA DE DISEÑO — CRÍTICO

**EL ARCHIVO `index.html` ES INTOCABLE EN SU DISEÑO Y RESULTADO VISUAL.**

El diseño fue desarrollado a lo largo de 4 sesiones de trabajo con el propietario
y representa el resultado final aprobado. NO SE MODIFICA NADA SIN AUTORIZACIÓN EXPLÍCITA.

✅ PERMITIDO:
- Agregar fotos en las carpetas correspondientes
- Actualizar textos de contenido real (reseñas, datos) cuando el usuario lo pida
- Configurar servidor / comandos de deploy
- Tareas específicas que el usuario indique explícitamente

❌ PROHIBIDO SIN AUTORIZACIÓN EXPLÍCITA:
- Modificar CSS (colores, tipografías, espaciados, layouts)
- Cambiar animaciones o transiciones
- Reorganizar secciones o su orden
- Tocar el sistema de idiomas ES/EN/PT
- Alterar validaciones de formulario
- Modificar mensajes de WhatsApp
- Cambiar el Schema.org o metaetiquetas SEO
- Cualquier cambio visual, por mínimo que parezca

**Si algo parece un error de diseño → CONSULTAR antes de tocar. Nunca asumir.**

---

## 👤 Contexto del proyecto

- **Propietario / Usuario:** Sebastián Giordano (GitHub: SebaGiordano)
- **Tipo:** Proyecto de tesis — Analista de Sistemas + sistema real para el negocio familiar
- **Stack:** HTML/CSS/JS puro — un solo archivo `index.html` sin frameworks ni dependencias
- **Sesiones de desarrollo:** 4 sesiones entre el 16 y 18 de mayo de 2026 en claude.ai
- **Estado actual:** Diseño completo y aprobado — pendiente carga de fotos y deploy a servidor

---

## 🏨 Datos del negocio

| Campo | Valor |
|-------|-------|
| Nombre | Hotel y Cabañas Brisas de Oro |
| Dirección | Av. Ramón J. Cárcano 2590, Villa Carlos Paz, Córdoba, Argentina |
| WhatsApp | +54 9 3541 548053 |
| Email | brisasdeoro@gmail.com |
| Instagram | @brisasdeoro — https://www.instagram.com/brisasdeoro |
| Dominio | https://www.brisasdeoro.com.ar/ |
| Coordenadas | LAT -31.4285 / LON -64.4872 |
| Código postal | X5152 |

**Plataformas externas (ya enlazadas en el sitio):**
- Welcome Argentina: https://www.welcomeargentina.com/villacarlospaz/cabanas-brisas-de-oro.html
- Alquiler Argentina: https://www.alquilerargentina.com/alojamientos/aw75-Caba%C3%B1a-Hotel-y-Caba%C3%B1as-Brisas-de-Oro-Villa-Carlos-Paz.html
- TripAdvisor: https://www.tripadvisor.com.ar/Hotel_Review-g312774-d5777680-Reviews-Brisas_de_Oro_Hotel_y_Cabanas-Villa_Carlos_Paz_Province_of_Cordoba_Central_Argentina.html

---

## 🏠 Alojamientos disponibles

| Tipo | Unidades | Capacidad | Características |
|------|----------|-----------|-----------------|
| Cabaña chica | incluida en 8 | Hasta 3 personas | 1 dormitorio, cocina equipada, asador privado |
| Cabaña mediana | incluida en 8 | Hasta 5 personas | 2 dormitorios, cocina equipada, asador privado |
| Cabaña grande | incluida en 8 | Hasta 7 personas | 3 dormitorios, cocina equipada, asador privado |
| Habitaciones de hotel | 4 (de 8 disponibles) | 1 a 4 personas | Doble/Triple/Cuádruple, baño privado |
| Apart Hotel | 2 unidades (4 hab.) | Hasta 4/5 personas | 2 hab. c/u, baño privado, cocina semi equipada |

**Nota importante:** El complejo tiene 8 cabañas + 11 habitaciones en total.
Solo 8 habitaciones están disponibles para huéspedes (3 son de uso familiar).
De las 8 hab. disponibles, 4 forman 2 apart hotel (2 hab. cada uno).
Los apart hotel pueden alquilarse como unidad completa o como habitaciones individuales.

---

## 🛠️ Stack técnico

- **Un solo archivo:** `index.html` — todo el CSS y JS está embebido dentro del HTML
- **Fuentes:** Cormorant Garamond (títulos) + Nunito (cuerpo) — Google Fonts
- **API Clima:** Tomorrow.io — key: `IfltJvQV87vmStKapeMIGw8EVsnR2FIc` — coords: LAT=-31.4285 LON=-64.4872 — ⚠️ requiere HTTPS
- **WhatsApp:** `https://api.whatsapp.com/send?phone=543541548053`
- **Google Maps:** ⚠️ requiere HTTPS

**Paleta de colores — NO MODIFICAR BAJO NINGÚN CONCEPTO:**
```
--oro:         #B8982A   (dorado principal — textos, bordes, íconos)
--oro-hover:   #C8A028   (dorado hover y favicon)
--verde-wsp:   #25D366   (verde WhatsApp oficial)
--blanco:      #FFFFFF
--crema-a:     #F7F5F1
--crema-b:     #F0EDE6
--borde:       #E2DDD4
--texto:       #1A1A1A
--texto-medio: #4A4A4A
--texto-suave: #6B6B6B
--footer-bg:   #2A2A2A
--footer-text: #C8C2B6
--nav-trans:   rgba(40,38,35,0.72)
--nav-solid:   rgba(32,30,27,0.97)
--sticky-bg:   rgba(48,46,42,0.96)
```

---

## 🌍 Sistema de idiomas

El sitio tiene 3 idiomas completos: **Español (ES)**, **Inglés (EN)**, **Portugués (PT)**

- Selector en el header (desktop y mobile) — etiquetas ES / EN / PT sin banderas de países
- Todos los textos visibles tienen atributo `data-i18n="clave"`
- El objeto `i18n` en el JS contiene ~195 claves por idioma (≈585 traducciones totales)
- Los mensajes automáticos de WhatsApp se envían en el idioma activo del sitio
- `getLang()` retorna el idioma actual ('es', 'en', 'pt')
- Al cambiar idioma se refresca automáticamente el widget de clima
- Los títulos del modal de fecha mobile también se traducen según idioma

---

## 📋 Secciones del sitio (orden exacto)

1. **Topbar** — dirección, teléfono, email (se oculta al hacer scroll)
2. **Nav** — logo, links internos, selector idioma, botón "Consultar →" (se vuelve sólido al scrollear)
3. **Sticky Bar** — barra de consulta con fechas / huéspedes / tipo / botón Buscar (aparece al scrollear)
4. **Hero** — carrusel de fondo, texto izquierda + widget consulta derecha, puntos indicadores
5. **Quiénes somos** — foto + texto + chips + highlight "El Algarrobo bicentenario"
6. **Nuestras familias** — carrusel circular de fotos de familias huéspedes
7. **Nuestra casa** — galería de fotos del complejo con carrusel
8. **Alojamientos** — grilla 3 arriba + 2 centradas abajo con cards individuales
9. **Franja transición** — texto con flecha animada (bounce) hacia información importante
10. **Información importante** — acordeón 7 secciones: condiciones, cancelación, AC, horarios, normas, garantía, formas de pago
11. **Servicios** — grilla de 12 servicios con íconos SVG
12. **Reseñas** — carrusel 4 columnas con cards de testimonios reales de huéspedes
13. **Clima** — widget clima actual + pronóstico 6 días (Tomorrow.io, tiempo real)
14. **Ubicación** — Google Maps embed + datos de distancias a puntos de interés
15. **CTA Banner** — franja oscura con título y botón WhatsApp verde
16. **Footer** — 4 columnas: logo+descripción / alojamientos / información / también en
17. **Botón flotante WhatsApp** — fijo esquina inferior derecha con animación pulse (desactivada en mobile)

---

## 📱 Comportamiento mobile — detalles críticos para iOS Safari

- **Breakpoints:** mobile ≤768px / tablet 769px–1024px
- Links de navegación: usan `onclick scrollIntoView` — NO `href="#"` (evita diálogo "Abrir enlace" de iOS)
- Botones WhatsApp: usan `href="javascript:void(0)"` con `onclick` — mismo motivo
- Modal de fecha: se activa en ≤768px al tocar campos (el input nativo es ignorado por iOS)
- Animación pulse botón flotante: `animation: none !important` en mobile
- Sistemas de texto diferenciado: `solo-desktop` / `solo-mobile` / `mobile-break` / `br-desktop`
- Mensajes de error de validación: inline visuals (sin `alert()`) — compatibles con iOS

---

## ✅ Funcionalidades implementadas

### Formularios de consulta
- Widget hero (cuadro blanco en el banner principal)
- Sticky bar horizontal (aparece al hacer scroll)
- Validación campos obligatorios: fecha llegada + fecha salida + huéspedes
- Validación fechas: no se permiten fechas pasadas (usa fecha LOCAL del dispositivo, no UTC)
- Mensajes de error visuales inline — sin `alert()`
- Modal de fecha para mobile con validación integrada
- Error desaparece automáticamente al corregir el campo
- Reset automático de campos tras enviar consulta (setTimeout 500ms)
- Mensajes de WhatsApp se generan en el idioma activo del sitio

### Carruseles y galerías
- Hero: carrusel de imágenes de fondo con puntos indicadores clicables
- Familias: carrusel circular con flechas prev/next y dots de posición
- Nuestra Casa: galería con flechas, dots y contador "X / total"
- Cards alojamiento: carrusel interno por card con flechas que aparecen en hover

### Sistema WhatsApp
- Todos los botones usan `getMsgWsp(tipo)` — función centralizada
- Tipos: `general`, `cabChica`, `cabMed`, `cabGrande`, `habit`, `apart`
- Mensajes traducidos automáticamente según `getLang()`
- 8 botones en total: header, hero widget, sticky bar, 5 cards alojamiento, info importante, CTA banner, botón flotante

### SEO
- Title, description, keywords con términos long-tail
- Open Graph completo (WhatsApp, Facebook, LinkedIn)
- Twitter Card summary_large_image
- Schema.org: Hotel + LodgingBusiness con amenidades, horarios, coordenadas, aggregateRating
- Datos geográficos: geo.region, geo.position, ICBM
- Canonical URL
- robots: index, follow
- hreflang para ES, EN, PT y x-default
- Favicon SVG embebido: "B" dorada `#C8A028` sobre fondo `#201E1B`
- theme-color: `#201E1B` (barra navegador en Chrome mobile)

---

## ⏳ PENDIENTES — requieren acción del usuario

### Contenido (cuando estén las fotos disponibles)
1. **Fotos reales** — cargar en carpetas `fotos/` según estructura de abajo
2. **Imagen OG propia** — reemplazar `og:image` y Schema.org `image[]`
   - URL actual apunta a `alqastatic.com` (dominio externo — riesgo si lo eliminan)
   - Usar foto propia del complejo — tamaño ideal: 1200x630px
   - Afecta preview de WhatsApp, Facebook, LinkedIn al compartir el link

### SEO y presencia online (después del deploy)
3. **Número de habilitación turística** — agregar al Schema.org cuando esté disponible
4. **Google Search Console** — registrar el sitio una vez online con HTTPS
5. **Google My Business** — verificar que los datos coincidan con el Schema.org
6. **Subir a servidor HTTPS** — clima y Google Maps requieren HTTPS obligatoriamente

---

## 📁 Estructura de carpetas

```
brisas-de-oro/
│
├── index.html                  ← Sitio completo (NO MODIFICAR diseño)
├── CLAUDE.md                   ← Este archivo
│
└── fotos/
    ├── general/                ← Hero (fondo del banner), sección Quiénes somos,
    │                              exteriores del complejo, pileta, parque
    │
    ├── familias/               ← Fotos de familias huéspedes reales
    │                              (carrusel sección "Nuestras familias")
    │
    ├── cabana-chica/           ← Fotos de la cabaña chica
    │                              (carrusel interno de su card)
    │
    ├── cabana-mediana/         ← Fotos de la cabaña mediana
    │                              (carrusel interno de su card)
    │
    ├── cabana-grande/          ← Fotos de la cabaña grande
    │                              (carrusel interno de su card)
    │
    ├── habitaciones/           ← Fotos de las habitaciones de hotel
    │                              (carrusel interno de su card)
    │
    └── apart-hotel/            ← Fotos del apart hotel
                                   (carrusel interno de su card)
```

---

## 🚀 Etapa 2 — fuera de scope actual (planificado a futuro)

- Backend: ASP.NET Core + SQL Server
- Disponibilidad en tiempo real
- Panel de administración para el propietario
- Sistema de reservas online con pagos integrados

---

## 📋 Protocolo de trabajo con Claude Code

1. **Leer este archivo completo — siempre, antes de cualquier acción**
2. **Esperar instrucciones explícitas del usuario — no actuar por iniciativa**
3. **Antes de cualquier cambio — confirmar con el usuario qué exactamente se modifica**
4. **Nunca tocar el diseño visual — ver restricción al inicio de este archivo**
5. **Para fotos** — el usuario indicará exactamente qué imágenes van en cada carpeta
6. **Para deploy** — esperar instrucciones sobre servidor, hosting y configuración
7. **Ante cualquier duda** — preguntar antes de actuar

---

*Proyecto desarrollado con Claude Sonnet (Anthropic) — claude.ai*
*4 sesiones: 16, 17 y 18 de mayo de 2026*
*Propietario y desarrollador: Sebastián Giordano — Tesis Analista de Sistemas*
