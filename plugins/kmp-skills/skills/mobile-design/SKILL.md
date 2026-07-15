---
name: mobile-design
description: Diseña y construye interfaces móviles (Compose Multiplatform) a partir de los tokens de DESIGN.md. Si DESIGN.md no existe lo crea preguntando por identidad, referencias visuales y paleta; si existe, lo audita y completa antes de mapearlo al tema.
---

# Skill: mobile-design

Esta skill es dueña de **cómo se ve** la aplicación: tokens de diseño, tema y componentes. No define qué sabe la pantalla (`kmp-expert-presentation`) ni a dónde navega (`kmp-expert-navigation`).

Aplicala **después** de que la pantalla tenga resueltos su estado y sus datos: estilar una UI cuyo contrato todavía va a cambiar es retrabajo.

> [!NOTE]
> **Placement (architecture-agnostic):** el tema, los tokens y los componentes reutilizables van en la **capa de diseño compartida**. En un proyecto **modular** eso es un módulo `:core:design-system` que consumen los features — ver `kmp-modular-architecture`. En un proyecto **single-module** es un paquete bajo `commonMain`. `DESIGN.md` va siempre en la **raíz del proyecto**.

## Filosofía de Diseño Móvil

1. **Jerarquía Visual y Densidad de Información**: las interfaces móviles se optimizan para pantallas táctiles de espacio limitado. Priorizá la claridad visual y la facilidad de interacción (touch zones).
2. **Coherencia mediante Tokens**: el tema es la única fuente de verdad. Ningún color, radio o tamaño de fuente se escribe a mano en una pantalla.
3. **Ergonomía Táctil**: diseñá considerando la zona del pulgar y el toque mínimo de 48dp.
4. **Prevenir el "AI Slop" en Mobile**: evitá layouts genéricos que no se ajustan a distintas densidades, la ausencia de estados interactivos (loading, pressed, disabled) y la inconsistencia en los radios.

---

## Workflow

Esta skill **acciona**, no describe. Ejecutá los pasos en orden.

### Paso 1 — Localizar `DESIGN.md`

Buscá `DESIGN.md` en la raíz del proyecto. El resultado decide la rama: **no existe** → Paso 2A. **Existe** → Paso 2B.

### Paso 2A — No existe: crearlo preguntando

> [!WARNING]
> **No inventes una identidad visual en silencio.** Elegir una paleta por el usuario es tomar una decisión de producto y de marca que no te corresponde, y que después se arrastra a toda la app y cuesta revertir. Preguntá **antes** de escribir una línea.

Preguntá al usuario, en una sola tanda:

1. **¿Existe una marca o paleta ya definida?** Colores hex, logo, manual de marca, o una app/web del mismo producto.
2. **¿Hay una UI de referencia?** Un screenshot, una app que le guste, un sitio, un Figma. Es la entrada más valiosa: una referencia concreta vale más que diez adjetivos.
3. **¿Qué tono busca el producto?** Por ejemplo: sobrio/corporativo, cálido/cercano, premium/oscuro, minimalista.
4. **¿Tema claro, oscuro, o ambos?**
5. **¿Alguna restricción tipográfica?** Fuente de marca obligatoria o licencia.

Si el usuario no tiene nada definido, **no lo bloquees**: proponé 2 o 3 direcciones concretas y contrastantes (cada una con su paleta y su razón) y que elija. Es más fácil reaccionar a opciones que describir un diseño desde cero.

Recién con esas respuestas, escribí `DESIGN.md` con el formato de la sección siguiente.

### Paso 2B — Existe: auditarlo antes de usarlo

Un `DESIGN.md` presente no es un `DESIGN.md` completo. Revisalo contra este checklist y **completá lo que falte** antes de mapear:

- **¿Están los pares de contenido?** Cada `primary` necesita su `on-primary`. Si falta, el color del texto sobre ese fondo queda librado al azar.
- **¿Hay esquema oscuro, o solo claro?** Si el producto lo necesita y no está, definilo.
- **¿Los contrastes cumplen WCAG AA** (4.5:1 en texto normal)? Un token lindo que no se lee es un bug de accesibilidad.
- **¿Están `error`, `surface` y `outline`?** Suelen faltar, y son justo los que después terminan hardcodeados.
- **¿Los radios y espaciados son un sistema** (múltiplos de 8dp) o valores sueltos?

Reportá los huecos al usuario y proponé valores. No cambies en silencio lo que contradiga algo ya definido: un token existente puede venir de la marca.

---

## Formato de `DESIGN.md`

Los tokens van en bloques YAML. Este es el contrato que consume el Paso 3:

