# Archivos de configuración de Apache Tomcat

**Alumno/a:** Alonso
**Módulo:** DAW2
**Ruta de instalación (`CATALINA_HOME`):** `/opt/tomcat`

---

## 1. Localización de los archivos clave

La carpeta `/opt/tomcat/conf` pertenece al usuario `tomcat` y solo es accesible por él, por lo que hay que usar `sudo`:

```bash
sudo ls -l /opt/tomcat/conf/
```

![Listado de la carpeta conf](<img width="1654" height="314" alt="image" src="https://github.com/user-attachments/assets/532d92b7-93ab-4f38-a99e-03196936b736" />
)

Para localizar los cuatro archivos en todo el sistema:

```bash
sudo find / -type f \( -name server.xml -o -name web.xml -o -name tomcat-users.xml -o -name context.xml \) -path "*conf*" 2>/dev/null
```

![Resultado del comando find](<img width="1671" height="329" alt="image" src="https://github.com/user-attachments/assets/36ed0b23-c99a-4b45-a5b6-65d476121b35" />
)

Rutas obtenidas:

| Archivo | Ruta |
|---|---|
| server.xml | `/opt/tomcat/conf/server.xml` |
| web.xml | `/opt/tomcat/conf/web.xml` |
| tomcat-users.xml | `/opt/tomcat/conf/tomcat-users.xml` |
| context.xml | `/opt/tomcat/conf/context.xml` |

---

## 2. Función de cada archivo

### 2.1 `server.xml`: configuración del servidor

Archivo principal. Define la arquitectura de Tomcat como una jerarquía de elementos.

| Elemento | Qué configura |
|---|---|
| `<Server>` | El servidor completo y su puerto de apagado (8005) |
| `<GlobalNamingResources>` | Recursos JNDI globales (`UserDatabase`, DataSources) |
| `<Service>` | Agrupa conectores con un motor |
| `<Connector>` | Puertos y protocolos (HTTP 8080, AJP, HTTPS/SSL) |
| `<Engine>` | Motor que procesa las peticiones (`defaultHost`) |
| `<Realm>` | Mecanismo de autenticación |
| `<Host>` | Host virtual (`appBase`, `unpackWARs`, `autoDeploy`) |
| `<Valve>` | Filtros: logs de acceso, restricción por IP |

```bash
sudo grep -n "Connector port" /opt/tomcat/conf/server.xml
```

![Conector HTTP en server.xml](<img width="870" height="118" alt="image" src="https://github.com/user-attachments/assets/dfc11297-b311-44ee-9c8e-8e884bcb7d3f" />
)

### 2.2 `web.xml`: descriptor de despliegue global

Se aplica por defecto a **todas las aplicaciones**.

| Elemento | Qué configura |
|---|---|
| `<servlet>` / `<servlet-mapping>` | `DefaultServlet` (estáticos) y `JspServlet` (JSP) |
| `<mime-mapping>` | Tipos MIME por extensión |
| `<session-config>` | Tiempo de expiración de sesión (30 min por defecto) |
| `<welcome-file-list>` | Archivos de inicio (`index.html`, `index.jsp`) |
| `<filter>` | Filtros y parámetros de inicialización |

```bash
sudo grep -n "session-timeout" /opt/tomcat/conf/web.xml
```

![session-timeout en web.xml](<img width="897" height="63" alt="image" src="https://github.com/user-attachments/assets/0ef6c9ed-746b-4744-b201-3e29dfa505eb" />
)

### 2.3 `tomcat-users.xml`: usuarios y roles

Base de datos de usuarios para autenticación (la usan Manager y Host Manager).

| Elemento | Qué configura |
|---|---|
| `<role rolename="...">` | Roles (`manager-gui`, `admin-gui`, ...) |
| `<user username="..." password="..." roles="...">` | Usuarios, contraseña y roles asignados |

```bash
sudo cat /opt/tomcat/conf/tomcat-users.xml
```

![Contenido de tomcat-users.xml](<img width="967" height="879" alt="image" src="https://github.com/user-attachments/assets/0256b705-2c17-4021-b6f2-7346a9903a5c" />
)

![Contenido de tomcat-users.xml](<img width="976" height="574" alt="image" src="https://github.com/user-attachments/assets/08251f55-1cb6-4a56-9f8c-5ce1239cc643" />
)

### 2.4 `context.xml`: contexto por defecto

Configuración que se aplica a **todas las aplicaciones web**.

| Elemento | Qué configura |
|---|---|
| `<WatchedResource>` | Archivos cuyo cambio provoca recarga de la app |
| `<Resource>` | DataSources JDBC y recursos JNDI |
| `<Manager>` | Persistencia de sesiones |
| `<Valve>` / `<Parameter>` | Filtros y parámetros del contexto |

```bash
sudo grep -n "WatchedResource" /opt/tomcat/conf/context.xml
```

![WatchedResource en context.xml](<img width="886" height="114" alt="image" src="https://github.com/user-attachments/assets/5339cd26-a9e7-4e98-894f-fb7cebe2b678" />
)

---

## 3. Mapa de dependencias

```mermaid
flowchart TD
    S["server.xml<br/>Arquitectura y conectores"]
    U["tomcat-users.xml<br/>Usuarios y roles"]
    C["context.xml<br/>Contexto por defecto"]
    W["web.xml<br/>Descriptor global"]
    AC["META-INF/context.xml<br/>(de cada aplicación)"]
    AW["WEB-INF/web.xml<br/>(de cada aplicación)"]

    S -->|"Realm + UserDatabase"| U
    S -->|"Host / appBase"| C
    C -->|"WatchedResource"| W
    W -->|"roles de seguridad"| U
    AC -->|"sobrescribe"| C
    AW -->|"sobrescribe"| W
```

![Mapa de dependencias](img/07-mapa-dependencias.png)

### Explicación de las relaciones

1. **server.xml → tomcat-users.xml:** el recurso `UserDatabase` de `<GlobalNamingResources>` apunta a `conf/tomcat-users.xml` y el `<Realm>` lo usa para autenticar.
2. **server.xml → context.xml:** el `<Host>` despliega las aplicaciones de `webapps/` y crea un `<Context>` para cada una, que parte de `conf/context.xml`.
3. **context.xml → web.xml:** los `<WatchedResource>` vigilan `WEB-INF/web.xml` y `conf/web.xml`; si cambian, la aplicación se recarga.
4. **web.xml → tomcat-users.xml:** los `<security-constraint>` (p. ej. de Manager) exigen roles definidos en `tomcat-users.xml`.
5. **Archivos de la aplicación → globales:** `META-INF/context.xml` y `WEB-INF/web.xml` sobrescriben la configuración global solo para esa aplicación.

### Orden de precedencia (de menor a mayor)

1. `conf/web.xml` y `conf/context.xml`
2. `conf/Catalina/localhost/<app>.xml`
3. `WEB-INF/web.xml` y `META-INF/context.xml` de la aplicación

Comprobación de las relaciones:

```bash
sudo grep -n "UserDatabase" /opt/tomcat/conf/server.xml
```

![UserDatabase en server.xml](<img width="849" height="245" alt="image" src="https://github.com/user-attachments/assets/9c1b0fc5-3338-4f0f-a106-f5a7890d764e" />
)

---

## 4. Conclusión
