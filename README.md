# Integraciones de SchemaSafe NoSQL

Usa una cuenta de [SchemaSafe](https://schemasafe-nosql.pages.dev/). DBeaver y Node-RED leen la base desde el entorno donde se ejecutan. Configura un usuario de solo lectura y un certificado válido para el nombre DNS o la IP que ingreses. Si utilizas una CA privada, indica la ruta local de su certificado PEM. Para una base interna, conecta el cliente a la red o VPN que te da acceso.

## VS Code

Instala [SchemaSafe NoSQL en Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=SchemaSafeNoSQL.schemasafe-vscode). En la paleta de comandos elige **SchemaSafe: Iniciar sesión**. Usa **Analizar una exportación propia** o **Analizar un cambio en mi base (TLS)**. Esta última modalidad usa la política de destinos de la API web.

## Conector local para DBeaver y Node-RED

Instala Python 3.11, 3.12 o 3.13 y usa un entorno separado con [pipx](https://pipx.pypa.io/stable/). El conector instala los drivers de los tres motores.

```text
pipx install https://github.com/GabrielaCohailaAlvaradoE/schemasafe-integrations/releases/download/v0.1.0/schemasafe_local-0.1.0-py3-none-any.whl
schemasafe-local --version
```

Reinicia los clientes para que vean el PATH actualizado. Si el cliente corre con otro usuario o como servicio, instala el conector con ese usuario o deja `SCHEMASAFE_CONNECTOR` apuntando a la ruta completa de `schemasafe-local` en el entorno del proceso.

| Motor | Conexión | Permiso |
| --- | --- | --- |
| MongoDB | Host y puerto TLS de un nodo, base y `authSource` si la cuenta se creó en otra base. | Rol `read` sobre la base. |
| CouchDB | Host HTTPS, puerto y nombre exacto de la base. | Cuenta con lectura y política que impida escrituras. La membresía de base por sí sola puede permitir escrituras de documentos. |
| Cassandra | Host y puerto CQL con TLS directo y keyspace. | `SELECT` sobre el recurso y acceso al catálogo CQL. El informe indica que la evidencia se limita al esquema y deja sin valor el impacto por filas. |

## DBeaver Community

1. Abre **Help → Install New Software**. En **Work with** pega el sitio p2 de [v0.1.0](https://raw.githubusercontent.com/GabrielaCohailaAlvaradoE/schemasafe-integrations/v0.1.0/p2/). Selecciona **SchemaSafe NoSQL**, instala y reinicia. La distribución portátil debe estar en una carpeta donde puedas escribir.
2. Abre **Window → Show View → Other → SchemaSafe → SchemaSafe NoSQL** e inicia sesión. Introduce el motor, host, puerto, base y credenciales de lectura.
3. Pulsa **Probar conexión y descubrir** y elige un recurso. Escribe la propuesta en JSON y pulsa **Analizar**. Para MongoDB puedes usar `{"operation":"change_type","field":"ubicacion.piso","target_type":"string"}`.
4. Comprueba el riesgo, la procedencia, las limitaciones y el indicador `command_executed: false` del informe. Al cerrar sesión se borran las contraseñas del panel y el informe actual.

## Node-RED

1. Busca `node-red-contrib-schemasafe-nosql` en **Manage Palette → Install**. La ficha 0.1.0 está en [Flow Library](https://flows.nodered.org/node/node-red-contrib-schemasafe-nosql). También puedes ejecutar `npm install node-red-contrib-schemasafe-nosql@0.1.0` en el directorio de usuario o instalar el [tarball](https://github.com/GabrielaCohailaAlvaradoE/schemasafe-integrations/releases/download/v0.1.0/node-red-contrib-schemasafe-nosql-0.1.0.tgz) y reiniciar Node-RED 4.
2. Añade **SchemaSafe NoSQL** o importa el ejemplo **CouchDB** de la biblioteca del editor. Si el editor se usa remotamente, configúralo con HTTPS y `adminAuth` antes de enviar credenciales.
3. Introduce la cuenta de SchemaSafe y la credencial lectora. Pulsa **Probar conexión y descubrir**, selecciona el recurso y escribe la propuesta. Para CouchDB puedes usar `{"operation":"remove_field","field":"estado"}`.
4. Conecta un **Inject** manual o programado y despliega. La salida es un informe en `msg.payload`; conecta un nodo **Catch** para tratar fallos. La programación requiere que la instancia esté encendida y pueda alcanzar la base.
5. El flujo exportado omite los campos de credenciales. Si guardas el informe o lo envías a otro nodo, controla el acceso a las salidas porque pueden contener nombres de recursos y campos.

## Procedencia y errores

Los informes LIVE proceden de una lectura TLS realizada por el cliente. Los informes de estas dos integraciones quedan en el entorno local. A Azure llegan las solicitudes de inicio de sesión y validación de sesión. Los errores de red, TLS, autenticación y lectura detienen el análisis. La propuesta nunca se ejecuta.

Los análisis documentales tienen un límite de 500 documentos. Si se obtiene una muestra, las métricas exactas quedan como no disponibles. Cassandra utiliza hasta 200 columnas de metadatos CQL. No hay fallback a ejemplos.
[Pruebas de la instalación desde npm](REGISTRY-ACCEPTANCE.md)
