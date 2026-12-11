# NYX Hotels — Reservación de cenas (frontend)

Sitio con el que los huéspedes del hotel NYX reservan cenas en los restaurantes, más un panel de administración. El huésped captura el código de su brazalete, ve a qué restaurantes tiene derecho y reserva fecha, horario y número de personas.

El backend (LoopBack 4) está en otro repositorio: la carpeta hermana `../nyxhotels-restaurant-reservation`. Su `CLAUDE.md` describe las reglas de negocio, los códigos de respuesta y la integración con el PMS. **Este frontend nunca llama al PMS (WinHotel) ni al proxy Fixie**: todo pasa por el backend.

## Stack

- Vue 3 con Vue CLI 4.5, Vuex 4 (módulo `auth`), vue-router 4 (modo history).
- Formularios con `vee-validate` 4 + `yup`.
- `vue-i18n` 9: español por defecto; también `en`, `fr`, `pt`, `ru`, en `src/locales/*.json`. Selector de idioma: `LocalSwitcher.vue`.
- Bootstrap 4, Font Awesome, `axios`, `export-from-json` (exporta CSV en el panel).

## Comandos

- `npm run serve`: servidor de desarrollo en el puerto 8081.
- `npm run build`: compila a `dist/`.
- `npm run lint`.

## Variables de entorno (`.env`, **guardado en git**)

| Variable | Uso |
|---|---|
| `VUE_APP_API` | URL base del backend **con `/` final**; el código concatena `API_URL + 'restaurants'`. |
| `VUE_APP_I18N_LOCALE` / `VUE_APP_I18N_FALLBACK_LOCALE` | Idioma inicial y de respaldo. |

Como el `.env` se versiona, no pongas secretos ahí. Las variables `VUE_APP_*` quedan públicas en el bundle de todos modos.

## Despliegue

- Remoto git `origin` en GitHub (`Miguel00/nyxhotel`), rama `main`.
- Hay un `Procfile` con `web: npm run start`, pero `package.json` no tiene script `start` (y `express`/`serve-static` están en dependencias sin un servidor en el repo). No está confirmado cómo se despliega hoy; pregúntalo antes de tocarlo.

## Estructura

- `src/services/user.service.js`: todas las llamadas al backend. `auth.service.js`: login y registro; guarda `{token}` en `localStorage['user']`. `auth-header.js` añade `Authorization: Bearer`.
- Rutas (`src/router.js`):
  - `/` y `/home` → `Home.vue`: flujo del huésped.
  - `/cancel/:id` → `Cancel.vue`: cancela con el token que llega en el correo.
  - `/login`, `/register`.
  - `/admin` → `Profile.vue`: panel de administración; redirige a `/login` sin sesión o con 401.
  - `/mod`, `/user`: restos de la plantilla original ("vue-3-authentication-jwt-example"), igual que `BoardAdmin/BoardModerator/BoardUser.vue`, `HelloI18n.vue`, `FormVerify.vue` y las imágenes `.png` de la raíz.

## Flujo del huésped (`Home.vue`)

1. Captura el brazalete en el campo `hotelReservationReference` → `POST client-validation` (`UserService.checkAvailability`).
   - `null` → `home.t5` (no encontrada); `20` → `home.t25` (régimen no incluido); `30` → `home.t26` (ya hizo check-out); ningún restaurante válido → `home.t6`.
   - Si es válido, guarda `hotelReservation.Code` (código de WinHotel) en `this.code` y lo usa como `hotelReservationReference` en los pasos siguientes. Solo permite elegir **hoy o mañana**.
2. Elige fecha y personas → `POST client-validation/availability` (`preCheckAvailability`): horarios con cupo por restaurante.
3. Elige restaurante, horario, correo y notas → `POST client-validation/validate-dates` (`verifyReservation`). Mensajes: `20` → `t15`, `30` → `t16`, `40` → `t14`, `60` → `t17`.
4. Si `valid` → `POST reservations` (`createReservation`): el backend descuenta cupo y envía el correo con el enlace de cancelación.

## Panel de administración (`Profile.vue`)

- Definir la disponibilidad por rango de fechas, restaurante y horario (`dateRange` → `restaurant-availabilities/update-date-range`).
- Consultar la disponibilidad y las reservas, y exportarlas a CSV.
- Borrar reservas (el backend devuelve el cupo).
- Crear reservas a mano: busca al huésped por brazalete (`client-validation`) y llama directo a `POST reservations`, **sin pasar por `validate-dates`**.

## Riesgos y deuda conocida

- `Home.vue` muestra todos los restaurantes que devuelve `client-validation/availability`, sin filtrar por los `valid` del primer paso. El huésped puede elegir un restaurante al que no tiene derecho, y solo al enviar recibe el mensaje del código 20 (`t15`).
- En `sendReservation` (`Home.vue`) no se manejan `validCode` `10` ni `50`: el spinner se queda cargando y no sale mensaje.
- La regla de "hoy después de las 14:00" se revisa con la hora del navegador (`today.getHours() > 14`); el backend usa la hora de Cancún y el límite de las 14:00 en punto.
- `Cancel.vue` no maneja errores de la cancelación.
- El enlace a `/register` es visible y el backend `POST /signup` es público: cualquiera puede crear un usuario con acceso al panel.
- Hay muchos `console.log` (incluido el token al iniciar sesión en `auth.service.js`).

## Estado al 2026-12-11

- Desde el 2026-12-11 el backend consulta WinHotel a través del proxy Fixie (IPs fijas autorizadas por WinHotel). **No requirió cambios en este frontend.**
