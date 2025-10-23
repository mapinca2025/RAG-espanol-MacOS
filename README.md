# RAG local con LM Studio en macOS

Este repositorio recopila recursos en español (videos, artículos y guías) que explican cómo instalar LM Studio, configurar modelos LLM y montar un sistema de recuperación aumentada de información (RAG) local en macOS. Un sistema RAG combina un modelo de lenguaje con una base de conocimientos (vector store) para responder a preguntas utilizando tus documentos. LM Studio proporciona una interfaz gráfica para descargar modelos como LLaMA o Mistral y ejecutarlos en tu ordenador. Al combinarlo con herramientas como AnythingLLM puedes incorporar tus propios documentos y realizar búsquedas vectoriales de forma privada y sin depender de la nube.

## Tabla de recursos

| Recurso | Tipo | Enlace |
| --- | --- | --- |
| Guía completa para configurar y usar LM Studio (Frogames Formación) | Artículo | https://cursos.frogamesformacion.com/pages/blog/lmstudio |
| LM Studio – La guía definitiva para instalar una IA privada en tu PC (Oscar Schmitz) | Artículo | https://martescoach.oscarschmitz.com/p/guia-lm-studio-ia-privada-pc-openai-gpt-oss |
| Cómo usar LM Studio – Guía para principiantes (Apidog) | Artículo | https://apidog.com/es/blog/lm-studio-2/ |
| Guía paso a paso para instalar LM Studio (Telefónica Tech) | Artículo | https://telefonicatech.com |
| Cómo utilizar tus propios documentos con LLMs – Conceptos fundamentales de sistemas RAG (La Hora Maker) | Video | https://www.youtube.com/watch?v=l2G8-iQYfoA |
| Cómo instalar LM Studio AI + DeepSeek y Llama (Guía completa 2025) – Instalación y configuración en macOS | Video | https://www.youtube.com/watch?v=X6VrTnMGxmk |

## Pasos generales para crear un RAG local con LM Studio

1. **Instalar LM Studio en macOS.** Descarga la aplicación desde su web oficial y ejecútala. Los artículos destacan que LM Studio ofrece una interfaz gráfica intuitiva para descargar y gestionar modelos de lenguaje y que no requiere conocimientos avanzados ([cursos.frogamesformacion.com](https://cursos.frogamesformacion.com/pages/blog/lmstudio)). También señalan la importancia de disponer de un procesador Apple Silicon y al menos 16 GB de RAM para un rendimiento óptimo ([guía paso a paso para instalar LM Studio - Telefónica Tech](https://telefonicatech.com/blog/guia-para-instalar-lm-studio#:~:text=3)).
2. **Descargar y cargar un modelo LLM compatible.** Desde la pestaña *Discover* de LM Studio puedes buscar modelos preentrenados como LLaMA 2, Mistral 7B o Falcon y descargar sus versiones GGUF optimizadas. Luego simplemente cargas el modelo desde la interfaz, como se explica en la guía de Frogames [cursos.frogamesformacion.com](https://cursos.frogamesformacion.com/pages/blog/lmstudio#:~:text=Paso%201%3A%20Descarga%20e%20Instalaci%C3%B3n,en%20LMStudio) y la guía de Apidog ([apidog.com](https://apidog.com/es/blog/lm-studio-2/)).
3. **Probar el modelo en la pestaña Chat.** Con el modelo cargado puedes abrir la pestaña *Chat* y escribir preguntas para comprobar su funcionamiento. La guía de Frogames sugiere probar con preguntas sencillas para verificar que el modelo responde correctamente ([cursos.frogamesformacion.com](https://cursos.frogamesformacion.com/pages/blog/lmstudio#:~:text=usado%C2%A0sin%20necesidad%20de%20conexi%C3%B3n%20a,el%20modelo%20genera%20una%20respuesta)).
4. **Iniciar el servidor local y exponer una API.** LM Studio permite arrancar un servidor de inferencia local (compatible con la API de OpenAI) con un clic, lo que posibilita que otras aplicaciones accedan al modelo. La guía de Oscar Schmitz destaca esta funcionalidad y explica que la aplicación es gratuita desde julio de 2025 ([martescoach.oscarschmitz.com](https://martescoach.oscarschmitz.com/p/guia-lm-studio-ia-privada-pc-openai-gpt-oss)).
5. **Conectar AnythingLLM u otra herramienta RAG.** AnythingLLM permite chatear con tus documentos de forma local y utiliza RAG para buscar fragmentos relevantes de textos largos. Las guías recomiendan configurar AnythingLLM como embedder y conectar LM Studio como backend de inferencia. Asegúrate de cargar tus documentos en AnythingLLM y que ambos servicios estén en ejecución.
6. **Probar la función RAG.** Finalmente, interactúa con tus documentos mediante la interfaz de AnythingLLM o LM Studio (función *Chat with Documents*). LM Studio usará RAG para recuperar fragmentos relevantes de documentos largos y los pasará al modelo para generar respuestas ([guía paso a paso para instalar LM Studio - Telefónica Tech](https://telefonicatech.com/blog/guia-para-instalar-lm-studio#:~:text=3)).

## Consejos adicionales

- **Privacidad y control total.** Todos los recursos resaltan que LM Studio ejecuta modelos de lenguaje de forma local, por lo que tus datos no se envían a la nube ([cursos.frogamesformacion.com](https://cursos.frogamesformacion.com/pages/blog/lmstudio#:~:text=con%20un%20ejemplo%20pr%C3%A1ctico,datos%20no%20se%20env%C3%ADan%20a)). Esto permite trabajar con información sensible en un entorno privado.
- **Hardware recomendado.** Para un rendimiento fluido, se recomiendan al menos 16 GB de RAM y un procesador Apple Silicon para macOS ([guía paso a paso para instalar LM Studio - Telefónica Tech](https://telefonicatech.com/blog/guia-para-instalar-lm-studio#:~:text=3)). Los modelos más pequeños pueden funcionar con 8 GB, pero las guías recomiendan más memoria para modelos medianos.
- **Uso de DeepSeek o Mistral.** El video de Jimmy Javier Dev muestra cómo configurar LM Studio con modelos como DeepSeek y Llama en macOS y explica paso a paso la instalación y configuración ([www.youtube.com](https://www.youtube.com/watch?v=X6VrTnMGxmk)). Puedes seguir este tutorial si deseas probar estos modelos concretos.
- **Aprender los conceptos de RAG.** El video de La Hora Maker explica de forma clara qué es RAG y cómo funciona al chatear con tus documentos. Es un buen recurso introductorio si quieres comprender mejor los sistemas de recuperación aumentada.
