# CLAUDE.md — Contexto del proyecto

> Leé este archivo completo antes de cada sesión. Al terminar una sesión, actualizá
> las secciones **Estado actual** y **Registro de decisiones**.

## Qué es

App mobile para repartidores de una sodería con reparto a domicilio (nombre provisorio:
**Sodería Reparto**). Resuelve el problema de capacitar a un repartidor nuevo: no conoce
el orden de las paradas, dónde queda cada cliente ni qué deja en cada casa.

**Es un proyecto de portfolio para el CV, no se va a usar en producción.** Está basado en
requerimientos relevados con el dueño de una sodería real. Todos los datos son ficticios
(seed). Prioridad: que se vea bien en una demo de 2 minutos y que el código y el README
muestren decisiones de ingeniería.

## Quién lo desarrolla

Julián, desarrollador full-stack (JS, React, Node, PHP/Symfony, MySQL, Docker). Es su
**primera app mobile**. Quiere aprender, no solo tener el código:
- Explicar el porqué de cada decisión antes del cómo.
- Ir paso a paso; preferir que él escriba el núcleo de la lógica y Claude guíe y revise.
- Respuestas en español.

## Stack

| Capa | Tecnología |
|---|---|
| App (repartidor + admin) | React Native + Expo (JavaScript) |
| Mapas | A definir: `react-native-maps` (requiere API key de Google en Android) o MapLibre + OpenStreetMap |
| Línea del recorrido | OSRM (servidor público de demo) |
| Almacenamiento local / offline | `expo-sqlite` |
| Backend | Node.js + Express |
| Base de datos | MySQL |
| Auth | JWT, roles `repartidor` y `admin` |
| Infra local | Docker Compose (MySQL + API) |
| Tests | Jest + Supertest (API) |
| CI | GitHub Actions |
| Deploy demo | Servicio gratuito, a definir |

El panel de admin vive en la **misma app Expo** (pantallas visibles con rol `admin`) y se
publica también como versión web con Expo para la demo.

## Estructura del repo

```
/
├── CLAUDE.md
├── PLAN.md
├── docker-compose.yml
├── api/            # Express + MySQL
│   ├── src/
│   ├── db/         # migraciones y seed
│   └── tests/
├── app/            # Expo
│   └── src/
└── docs/           # diagramas, capturas, CSV de banco de ejemplo
```

## Glosario del dominio

- **Recorrido**: combinación de día de la semana + turno (mañana/tarde). Hay ~14.
  No está asignado a un repartidor fijo: lo hace quien vaya ese día.
- **Parada**: un cliente dentro de un recorrido, con un orden. Un cliente puede estar en
  varios recorridos.
- **Entrega**: lo que se dejó en una parada un día concreto (productos y cantidades) y
  cómo se pagó: `efectivo`, `transferencia` o `a_cuenta`.
- **Cuenta corriente**: todos los clientes la tienen. Saldo = suma de movimientos.
- **Movimiento**: `cargo` (entrega) o `pago` (efectivo / transferencia).
- **Titular asociado**: nombre o CUIT de quien transfiere en nombre de un cliente
  (esposa, hijo, empresa). Se usa para conciliar automáticamente.
- **Conciliación**: cruzar los movimientos de un extracto bancario (CSV) con los clientes.

## Reglas de negocio

1. **Orden de paradas**: campo `orden` decimal, numerado de 10 en 10. Insertar entre dos
   paradas = promedio de sus órdenes. Renumerar solo si los huecos se agotan.
2. **Cliente nuevo**: cualquier repartidor lo puede cargar desde la calle; se toma la
   ubicación por GPS y se elige recorrido + "después de X".
3. **Pagos**: se imputan al cliente, no a una entrega. Cancelan primero las deudas más
   viejas (FIFO). Los clientes pueden pagar días o semanas después.
4. **Transferencias**: quedan `a_confirmar` hasta que el admin las concilia.
5. **Conciliación**: el admin sube un CSV del banco; la app propone coincidencias por
   titular asociado, nombre y monto. Al confirmar una coincidencia nueva, se guarda el
   titular como asociado al cliente, así la próxima vez el match es automático.
6. **Offline**: al iniciar el turno se descarga el recorrido del día a SQLite. Entregas y
   clientes nuevos se guardan localmente en una cola (outbox) y se sincronizan al volver
   la señal. Los registros usan UUID generados en el cliente para evitar conflictos.

## Modelo de datos (borrador)

- `usuarios` (id, nombre, email, password_hash, rol)
- `clientes` (id, nombre, direccion, lat, lng, telefono, notas, activo)
- `titulares_asociados` (id, cliente_id, nombre, cuit)
- `productos` (id, nombre, precio)
- `recorridos` (id, dia_semana, turno)
- `paradas` (id, recorrido_id, cliente_id, orden DECIMAL)
- `entregas` (id UUID, cliente_id, recorrido_id, usuario_id, fecha, forma_pago)
- `entrega_items` (id, entrega_id, producto_id, cantidad, precio_unitario)
- `movimientos` (id UUID, cliente_id, tipo, monto, medio, estado, fecha, entrega_id NULL)
- `importaciones_banco` (id, archivo, fecha, usuario_id)
- `movimientos_banco` (id, importacion_id, fecha, monto, titular, cuit, concepto,
  estado: `pendiente` | `conciliado` | `ignorado`, movimiento_id NULL)

## Convenciones

- Código (variables, funciones) en inglés; tablas, dominio y UI en español, según este glosario.
- Commits en español, formato `tipo: descripción` (feat, fix, docs, test, refactor, chore).
- Una rama por etapa del PLAN; merge a `main` al cumplir el hito.
- Nunca datos reales de clientes en el repo.

## Cómo levantar el proyecto

Requisitos: Docker Desktop, Node.js LTS, app Expo Go en el celular.

```bash
cp .env.example .env        # completar contraseñas
docker compose up --build   # levanta MySQL + API
# verificar: http://localhost:3000/health  →  {"status":"ok","db":"ok"}
```

App: _(completar al crear el proyecto Expo)_

## Estado actual

- **Etapa:** 0 — Setup (en curso)
- **Último avance:** repo creado; estructura `api/`, `app/`, `docs/`; docker-compose con MySQL 8.4 + API Express 5 con `GET /health` que verifica la conexión a la base.
- **Próximo paso:** probar `docker compose up` en Windows; crear el proyecto Expo en `app/` y abrirlo con Expo Go.
- **Bloqueos / dudas abiertas:** elegir librería de mapas.

## Registro de decisiones

| Fecha | Decisión | Motivo |
|---|---|---|
| 2026-12-03 | Expo en vez de PWA | Offline y GPS más confiables; suma "mobile" al CV |
| 2026-12-03 | Cuenta corriente para todos los clientes | Unifica efectivo, transferencia y fiado |
| 2026-12-03 | Conciliación por CSV en vez de integración bancaria | No hay open banking operativo en Argentina; el banco no es Mercado Pago |
| 2026-12-03 | Orden decimal de 10 en 10 | Insertar paradas sin renumerar todo |
| 2026-12-03 | Admin dentro de la misma app | Un solo código; demo web con Expo |
