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

## ubicacionCard.dart
**Definición del Widget `UbicacionCard`:**
   - El widget `UbicacionCard` hereda de `StatefulWidget` y se utiliza para mostrar información detallada sobre una ubicación, que incluye título, subtítulo, áreas y una imagen.

**Método `build`:**
   - Construye la interfaz de usuario de la tarjeta expansible.
   - La tarjeta tiene una imagen que puede expandirse y contraerse según el estado de `isExpanded`.
   - Incluye un título y un subtítulo dentro de un `ListTile`.
   - Utiliza un `AnimatedContainer` para animar la expansión de contenido adicional (áreas) cuando se toca la tarjeta.

**Método `onTap` y `onLongPress`:**
   - Cuando se toca la tarjeta, cambia el estado de `isExpanded` para expandir o contraer la imagen y el contenido adicional.
   - Cuando se realiza un toque largo en la tarjeta, se invoca la función `onOpenLocation` proporcionada por el componente padre.

**Contenido Adicional Expansible:**
   - Dentro del `AnimatedContainer`, hay una sección adicional que se expande o contrae en función del estado de `isExpanded`.
   - Contiene un `ExpansionTile` que muestra los detalles de los departamentos de la ubicación.

## horarioCard.dart
**Definición del Widget `HorarioCard`:**
   - El widget `HorarioCard` hereda de `StatelessWidget` y se utiliza para mostrar información sobre un título y un horario.

**Método `build`:**
   - Construye la interfaz de usuario de la tarjeta de horario.
   - Utiliza un `Card` para crear la tarjeta con un borde redondeado y una elevación para un aspecto tridimensional.
   - Incluye un `ListTile` que muestra el título y el horario.

**Personalización del Contenido:**
   - El `ListTile` tiene contenido de título y subtítulo que muestran el título y el horario proporcionados.

## eventosCard.dart
**Definición del Widget `EventosCard`:**
   - El widget `EventosCard` hereda de `StatefulWidget` y se utiliza para mostrar información detallada sobre un evento, incluyendo su título, fecha, ubicación, descripción e imagen.

**Método `build`:**
   - Construye la interfaz de usuario de la tarjeta de evento.
   - La tarjeta tiene una imagen que puede expandirse y contraerse según el estado de `isExpanded`.
   - Incluye un título y una fecha dentro de un `ListTile`.

**Método `onTap`:**
   - El widget responde a toques en la tarjeta.
   - Cuando se toca la tarjeta, cambia el estado de `isExpanded` para expandir o contraer la imagen y la descripción.

**Contenido Adicional Expansible:**
   - Dentro del `AnimatedContainer`, hay una sección adicional que se expande o contrae en función del estado de `isExpanded`.
   - Contiene la descripción del evento, que es una vista de desplazamiento única (`SingleChildScrollView`) para manejar el contenido largo.

# Components

## ubicacion_selector.dart
El propósito de este código en Dart es definir un widget llamado `UbicacionSelector` que muestra un selector de ubicaciones y botones para crear una ruta o limpiar la selección. Este widget se utiliza para permitir al usuario elegir ubicaciones de origen y destino, y luego realizar acciones como crear una ruta entre esas ubicaciones o limpiar las selecciones.
Las principales características y funcionalidades del widget son las siguientes:
- El widget `UbicacionSelector` toma varios callbacks y funciones como parámetros para manejar las interacciones y actualizaciones relacionadas con las ubicaciones y las acciones.
- Dentro del widget, hay dos `DropdownUbication` 
- Cuando se selecciona una ubicación de origen o destino, se invocan las funciones `updateOrigin` o `updateDestino`, respectivamente.
- Se muestran botones "Limpiar" y "Crear Ruta" que ejecutan las funciones `onCleanPressed` y `onCreatePressed`, respectivamente, cuando se presionan.

- En general, el widget `UbicacionSelector` crea una interfaz de usuario que permite al usuario seleccionar ubicaciones de origen y destino, y luego realizar acciones específicas (como crear una ruta) basadas en esas selecciones.

## dropdownUbication.dart
El propósito de este código es implementar un widget personalizado llamado `DropdownUbication` que muestra un menú desplegable (dropdown) para seleccionar ubicaciones. Este widget se utiliza para proporcionar una interfaz de usuario interactiva para elegir una ubicación de una lista de edificios o lugares disponibles. Cuando el usuario selecciona una ubicación en el menú desplegable, se actualiza el estado y se ejecuta una función `updateData` proporcionada por el componente padre para comunicar la selección.

