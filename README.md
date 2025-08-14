# api rest crud de usuarios en go

esta es una api rest escrita en go que permite gestionar usuarios (crear, leer, actualizar y eliminar) usando una base de datos mysql. incluye manejo de errores y respuestas en formato json.

## características

- **framework router:** [gorilla/mux](https://github.com/gorilla/mux) para el enrutamiento de endpoints.
- **base de datos:** mysql.
- **formato de respuesta:** json.
- **métodos implementados:**
  - listar todos los usuarios.
  - obtener un usuario por id.
  - crear usuario.
  - actualizar usuario.
  - eliminar usuario (retorna los datos eliminados).

---

## instalación

1. **clonar el repositorio**
   ```bash
   git clone https://github.com/Choqlito-dev/app-crud-golang.git
   cd app-crud-golang
   ```
