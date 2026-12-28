# Octoffice (Español)

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **Español** · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**Una aplicación de PC para crear tu propio equipo de IA: organiza Claude, ChatGPT, Gemini, DeepSeek y otras IA con la estructura que quieras.**

> **Esta es una versión preliminar gratuita (de prueba).** Todavía está en desarrollo, por lo que las funciones y las pantallas cambian a menudo y puede haber errores. El precio y las condiciones de la versión final pueden ser distintos.

## ¿Qué es Octoffice?

Octoffice es una aplicación de PC para Windows que te permite **organizar varias IA, como Claude, ChatGPT/Codex, Gemini y DeepSeek, como si fueran los departamentos de una empresa.** Tenemos previsto seguir añadiendo más IA.

- **Tu propia estructura:** crea carpetas de departamento, coloca en ellas chats responsables y chats de equipo, y añade chats de trabajo debajo de cada uno. Forma tu equipo como si dibujaras un organigrama.
- **La IA adecuada para cada puesto:** elige la IA que mejor encaje con el trabajo de cada chat y cámbiala cuando quieras.
- **Los responsables reparten el trabajo:** una IA responsable envía instrucciones a los chats que tiene debajo. Cada chat empieza a trabajar de inmediato y su informe sube automáticamente al terminar. El trabajo puede bajar varios niveles y repartirse entre muchos chats a la vez.
- **Tú decides lo importante:** las instrucciones entre IA no equivalen a tu aprobación. De forma predeterminada, la app te pregunta antes de subir archivos, enviar, pagar o eliminar. La frecuencia depende del modo de permisos que elijas y de lo que hayas marcado como «Always allow»; en el modo «Ignore permissions», la mayoría de las acciones se ejecutan sin preguntar.
- **Cada puesto conserva su contexto:** cada chat tiene su propio historial de conversación y su carpeta de trabajo.
- **Una sola pantalla, y también tu teléfono:** ve de un vistazo quién está trabajando y quién espera aprobación, y consulta o aprueba desde el teléfono.
- **Sin coste por la aplicación (versión preliminar):** Octoffice usa las suscripciones, los créditos o las claves de API que ya tienes para cada IA. No hay que pagar nada más por la aplicación.

### Ejemplo de estructura

```
📁 Mi empresa
 ├─ 🧑‍💼 Responsable general (Claude)
 │
 ├─ 📁 Equipo de marketing
 │   ├─ 🧑‍💼 Responsable de marketing (Claude)
 │   ├─ ✍️ Encargado del blog (Gemini)
 │   │   └─ 🛠 Redacción de artículos (DeepSeek)
 │   └─ 🎬 Encargado de YouTube (Claude)
 │       ├─ 🛠 Redacción de guiones (Claude)
 │       └─ 🛠 Creación de miniaturas (Gemini)
 │
 └─ 📁 Equipo de desarrollo
     ├─ 🧑‍💼 Responsable de desarrollo (Claude)
     └─ 📱 Encargado de la app de compras (Claude)
         ├─ 🛠 Creación de la app (Codex)
         └─ 🛠 Revisión de la app (Gemini)
```

Las instrucciones bajan y los informes suben.

## Descarga

