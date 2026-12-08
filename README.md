# SUG — Sistema Unificado de Gamificación

SUG es una aplicación educativa web que permite aprender y practicar contenidos mediante preguntas organizadas por **temas** y **niveles**. Incluye una guía de estudio por tema y elementos de gamificación para seguir el progreso: puntaje, logros y ranking.

## ¿Qué ofrece?

- Registro e inicio de sesión de usuarios.
- Navegación por temas y niveles de dificultad.
- Modo de juego con preguntas que todavía no fueron respondidas por el usuario.
- Modo de práctica para volver a intentar preguntas ya respondidas.
- Corrección de respuestas y acumulación de puntos por respuestas correctas.
- Perfil de usuario y seguimiento del progreso.
- Guías de estudio asociadas a los temas.
- Logros que se desbloquean al alcanzar determinados puntajes y ranking de usuarios.

## Tecnologías

- **Lenguaje:** Ruby 2.7.5.
- **Aplicación web:** Sinatra y vistas ERB.
- **Persistencia:** ActiveRecord con SQLite.
- **Contenedores:** Docker y Docker Compose.
- **Pruebas:** RSpec.

## Requisitos

Para ejecutar con Docker:

- Docker.
- Docker Compose (comando `docker compose`).

Para ejecutar sin Docker, también se necesita Ruby 2.7.5 y Bundler.

## Instalación y ejecución con Docker

El backend y el archivo `docker-compose.yml` se encuentran en `src/`. Desde la raíz del repositorio:

```bash
cd src
docker compose up --build
```

La aplicación quedará disponible en [http://localhost:4567](http://localhost:4567). Para detenerla, presioná `Ctrl+C` o ejecutá `docker compose down` en otra terminal desde `src/`.

### Preparar la base de datos

El proyecto usa SQLite. Si necesitás crear o actualizar el esquema y cargar los datos iniciales, desde `src/` ejecutá:

```bash
docker compose run --rm app bundle exec rake db:migrate db:seed
```

## Ejecución local sin Docker

Desde la carpeta `src/`, instalá las dependencias y levantá el servidor:

```bash
bundle install
bundle exec rake db:migrate db:seed
bundle exec rackup --host 0.0.0.0 -p 4567
```

Abrí [http://localhost:4567](http://localhost:4567) en el navegador.

## Cómo usar la aplicación

1. Creá una cuenta o iniciá sesión.
2. Elegí un tema y consultá los niveles disponibles.
3. Iniciá el modo de juego para responder preguntas pendientes.
4. Revisá la devolución de cada respuesta y acumulá puntos al contestar correctamente.
5. Consultá la guía del tema o usá el modo de práctica para repasar preguntas respondidas.
6. Revisá tu perfil, tus logros y tu posición en el ranking.

## Pruebas

Con la aplicación levantada mediante Docker, ejecutá RSpec desde `src/`:

```bash
docker compose exec app bundle exec rspec
```

También podés correrlas sin Docker:

```bash
cd src
bundle exec rspec
```

## Estructura del proyecto

```text
.
├── doc/                 # Especificación de requisitos (SRS)
├── IS/                  # Material relacionado con la materia
└── src/
    ├── controllers/     # Rutas y lógica de la aplicación
    ├── db/              # Esquema, migraciones y datos iniciales
    ├── models/          # Usuarios, temas, preguntas, respuestas y logros
    ├── spec/            # Pruebas con RSpec
    ├── styles/          # Recursos estáticos y estilos
    ├── views/           # Vistas ERB
    ├── Dockerfile
    ├── docker-compose.yml
    └── Gemfile
```

## Documentación

La especificación de requisitos del proyecto está disponible en [`doc/SRS_Proyecto.pdf`](doc/SRS_Proyecto.pdf).

## Participantes

- Buchieri Giovanni
- Guzman Uriel
- Vazquez Santiago

## Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
