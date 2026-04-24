# Skills de IA — Mi Equipo

Skills reutilizables para agentes IA, listos para usar con
Claude Code, Cursor, GitHub Copilot y más.

## Instalar un skill

```bash
npx skills add https://github.com/TU-USUARIO/ai-skills --skill quarkus-rest-crud
```

## Instalar todos los skills

```bash
npx skills add https://github.com/TU-USUARIO/ai-skills
```

## Skills disponibles

| Skill | Descripción |
|---|---|
| `quarkus-rest-crud` | CRUD REST completo en Quarkus con Panache |

## ¿Cómo contribuir un nuevo skill?

1. Creá una rama: `git checkout -b skill/nombre-del-skill`
2. Copiá tu skill a `skills/nombre-del-skill/`
3. Actualizá `skills.json`
4. Abrí un Pull Request