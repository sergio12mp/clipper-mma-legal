---
title: Política de privacidad · Privacy Policy — Clipper MMA
---

# Política de privacidad — Clipper MMA

*Última actualización: 3 de diciembre de 2026* · [English version below](#privacy-policy--clipper-mma)

Clipper MMA («la app») es una aplicación de escritorio que convierte pódcast de MMA en clips verticales con
subtítulos y, si el usuario lo decide, los publica en sus propias cuentas de YouTube, TikTok e Instagram.
La app la desarrolla y usa MuekingMMA («nosotros»).

## 1. Resumen

- La app **se ejecuta por completo en el ordenador del usuario**. No tenemos servidores ni recibimos ningún dato.
- La transcripción (Whisper) y el modelo de lenguaje (Ollama) funcionan **en local**; el contenido no se envía a servicios de IA externos.
- Solo se contacta con YouTube, TikTok o Instagram cuando el usuario conecta su cuenta o publica un clip que ha aprobado.
- No hay analítica, publicidad, rastreo ni venta de datos.

## 2. Datos que trata la app

| Dato | Para qué | Dónde se guarda |
|---|---|---|
| Vídeos de origen, transcripciones, clips, miniaturas, títulos, descripciones y hashtags | Generar y editar los clips | Disco local del usuario (`output/`, `workspace/`) |
| Claves de la app (ID y secreto de cliente) que introduce el usuario | Iniciar sesión con cada plataforma | `secrets/credentials.yaml`, en local |
| Tokens de acceso y de renovación OAuth | Publicar en la cuenta conectada | `secrets/tokens.json`, en local |
| Datos básicos de perfil (ver abajo) | Mostrar qué cuenta está conectada | Solo en local |
| Historial de publicaciones (qué clip se subió, dónde y su ID) | Evitar subidas duplicadas | `workspace/`, en local |

Datos de perfil que se leen de cada plataforma:

- **YouTube** (Google): nombre e ID del canal (`youtube.readonly`).
- **TikTok**: `open_id` y nombre visible (`user.info.basic`).
- **Instagram** (Meta): ID de usuario, nombre de usuario y tipo de cuenta (`instagram_business_basic`).

## 3. Permisos que solicita

- **YouTube**: `youtube.upload` (subir vídeos y miniaturas) y `youtube.readonly` (identificar el canal).
- **TikTok**: `user.info.basic`, `video.upload` y, solo si se activa la publicación directa, `video.publish`.
- **Instagram**: `instagram_business_basic` e `instagram_business_content_publish`.

La app solo usa estos permisos para identificar la cuenta conectada y publicar los clips que el usuario ha revisado y
aprobado expresamente. Nunca publica, comenta, sigue, borra ni lee contenido de la cuenta por su cuenta.

## 4. Con quién se comparten los datos

Con nadie salvo la plataforma de destino: al publicar, el vídeo, la miniatura y los textos del clip se envían a
YouTube, TikTok o Instagram, que los tratan según sus propias políticas:

- YouTube: [Condiciones de servicio de YouTube](https://www.youtube.com/t/terms) y [Política de privacidad de Google](https://policies.google.com/privacy)
- TikTok: [Política de privacidad de TikTok](https://www.tiktok.com/legal/privacy-policy)
- Instagram: [Política de privacidad de Meta](https://privacycenter.instagram.com/policy)

La app usa los **servicios de la API de YouTube**. Al conectar una cuenta de YouTube, el usuario acepta las
Condiciones de servicio de YouTube. El uso de los datos recibidos de las API de Google se ajusta a la
[Política de datos de usuario de los servicios de la API de Google](https://developers.google.com/terms/api-services-user-data-policy),
incluidos los requisitos de uso limitado.

## 5. Conservación y eliminación

Los datos permanecen en el ordenador del usuario hasta que este los borra. Para eliminarlos:

- **Desconectar una cuenta**: *Ajustes → Redes sociales → Desconectar* (o `publicar.py logout <plataforma>`) borra sus tokens.
- **Borrar todo**: eliminar las carpetas `secrets/`, `output/`, `workspace/` y `data/` de la app.
- **Revocar el acceso** desde cada plataforma:
  [Google](https://myaccount.google.com/permissions) ·
  TikTok (*Ajustes y privacidad → Seguridad → Apps y servicios*) ·
  Instagram (*Configuración → Apps y sitios web*).

Los vídeos ya publicados se gestionan y eliminan desde la propia plataforma.

## 6. Seguridad

Los tokens y secretos se guardan solo en el equipo del usuario, nunca se suben a repositorios ni a servidores
nuestros, y se transmiten a las plataformas únicamente por HTTPS. El usuario es responsable de proteger el acceso a su ordenador.

## 7. Menores

La app no está dirigida a menores de 13 años (o de la edad mínima que exija cada plataforma) ni recoge datos de ellos a sabiendas.

## 8. Cambios y contacto

Si esta política cambia, se actualizará esta página y su fecha. Para cualquier consulta sobre privacidad, escríbenos a
[sermorepe@gmail.com](mailto:sermorepe@gmail.com).

---

# Privacy Policy — Clipper MMA

*Last updated: December 3, 2026*

Clipper MMA ("the app") is a desktop application that turns MMA podcasts into vertical, subtitled clips and, when
the user chooses to, publishes them to the user's own YouTube, TikTok and Instagram accounts.
The app is developed and operated by MuekingMMA ("we").

## 1. Summary

- The app **runs entirely on the user's computer**. We operate no servers and receive no data.
- Transcription (Whisper) and the language model (Ollama) run **locally**; content is not sent to external AI services.
- The app only contacts YouTube, TikTok or Instagram when the user connects an account or publishes a clip they approved.
- No analytics, advertising, tracking or sale of data.

## 2. Data the app processes

| Data | Purpose | Where it is stored |
|---|---|---|
| Source videos, transcripts, clips, thumbnails, titles, descriptions and hashtags | Creating and editing clips | User's local disk (`output/`, `workspace/`) |
| App keys (client ID and secret) entered by the user | Signing in to each platform | `secrets/credentials.yaml`, locally |
| OAuth access and refresh tokens | Publishing to the connected account | `secrets/tokens.json`, locally |
| Basic profile data (see below) | Showing which account is connected | Locally only |
| Publishing history (which clip was posted, where, and its ID) | Avoiding duplicate uploads | `workspace/`, locally |

Profile data read from each platform:

- **YouTube** (Google): channel name and ID (`youtube.readonly`).
- **TikTok**: `open_id` and display name (`user.info.basic`).
- **Instagram** (Meta): user ID, username and account type (`instagram_business_basic`).

## 3. Permissions requested

- **YouTube**: `youtube.upload` (upload videos and thumbnails) and `youtube.readonly` (identify the channel).
- **TikTok**: `user.info.basic`, `video.upload` and, only if direct posting is enabled, `video.publish`.
- **Instagram**: `instagram_business_basic` and `instagram_business_content_publish`.

The app uses these permissions only to identify the connected account and to publish clips the user has reviewed
and explicitly approved. It never posts, comments, follows, deletes or reads account content on its own.

## 4. Who data is shared with

No one except the destination platform: when publishing, the clip's video, thumbnail and text are sent to YouTube,
TikTok or Instagram, which handle them under their own policies:

- YouTube: [YouTube Terms of Service](https://www.youtube.com/t/terms) and [Google Privacy Policy](https://policies.google.com/privacy)
- TikTok: [TikTok Privacy Policy](https://www.tiktok.com/legal/privacy-policy)
- Instagram: [Meta Privacy Policy](https://privacycenter.instagram.com/policy)

The app uses **YouTube API Services**. By connecting a YouTube account, the user agrees to the YouTube Terms of
Service. The app's use of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## 5. Retention and deletion

Data stays on the user's computer until the user deletes it. To delete it:

- **Disconnect an account**: *Settings → Social networks → Disconnect* (or `publicar.py logout <platform>`) deletes its tokens.
- **Delete everything**: remove the app's `secrets/`, `output/`, `workspace/` and `data/` folders.
- **Revoke access** from each platform:
  [Google](https://myaccount.google.com/permissions) ·
  TikTok (*Settings and privacy → Security → Apps and services*) ·
  Instagram (*Settings → Apps and websites*).

Videos already published are managed and deleted on the platform itself.

## 6. Security

Tokens and secrets are stored only on the user's machine, are never uploaded to repositories or to servers of ours,
and are transmitted to the platforms only over HTTPS. The user is responsible for securing access to their computer.

## 7. Children

The app is not directed at children under 13 (or the minimum age each platform requires) and does not knowingly collect their data.

## 8. Changes and contact

If this policy changes, this page and its date will be updated. For any privacy question, contact us at
[sermorepe@gmail.com](mailto:sermorepe@gmail.com).