# Constants

# Models

# Providers

# Screens

## ubicaciones.dart
La clase Ubicaciones se encarga de mostrar una lista de ubicaciones en forma de tarjetas personalizadas, filtrando las ubicaciones según una consulta de búsqueda y manejando la interacción con las ubicaciones. Cada tarjeta de ubicación contiene detalles como el título, el subtítulo, las áreas y una imagen, y puede abrirse cuando se hace clic en ella mediante la función onOpenLocation.

**Clase Ubicaciones**:
- La clase Ubicaciones toma dos parámetros obligatorios en su constructor: items (una lista de mapas con detalles de ubicaciones) y onOpenLocation (una función para abrir una ubicación específica).
La clase crea un estado (_UbicacionesState) para gestionar los cambios en la interfaz de usuario.

**Método build:**
- El método build se encarga de construir la interfaz de usuario de la lista de ubicaciones.
Utiliza Provider.of<SearchQueryProvider>(context) para acceder al estado del proveedor SearchQueryProvider y obtener la consulta de búsqueda actual.

**Lista de Ubicaciones:**
- Utiliza un ListView.builder para crear una lista de ubicaciones. Cada ubicación se muestra en una tarjeta personalizada (UbicacionCard).
Itera sobre la lista widget.items y construye las tarjetas UbicacionCard correspondientes.

**Filtrado de Ubicaciones por Consulta de Búsqueda:**
- Comprueba si la consulta de búsqueda no está vacía y si el título, el subtítulo, las áreas y el grupo de búsqueda relacionado no contienen la consulta de búsqueda.
- Si la consulta de búsqueda no coincide con ninguno de estos campos, se devuelve un Container vacío para ocultar la ubicación de la lista.

**Manejo de Búsqueda Rápida:**
- Comprueba si la consulta de búsqueda es corta (menos de 3 caracteres) y si el título no coincide exactamente con la consulta.
- Si se cumplen estas condiciones, se devuelve un Container vacío para ocultar la ubicación.

**Renderización de la Tarjeta de Ubicación:**
- Si la ubicación pasa los filtros de búsqueda, se crea una instancia de UbicacionCard con los detalles correspondientes y se devuelve.

## horarios.dart
**Definición de la Clase Horarios:**
- La clase Horarios hereda de StatefulWidget y se utiliza para mostrar horarios y opciones de selección.
- Tiene tres listas _list1, _list2 y _days que contienen opciones para seleccionar (edificios, aulas y días de la semana).
- Inicializa _selectedItem1, _selectedItem2 y _selectedDay con los primeros elementos de las listas.

**Método build:**
- Construye la interfaz de usuario de la página de horarios.
- Crea un Container con opciones de selección (ListWheelScrollView) para edificios, aulas y días.
- Muestra una lista de tarjetas HorarioCard (aunque actualmente muestra la misma información para todas las tarjetas).

**Método _buildListWheelScrollView:**
- Construye un ListWheelScrollView personalizado con íconos y texto.
- Cada opción en la lista es una fila con un ícono y texto, que se pueden seleccionar mediante desplazamiento.

**Método initState:**
- Inicializa _selectedDay, _selectedItem1 y _selectedItem2 con los primeros elementos de las listas.

**Actualizaciones de Selección:**
- Cada vez que se selecciona un elemento en las opciones de desplazamiento (ListWheelScrollView), el estado se actualiza usando setState.

**Construcción de la Lista de Tarjetas:**
- Utiliza ListView.builder para mostrar una lista de tarjetas HorarioCard, aunque actualmente muestra la misma información para todas las tarjetas.

## eventos.dart
**Clase Eventos:**
- La clase Eventos es un widget Stateless que muestra una lista de tarjetas de eventos.
- Toma una lista de mapas (items) que contiene detalles de eventos como título, fecha, ubicación, descripción, etc.

**Método build:**
- Construye la interfaz de usuario de la página de eventos.
- Utiliza un ListView.builder para crear una lista de tarjetas de eventos.
- Para cada elemento en items, crea una tarjeta EventosCard con los detalles correspondientes.

**Tarjetas de Eventos:**
- Utiliza el constructor EventosCard para crear tarjetas de eventos con detalles de título, fecha, ubicación, descripción y una URL de imagen de demostración.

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