# Aspectos a tener cuenta

Para la realización de este proyecto hemos integrado diversos servicios para ofrecer una experiencia completa a los usuarios, incluyendo funcionalidades de geolocalización. La Libreria [FlutterMap](https://docs.fleaflet.dev/) utiliza varios servicios para la ejecucion de un mapa dinamico. 

Esta libreria obtiene "tiles" ( refieriendo a las pequeñas imágenes cuadradas que componen un mapa en línea), estas imágenes se cargan de manera dinámica a medida que el usuario navega por el mapa. Para cargar estos tiles se pueden utilizar diferentes servicios, esta aplicación utiliza un provedor de tiles, en este caso , Mapbox el cual tiene sus requisitos y costos para cargarlas. No obstante se pueden utilzar otros proveedores.

**Para cambiar el proveedor es necesario checar la documentación de la [FlutterMap](https://docs.fleaflet.dev/), y de igual manera en el codigo en la seccion de screens, en mapa.dart** . 

## Presupuestos

Para Mapbox, es necesario crear una cuenta y monitorear el que las request de los tiles no sobreepasen el limite gratuito, el servicio se encuentra en Mapbox como [Static tiles API](https://www.mapbox.com/pricing#maps)

# Edición de Mapa

# Atribuciones