```yaml
colors:
  light:
    primary: "#4F46E5"
    on-primary: "#FFFFFF"
    primary-container: "#E0E7FF"
    on-primary-container: "#1E1B4B"
    secondary: "#0EA5E9"
    on-secondary: "#FFFFFF"
    background: "#FDFCFF"
    on-background: "#1B1B1F"
    surface: "#F5F3FA"
    on-surface: "#1B1B1F"
    outline-variant: "#C7C5D0"
    error: "#B3261E"
    on-error: "#FFFFFF"
  dark:
    primary: "#A5B4FC"
    on-primary: "#1E1B4B"
    # ... el mismo juego de tokens
typography:
  display: "Hanken Grotesk"
  body: "Inter"
rounded:
  small: 4
  medium: 8
  large: 16
```

Cada token de `colors:` mapea 1:1 a una propiedad de `MaterialTheme.colorScheme`.

### Paso 3 — Mapear los tokens al tema

Traducí `DESIGN.md` a `lightColorScheme(...)` / `darkColorScheme(...)`, `Typography` y `Shapes`, en la capa de diseño compartida.

**Referencia detallada:** [design_system_mapping.md](references/design_system_mapping.md) — tabla completa de tokens → `ColorScheme`, carga de fuentes y mapeo de formas.

### Paso 3b — Recursos: crear la estructura y pedir las fuentes

Los recursos de Compose Multiplatform viven en el módulo de diseño, bajo `src/commonMain/composeResources/`. Creá las tres carpetas aunque arranquen vacías: si no existen, cada quien inventa dónde poner las cosas y terminan dispersas entre módulos.

```
core/design-system/src/commonMain/composeResources/
├── drawable/            # iconos e imagenes (Res.drawable.*)
├── font/                # tipografias (Res.font.*)
└── values/strings.xml   # textos (Res.string.*)
```

El módulo necesita `implementation(compose.components.resources)`.

> [!WARNING]
> **Una fuente es un binario: no la podés crear, y no la degrades en silencio.** Si `DESIGN.md` declara `typography: display: "Plus Jakarta Sans"` y el `.ttf` no está, `Res.font.plusjakartasans_regular` no compila. La salida fácil es poner `FontFamily.Default` y seguir — y ahí el `DESIGN.md` pasa a **mentir**: el archivo de tokens dice que la app usa una fuente que la app no usa. Nadie se entera hasta que el diseñador mira la pantalla.
>
> Cuando falte el archivo:
> 1. **Decile al usuario exactamente qué archivos poner y dónde**, con el nombre final. Compose Resources exige minúsculas y guión bajo: `plusjakartasans_regular.ttf`, `plusjakartasans_bold.ttf` → `Res.font.plusjakartasans_regular`.
> 2. **Preguntá si prefiere aportarlas ahora o arrancar con la fuente del sistema.**
> 3. Si arranca con la del sistema, dejá el rastro visible en el código **y** avisalo en tu respuesta:
>
> ```kotlin
> // WRONG — el DESIGN.md declara Plus Jakarta Sans y esto lo contradice sin dejar rastro
> val AppTypography = Typography(
>     headlineLarge = TextStyle(fontFamily = FontFamily.Default, ...)
> )
>
> // RIGHT — fallback explicito, con la deuda anotada en un solo lugar
> // TODO(design): DESIGN.md declara Plus Jakarta Sans (display) e Inter (body).
> // Faltan los .ttf en composeResources/font/. Al agregarlos, reemplazar por:
> //   FontFamily(Font(Res.font.plusjakartasans_bold, FontWeight.Bold), ...)
> private val DisplayFontFamily = FontFamily.Default
> private val BodyFontFamily = FontFamily.Default
> ```
>
> Centralizá el fallback en una constante, nunca repitas `FontFamily.Default` en cada `TextStyle`: cuando lleguen las fuentes se cambia en un lugar y no en nueve.

### Paso 4 — Aplicar a las pantallas

Consumí siempre desde el tema, nunca literales.

**Referencia detallada:** [mobile_ui_guidelines.md](references/mobile_ui_guidelines.md) — ergonomía táctil, touch targets, especificación de componentes y anti-patrones.

### Paso 5 — Verificar

Los dos primeros puntos se verifican leyendo código; los dos últimos **exigen correr la app**.

- Ningún literal en la capa de presentación: `grep -rn "Color(0x"` sobre las pantallas debe dar vacío.
- Todo elemento interactivo mide 48x48dp o más.
- **Áreas seguras**: ningún texto queda tapado por la barra de estado y ninguna acción queda debajo de la barra de navegación. Si el proyecto tiene `enableEdgeToEdge()` y la raíz no aplica `WindowInsets.safeDrawing`, esto **está roto** aunque compile — ver la sección de áreas seguras en la referencia de UI.
- La app se ve consistente en tema claro **y** oscuro, si ambos están definidos.

---

## Cuándo Usar

- Al diseñar y programar nuevas pantallas o flujos en aplicaciones móviles.
- Al refactorizar o embellecer vistas móviles para alinearlas con un sistema de diseño.
- Al crear nuevos componentes reutilizables en el módulo de diseño compartido.
