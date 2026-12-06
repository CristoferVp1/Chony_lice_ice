# Chony Li Ice · módulo web con Spring Boot

**Evidencia GA7-220501096-AA3-EV01. Codificación de módulos del software stand-alone, web y móvil.**

**Aprendiz:** Cristofer Villa Pérez · **Ficha:** 3336097

**Programa:** Análisis y Desarrollo de Software · **Institución:** SENA

**Fecha:** 6 de diciembre de 2026

Aplicación web para registrar, consultar, buscar, editar y eliminar productos del sistema POS **Chony Li Ice**. Esta versión continúa el proyecto de AA2-EV02 y aplica **Spring Boot, Spring MVC y Thymeleaf**, conservando los campos y la tabla de productos del módulo anterior. Incluye código comentado, pruebas automatizadas y el historial de Git local.

**Decisión de alcance:** se desarrolla la alternativa **web** del enunciado. No es necesario interpretar el título como una obligación de construir tres aplicaciones: la instrucción pide escoger el proyecto móvil o web. Spring Boot es el framework seleccionado para esta propuesta; el aprendiz debe verificar que corresponda a los frameworks admitidos en su componente formativo, cuya lista no se adjuntó.

**Pendiente para completar la entrega:** publicar el proyecto en el repositorio de GitHub del aprendiz y escribir su URL real en `ENLACE_REPOSITORIO.txt`. El archivo identifica este pendiente; no contiene un enlace inventado.

## 1. Iniciar el proyecto

Descomprime la entrega y abre la carpeta **CRISTOFER_VILLA_PEREZ_AA3_EV01**. Para ejecutar el archivo preparado necesitas **Java 17 o 21** disponible en el equipo. Compruébalo en una terminal:

```powershell
java -version
```

En Windows, abre **`ejecutar-demo.bat`**. También puedes iniciar desde la terminal de la carpeta del proyecto:

```powershell
java -jar ejecutable/chony-li-ice-framework.jar
```

Espera al mensaje de inicio y visita:

