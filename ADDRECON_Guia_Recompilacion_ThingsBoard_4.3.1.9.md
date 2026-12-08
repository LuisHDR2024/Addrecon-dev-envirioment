# ADDRECON — Guía para recompilar ThingsBoard y regenerar la imagen Docker

**Última actualización:** 6 de diciembre de 2026  
**Versión del código fuente:** ThingsBoard CE 4.3.1.9  
**Imagen final deseada:** `addrecon:4.3.1.9`

Esta guía registra el procedimiento validado durante la preparación del entorno. Sirve como contexto para futuras sesiones de ChatGPT y como checklist para recompilar después de modificar el código.

---

## 1. Entorno de desarrollo

- Entorno: VS Code Dev Container conectado a Docker Desktop mediante WSL2.
- Usuario habitual del contenedor: `vscode`.
- Directorio del repositorio: `/workspaces/thingsboard/source`.
- Frontend Angular: `/workspaces/thingsboard/source/ui-ngx`.
- Docker está disponible desde el Dev Container. No instalar Docker dentro del contenedor.
- Docker daemon observado: Docker Desktop, 12 CPUs y aproximadamente 7.68 GiB de memoria disponibles.

Antes de compilar, entrar al repositorio:

```bash
cd /workspaces/thingsboard/source
```

## 2. Versión y personalizaciones que deben preservarse

La versión comprobada en los POM es **4.3.1.9**.

Existe una modificación local que no debe perderse:

```text
common/transport/mqtt/src/main/java/org/thingsboard/server/transport/mqtt/adaptors/JsonMqttAdaptor.java
```

Cambios realizados:

1. `convertToPostTelemetry`: intenta interpretar el payload como JSON. Si no es JSON válido, lo envuelve como `{"mqtt": payload}`. Si el JSON es un array o un valor primitivo en vez de un objeto, también lo envuelve bajo `mqtt`.
2. `convertToPublish`: publica `rpcRequest.getParams().getBytes(UTF8)` en lugar de serializar el objeto `rpcRequest` completo como JSON.

**No sobrescribir, revertir ni descartar estos cambios.** Antes de cada compilación, revisar `git status` y conservar cualquier modificación local intencional.

```bash
git status --short
git diff -- common/transport/mqtt/src/main/java/org/thingsboard/server/transport/mqtt/adaptors/JsonMqttAdaptor.java
```

Después de nuevos cambios, conviene guardar un commit o un parche fuera del contenedor antes de hacer operaciones de limpieza.

## 3. Estado del frontend

El frontend de producción ya se compiló correctamente y se comprimió:

```bash
cd /workspaces/thingsboard/source/ui-ngx
yarn compress
```

Resultados observados el 6 de diciembre de 2026:

- Angular production build completado correctamente.
- Salida en `ui-ngx/target/generated-resources/public`.
- `yarn compress` comprimió 241 archivos `.br` y `.gz`.
- La carpeta generada ocupaba aproximadamente 63 MB antes de compresión.

Para reutilizar esos recursos en compilaciones posteriores sin reconstruir Angular, usar:

```text
-Dskip.ui.build=true
```

**Advertencia crítica:** no ejecutar `mvn clean`, `mvn clean install`, `build.sh` ni borrar carpetas `target` si se pretende reutilizar el frontend generado. `build.sh` incluye `clean` y además omite el empaquetado que necesitamos.

Si en el futuro se modifica el frontend, entonces sí habrá que volver a compilarlo y comprimirlo, y después regenerar la imagen. En ese caso no usar `-Dskip.ui.build=true` durante la compilación del frontend.

## 4. Configuración Maven y Docker descubierta

Las propiedades comunes están definidas en `msa/pom.xml`:

| Propiedad | Valor observado |
|---|---|
| `pkg.deb.phase` | `package` por defecto |
| `docker.repo` | `thingsboard` por defecto |
| `docker.version.tag` | `${project.version}` |
| `docker.base.image` | `thingsboard/openjdk25:trixie-slim` |
| `dockerfile.skip` | `true` por defecto |

En `msa/tb-node/pom.xml`:

