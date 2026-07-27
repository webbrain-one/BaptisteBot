GUÍA COMPLETA DE DISCORD.JS : https://discordjs.guide/

# [UPDATE] Reescritura en TypeScript

Para ejecutarlo en tu propio servidor, primero debes compilarlo.

Primero, instala las dependencias:

`npm install`

Luego compila el bot:

`npm run build`

Después, puedes iniciar el bot:

`npm start`

# Español

## Dependencias

Necesitarás NodeJs 16.8.0+ para ejecutar BaptisteBot.

Intenta crear un servidor de Discord para realizar pruebas antes de desplegar en producción.

## Cómo funciona

BaptisteBot es un bot de Discord en Node.js desplegado en la nube utilizando **el código fuente de este repositorio actual.**

Cualquier cambio en el repositorio (mediante pull requests) cambiará el comportamiento del bot instantáneamente.

**No tienes que gestionar variables de entorno, dependencias ni claves de API.**

**Para enviar un cambio al bot de Baptiste, simplemente envía un pull request en GitHub.**

## Cómo enviar un pull request

[Puedes ver este vídeo de 5 minutos para entender los pull requests en GitHub](https://www.youtube.com/watch?v=rgbCcBNZcdQ)

1. Haz un fork de este repositorio.

2. Clona tu repositorio.

3. Realiza tus cambios en una nueva rama y haz push a tu repositorio forkeado.

4. Regresa al repositorio de tu fork. Aparecerá un botón verde que dice "Submit Pull Request". Haz clic en él, añade una descripción y envía tu PR.

Puedes [consultar la documentación de GitHub haciendo clic aquí](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

## Pruebas y depuración antes del pull request

1. [Sigue esta guía para configurar un bot en tu propio servidor de Discord](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot)

2. Clona el repositorio (_necesitarás NodeJs 16.8.0+ para ejecutar BaptisteBot_).

3. Navega hasta el repositorio clonado.

4. Crea un nuevo archivo llamado `.env` - En este archivo, añade la línea `API_KEY=TU_API_KEY_AQUÍ`.

5. Ejecuta `npm i`. Solo necesitas ejecutar esto una vez por sesión.

6. Ejecuta `npm start`. Cuando el bot esté listo para responder a los comandos, la terminal mostrará `Prêt`.
