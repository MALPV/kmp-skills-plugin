# Directrices Estéticas y de Componentes Móviles

Esta referencia define las pautas visuales, de usabilidad y los enfoques técnicos para construir componentes móviles interactivos y de alta fidelidad, evitando la estética genérica y las plantillas predecibles de IA.

---

## 1. Ergonomía Táctil y Espaciados

Las pantallas móviles se manejan principalmente con una sola mano y el pulgar. El diseño debe ajustarse a esta realidad física:

- **Área de Toque Mínima (Touch Target)**: Todo componente interactivo (botones, iconos clicables, switches) debe medir al menos **48 x 48 dp** para evitar pulsaciones accidentales y facilitar el uso.
- **Ley de Fitts (Thumb Zone)**: Las acciones principales (guardar, continuar, confirmar) deben ubicarse en la parte inferior de la pantalla o a un alcance sencillo del pulgar. Las acciones secundarias o destructivas pueden ubicarse en zonas de menor alcance (arriba).
- **Consistencia de Espaciados**: Los márgenes y rellenos (padding) deben regirse de forma estricta por incrementos de **8dp** (8dp, 16dp, 24dp, 32dp).
  - *Móvil*: Margen de pantalla general de **16dp**.
  - *Tableta/Pantallas anchas*: Margen general de **24dp** a **32dp**.

### Áreas Seguras (Window Insets) — obligatorio

Desde Android 15, las apps con `targetSdk` 35+ dibujan **edge-to-edge de forma obligatoria**: el sistema pinta el contenido por debajo de la barra de estado y de la de navegación. Si la app no descuenta esos *insets*, el título queda cortado por el reloj y los botones inferiores quedan **debajo de la barra de navegación**, inalcanzables.

Es un fallo que **no rompe la compilación, no aparece en los tests y no se ve en un `@Preview`**: solo se detecta corriendo la app en un dispositivo. Y es especialmente traicionero porque el wizard de proyecto ya deja `enableEdgeToEdge()` en la `MainActivity` — la app activa el modo y nunca lo maneja.

Aplicá los insets **una vez, en la raíz**, no pantalla por pantalla:

```kotlin
// commonMain — el contenedor raiz de la app
@Composable
fun App() {
    AppTheme {
        Surface(
            modifier = Modifier
                .fillMaxSize()
                .windowInsetsPadding(WindowInsets.safeDrawing)
        ) {
            AppNavigation()
        }
    }
}
```

`WindowInsets.safeDrawing` cubre barras del sistema, notch/cutout y teclado, y funciona igual en Android y iOS desde `commonMain`.

**Verificación**: corré la app y confirmá que ningún texto toca el reloj y que la acción principal inferior queda **por encima** de la barra de navegación. Si el diseño necesita que una lista scrollee por detrás de la barra (el efecto edge-to-edge pulido), no quites el inset de la raíz: usá `Scaffold` con `contentWindowInsets` y pasá el inset como `contentPadding` del `LazyColumn`, para que el contenido pase por debajo pero el último ítem siga siendo alcanzable.

---

## 2. Componentes Clave del Sistema de Diseño

### A. Botones Principales y Secundarios
- **Altura**: Altura óptima de **48dp** (o **56dp** para botones de alta visibilidad/mobile login).
- **Forma**: Bordes redondeados de **8dp** (`shapes.medium`).
- **Texto**: Mayúsculas negrita (`FontWeight.Bold`), tamaño de fuente entre **14.sp** y **16.sp**.
- **Estados**: Siempre define estados visuales claros para:
  - *Pressed*: Reducción de opacidad o tinte de color de fondo.
  - *Disabled*: Color gris neutral atenuado sobre fondo desaturado.
  - *Loading*: Ocultar texto y mostrar un `CircularProgressIndicator` centrado y adaptado en tamaño (ej. 24dp).

```kotlin
Button(
    onClick = { /* Acción */ },
    modifier = Modifier
        .fillMaxWidth()
        .height(48.dp),
    shape = MaterialTheme.shapes.medium,
    colors = ButtonDefaults.buttonColors(
        containerColor = MaterialTheme.colorScheme.primary,
        contentColor = MaterialTheme.colorScheme.onPrimary
    )
) {
    if (isLoading) {
        CircularProgressIndicator(
            modifier = Modifier.size(24.dp),
            color = MaterialTheme.colorScheme.onPrimary,
            strokeWidth = 2.dp
        )
    } else {
        Text(
            text = "CONFIRMAR ACCIÓN",
            style = MaterialTheme.typography.labelMedium,
            fontWeight = FontWeight.Bold
        )
    }
}
```

