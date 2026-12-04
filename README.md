# La figura lógica de la velocidad

Ensayo de **Samantha GR (metáfora 404)**, presentado como página web de una sola pieza.

Una narradora que, con un módem antiguo y una facultad de abstracción cultivada "como quien riega una planta venenosa", experimenta la velocidad como pura forma lógica. El texto es una variación sobre un fragmento de Bernardo Soares (*Libro del desasosiego*, de Fernando Pessoa) y dialoga con la ontología del *Tractatus* de Wittgenstein: el mundo como totalidad de los hechos, el sujeto como límite del mundo y la eternidad como presente. Lo abre un epígrafe del *Tractatus* (5.632).

## Privilegios de administrador

En `privilegios/` está una segunda pieza: un mensaje cifrado en siete proposiciones. El texto se publica solo cifrado (AES-256-GCM, con la clave derivada por PBKDF2-SHA256 en 600 000 vueltas) y se descifra en el navegador del lector. La página da una pista en metáfora; el repositorio no guarda ni el texto original ni la clave. Al escribirla no importan mayúsculas, acentos ni espacios.

## Diseño

- **Fondo negro siempre**, con dos temas que cambian solos según la hora del lector:
  - **Día (7:00–18:59):** negro neutro `#111318`, texto marfil y acento ámbar `#E0A458`.
  - **Noche (19:00–6:59):** negro azulado `#0A0E17`, texto blanco frío y acento azul `#8FB8E8`.
- Cada párrafo va numerado al margen, a la manera de las proposiciones del *Tractatus*. El cierre es la proposición 7.
- Tipografía: [Newsreader](https://fonts.google.com/specimen/Newsreader) para el texto e [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) para los detalles.
- Todos los textos superan 6.9:1 de contraste (WCAG AA pide 4.5:1).
- Se adapta a celulares y respeta la preferencia de movimiento reducido.

## Publicar con GitHub Pages

1. Sube `index.html` y este `README.md` a la raíz del repositorio.
2. En el repositorio, ve a **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la página estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa: texto, estilos y el script del cambio de tema. No depende de nada más salvo Google Fonts. |
| `privilegios/index.html` | La pieza cifrada *Privilegios de administrador*. |
| `og-image.png` | Imagen de vista previa (1200×630) que aparece al compartir el enlace en redes. |
| `README.md` | Este archivo. |

---

© Samantha GR (metáfora 404). Todos los derechos reservados sobre el texto.
