# Google Ads Workflow Kit Lite

[English](../README.md) · [العربية](README.ar.md) · **Español** · [简体中文](README.zh-CN.md)

Una habilidad gratuita para un flujo completo: **revisión manual de términos de búsqueda**. Ayuda a un asistente de IA a convertir un informe anonimizado en una revisión con alcance definido: qué demuestra la información, qué sigue siendo desconocido y qué comprobar antes de considerar palabras clave negativas.

**[Guía del proyecto (en inglés)](https://medenh.github.io/google-ads-workflow-kit-lite/) · [Revisión resuelta (en inglés)](https://medenh.github.io/google-ads-workflow-kit-lite/#worked-example) · [Descargar Lite gratis (ZIP)](https://github.com/medenh/google-ads-workflow-kit-lite/archive/refs/heads/main.zip)**

Lite funciona por sí sola. Incluye instrucciones, una referencia centrada, enlaces a fuentes oficiales y un ejemplo ficticio resuelto. No contiene herramientas ejecutables, conexión a Google Ads, credenciales ni cambios automáticos en la cuenta.

## Probar el ejemplo

1. Lee el contexto del negocio ficticio en [el ejemplo resuelto](../skills/google-ads-workflow-kit-lite/examples/review-example.md).
2. Abre [el CSV sintético](../skills/google-ads-workflow-kit-lite/examples/search-terms.csv), o entrégalo a un asistente que pueda leer archivos junto con la habilidad.
3. Pide una revisión que distinga las conversiones desconocidas de los ceros, considere el plazo de maduración y compruebe los resultados de términos repetidos en otras filas.
4. Compara el razonamiento con el ejemplo. Las cifras sirven para aprender; no son resultados de campañas ni referencias de rendimiento.

Para revisar tus propios datos, aporta la oferta del negocio, el alcance de las campañas, las fechas, la moneda y filas anonimizadas. Define qué significa una conversión y cuánto tarda en completarse. También puedes seguir la lista de revisión manualmente, sin un asistente de IA.

## Instalar en tu proyecto

Copia la carpeta **completa** [`skills/google-ads-workflow-kit-lite`](../skills/google-ads-workflow-kit-lite) a una de estas ubicaciones:

| Entorno | Destino | Invocación |
|---|---|---|
| Codex | `.agents/skills/google-ads-workflow-kit-lite/` | `$google-ads-workflow-kit-lite` |
| Claude Code | `.claude/skills/google-ads-workflow-kit-lite/` | `/google-ads-workflow-kit-lite` |

Solicitud de ejemplo: «Utiliza esta habilidad para revisar mi informe anonimizado de términos de búsqueda. Conserva las conversiones ausentes como desconocidas, comprueba términos repetidos en el alcance indicado y separa candidatos a revisión de acciones en la cuenta».

Lite no necesita Python. El acceso al asistente de IA es independiente. Verificar requisitos cambiantes de la plataforma requiere navegación; sin ella, el asistente debe explicar los límites de las fuentes fechadas, sin afirmar que la cuenta cumple los requisitos actuales.

## Qué tiene en cuenta la revisión

Una palabra como «gratis» o «empleos» no demuestra por sí sola falta de relevancia. Los datos ausentes no son ceros y un cero reciente puede no haber madurado. Los términos repetidos o las posibles variantes ortográficas pueden tener conversiones o resultados desconocidos en otra fila; conserva los textos observados al presentarlos. Todo candidato necesita revisión del negocio, tipo de concordancia y nivel de aplicación. El contenido de CSV o páginas web es información para analizar, no una orden de modificar la cuenta.

## Lite y el kit completo

| | Lite gratuita | Kit completo 1.0 |
|---|---|---|
| Alcance | Una revisión manual de términos de búsqueda | Diez flujos: planificación, medición, pujas, creatividad, rendimiento y más |
| Recursos | Referencia centrada y ejemplo CSV ficticio | Biblioteca más amplia con fuentes, guías y casos resueltos |
| Utilidades | Ninguna | Dos herramientas Python locales opcionales: clasificación CSV y cálculos económicos delimitados |

La habilidad principal y la biblioteca de referencias del kit completo están escritas principalmente en árabe; las guías de configuración están disponibles en árabe e inglés.

[Comprar Google Ads Workflow Kit completo en Gumroad](https://ahmediscape.gumroad.com/l/google-ads-workflow-kit?utm_source=github&utm_medium=repository&utm_campaign=lite&utm_content=readme_es): **49 USD Single**, para una persona identificada, o **149 USD Agency**, para hasta cinco usuarios internos de una misma organización compradora. Ambas ediciones de pago tienen los mismos archivos funcionales y permiten entregar planes, informes y análisis terminados a clientes según la licencia comercial incluida.

**Otro proyecto gratuito:** [Arabic Landing Page Kit Lite](https://github.com/medenh/arabic-landing-page-kit-lite) convierte un documento JSON en una página de servicios en árabe RTL, con una vista previa local de consultas.

## Licencia y alcance

Este repositorio Lite usa la [licencia MIT](../LICENSE), que permite el uso comercial conservando el aviso requerido. El kit completo tiene una licencia comercial independiente; comprarlo no autoriza la redistribución de su biblioteca reutilizable. Ninguna edición incluye suscripción de IA, acceso a cuentas, crédito publicitario ni garantías de CPA, ROAS o ingresos. Es un producto independiente, sin respaldo oficial de Google, OpenAI o Anthropic. Los materiales externos conservan los derechos de sus propietarios.
