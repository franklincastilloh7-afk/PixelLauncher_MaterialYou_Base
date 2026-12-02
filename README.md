# Pixel Launcher Material You Base

Estructura base en Kotlin y XML con soporte nativo para colores dinámicos (**Material You / Monet** en Android 12+) y formas redondeadas estilo Google Pixel.

## Contenido incluido
- `build.gradle.kts` (raíz y módulo `app` configurados con Material 3 y SDK 35).
- `app/src/main/AndroidManifest.xml` (intent-filters `HOME` y `DEFAULT`, permisos de launcher y widgets).
- `app/src/main/res/values*/colors.xml` (paletas dinámicas `@android:color/system_*` para modo claro y oscuro).
- `app/src/main/res/values/themes.xml` (`Theme.Material3.DynamicColors.DayNight.NoActionBar` con fondo transparente para wallpaper).
- `app/src/main/res/values/dimens.xml` y `drawable/bg_pixel_search_pill.xml` (radios de 28dp estilo Pixel).
