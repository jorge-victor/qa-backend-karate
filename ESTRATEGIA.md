# Estrategia de Automatización – API ServeRest

## Enfoque
La suite se construyó con **Karate DSL** porque integra en un mismo lenguaje declarativo (Gherkin extendido) la ejecución HTTP, las aserciones, la validación de esquemas JSON y el manejo de datos. Esto reduce la curva de adopción para QA y elimina la capa de step definitions que se requiere en otros frameworks BDD.

## Patrones aplicados

1. **Separación por endpoint**: cada operación CRUD vive en su propio `.feature`. Esto facilita ejecución parcial, lectura y mantenimiento.
2. **Background reutilizable**: cada feature define `url baseUrl` y carga schemas/helpers en su `Background`, evitando repetición.
3. **Helpers JS para datos**: `data-helper.js` centraliza la generación de usuarios únicos (combinando timestamp + random) para evitar colisiones entre corridas y escenarios paralelos.
4. **Schemas tipados**: `usuario-schema.js` declara la forma esperada de cada respuesta usando los marcadores nativos de Karate (`#string`, `#number`, `#array`). Las aserciones se hacen con `match contains`, lo que valida estructura y tipos sin acoplarse al orden o a campos extra.
5. **Runner JUnit 5 (`@Karate.Test`)**: `UsuariosRunner` expone un método por feature, permitiendo correr la suite completa o cualquier feature individual desde IDE o CLI.
6. **Setup-acción-verificación dentro del feature**: en escenarios como buscar/actualizar/eliminar se crea primero el recurso (POST), se ejecuta la operación bajo prueba y se valida con un GET posterior. Esto garantiza que cada escenario es autocontenido y no depende del estado previo del entorno.

## Cobertura

Se cubren los cinco endpoints del reto con **casos positivos y negativos** en cada uno. Para POST se incluye además un `Scenario Outline` que recorre los cuatro campos requeridos (`nome`, `email`, `password`, `administrador`) garantizando que el contrato del API responda 400 ante cada omisión.

## Validación de respuestas

Tres niveles de validación combinados:

- **Status code**: `Then status 200|201|400`.
- **Schema**: `match response contains schemas.<nombre>` para tipos y estructura.
- **Valor exacto**: `match response.message == '...'` para verificar mensajes de negocio.

## Datos de prueba

ServeRest es un entorno público compartido, por lo que **no se confía en datos preexistentes**. Cada escenario crea sus propios usuarios con email único (`qa.<random><timestamp>@test.com`), opera sobre ellos y, cuando aplica, los elimina. No hay contaminación cruzada entre ejecuciones.

## Reporte

Karate genera un HTML rico en `target/karate-reports/karate-summary.html` con request, response, headers y assertions por step — suficiente para evidencia de QA y para debugging sin necesidad de herramientas externas.

## Escalabilidad

- Agregar un nuevo endpoint = agregar un `.feature` y un método `@Karate.Test` en el runner.
- Cambiar el entorno = editar `karate-config.js` y/o pasar `-Dkarate.env=...`.
- Reutilizar autenticación o flujos comunes = mover a una feature compartida y llamarla con `call read(...)`.
