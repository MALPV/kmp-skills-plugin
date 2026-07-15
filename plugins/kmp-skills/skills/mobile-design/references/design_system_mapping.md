# Mapeo del Sistema de Diseño (DESIGN.md a Mobile)

Esta referencia define cómo traducir los tokens visuales del archivo `DESIGN.md` del espacio de trabajo al sistema de tematización móvil (ej. Jetpack Compose o Compose Multiplatform con Material 3).

---

## 1. Mapeo de Colores (Color Palette)

Los colores definidos en el bloque YAML de `DESIGN.md` bajo `colors:` deben mapearse a las propiedades equivalentes de `MaterialTheme.colorScheme`.

| Token YAML en `DESIGN.md` | Propiedad en Compose `ColorScheme` | Propósito Común en Móvil |
|:---|:---|:---|
| `primary` | `primary` | Color principal de la marca, acciones principales, botones de énfasis alto. |
| `on-primary` | `onPrimary` | Color del contenido (texto/iconos) sobre fondos de color primario. |
| `primary-container` | `primaryContainer` | Fondo alternativo de énfasis medio para elementos primarios. |
| `on-primary-container` | `onPrimaryContainer` | Texto o iconos sobre `primary-container`. |
| `secondary` | `secondary` | Acentos de alta visibilidad, marcas de marca de realce, estados clave. |
| `on-secondary` | `onSecondary` | Contenido sobre fondo secundario. |
| `background` | `background` | Fondo principal de pantallas o vistas principales. |
| `on-background` | `onBackground` | Color de texto e iconos sobre el fondo principal. |
| `surface` | `surface` | Fondo para tarjetas, contenedores de diálogo, barras y hojas inferiores. |
| `on-surface` | `onSurface` | Color de texto principal sobre superficies. |
| `outline-variant` o `surface-border` | `outlineVariant` | Bordes decorativos sutiles de contenedores y divisores. |
| `error` | `error` | Estados de error, advertencias críticas o validaciones fallidas. |
| `on-error` | `onError` | Texto o iconos sobre el fondo de error. |

### Regla de Oro (Tematización)
- No uses `Color(0xFF...)` de forma hardcoded en las pantallas de presentación de los módulos.
- Obtén siempre los colores a través del tema: `MaterialTheme.colorScheme.primary` u otras propiedades relevantes.
- Asegura soporte para **Tema Oscuro** y **Tema Claro** definiendo esquemas de color diferenciados (ej. `lightColorScheme(...)` y `darkColorScheme(...)`) que correspondan con los contrastes definidos en `DESIGN.md`.

---

## 2. Mapeo de Tipografía (Typography)

La sección `typography:` de `DESIGN.md` determina las familias de fuentes y jerarquías que deben respetarse en la aplicación móvil.

### Emparejamiento Tipográfico
- **Display y Headings**: Si `DESIGN.md` especifica fuentes distintivas (ej. *Hanken Grotesk*, *Space Mono*), estas se cargan como recursos de fuentes en el módulo de diseño de la aplicación móvil (usualmente dentro de `composeResources/font/`) y se configuran mediante `FontFamily`.
- **Pesos (Weights)**:
  - `700` o `Bold` -> `FontWeight.Bold`
  - `600` o `SemiBold` -> `FontWeight.SemiBold`
  - `500` o `Medium` -> `FontWeight.Medium`
  - `400` o `Regular` -> `FontWeight.Normal`
- **Line Heights y Letter Spacing**: Deben ajustarse de manera explícita en las propiedades de `TextStyle` (usando `.sp` o `.em` según corresponda) para evitar que los textos se encimen o tengan tracking inconsistente en pantallas pequeñas.

### Ejemplo de Configuración en Compose:
```kotlin
@Composable
fun rememberAppTypography(): Typography {
    val appFontFamily = FontFamily(
        Font(Res.font.hankengrotesk_regular, FontWeight.Normal),
        Font(Res.font.hankengrotesk_medium, FontWeight.Medium),
        Font(Res.font.hankengrotesk_semibold, FontWeight.SemiBold),
        Font(Res.font.hankengrotesk_bold, FontWeight.Bold)
    )
    return remember(appFontFamily) {
        Typography(
            headlineMedium = TextStyle(
                fontFamily = appFontFamily,
                fontWeight = FontWeight.SemiBold,
                fontSize = 24.sp,
                lineHeight = 32.sp
            ),
            bodyMedium = TextStyle(
                fontFamily = appFontFamily,
                fontWeight = FontWeight.Normal,
                fontSize = 14.sp,
                lineHeight = 20.sp
            )
        )
    }
}
```

---

## 3. Mapeo de Formas (Shapes)

El redondeo de los componentes interactivos y contenedores debe reflejar los tokens de `rounded:` definidos en `DESIGN.md`. En Kotlin Multiplatform/Compose se mapea utilizando `androidx.compose.material3.Shapes`:

- **Bordes Pequeños (`rounded.sm`)**: Usualmente para elementos pequeños como badges o tooltips. Mapeado a `Shapes.small`.
- **Bordes Medios (`rounded.md` o `rounded.DEFAULT`)**: Para inputs de texto (`OutlinedTextField`), botones principales y switches. Mapeado a `Shapes.medium`.
- **Bordes Grandes (`rounded.lg` o `rounded.xl`)**: Para tarjetas de información (Cards), diálogos modales y contenedores de pantallas principales. Mapeado a `Shapes.large`.

### Ejemplo en Compose:
```kotlin
val AppShapes = Shapes(
    small = RoundedCornerShape(4.dp),    // correspondiente a sm
    medium = RoundedCornerShape(8.dp),   // correspondiente a md
    large = RoundedCornerShape(12.dp)    // correspondiente a lg
)
```

---

## 4. Verificación del Mapeo

El workflow completo (localizar, crear o auditar `DESIGN.md`) vive en `SKILL.md`. Esta referencia cubre solo la traducción de tokens al tema. Una vez mapeado, verificá:

1. **Cobertura**: cada token de `DESIGN.md` tiene su propiedad en el `ColorScheme`. Un token declarado y no mapeado es un color que alguien va a terminar hardcodeando.
2. **Pares completos**: ningún `on-*` quedó con el valor por defecto de Material. Si `onPrimary` no se definió, el texto sobre `primary` sale del esquema base y rompe la identidad.
3. **Sin literales**: `grep -rn "Color(0x"` sobre la capa de presentación debe dar vacío.
4. **Ambos temas**: si `DESIGN.md` define `dark:`, la app se revisa en oscuro además de en claro. Un `darkColorScheme` declarado y nunca mirado suele tener contrastes rotos.
