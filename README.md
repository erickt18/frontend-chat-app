# Chat web

Cliente React con Vite, Tailwind CSS 4 y Socket.IO. El backend usa el puerto 3100 y el cliente el 5173.

Desde la raíz del repositorio, inicia PostgreSQL con `docker compose up -d --wait`. En una terminal, entra en `backend` y ejecuta `bun run dev`. Consulta el README del backend para configurar una instalación nueva.

En otra terminal, desde `frontend`:

```powershell
bun install --frozen-lockfile
if (!(Test-Path .env.local)) { Copy-Item .env.example .env.local }
bun --bun run dev
```

Abre http://localhost:5173. Para compilar, ejecuta `bun --bun run build`.

## Matriz de pruebas

| Prueba | Comprobación | Resultado |
| --- | --- | --- |
| Arranque | Vite sirve la página, los módulos y el CSS. La API responde a /api/health. | Verificado |
| Compilación | Vite genera HTML, JavaScript y CSS en dist. | Verificado |
| Sesión | Registra dos cuentas en ventanas separadas. Cierra sesión, vuelve a entrar y recarga la pestaña. | Pendiente en navegador |
| Envío | Crea el chat en una ventana y pulsa Actualizar lista en la otra. Envía en ambas direcciones y comprueba que cada mensaje aparece una sola vez. | Pendiente en navegador |
| Historial y reconexión | Recarga y reabre el chat. Desconecta un cliente, envía desde el otro y confirma que al regresar se recupera el mensaje. | Pendiente en navegador |
| Cruce REST y socket | Envía por Postman con el token de un participante y observa el mensaje en el navegador. | Pendiente en navegador |
| Permisos | Con una tercera cuenta, verifica que consultar y enviar mensajes por REST devuelve 403. | Verificado en las pruebas del backend |
| Diseño y entrada | Reduce el ancho de la ventana y confirma que los paneles se apilan. Escribe solo espacios y comprueba que el botón Enviar queda desactivado. | Pendiente en navegador |

Para la entrega, captura las dos ventanas conversando, el historial recuperado y el HTTP 403. Oculta los tokens de autorización.

REST gestiona la sesión, la lista de conversaciones y el historial. Socket.IO entrega los mensajes en vivo. El cliente combina el historial, los eventos y las confirmaciones por ID de mensaje.