### B. Campos de Entrada (OutlinedTextField)
- **Forma**: Bordes redondeados de **8dp** (`shapes.medium`).
- **Colores de Estado**:
  - *Focused*: Borde del color primario del tema (`primary`).
  - *Unfocused*: Borde gris sutil (`outlineVariant` u `outline`).
- **Uso de Iconos**: Coloca siempre iconos de apoyo al inicio (`leadingIcon`) para dar contexto inmediato (ej. usuario, candado, búsqueda) alineados con el color primario o secundario.
- **Acciones Rápidas**: Incorpora iconos al final (`trailingIcon`) para acciones rápidas (ej. borrar texto o alternar visibilidad de contraseña).

```kotlin
OutlinedTextField(
    value = textState,
    onValueChange = { textState = it },
    label = { Text("Usuario / Correo") },
    leadingIcon = {
        Icon(
            painter = painterResource(Res.drawable.ic_user),
            contentDescription = "User Icon",
            tint = MaterialTheme.colorScheme.primary
        )
    },
    modifier = Modifier.fillMaxWidth(),
    shape = MaterialTheme.shapes.medium,
    colors = OutlinedTextFieldDefaults.colors(
        focusedBorderColor = MaterialTheme.colorScheme.primary,
        unfocusedBorderColor = MaterialTheme.colorScheme.outlineVariant
    ),
    singleLine = true
)
```

### C. Tarjetas (Cards)
Las tarjetas organizan y delimitan la información relevante.
- **Estructura**: Bordes de **12dp** (`shapes.large`) con un borde decorativo sutil de 1dp (`outlineVariant`) para destacar en fondos blancos.
- **Detalle de Marca (Apolo Accent)**: Se recomienda incorporar una barra superior o lateral de **4dp** de altura pintada con el color secundario (`secondary`) para dar una firma visual distintiva del sistema.
- **Sombras**: Utiliza sombras suaves y ambientadas (tinte azulado o del fondo) con alto radio de difuminado (`blur`) en lugar de sombras negras directas y duras.

```kotlin
Column(
    modifier = Modifier
        .fillMaxWidth()
        .clip(MaterialTheme.shapes.large)
        .background(MaterialTheme.colorScheme.surface)
        .border(1.dp, MaterialTheme.colorScheme.outlineVariant, MaterialTheme.shapes.large)
) {
    // Barra de acento superior
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(4.dp)
            .background(MaterialTheme.colorScheme.secondary)
    )
    
    // Contenido de la Card
    Column(
        modifier = Modifier.padding(24.dp)
    ) {
        Text("Título de la Tarjeta", style = MaterialTheme.typography.titleLarge)
        Text("Descripción de la información relevante...", style = MaterialTheme.typography.bodyMedium)
    }
}
```

### D. Contenedores y Cuadrículas (Blueprint Grid)
Para pantallas completas que deban mostrar una estética de "plano de ingeniería" o "plano técnico" (como la de Apolo):
- **Degradado de Fondo**: Usa un degradado lineal suave desde un tono celeste/azul sutil hasta blanco en la dirección diagonal.
- **Cuadrícula de Fondo (Canvas Grid)**: Dibuja líneas técnicas espaciadas a intervalos consistentes (ej. **32dp** de cuadrícula) utilizando un pincel tenue con espesor de 1dp.

---

## 3. Lo que se debe evitar (Anti-patrones móviles)

1. **AI Slop Estético**: No uses degradados ruidosos de alto contraste y colores discordantes (morados eléctricos sobre blanco plano) a menos que esté especificado por el diseño.
2. **Textos sin Escala**: No uses tamaños de fuente fijos con `fontSize = 14.sp` ignorando la tipografía del sistema. Asegúrate de estructurar el código con `MaterialTheme.typography` para heredar configuraciones responsivas.
3. **Falta de Feedback**: Evita botones que al ser pulsados no cambien de estado o no muestren un indicador de progreso ante llamadas de red asíncronas.
4. **Bordes Inconsistentes**: No mezcles bordes de 4dp, 8dp, 16dp y 24dp en la misma pantalla sin un criterio sistemático. Usa las constantes `shapes.small`, `shapes.medium` y `shapes.large` del tema de la aplicación.
