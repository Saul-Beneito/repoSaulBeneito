# Portfolio de Saúl Beneito

Portfolio personal de Saúl Beneito, estudiante del Grado Superior de Desarrollo de Aplicaciones Web. Presenta mi formación, mis habilidades y los proyectos que he publicado.

**Web pública:** https://saul-beneito.github.io/repoSaulBeneito/

## Proyectos que enseña

| Proyecto                                                                        | Tecnologías                                 |
| ------------------------------------------------------------------------------- | ------------------------------------------- |
| [Papelería Sambori](https://sambori-web-758961810547.europe-southwest1.run.app) | Angular, Spring Boot, PostgreSQL, Cloud Run |
| [Mussic Sonnar](https://mussic-web-1099329452852.europe-southwest1.run.app)     | Next.js, NestJS, PostgreSQL, Cloud Run      |

## Cómo se publica

- **Qué lo dispara:** cada fusión en `main` (evento `push`) o el botón _Run workflow_ (`workflow_dispatch`).
- **Quién lo ejecuta:** GitHub Actions, con el workflow [`.github/workflows/static.yml`](.github/workflows/static.yml). Empaqueta la raíz del repositorio y la publica en GitHub Pages con un token de corta duración (OIDC), sin secretos guardados.
- `main` está protegida: los cambios entran por pull request y se fusionan con _Squash and merge_.

## Comprobaciones automáticas

Cada pull request pasa por [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Los cuatro checks son obligatorios para fusionar:

| Check                  | Qué comprueba                                                                                      |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| HTML válido            | `html-validate` con la configuración de [`.htmlvalidate.json`](.htmlvalidate.json)                 |
| Enlaces vivos          | Que todos los enlaces respondan (Lychee)                                                           |
| Formato                | Que HTML, CSS, JSON y Markdown sigan el formato de Prettier                                        |
| Presupuesto de calidad | Lighthouse: accesibilidad, SEO y buenas prácticas ≥ 0,9 ([`lighthouserc.json`](lighthouserc.json)) |

### Excepciones declaradas

- **`html-validate:prettier`:** desactiva `doctype-style` y `void-style`, que chocan con el formato que aplica Prettier (`<!doctype html>`, `<meta />`).
- **LinkedIn excluido de Enlaces vivos:** responde con el código 999 a cualquier robot aunque el perfil exista.
- **`.gitattributes` con `eol=lf`:** los archivos se guardan con finales de línea LF para que Prettier dé el mismo resultado en Windows y en el runner de Linux.

## Probarlo en local

Abrir `index.html` en el navegador. Para pasar las comprobaciones antes de subir:

```bash
npx --yes html-validate@9 "**/*.html"
npx --yes prettier@3 --check "**/*.{html,css,json,md}"
```
