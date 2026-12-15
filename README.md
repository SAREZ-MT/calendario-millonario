# Calendario Millonario 2027 · Parroquia Juan Pablo II

Página para que la gente escoja su número del calendario sin iniciar sesión. Cuando alguien aparta un número, queda en rojo para todos al instante.

- **Página del bono:** la dirección del proyecto en Vercel
- **Panel del vendedor:** la misma dirección con `/vendedor` al final (pide la clave `CLAVE_PANEL`)

## Cómo está montado

- **Vercel** sirve la página y las funciones de `/api`.
- **Vercel Blob (privado)** guarda en un solo archivo JSON los números apartados, los datos de cada comprador y tus datos de contacto. La página entra con OIDC (credenciales temporales que Vercel da en cada petición) usando la variable `BLOB_STORE_ID`, así que no hay ningún token fijo guardado.


Cada cambio de un número usa la versión (ETag) del archivo, así dos personas no pueden quedarse con el mismo número aunque lo toquen al mismo tiempo.