| Propiedad | Valor |
|---|---|
| `pkg.name` | `thingsboard` |
| `docker.name` | `tb-node` |
| `pkg.installFolder` | `/usr/share/thingsboard` |

El Dockerfile está en:

```text
msa/tb-node/docker/Dockerfile
```

El Dockerfile instala el paquete Debian `thingsboard.deb`; no copia directamente un JAR. El paquete se genera desde el módulo `application` y se copia al contexto Docker de `msa/tb-node/target`.

El Docker build se ejecuta en la fase Maven `pre-integration-test`. Por eso se usa `install`, que alcanza esa fase.

## 5. Comando usado para construir la imagen

Este es el comando utilizado para compilar `tb-node`, sus dependencias, generar el paquete Debian y construir la imagen ADDRECON, reutilizando el frontend ya generado:

```bash
cd /workspaces/thingsboard/source

MAVEN_OPTS="-Xmx3g" mvn -T2 \
  -Ppackaging \
  -pl msa/tb-node \
  -am \
  install \
  -Dskip.ui.build=true \
  -DskipTests \
  -Dpkg.skip.bootjar=false \
  -Dpkg.skip.deb=false \
  -Dpkg.skip.rpm=true \
  -Dpkg.skip.zip=true \
  -Dpkg.deb.phase=package \
  -Ddockerfile.skip=false \
  -Ddocker.repo=addrecon \
  -Ddocker.name=tb-node \
  -Ddocker.version.tag=4.3.1.9
```

### Por qué hay parámetros aparentemente redundantes

- `-Ppackaging`: activa explícitamente el perfil de empaquetado.
- `-Dskip.ui.build=true`: evita ejecutar de nuevo el build de Angular/Yarn.
- `-Dpkg.deb.phase=package`: importante porque `skip.ui.build=true` activa un perfil de `msa/pom.xml` que, de otro modo, cambia esa fase a `none`.
- `-Dpkg.skip.bootjar=false` y `-Dpkg.skip.deb=false`: solicitan explícitamente los artefactos necesarios.
- `-Ddockerfile.skip=false`: habilita las ejecuciones que construyen y etiquetan la imagen.
- `-pl msa/tb-node -am`: selecciona el módulo `tb-node` y los módulos requeridos por sus dependencias, en lugar de construir todos los microservicios.
- `-Ddocker.repo=addrecon`: cambia el repositorio de imagen de `thingsboard` a `addrecon`.

El comando **no contiene `clean`**.

## 6. Etiqueta corta de imagen ADDRECON

El build de Maven etiqueta la imagen como:

```text
addrecon/tb-node:4.3.1.9
addrecon/tb-node:latest
```

Para crear además el nombre corto deseado:

```bash
docker tag addrecon/tb-node:4.3.1.9 addrecon:4.3.1.9
```

Verificar:

```bash
docker image ls | grep addrecon
```

La imagen principal que se desea utilizar es:

```text
addrecon:4.3.1.9
```

## 7. Verificaciones posteriores al build

Primero comprobar que Maven terminó con:

```text
BUILD SUCCESS
```

Después:

```bash
test -f application/target/thingsboard.deb && echo "Paquete DEB encontrado"
test -f msa/tb-node/target/thingsboard.deb && echo "DEB copiado al contexto Docker"
docker image inspect addrecon/tb-node:4.3.1.9
docker image inspect addrecon:4.3.1.9
```

Si la etiqueta corta todavía no existe, ejecutar el `docker tag` del apartado anterior.

Para inspeccionar las imágenes:

```bash
docker image ls | grep -E 'addrecon|thingsboard'
```

## 8. Qué hacer cuando se modifique el código en el futuro

### Caso A: cambio solo en backend Java

1. Editar el código.
2. Revisar `git status` y confirmar que se conservan las personalizaciones.
3. Ejecutar el comando Maven del apartado 5, manteniendo `-Dskip.ui.build=true`.
4. Si el build termina correctamente, volver a crear la etiqueta corta con `docker tag`.
5. Verificar la imagen.

### Caso B: cambio en frontend Angular

