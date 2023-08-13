# Aspectos a tener cuenta

Para la realización de este proyecto hemos integrado diversos servicios para ofrecer una experiencia completa a los usuarios, incluyendo funcionalidades de geolocalización. La Libreria [FlutterMap](https://docs.fleaflet.dev/) utiliza varios servicios para la ejecucion de un mapa dinamico. 

Esta libreria obtiene "tiles" ( refieriendo a las pequeñas imágenes cuadradas que componen un mapa en línea), estas imágenes se cargan de manera dinámica a medida que el usuario navega por el mapa. Para cargar estos tiles se pueden utilizar diferentes servicios, esta aplicación utiliza un provedor de tiles, en este caso , Mapbox el cual tiene sus requisitos y costos para cargarlas. No obstante se pueden utilzar otros proveedores.

**Para cambiar el proveedor es necesario checar la documentación de [FlutterMap](https://docs.fleaflet.dev/layers/tile-layer), y de igual manera en cambiar el codigo en la seccion de screens, en mapa.dart** . 

## Presupuestos

Para Mapbox, es necesario crear una cuenta y monitorear el que las request de los tiles no sobreepasen el limite gratuito, el servicio se encuentra en Mapbox como [Static tiles API](https://www.mapbox.com/pricing#maps)

# Edición de Mapa

Para la edicion del mapa, se utiliza el servicio de [OpenStreetMap](https://www.openstreetmap.org) el cual es un proyecto colaborativo y una base de datos de mapas de todo el mundo, creados y mantenidos por una comunidad global de voluntarios.

Para editar un mapa en OpenStreetMap, primero es necesario crear una cuenta en OpenStreetMap, busca la ubicación que deseas editar y haz clic en "Editar". Utiliza las herramientas de edición para agregar carreteras, lugares y detalles. Puedes dibujar nuevas formas, mover puntos existentes y agregar nombres. Una vez que estés satisfecho con los cambios, añade un mensaje de edición que explique lo que has hecho y haz clic en "Guardar". Tus cambios serán revisados por la comunidad y, una vez aprobados, se reflejarán en el mapa para que todos los vean.

# Atribuciones

Cumplir con los requisitos de atribución también suele ser un requisito legal o de términos de uso en muchos casos, asegurando el uso adecuado de los datos y servicios proporcionados por terceros. Por lo tanto, es necesario cumplir con los requisitos de atribucion, en este caso, Openstreetmap y cualquier proveedor de tiles que se utilice.
