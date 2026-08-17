# assets

Imagenes publicas de los negocios que usan el sistema de tarjetas de fidelidad.

Tienen que ser publicas porque **Google Wallet las descarga desde sus propios
servidores** para armar la tarjeta del cliente (campo `programLogo` de la
`loyaltyClass`). Una URL privada, `http://` o interna hace fallar la creacion
de la clase.

## Logos

| Negocio | Archivo | URL |
|---|---|---|
| Ahumados Trancura | `logos/ahumados-trancura.png` | https://raw.githubusercontent.com/jSandovali/assets/main/logos/ahumados-trancura.png |

## Para agregar un negocio nuevo

Sube su logo a `logos/`, cuadrado y en PNG, y usa la URL `raw` de GitHub en el
campo `logo_url` del negocio.

Aca solo van logos. Nada de credenciales, datos de clientes ni configuracion:
este repo es publico a proposito.