Descarga la versión más reciente desde la página de [Releases](https://github.com/RyanLRyou/octoffice/releases).

| Archivo | Descripción |
|---|---|
| `Octoffice-PC-r169-….exe` | Aplicación de PC para Windows |
| `Octoffice-Phone-….apk` | Aplicación para teléfonos Android (opcional) |

## Requisitos

- Windows 10 u 11 (64 bits). Si no hay tarjeta gráfica o el controlador gráfico tiene un problema, la aplicación dibuja la pantalla con la CPU (aparece «WARP» en la barra de título y puede ir un poco más lenta).
- Una cuenta de cada IA que quieras usar (suscripción, créditos o clave de API): al menos una entre Claude, ChatGPT, Gemini, DeepSeek y otras
- Para la aplicación móvil: un teléfono Android

## Instalación y primer inicio

1. Descarga el archivo `.exe` para PC desde Releases y ejecútalo.
2. Es posible que Windows muestre el aviso «Windows protegió su PC», porque la aplicación aún no tiene firma de código. Haz clic en «Más información» y después en «Ejecutar de todas formas».
3. En la primera pantalla, haz clic en «Sign in» en cada IA que quieras usar. Se abrirá la página oficial de inicio de sesión de cada empresa. Si falta alguna herramienta de IA necesaria, la aplicación te indica cómo instalarla.
4. La aplicación está disponible en 12 idiomas (los mismos que este README). Todos, salvo el inglés y el coreano, son borradores traducidos por IA. Al principio sigue el idioma de Windows; puedes cambiarlo en Ajustes › Idioma de la pantalla (Settings › Display language).

## Aplicación móvil (opcional)

1. Descarga el archivo `.apk` desde Releases e instálalo en el teléfono. Puede que tengas que permitir la instalación de aplicaciones de orígenes desconocidos.
2. En la aplicación de PC, ve a Settings › Phone & other PCs y haz clic en «Start remote connection».
3. Vincula el teléfono de una de estas dos formas.
   - **QR:** haz clic en «Connect with the phone QR» y apunta la cámara del teléfono al código QR de la pantalla del PC.
   - **USB:** conecta el teléfono por USB, permite la depuración USB y haz clic en «Send the invitation to the Galaxy connected by USB».
4. Activa «Connect from anywhere» para conectarte aunque el teléfono no esté en la misma red Wi-Fi.

## Si usaste una versión preliminar anterior (r169-273 o anterior)

- La primera vez que se ejecuta la nueva versión para PC, tus datos se copian a una carpeta nueva (`%LOCALAPPDATA%\Octoffice`). La carpeta antigua (`%LOCALAPPDATA%\WoneLabsWorkspace`) se conserva; no se elimina.
- La aplicación móvil tiene un nombre nuevo, así que **debes instalar la nueva aplicación y volver a vincular el teléfono.** Elimina la antigua cuando hayas comprobado que la nueva funciona.

## Datos y privacidad

- Tus conversaciones y ajustes se guardan solo en tu PC (`%LOCALAPPDATA%\Octoffice`). No se envían a los servidores del desarrollador.
- Con «Connect from anywhere» activado, la conexión con el teléfono puede pasar por un servidor de retransmisión público. El contenido va cifrado, por lo que ese servidor no puede leerlo. Las notificaciones que activan el teléfono solo envían una señal, sin contenido de las conversaciones.
- El inicio de sesión lo gestiona la herramienta oficial de cada empresa de IA. La aplicación lee los datos de inicio de sesión guardados por Claude Code solo para consultar o usar los créditos de restablecimiento del límite de uso de Claude, los envía únicamente a Anthropic y no los almacena. Si añades más cuentas, sus archivos de inicio de sesión se guardan en la carpeta de datos de la aplicación en tu PC.
- Lo que envías a una IA está sujeto a las condiciones y a la política de privacidad de esa empresa.

## Condiciones de la versión preliminar

- Esta versión preliminar se ofrece gratis para pruebas personales, **tal cual, sin garantía.**
- El desarrollador no se hace responsable de la pérdida de datos ni de los daños causados por el uso de la aplicación. Haz tus propias copias de seguridad de los archivos importantes.
- No redistribuyas, vendas, descompiles ni modifiques los archivos de instalación. Si quieres compartirla, comparte la dirección de este repositorio.
- La versión preliminar puede cambiar o finalizar sin previo aviso.

## Contacto

Comunica problemas o sugerencias en los [Issues](https://github.com/RyanLRyou/octoffice/issues) de este repositorio. Los Issues son públicos, así que oculta tus datos personales y cualquier información sensible de las capturas de pantalla.

---

© WoneLabs. Este repositorio contiene solo archivos de instalación; el código fuente no se publica.
