# Preguntas de aprendizaje

### 1. ¿Qué es una API REST y qué diferencia hay entre los métodos GET, POST, PUT y DELETE?
Es una interfaz que permite que un cliente (como una app o el navegador) se comunique con el servidor mediante HTTP usando rutas y JSON. `GET` solo lee o consulta datos; `POST` crea registros nuevos; `PUT` actualiza información que ya existe y `DELETE` la borra.

---

### 2. ¿Qué es un middleware en Express? Da un ejemplo de uno que hayas usado en la práctica.
Es una función intermediaria que intercepta la petición antes de que llegue a su ruta final para procesarla, validarla o registrar datos. En la práctica usé `express.json()` para interpretar los cuerpos en formato JSON y mi propio `logger.js` para imprimir en consola cada método y URL solicitada.

---

### 3. ¿Por qué usamos `.env` y por qué no debe subirse a GitHub?
Se usa para separar la configuración del entorno (como el puerto o el nombre de la base de datos) del código fuente. No se sube a GitHub por seguridad, ya que en proyectos reales guarda contraseñas, llaves de API y credenciales que quedarían expuestas si el repositorio es público.

---

### 4. ¿Qué diferencia hay entre los códigos 400, 404 y 409? ¿En qué caso de tu API usaste cada uno?
* **`400` (Bad Request):** El cliente mandó datos incompletos o mal formados; lo usé al intentar crear un libro sin título o autor, o un préstamo sin `libro_id` ni usuario.
* **`404` (Not Found):** El recurso buscado no existe; lo usé al pedir, editar o borrar un libro o préstamo con un ID inexistente.
* **`409` (Conflict):** La petición choca con una regla de negocio o restricción de la base de datos; lo usé al registrar un ISBN duplicado o al intentar prestar un libro que ya estaba ocupado.

---

### 5. ¿Qué es una llave foránea y qué problema resuelve en la relación libros-préstamos?
Es un campo en una tabla que apunta a la llave primaria de otra (`libro_id` en `prestamos` apuntando a `id` en `libros`). Evita inconsistencias: impide registrar un préstamo de un libro que no existe y bloquea que se borre un libro si tiene historial de préstamos.

---

### 6. ¿Qué ventajas tiene separar el código en rutas, controladores y modelos?
Mantiene el proyecto ordenado bajo el principio de responsabilidad única: las rutas solo reciben la URL, los controladores validan y deciden qué responder, y los modelos son los únicos que hablan con SQLite. Si mañana cambio de base de datos, solo modifico los modelos sin tocar el resto.

---

### 7. ¿Qué es una inyección SQL y cómo la evitaste (por ejemplo, con consultas parametrizadas)?
Es un ataque donde alguien mete código SQL malicioso dentro de los datos de entrada para manipular o borrar la base de datos. Lo evité usando signos de interrogación (`?`) como marcadores en `better-sqlite3` (`.prepare(...).run(parametros)`), lo que hace que SQLite trate los valores como texto plano y nunca como comandos ejecutables.

---

### 8. ¿Qué diferencia hay entre `git commit`, `git push` y un Pull Request?
`git commit` guarda una foto de mis cambios únicamente en mi computadora; `git push` sube esos commits a mi repositorio remoto en GitHub; y un **Pull Request** es una solicitud formal en GitHub para revisar y fusionar el código de una rama secundaria (`feature/prestamos`) hacia la rama principal (`main`).

---

### 9. ¿Qué dificultad fue la más grande de la práctica y cómo la resolviste?
Al principio tuve problemas en Windows al instalar `better-sqlite3` porque mi versión de Node.js intentaba compilar módulos nativos con `node-gyp` y fallaba, además de que en PowerShell las peticiones `curl` rompían las comillas del JSON. Lo resolví ajustando la compatibilidad del entorno/paquetes, usando `Invoke-RestMethod` para las pruebas en consola y apoyándome en la extensión REST Client con `requests.http`.

---

### 10. Si esta API fuera a producción, ¿qué le faltaría?
Le faltaría un sistema de autenticación y autorización (por ejemplo con JWT) para que no cualquiera pueda borrar libros o registrar préstamos, validación estricta de esquemas (como Zod), limitación de peticiones (*rate limiting*) contra abusos, pruebas automatizadas y migrar SQLite a un motor cliente-servidor robusto como PostgreSQL antes de desplegarla en la nube.
