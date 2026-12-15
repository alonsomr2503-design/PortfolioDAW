# Tomcat: componentes e instalación

## 1. Componentes

- **Catalina**: es el contenedor de servlets, es decir, el núcleo de Tomcat. Gestiona el ciclo de vida de los componentes (Server, Service, Engine, Host, Context) y ejecuta los servlets. Su configuración principal es `server.xml`.
- **Coyote**: es el conector HTTP/AJP. Escucha en un puerto (8080 por defecto), recibe las peticiones de los clientes, las traduce a objetos `Request`/`Response` y se las pasa a Catalina.
- **Jasper**: es el motor de JSP. Compila las páginas `.jsp` a servlets Java y las recompila si cambian. El código generado se guarda en el directorio `work`.
- **Manager**: es una aplicación web (`/manager`) para desplegar, recargar, detener y repasar aplicaciones.
- **Host Manager** (`/host-manager`): permite crear y administrar hosts virtuales. Ambos requieren un usuario con rol definido en `tomcat-users.xml`.

## 2. Estructura de directorios

| Directorio | Contenido |
|---|---|
| `bin` | Scripts de arranque y parada (`startup.sh`, `shutdown.sh`, `catalina.sh`) |
| `conf` | Configuración (`server.xml`, `web.xml`, `tomcat-users.xml`, `context.xml`) |
| `webapps` | Aplicaciones desplegadas (`.war` o carpetas) |
| `lib` | Librerías `.jar` compartidas (servlet-api, jasper, etc.) |
| `logs` | Registros (`catalina.out`, `localhost.log`, `access_log`) |
| `work` / `temp` | Código JSP compilado y archivos temporales |

## 3. Flujo interno

1. El cliente envía una petición HTTP al puerto del **conector Coyote**.
2. Coyote la procesa y la entrega al **Engine** de Catalina.
3. El Engine elige el **Host** según el nombre de dominio.
4. El Host elige el **Context** (la aplicación) según la ruta de la URL.
5. El Context pasa la petición por filtros y la dirige al **Wrapper/Servlet** correspondiente. Si es una JSP, Jasper la compila antes.
6. La respuesta vuelve por el mismo camino hasta el cliente.

**Despliegue:** al colocar un `.war` en `webapps`, el Host lo descomprime y crea el Context automáticamente (*autoDeploy*). También se puede desplegar desde el Manager.

## 4. Instalación en Ubuntu

Pasos probados en Ubuntu 22.04/24.04 (la versión del paquete puede variar; comprueba con `apt search tomcat`):

```bash
sudo apt update
sudo apt install default-jdk -y
sudo apt install tomcat10 tomcat10-admin -y   # admin incluye Manager y Host Manager
sudo systemctl enable --now tomcat10
sudo systemctl status tomcat10
```

Para probarlo, abre `http://localhost:8080`. Si usas el firewall:

```bash
sudo ufw allow 8080
```

Para acceder al Manager, añade en `/etc/tomcat10/tomcat-users.xml`:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="admin" password="TuClaveSegura" roles="manager-gui,admin-gui"/>
```

Luego reinicia el servicio:

```bash
sudo systemctl restart tomcat10
```

## 5. Resumen

Tomcat es un servidor de aplicaciones Java formado por varios componentes. **Catalina** es el contenedor de servlets que gestiona aplicaciones y peticiones; sus librerías están en `/usr/share/tomcat10/lib` y su configuración en `/etc/tomcat10/server.xml`. **Coyote** es el conector que recibe las peticiones HTTP en el puerto 8080 y se define en `server.xml`. **Jasper** compila las páginas JSP a servlets; está en los `.jar` de `/usr/share/tomcat10/lib` y genera su código en `/var/lib/tomcat10/work`. **Manager** y **Host Manager** son aplicaciones web de administración (despliegue de apps y hosts virtuales), instaladas con el paquete `tomcat10-admin` en `/usr/share/tomcat10-admin` y protegidas por `/etc/tomcat10/tomcat-users.xml`. Las aplicaciones se despliegan en `/var/lib/tomcat10/webapps`, los scripts están en `/usr/share/tomcat10/bin` y los registros en `/var/log/tomcat10`.
