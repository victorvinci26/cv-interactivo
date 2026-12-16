# CV interactivo de Víctor Vinciguerra Clavijo

Web personal con mi perfil, tres vídeos de 30 segundos y un asistente con Gemini que responde preguntas sobre mi trayectoria.

## Estructura

```
mi-cv-interactivo/
├── index.html        Web completa (HTML, CSS y JavaScript)
├── perfil_cv.txt     Base de conocimiento del asistente
├── README.md
└── videos/
    ├── pitch.mp4
    ├── proyecto.mp4
    └── habilidades.mp4
```

## Cómo funciona el asistente

- El contenido de `perfil_cv.txt` está incluido en `index.html` y se envía a Gemini como `system_instruction`. Si cambias el perfil, actualiza los dos archivos.
- Usa `gemini-2.5-flash`. Si Google no lo ofrece para esa clave, está saturado o tarda demasiado, pasa solo a otro modelo Flash (`gemini-3.5-flash-lite` y siguientes).
- Si un dato no está en el perfil, lo dice y remite a mi email.

## Seguridad

No hay ninguna clave en el código. Cada visitante introduce su clave de [Google AI Studio](https://aistudio.google.com/apikey), que se guarda en el `localStorage` de su navegador y solo se envía a la API de Google.

## Publicación

GitHub Pages: Settings, Pages, Deploy from a branch, `main`, `/ (root)`.

Proyecto académico desarrollado con asistencia de IA.
