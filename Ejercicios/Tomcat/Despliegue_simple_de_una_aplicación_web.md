# Despliegue de una aplicación WAR en Apache Tomcat

**Alumno/a:** _(tu nombre)_
**Módulo:** DAW2
**Fecha:** _(fecha)_
**Aplicación:** Hello World JSP (`holamundo.war`)
**Carpeta de despliegue:** `/opt/tomcat/webapps/`

---

## 1. Generación del archivo WAR

Se crea la estructura de la aplicación con un `index.jsp` y un descriptor `WEB-INF/web.xml`:

```bash
mkdir -p ~/holamundo/WEB-INF
cd ~/holamundo

cat > index.jsp <<'EOF'
<%@ page contentType="text/html;charset=UTF-8" %>
<html>
<head><title>Hola Mundo</title></head>
<body>
  <h1>¡Hola Mundo desde Tomcat!</h1>
  <p>Fecha y hora del servidor: <%= new java.util.Date() %></p>
</body>
</html>
EOF

cat > WEB-INF/web.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee" version="6.0">
  <display-name>holamundo</display-name>
  <welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
  </welcome-file-list>
</web-app>
EOF
```

Se empaqueta con la herramienta `jar` del JDK:

```bash
jar -cvf ~/holamundo.war .
ls -l ~/holamundo.war
```

---

## 2. Despliegue en la carpeta `webapps`

Para observar el despliegue automático se usan dos terminales.

**Terminal 1:** log de Tomcat en directo (se deja abierto antes de copiar el WAR):

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

**Terminal 2:** copia del WAR a la carpeta que vigila Tomcat:

```bash
sudo cp ~/holamundo.war /opt/tomcat/webapps/
sudo chown tomcat:tomcat /opt/tomcat/webapps/holamundo.war
```

### Evidencia del despliegue automático

Mensajes aparecidos en el log al copiar el WAR:

Contenido de `webapps/` tras el despliegue (el `.war` y la carpeta descomprimida):

```bash
sudo ls -l /opt/tomcat/webapps/
sudo ls -R /opt/tomcat/webapps/holamundo
```

---

## 3. Pasos internos que realiza Tomcat

| Paso | Qué ocurre |
|---|---|
| 1. Detección | El `<Host>` revisa `appBase` periódicamente (cada ~10 s, `backgroundProcessorDelay`). Con `autoDeploy="true"` detecta el WAR nuevo |
| 2. Context path | Se deduce del nombre del archivo: `holamundo.war` → `/holamundo` |
| 3. Configuración | Lee `META-INF/context.xml` (si existe) y lo combina con `conf/context.xml` |
| 4. Descompresión | Con `unpackWARs="true"` extrae el contenido en `webapps/holamundo/` |
| 5. Creación del contexto | Instancia un `StandardContext` y un `WebappClassLoader` propio (clases aisladas por aplicación) |
| 6. Descriptores | Procesa `conf/web.xml` (global) y después `WEB-INF/web.xml` (de la app), además de anotaciones y librerías |
| 7. Arranque | Inicializa listeners, filtros y servlets (`load-on-startup`) y registra la URL `/holamundo/*` en el `Mapper` |
| 8. Finalización | Escribe `Deployment ... has finished in [xxx] ms` y la aplicación queda disponible |
| 9. Primera petición | El `JspServlet` compila `index.jsp` a `index_jsp.java` y a `index_jsp.class` en `work/`, y lo ejecuta |

Código generado a partir del JSP tras la primera petición:

```bash
sudo ls -R /opt/tomcat/work/Catalina/localhost/holamundo
```

---

## 4. Acceso a la aplicación

URL de acceso:

```
http://localhost:8080/holamundo/
```

Comprobación desde terminal:

```bash
curl -s http://localhost:8080/holamundo/
```

### Evidencia

![Aplicación en el navegador](https://github.com/user-attachments/assets/e0b8c29a-05c5-447a-849d-1d235e1a0dd9)

---

## 5. Repliegue de la aplicación (opcional)

```bash
sudo rm /opt/tomcat/webapps/holamundo.war
```

Tomcat detecta que el WAR ha desaparecido, repliega el contexto (`Undeploying context [/holamundo]`) y elimina la carpeta `holamundo/`.

---

