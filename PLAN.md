# PLAN.md — Sodería Reparto

Ritmo estimado: 1–1,5 h por día, unas 10–12 semanas. Cada etapa termina con un **hito**
que se puede mostrar y se sube a GitHub. Al cerrar una etapa, actualizar
"Estado actual" en `CLAUDE.md`.

---

## Etapa 0 — Setup (semana 1)
- [x] Crear repo y estructura `api/`, `app/`, `docs/`
- [x] `docker-compose.yml` con MySQL + API
- [x] Express con endpoint `GET /health`
- [ ] Proyecto Expo creado, corriendo en el celular con Expo Go
- [ ] Completar "Cómo levantar el proyecto" en `CLAUDE.md`

**Hito:** `docker compose up` levanta la API y la app abre en el celular.

## Etapa 1 — Backend base (semanas 2–3)
- [ ] Migraciones de todas las tablas del modelo
- [ ] Seed: ~100 clientes ficticios en barrios de Santa Fe, 14 recorridos, productos, usuarios demo
- [ ] Auth con JWT y roles
- [ ] Endpoints: clientes, recorridos, paradas (con inserción por orden decimal)
- [ ] Tests con Jest + Supertest para auth y paradas

**Hito:** la API devuelve el recorrido de "lunes mañana" con las paradas ordenadas.

## Etapa 2 — App: recorrido del día (semana 4)
- [ ] Navegación (Expo Router)
- [ ] Login
- [ ] Elegir recorrido (día + turno), sugiriendo el actual
- [ ] Lista de paradas en orden
- [ ] Ficha del cliente: dirección, notas, productos habituales, saldo

**Hito:** un repartidor entra y ve su recorrido en orden.

## Etapa 3 — Mapa (semana 5)
- [ ] Decidir librería de mapas y registrar la decisión
- [ ] Pines numerados por orden
- [ ] Línea del recorrido con OSRM
- [ ] "Próxima parada" destacada + botón para abrir en Google Maps

**Hito:** mapa con el recorrido dibujado y navegación a la próxima parada.

## Etapa 4 — Entregas y cuenta corriente (semana 6)
- [ ] Registrar entrega: productos, cantidades y forma de pago
- [ ] Generar movimientos (cargo y pago) en el backend
- [ ] Cálculo de saldo e imputación FIFO de pagos
- [ ] Marcar paradas como entregadas en la lista y el mapa
- [ ] Tests de la lógica de saldos

**Hito:** se completa un recorrido entero y los saldos quedan bien.

## Etapa 5 — Modo sin señal (semanas 7–8)
- [ ] Descargar el recorrido del día a SQLite
- [ ] Leer siempre desde SQLite en la app
- [ ] Cola (outbox) de entregas y clientes nuevos con UUID
- [ ] Sincronización al detectar conexión; manejo de errores y reintentos
- [ ] Indicador de "pendiente de sincronizar"

**Hito:** con el modo avión activado se hace el recorrido completo, y al volver la señal todo se sincroniza.

## Etapa 6 — Cliente nuevo en el recorrido (semana 9)
- [ ] Formulario con ubicación GPS actual
- [ ] Elegir recorrido y "después de X"
- [ ] Funciona sin señal (pasa por la outbox)

**Hito:** se agrega un cliente entre dos paradas y aparece en el orden correcto.

## Etapa 7 — Panel admin y conciliación (semanas 10–11)
- [ ] Pantallas admin: clientes, recorridos, saldos, transferencias a confirmar
- [ ] Generar CSV de banco ficticio en `docs/` (con coincidencias y no coincidencias)
- [ ] Importar CSV y proponer coincidencias (titular asociado → nombre → monto)
- [ ] Confirmar / ignorar; guardar titular asociado al confirmar
- [ ] Tests del algoritmo de matching

**Hito:** se sube el CSV, la mayoría se concilia, y en una segunda importación los titulares aprendidos se reconocen solos.

## Etapa 8 — Calidad y presentación (semana 12)
- [ ] GitHub Actions: tests en cada push
- [ ] Deploy de la API + base de datos demo
- [ ] Versión web de Expo publicada con usuario demo
- [ ] README: problema, capturas/GIFs, diagrama de arquitectura, decisiones técnicas
      (offline, orden decimal, conciliación), cómo correrlo
- [ ] Video de demo de 2 minutos
- [ ] Agregar al CV y LinkedIn

**Hito:** un reclutador entiende y prueba el proyecto sin instalar nada.

---

## Para después (fuera del alcance inicial)
- Reordenar paradas arrastrando
- Historial por cliente y reportes
- Cobro por QR / link de Mercado Pago con webhooks
- Pipeline de datos sobre las entregas (conexión con la ruta de data engineering)
