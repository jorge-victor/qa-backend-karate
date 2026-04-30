# Automatización QA – API Usuarios ServeRest con Karate DSL

Suite de pruebas automatizadas para la API de Usuarios de [ServeRest](https://serverest.dev/) usando **Karate DSL** sobre Maven y JUnit 5.

## Requisitos

- Java 17+ (`java -version`)
- Maven 3.8+ (`mvn -version`)
- Conexión a internet (la API pública vive en `https://serverest.dev`)

## Instalación

```bash
mvn clean install -DskipTests
```

## Ejecutar pruebas

```bash
# Toda la suite
mvn test

# Por feature individual (usando Karate options)
mvn test -Dtest=UsuariosRunner#listarUsuarios
mvn test -Dtest=UsuariosRunner#registrarUsuario
mvn test -Dtest=UsuariosRunner#buscarUsuario
mvn test -Dtest=UsuariosRunner#actualizarUsuario
mvn test -Dtest=UsuariosRunner#eliminarUsuario

# Por tag (si agregas @smoke, @negativo, etc.)
mvn test -Dkarate.options="--tags @smoke"
```

Reporte HTML generado por Karate en:

```
target/karate-reports/karate-summary.html
```

## Estructura del proyecto

```
backend-karate/
├── pom.xml
├── README.md
├── ESTRATEGIA.md
└── src/test/java/
    ├── karate-config.js                     # Config global (baseUrl, timeouts)
    └── com/qa/serverest/
        ├── UsuariosRunner.java              # Runner JUnit 5 con métodos por feature
        ├── helpers/
        │   └── data-helper.js               # Generación de datos únicos
        ├── schemas/
        │   └── usuario-schema.js            # Schemas para match contains
        └── usuarios/
            ├── listar-usuarios.feature      # GET /usuarios
            ├── registrar-usuario.feature    # POST /usuarios
            ├── buscar-usuario.feature       # GET /usuarios/{_id}
            ├── actualizar-usuario.feature   # PUT /usuarios/{_id}
            └── eliminar-usuario.feature     # DELETE /usuarios/{_id}
```

## Cobertura

CRUD completo sobre `/usuarios`, casos positivos y negativos en cada uno:

| Endpoint                  | Positivo                              | Negativo                                              |
|---------------------------|---------------------------------------|-------------------------------------------------------|
| `GET /usuarios`           | Listado completo, filtro `administrador` | Filtro por email inexistente devuelve `[]`         |
| `POST /usuarios`          | Registro 201                          | Email duplicado, campos requeridos, formato inválido  |
| `GET /usuarios/{_id}`     | Datos consistentes con el POST        | ID inexistente → 400                                  |
| `PUT /usuarios/{_id}`     | Actualización 200, creación 201       | Email ya registrado → 400                             |
| `DELETE /usuarios/{_id}`  | Eliminación 200 + verificación        | ID inexistente devuelve mensaje específico            |

## Reporte y debugging

- `target/karate-reports/` – HTML browseable con request/response por step
- `target/surefire-reports/` – XML para CI

## Variables de entorno

- `karate.env=local` para apuntar a `http://localhost:3000` (instancia local de ServeRest, opcional)
- Default: `dev` → `https://serverest.dev`
