# Random Reversi — Frontend Web

> **ES:** Cliente web oficial de **Random Reversi**, una reinvención multijugador en tiempo real del clásico Reversi/Othello con modos 1v1, 4 jugadores (*todos contra todos*), partidas contra IA, 15 habilidades especiales y sistema competitivo ELO/RR.  
> **EN:** Real-time multiplayer web client for **Random Reversi** featuring 1v1, 4-player free-for-all, and vs-AI modes, 15 special board abilities, and an ELO/RR competitive ranking system. Built with React 18, TypeScript, Vite 6, REST + JWT, and native WebSockets.

Proyecto desarrollado en un equipo de **8 personas** dentro de la asignatura *Proyecto Software* (Grado en Ingeniería Informática, Universidad de Zaragoza — organización [`UNIZAR-30226-2026-12`](https://github.com/UNIZAR-30226-2026-12)). Este repositorio es mi fork personal de portfolio correspondiente al cliente **Frontend Web**.

---

## Características principales

- **Modos de juego:**
  - **Duelo 1 vs 1** (tablero 8×8) online en tiempo real o contra **IA**.
  - **Todos contra todos de 4 jugadores — 1v1v1v1** (tablero 16×16).
  - **Salas públicas, salas privadas por invitación a amigos y partidas pausadas/reanudables.**
- **Mecánica *Random Reversi*:** Casillas sorpresa (`?`) repartidas por el tablero que otorgan **15 habilidades especiales** (*Bomba*, *Poner/Quitar ficha fija*, *Girar ficha rival*, *Ficha libre*, *Gravedad en 4 direcciones*, *Cambiar colores*, *Saltar/Perder turno*, *Robar/Intercambiar/Dar habilidad*).
- **Progresión competitiva y social:**
  - Sistema de puntuación **ELO / RR** con **arenas temáticas dinámicas** (Madera, Hielo, Fuego y Cuarzo) y **Ranking Global**.
  - **Perfil y estadísticas avanzadas** separadas por modo (1v1 y 4P): *winrate*, rachas, pico de RR, némesis, víctima frecuente y enfrentamientos directos (*Head-to-Head*).
  - **Sistema social:** gestión de amigos, solicitudes, chat privado entre amigos y chat en tiempo real dentro de la partida.
  - **Personalización:** subida de avatar propio o selección predefinida y estilos de fichas/tablero por modo de juego.

---

## Stack técnico

| Área | Tecnologías |
| :--- | :--- |
| **Core & UI** | React 18, TypeScript 5, CSS3 modularizado (sin librerías externas de componentes) |
| **Build & Dev Server** | Vite 6 (`@vitejs/plugin-react`) |
| **Comunicación Backend** | API REST (`fetch` nativo con interceptor y autenticación **JWT Bearer**) + **WebSockets nativos** |
| **Testing** | Vitest 4, React Testing Library, `jsdom` |
| **Despliegue** | Docker *multi-stage* (`node:18-alpine` → `nginx:alpine`) + **Nginx** como servidor SPA y *reverse proxy* |

---

## Arquitectura del proyecto

```text
Frontend-Web/
├── src/
│   ├── assets/        # Recursos gráficos de tableros, arenas, avatares e iconografía de habilidades
│   ├── components/    # Modales reutilizables (Auth, Selección de modo, Confirmación) y chat in-game
│   ├── config/        # Configuración de arenas temáticas, avatares y estilos de fichas
│   ├── pages/         # Vistas principales (Home, MainMenu, OnlineGame, WaitingRoom, GameBoard1v1,
│   │                  # GameBoard1v1v1v1, Profile, Ranking, Friends, Customization, Rules)
│   ├── services/      # Cliente HTTP REST centralizado (api.ts) y resolución dinámica de WebSockets
│   ├── shell/         # Raíz SPA (App.tsx), estado global de sesión/navegación y canal WS de notificaciones
│   └── styles/        # Hojas de estilo CSS organizadas por páginas y componentes
├── tests/             # Suites unitarias y de componentes (Vitest + Testing Library)
├── docs/              # Documentación técnica interna e integración con el backend
├── scripts/           # Utilidades auxiliares para entorno Docker en Windows
├── Dockerfile         # Build multi-etapa para producción
└── nginx.conf         # Configuración SPA y proxy inverso (/api/, /ws/, /uploads/)
```

### Integración con el Backend

- **REST (`/api/*`):** Autenticación JWT (`HS256`), gestión de perfil/avatares (`multipart/form-data`), estadísticas/H2H, ranking global, amigos/chat y ciclo de vida de salas.
- **WebSockets (`/ws/*`):**
  - `/ws/notifications?token={jwt}`: notificaciones globales en tiempo real (invitaciones a duelo, respuestas y cierre/expulsión de salas).
  - `/ws/play/{gameId}?token={jwt}`: sincronización de estado en sala de espera, movimientos del tablero (1v1 y 1v1v1v1), uso de habilidades y chat de partida.

*(Más detalles sobre contratos y rutas en [`docs/CONEXION_BACKEND.md`](docs/CONEXION_BACKEND.md)).*

---

## Ejecución del proyecto

> **Requisito importante:** Para disponer de autenticación, matchmaking, persistencia y partidas online es necesario tener levantado el servicio de backend de la organización: **`UNIZAR-30226-2026-12/Backend`** (escuchando por defecto en `http://localhost:8081` en local o como servicio `reversi_backend:8000` en la red de Docker).

### 1. Desarrollo local

Requisitos: **Node.js 18+** y **npm**.

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo en http://localhost:3000
# (Vite redirige automáticamente /api, /ws y /uploads a localhost:8081)
npm run dev

# Ejecutar la suite de tests
npm test -- --run   # ejecución única (o `npm run test:run`)
npm test            # modo watch interactivo

# Generar build de producción en dist/
npm run build
```

### 2. Despliegue con Docker

El [`Dockerfile`](Dockerfile) compila la aplicación estática y la sirve mediante Nginx en el puerto `80`, enrutando `/api/`, `/ws/` y `/uploads/` hacia `http://reversi_backend:8000`:

```bash
# Construir imagen del frontend
docker build -t random-reversi-web .

# Ejecutar contenedor (requiere compartir red Docker con `reversi_backend`)
docker run --rm -p 8080:80 random-reversi-web
```

Si utilizas el `docker-compose.yml` global del proyecto junto al repositorio `Backend`, basta con ejecutar `docker compose up -d --build`.

---

## Mi aportación en el equipo

Este proyecto fue construido de forma colaborativa por un equipo de **8 estudiantes** repartidos entre Backend, Frontend Web, Cliente Móvil e IA. Dentro del subequipo de **Frontend Web** (donde realicé 30 commits como [`sesko22`](https://github.com/rubenpuyuelo)), mis responsabilidades reales fueron:

1. **Lógica interactiva del juego 1v1, sistema de habilidades y co-desarrollo 4P:**
   - Implementación en cliente de la mecánica jugable de *Random Reversi* en `GameBoard1v1.tsx` (validación de movimientos en las 8 direcciones, volteo de fichas, casillas sorpresa `?`, arenas dinámicas según ELO/RR y lógica de las 15 habilidades especiales), así como el co-desarrollo e iteración de la vista multijugador para 4 jugadores (`GameBoard1v1v1v1.tsx`).
2. **Módulos de Perfil/Estadísticas, Ranking Global, modo IA y estabilidad WebSocket:**
   - Desarrollo completo e integración con la API REST de la pantalla de **Perfil, estadísticas competitivas y ajustes de cuenta** (`Profile.tsx`) y de la pantalla de **Ranking Global** (`Ranking.tsx`).
   - Integración en frontend de la creación y arranque de **partidas contra la IA** desde el menú principal (`MainMenu.tsx`, `GameModal.tsx`).
   - Corrección de errores de sincronización y desconexión de WebSockets en la transición entre sala de espera (`WaitingRoom.tsx`) y tablero de juego.
3. **Auditoría e implementación transversal de Accesibilidad Web (a11y):**
   - Endurecimiento de accesibilidad a lo largo de **23 componentes y pantallas**: *focus trap* y control por teclado (`Escape` / `Tab`) en modales y diálogos de alerta (`Modal.tsx`, `App.tsx`), enlace *skip-to-content*, títulos de documento dinámicos por pantalla, atributos ARIA, estados `aria-live` y mejoras de foco en formularios, chat en partida (`InGameChat.tsx`) y tableros.
4. **Liderazgo del rediseño visual integral (UI/UX):**
   - Renovación visual completa a pantalla completa y maquetación CSS responsive de las vistas de la aplicación (Inicio, Menú Principal, Autenticación, Amigos, Personalización, Perfil, Jugar Online, Ranking, Reglas, Sala de Espera 2P/4P y Tableros 1v1/4P), integrando los nuevos *assets* e iconografía de habilidades.

> *Nota de autoría:* Otras partes valiosas de este repositorio —como la configuración de despliegue con Docker/Nginx, la suite de tests automatizados en Vitest o funcionalidades específicas como el chat entre amigos y las partidas pausadas— fueron desarrolladas por mis compañeros de equipo, tal y como refleja el historial de commits del repositorio.

---

## Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más información.
