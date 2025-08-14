Conversor de Monedas

Aplicación Java (Maven) de consola para convertir montos entre monedas en tiempo real, utilizando una API de tipos de cambio. Pensada para ser sencilla de ejecutar, extensible y fácil de mantener.

Características

Conversión entre múltiples monedas (por ejemplo: USD, EUR, MXN, ARS, etc.).

Obtención de tipos de cambio en tiempo real mediante una API pública.

Arquitectura simple y clara para facilitar pruebas y mantenimiento.

Proyecto gestionado con Maven, lo que simplifica la compilación y empaquetado.

Requisitos

Java 17 o superior (ajusta según tu pom.xml).

Maven 3.8+.

Conexión a Internet para consultar la API de tipos de cambio.

Configuración
Clona el repositorio:
git clone https://github.com/Yeashua7/conversor-monedas.git
cd conversor-monedas


Revisa el archivo pom.xml para confirmar la versión de Java y dependencias.

Configura la clave de API (si aplica). Si el proyecto utiliza una API que requiere token, define una variable de entorno, por ejemplo:

export EXCHANGE_API_KEY="tu_token"


y en el código o pom.xml referencia esta variable según corresponda.

Compilación y ejecución

Compilar y ejecutar pruebas:

mvn clean test


Ejecutar la aplicación (ejemplo con clase principal):

mvn clean package
java -jar target/conversor-monedas-1.0.0.jar


Nota: ajusta el nombre del JAR según la versión definida en el pom.xml.

Uso

Al iniciar, la aplicación solicitará:

Moneda de origen (ej. USD).

Moneda de destino (ej. EUR).

Monto a convertir (ej. 100).

La aplicación consultará el tipo de cambio actual y mostrará el resultado de la conversión.

Estructura del proyecto
conversor-monedas/
├─ pom.xml
└─ src/
   └─ main/
      └─ java/
         └─ com/
            └─ ejemplo/
               └─ CurrencyConverter.java

Calidad y buenas prácticas

.gitignore configurado para Java/IntelliJ (/target, .idea, *.iml, etc.).

Código formateado y con convenciones estándar de Java.

Dependencias gestionadas con Maven con versiones fijas para reproducibilidad.

Roadmap

Añadir soporte para múltiples proveedores de tasas de cambio y fallback.

Cache local de tasas por periodo corto para reducir llamadas a la API.

Internacionalización de mensajes (i18n).

Publicar como imagen Docker para ejecución rápida.

Contribución

Las contribuciones son bienvenidas. Para colaborar:

Crea un fork del repositorio.

Crea una rama feature: git checkout -b feature/mi-mejora.

Envía un Pull Request describiendo los cambios y el porqué.

Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo LICENSE para más detalles.