1. Compilar Angular desde `ui-ngx`.
2. Ejecutar `yarn compress`.
3. Regresar al directorio raíz.
4. Ejecutar la compilación Maven sin `-Dskip.ui.build=true`, para que Maven procese el frontend actualizado. Revisar cuidadosamente los perfiles de empaquetado antes de hacerlo, ya que `skip.ui.build` afecta también a la fase Debian.
5. Construir y etiquetar la imagen.

No mezclar un frontend antiguo con cambios que se esperaba que aparecieran en la interfaz.

### Caso C: cambio en Dockerfile o configuración de empaquetado

Revisar primero:

```text
msa/tb-node/docker/Dockerfile
msa/tb-node/pom.xml
msa/pom.xml
```

El Dockerfile filtrado y copiado al contexto se genera en `msa/tb-node/target` durante Maven. No editar únicamente una copia generada dentro de `target`; modificar el archivo fuente correspondiente.

## 9. Precauciones y diagnóstico

- No usar `mvn clean` si se quiere conservar el frontend ya generado.
- No ejecutar `build.sh` sin revisar su contenido: la versión examinada ejecuta `clean` y `-Dpkg.skip=true`.
- No asumir que `dockerfile.skip` está desactivado: por defecto es `true`.
- Si falla la creación del `.deb`, revisar `application/target/thingsboard.deb` y la fase `pkg.deb.phase`.
- Si no se ejecuta `docker build`, revisar que `-Ddockerfile.skip=false` esté presente.
- Si falla Docker durante `apt-get update` o `apt-get install`, comprobar la conectividad del daemon/construcción a los repositorios Debian.
- Si Maven informa que falta el frontend, comprobar que existe `ui-ngx/target/generated-resources/public` y que no se eliminó ningún `target`.
- Si se cambia la versión del proyecto, actualizar `-Ddocker.version.tag` y el nombre de la etiqueta corta.
- El Dockerfile usa Java 25 (`thingsboard/openjdk25:trixie-slim`); no sustituir la imagen base por Java 17 sin verificar compatibilidad con esta versión del código.

## 10. Contexto breve para pegar en una futura conversación

Puedes pegar este bloque al iniciar una nueva sesión:

> Estoy desarrollando ADDRECON sobre ThingsBoard CE 4.3.1.9 en un VS Code Dev Container. El repositorio está en `/workspaces/thingsboard/source` y Docker funciona desde el contenedor mediante Docker Desktop/WSL2. Ya compilé el frontend Angular de producción y ejecuté `yarn compress`; los recursos están en `ui-ngx/target/generated-resources/public`. Quiero conservarlos y, para cambios solo de backend, compilar sin `clean` y con `-Dskip.ui.build=true`.
>
> La imagen se construye desde `msa/tb-node/docker/Dockerfile`, que instala `application/target/thingsboard.deb`. El módulo Docker es `msa/tb-node` y el nombre es `tb-node`. En `msa/pom.xml`, `dockerfile.skip` es `true` por defecto y `pkg.deb.phase` es `package`. Al saltar UI se activa un perfil que cambia la fase Debian a `none`, por lo que el comando debe incluir `-Dpkg.deb.phase=package`. La compilación usada es `mvn -T2 -Ppackaging -pl msa/tb-node -am install` con los parámetros completos documentados aquí. Se construye `addrecon/tb-node:4.3.1.9` y luego se etiqueta como `addrecon:4.3.1.9`.
>
> Hay una modificación local intencional en `common/transport/mqtt/src/main/java/org/thingsboard/server/transport/mqtt/adaptors/JsonMqttAdaptor.java`: el adaptador admite payload MQTT no JSON y publica los parámetros RPC como bytes UTF-8. No revertirla. Antes de sugerir comandos, revisar el estado actual de Git y confirmar qué targets y artefactos existen. No ejecutar `mvn clean` ni `build.sh` sin evaluar el efecto sobre el frontend compilado.

---

**Nota sobre el estado del build:** al momento de crear esta guía, el comando Maven de la sección 5 ya había sido iniciado en la terminal. Esta guía no confirma que haya terminado correctamente. Registrar el resultado real (`BUILD SUCCESS` o el error) después de que finalice.
