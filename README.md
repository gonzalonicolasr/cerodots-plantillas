# Plantillas de la comunidad de CeroDots

Catálogo abierto de equipos y bots listos para cargar desde la ventana **Plantillas** de CeroDots.

## Estructura del repositorio

```text
catalog.json                         # Índice del catálogo que lee CeroDots
packages/<slug>.md                   # Playbook portable listo para importar
teams/<slug>/
  README.md                          # Qué hace la plantilla y qué apps usa
  team.cerodotsteam.json             # Manifiesto del equipo (format: "cerodots.team")
  team.md o bot.md                   # Definición editable del equipo o bot
  skills/<nombre>/SKILL.md           # Habilidades opcionales del equipo
```

## Cómo sumar una plantilla

1. Creá una carpeta nueva en `teams/<slug>/` usando solo minúsculas, números y guiones en `<slug>` (por ejemplo `teams/soporte-clientes/`).
2. Agregá `teams/<slug>/README.md`, `teams/<slug>/team.cerodotsteam.json` y el playbook portable en `packages/<slug>.md` (podés exportarlo directamente desde CeroDots con **Plantillas → Compartir**).
3. Sumá la entrada correspondiente en `catalog.json` respetando el esquema (`slug`, `name`, `summary`, `category`, `package`, `manifest`, `readme`, `members`, `skills`, `requires`).
4. No incluyas claves, tokens, correos privados ni datos personales en ningún archivo.
5. Abrí un Pull Request a `main`.

## Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](./LICENSE). Algunas habilidades vienen de otros proyectos y conservan su propia licencia: ver [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
