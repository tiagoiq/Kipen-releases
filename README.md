# Kipen

**Notas locales sobre una pizarra infinita, con un asistente de IA que escribe y dibuja con vos.**

Kipen es una app de escritorio para tomar apuntes. Tus notas se organizan en **cuadernos → secciones → páginas y subpáginas**, y cada página es una **pizarra infinita**: podés moverte, hacer zoom y sumar texto, formas, flechas, tablas, imágenes y trazos a mano alzada. Todo queda **en tu compu**, en archivos comunes.

🌐 **Página del proyecto:** https://tiagovazquez.dev/projects/kipen-notas-pizarra

## ⬇️ Descarga

**[Descargar Kipen para Windows](https://drive.google.com/file/d/1YujoT5BADuZrApIMqUI-WgiksTAZuDkK/view?usp=sharing)**

1. Descargá el instalador (`Kipen-Setup-<versión>.exe`).
2. Ejecutalo y seguí los pasos.
3. Si Windows SmartScreen muestra un aviso, hacé clic en **Más información → Ejecutar de todas formas**.

> Requiere Windows 10 u 11 (64 bits).

## ✨ Qué trae

### Notas y pizarra
- **Cuadernos, secciones y páginas** con subpáginas, colores y orden con arrastrar y soltar.
- **Pizarra infinita** con texto, formas, flechas, imágenes (pegar o arrastrar) y tablas editables.
- **Lápices configurables**: color, grosor y opacidad, con atajos `Alt+1…4`.
- **Gráficos interactivos 2D y 3D** con parámetros que se ajustan con deslizadores, y fórmulas matemáticas.
- **Cuadrícula y color de hoja**, tema oscuro y una apariencia de vidrio translúcido.
- **Búsqueda en todas tus notas** con `Ctrl+E`.
- **Exportación** de páginas a PNG o SVG.
- **Guardado automático**, y al instante con `Ctrl+S`.

### Asistente de IA
- **Chat acoplado sobre la página**: lee lo que tenés en la pizarra y puede escribir, dibujar y armar gráficos directamente en ella, con estilos de letra y color a elección.
- **Varios motores**: Claude, ChatGPT (con tu plan Plus o Pro, sin clave de API), OpenAI, Gemini o cualquier servidor compatible con la API de OpenAI (OpenRouter, Ollama, LM Studio…).
- **"Preguntá acá" y "Mejorá esto"** sobre lo que seleccionás en la pizarra.
- **Dictado por voz** y **palabra de activación**: decí *"Kipen, …"* y el asistente se abre con tu pregunta. El reconocimiento de la palabra corre en tu compu.
- **Fuentes de conocimiento**: cargale apuntes, documentos, PDF o imágenes para que los tenga en cuenta en cada conversación.

## 📁 Tus notas son tuyas

Por defecto se guardan en `Documentos\Kipen`. La carpeta se puede cambiar desde la app:

    Kipen/
      Mi cuaderno/
        notebook.json
        Notas rápidas/
          section.json        orden y títulos de las páginas
          pages/<id>.kipen    cada página
          assets/<id>.png     imágenes de la sección
      .trash/                 lo que eliminás va acá, nunca se borra del todo

Las carpetas tienen nombres legibles, así que podés hacer copias de seguridad o sincronizarlas con OneDrive, Google Drive o Git sin complicaciones.

## ⌨️ Atajos útiles

| Acción | Atajo |
| --- | --- |
| Nueva sección | `Ctrl+T` |
| Nueva página | `Ctrl+N` |
| Nueva subpágina | `Ctrl+Shift+N` |
| Subir o bajar el nivel de una página | `Tab` / `Shift+Tab` |
| Renombrar | `F2` o doble clic |
| Buscar en todo | `Ctrl+E` |
| Guardar ya | `Ctrl+S` |

## 📄 Licencias

Las licencias de terceros están en **Ajustes → Acerca de**, y el instalador las incluye en `THIRD_PARTY_LICENSES.txt`.

---

Hecho por [Tiago Ilacqua](https://www.tiagovazquez.dev).