[http://127.0.0.1:8080/productos](http://127.0.0.1:8080/productos)

Para detenerla, presiona **Ctrl+C** en la terminal. El servidor está configurado para escuchar en `127.0.0.1`, en el equipo local. Si el puerto está ocupado, inicia con otro:

```powershell
$env:APP_PORT = "8081"
java -jar ejecutable/chony-li-ice-framework.jar
```

Después abre [http://127.0.0.1:8081/productos](http://127.0.0.1:8081/productos). La variable afecta a la terminal donde la configuras. No necesitas instalar Tomcat ni H2 por separado.

### Ejecutar desde el código fuente

Para compilar o modificar necesitas **JDK 17 o 21**, que incluye el compilador `javac`. El proyecto incorpora **Maven Wrapper** (`mvnw`, `mvnw.cmd` y `.mvn/wrapper/`): descarga la versión de Maven configurada, sin que tengas que instalarla manualmente. La primera compilación requiere internet para resolver las dependencias. Spring Boot 3.5 requiere Java 17 como mínimo. [1]

En PowerShell, dentro de la carpeta que contiene `pom.xml`:

```powershell
javac -version
.\mvnw.cmd -version
.\mvnw.cmd spring-boot:run
```

En Linux o macOS utiliza `./mvnw spring-boot:run`; si el ZIP no conservó el permiso de ejecución, aplica `chmod +x mvnw` una vez. También puedes usar tu instalación de Maven 3.9 o posterior sustituyendo el wrapper por `mvn`.

Puedes editar el proyecto con VS Code, IntelliJ IDEA o Spring Tool Suite. **Git** se necesita para revisar los commits y publicar tus cambios; compruébalo con `git --version`.

### Base de demostración

El perfil predeterminado es `demo`, con una base **H2 persistente** en `datos/`. Al abrir el módulo por primera vez, registra un producto como el siguiente:

| Campo | Ejemplo |
| --- | --- |
| Nombre | Helado de vainilla |
| Categoría | Helados |
| Precio de venta, COP | 5000.00 |
| Cantidad | 20 |
| Marca | Chony Li Ice |
| Estado | Activo |

Los datos se conservan al detener y volver a iniciar desde la misma carpeta. No ejecutes dos instancias simultáneas sobre el mismo archivo de H2. Este perfil no copia información desde MySQL ni hacia MySQL.

## 2. Recorrido de demostración

1. Abre **Registrar producto**, completa los campos y guarda.
2. Comprueba que aparece en el catálogo y búscalo por nombre, categoría o marca.
3. Abre **Editar**, cambia el precio o la cantidad y guarda. Verifica el cambio en el listado.
4. Envía un formulario incompleto o con un valor negativo para revisar la validación. Los errores deben permitir corregir los valores sin registrar datos inválidos.
5. Abre **Eliminar** y revisa la confirmación. Cancela para conservar el registro o confirma para retirarlo.
6. Cierra e inicia otra vez la aplicación para comprobar que los productos conservados siguen disponibles.

La eliminación confirmada es **física**: retira la fila de esta tabla académica. El sistema todavía no relaciona productos con ventas históricas.

El resumen del catálogo corresponde a los **resultados de la búsqueda actual**. Muestra referencias, unidades y valor a precio de venta, calculado como `precio × cantidad`. Ese valor no representa el costo de inventario ni la utilidad.

## 3. Compilar, probar y ejecutar el JAR

Ejecuta:

```powershell
.\mvnw.cmd clean verify
```

Maven compila y ejecuta las pruebas incluidas. Consulta los resultados reales de esta preparación, su motor de base de datos y sus límites en [docs/PRUEBAS.md](docs/PRUEBAS.md), junto con `evidencias/`. Los reportes nuevos de tu propia ejecución se generan en `target/`.

**Resultado de esta versión:** 37 casos web con H2, 37 con MySQL real y 3 pruebas de cálculos, sin fallos. También se verificó la persistencia al reiniciar el JAR mediante `scripts/verificar_jar.py`. El informe distingue los casos ejecutados de las entradas MySQL omitidas cuando ese motor no se habilita.

Tras una construcción correcta, ejecuta el archivo empaquetado:

```powershell
java -jar target/chony-li-ice-framework.jar
```

Esta forma inicia la misma aplicación web y su servidor embebido. El JAR necesita Java; no es una aplicación móvil ni un instalador de Windows. La copia preparada en `ejecutable/` facilita el primer inicio; si modificas el código, vuelve a compilar y ejecuta la versión nueva de `target/`.

`.\mvnw.cmd clean` elimina los resultados de compilación de `target/`. No elimina los datos de la demostración, que están en `datos/`.

## 4. Usar la base MySQL del proyecto anterior

La tabla mantiene el esquema **`pos_chony_li_ice_modulo.productos`**. Con MySQL 8.0.16 o posterior, abre `sql/base_datos.sql` en MySQL Workbench y ejecútalo. El script crea los objetos si no existen y no borra registros. Si ya tienes una tabla con estructura diferente, debes revisar esa diferencia antes de usarla: `CREATE TABLE IF NOT EXISTS` no modifica una tabla existente.

Puedes ejecutar después `sql/datos_ejemplo.sql`, que agrega productos de ejemplo cuando no encuentra sus nombres. Es opcional.

En PowerShell configura la conexión e inicia el perfil `mysql`:

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/pos_chony_li_ice_modulo"
$env:DB_USER = "root"
$claveLocal = Read-Host "Contraseña de MySQL" -AsSecureString
$env:DB_PASSWORD = [System.Net.NetworkCredential]::new('', $claveLocal).Password
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=mysql"
```

Ajusta el usuario, el puerto y el nombre de esquema si tu instalación usa otros valores. También puedes ejecutar el JAR compilado con las mismas variables:

```powershell
java -jar target/chony-li-ice-framework.jar --spring.profiles.active=mysql
```

Verifica los datos desde Workbench:

```sql
SELECT id, nombre, categoria, precio, cantidad, marca, estado
FROM pos_chony_li_ice_modulo.productos
ORDER BY id DESC;
```

El perfil MySQL no importa datos de H2 ni ejecuta una migración automática del esquema. Las contraseñas se proporcionan mediante el entorno; no forman parte del código ni del repositorio.

## 5. Archivos principales

| Elemento | Ubicación | Responsabilidad |
| --- | --- | --- |
| Configuración de construcción | `pom.xml` | Dependencias de Spring Boot, compilación y empaquetado. |
| Maven Wrapper | `mvnw`, `mvnw.cmd`, `.mvn/wrapper/` | Descarga y ejecuta la versión de Maven configurada. |
| Ejecución preparada | `ejecutable/chony-li-ice-framework.jar` | Aplicación compilada para iniciar con Java. |
| Inicio de la aplicación | `src/main/java/com/chonyliice/pos/PosAplicacion.java` | Arranque de Spring Boot. |
| Modelo | `src/main/java/com/chonyliice/pos/modelo/Producto.java` | Producto y reglas de sus campos. |
| Formulario | `src/main/java/com/chonyliice/pos/dto/ProductoFormulario.java` | Datos recibidos y restricciones de validación. |
| Repositorio JDBC | `src/main/java/com/chonyliice/pos/repositorio/ProductoRepositorio.java` | Consultas SQL parametrizadas con `JdbcTemplate`. |
| Servicio | `src/main/java/com/chonyliice/pos/servicio/ProductoServicio.java` | Operaciones y reglas del módulo. |
| Controlador web | `src/main/java/com/chonyliice/pos/web/ProductoControlador.java` | Rutas, formularios y selección de vistas. |
| Configuración web | `src/main/java/com/chonyliice/pos/config/` | Protección de formularios y configuración de seguridad. |
| Plantillas HTML | `src/main/resources/templates/` | Listado, formulario, confirmación y errores. |
| Recursos visuales | `src/main/resources/static/` | Estilos de la interfaz. |
| Configuración de perfiles | `src/main/resources/application*.properties` | Entornos demo y MySQL. |
| Scripts MySQL | `sql/` | Esquema y datos de ejemplo. |
| Pruebas | `src/test/` | Comprobaciones reproducibles del módulo. |
| Trazabilidad | [docs/ARQUITECTURA_Y_TRAZABILIDAD.md](docs/ARQUITECTURA_Y_TRAZABILIDAD.md) | Antecedentes, decisiones y correspondencia con la evidencia. |
| Estándares | [docs/ESTANDARES_CODIFICACION.md](docs/ESTANDARES_CODIFICACION.md) | Nombres, organización, comentarios y reglas de código. |
| Publicación | [docs/GUIA_GITHUB.md](docs/GUIA_GITHUB.md) | Creación del remoto y actualización del enlace. |

Spring MVC recibe las solicitudes HTTP y Thymeleaf genera el HTML de las pantallas. [2] `JdbcTemplate` conserva el acceso por JDBC y administra la ejecución de SQL y sus recursos. [3] El proyecto no depende de JSP ni de un Tomcat instalado por separado.

## 6. Versionamiento y entrega

El repositorio local conserva el historial del módulo JDBC y de la versión con servlets de AA2-EV02. Revísalo con:

```powershell
git log --oneline
git status
```

Publica en GitHub siguiendo [docs/GUIA_GITHUB.md](docs/GUIA_GITHUB.md), completa `ENLACE_REPOSITORIO.txt` con la URL real y registra el cambio con Git. El instructor debe tener acceso al repositorio.

Vuelve a comprimir la carpeta completa con el nombre:

```text
CRISTOFER_VILLA_PEREZ_AA3_EV01.zip
```

El paquete final debe contener los archivos del proyecto y el enlace actualizado. El ZIP preparado antes de tener la URL requiere ese último ajuste para cumplir todos los lineamientos de entrega.

## 7. Solución de problemas

| Situación | Revisión |
| --- | --- |
| No se reconoce `java` o `javac` | Comprueba la instalación de Java o del JDK; abre una terminal nueva después de ajustar `PATH`. |
| No se encuentra `mvnw.cmd` | Entra a la carpeta que contiene `pom.xml` y usa el prefijo `.\` en PowerShell. |
| Maven usa un Java distinto | Revisa `.\mvnw.cmd -version`; debe utilizar JDK 17 o 21. |
| No se descargan dependencias | Revisa conexión a internet y configuración de proxy de tu red. |
| El puerto está ocupado | Detén la otra aplicación o cambia `APP_PORT`. |
| H2 informa un archivo ocupado | Cierra otras instancias que usan `datos/`. |
| No conecta a MySQL | Revisa servicio, puerto, usuario, contraseña, esquema y perfil `mysql`. |
| Formulario rechazado con 403 | Vuelve al catálogo y abre un formulario nuevo; la sesión o el token pueden haber vencido. |
| Error de datos con 422 | Corrige los campos señalados y vuelve a guardar. |
| Producto no encontrado con 404 | El registro puede haber sido eliminado desde otra pestaña. Vuelve al catálogo. |

## 8. Alcance de esta evidencia

El módulo cubre **catálogo y existencias básicas**. No incluye ventas, facturación, caja, autenticación de usuarios, roles, stock mínimo ni movimientos transaccionales de inventario. Spring Security se utiliza para proteger formularios contra solicitudes entre sitios y configurar cabeceras; no se implementa un inicio de sesión. La ejecución prevista es local y académica.

## Fuentes técnicas

[1] Spring. Requisitos de Spring Boot 3.5: <https://docs.spring.io/spring-boot/3.5/system-requirements.html>.

[2] Spring. Serving Web Content with Spring MVC: <https://spring.io/guides/gs/serving-web-content/>.

[3] Spring. JDBC core classes: <https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html>.

Consulta: 6 de diciembre de 2026. Las versiones fijadas para construir el proyecto se encuentran en `pom.xml`.
