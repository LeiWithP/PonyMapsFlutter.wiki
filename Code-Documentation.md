# Main Structure

```
cards	
	eventosCard.dart
	horarioCard.dart
	ubicacionCard.dart
components
	dropdownUbication.dart
	ubicacion_selector.dart
constants
	app_constants.dart
	app_keys.dart
models
	map_marker_model.dart
	ubicacion_models.dart
providers
	SearchQueryProvider.dart
screens
	eventos.dart
	horarios.dart
	mapa.dart
	ubicaciones.dart
settings
	colors.dart
	testData.dart
main.dart
```

# Main.dart
**MyApp (Clase principal de la aplicación):**
   - Esta clase es la entrada principal de la aplicación y crea la estructura general de la aplicación.
   - Utiliza el paquete `sizer` para asegurarse de que la interfaz de usuario se ajuste de manera adecuada a diferentes tamaños de pantalla.
   - Define un `ChangeNotifierProvider` que proporciona un objeto `SearchQueryProvider` para gestionar el estado de las consultas de búsqueda en toda la aplicación.

**MyHomePage (Página de inicio de la aplicación):**
   - Esta clase es la página principal de la aplicación y define la interfaz de usuario que se muestra en la pantalla.
   - Tiene un índice `_selectedIndex` que controla qué página se muestra actualmente en la parte inferior de la navegación.
   - Muestra una barra de navegación inferior (`BottomNavigationBar`) con elementos para "Mapa", "Ubicaciones" y "Eventos".
   - Contiene una barra de búsqueda en la parte superior (un `TextField`) que se muestra u oculta según el valor de `_isSearchBarVisible`.
   - Cambia dinámicamente el título de la barra de la aplicación según la ubicación actual seleccionada y la visibilidad de la barra de búsqueda.
   - Utiliza un `AnimatedSwitcher` para cambiar su contenido según el índice seleccionado en la barra de navegación inferior.

**_openAndFindLocation y _onItemTapped (Métodos de gestión de eventos):**
   - `_openAndFindLocation` cambia la ubicación actual seleccionada y luego llama a `_onItemTapped` para cambiar la página mostrada.
   - `_onItemTapped` actualiza el índice `_selectedIndex` para cambiar la página mostrada en la barra de navegación inferior.

**_toggleSearchBarVisibility (Método para mostrar/ocultar la barra de búsqueda):**
   - Cambia el valor de `_isSearchBarVisible` para mostrar u ocultar la barra de búsqueda en la parte superior de la pantalla.
   - También restablece la consulta de búsqueda en el objeto `SearchQueryProvider` cuando se muestra la barra de búsqueda.

**AnimatedSwitcher y IndexedStack (Cambios de contenido dinámicos):**
   - El `AnimatedSwitcher` permite cambiar su contenido con una animación cuando el índice `_selectedIndex` cambia.
   - El `IndexedStack` muestra una de las tres páginas (Mapa, Ubicaciones o Eventos) según el valor de `_selectedIndex`.

# Cards

# Components

# Constants

# Models

# Providers

# Screens

# Settings
**testData.dart** contiene los valores en formato Json vi la distinta información que se mostrará en las plantillas de las cartas para cada una de las ventanas. 

Formato lista `buildings`:
- "id": Identificador único del edificio (cadena).
- "building": Letra o código del edificio (cadena).
- "name": Nombre del edificio (cadena).
- "areas": Lista de áreas dentro del edificio, representadas como una cadena que contiene elementos separados por saltos de línea (\n).
- "photo": Ruta de la foto asociada al edificio (cadena).
- "related": Lista de palabras clave relacionadas con el edificio (cadena).

Formato lista `schoolEvents`:
- "title": Título del evento (cadena).
- "date": Fecha del evento (cadena).
- "location": Lugar o ubicación del evento (cadena).
- "description": Descripción del evento, que puede incluir múltiples líneas separadas por saltos de línea (\n).
- "imageUrl": Ruta de la imagen asociada al evento (cadena).