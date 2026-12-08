# guided-implement

Skill de Cursor para implementar cambios de forma **guiada**, como un tutorial en español.

En lugar de aplicar todo el código de golpe, el agente:

1. Toma el contexto (chat o un issue/ticket/PR)
2. Resume qué hay que hacer
3. Muestra un overview de pasos
4. Te lleva **paso a paso**, explicando cada fragmento de código con archivo y líneas

Así entiendes **qué** se hace y **para qué**, mientras vas aplicando los cambios tú (o pides que los aplique).

## Qué hace

| Aspecto | Comportamiento |
| --- | --- |
| Idioma | Siempre español |
| Ritmo | Híbrido: overview corto → un paso a la vez |
| Docs del proyecto | Lee `docs/`, `AGENTS.md`, etc. antes de plantear la guía y ancla el «por qué» a esas convenciones |
| Código | Cada bloque indica `archivo` + rango de líneas |
| Cambios en el repo | Por defecto **no** edita archivos; solo guía |
| Implementación automática | Solo si lo pides («aplícalo», «hazlo tú», etc.) |

## Cómo usarla

En el chat de Cursor, invoca la skill por nombre, por ejemplo:

```text
/guided-implement
```

o:

```text
Usa guided-implement con este issue: <url o número>
```

```text
guided-implement: quiero agregar autenticación JWT al endpoint /login
```

Luego puedes responder:

- `siguiente` — avanza al siguiente paso
- un número de paso — salta a ese paso
- `aplícalo` / `hazlo tú` — pide que el agente implemente ese paso en el repo

## Instalación

La skill debe quedar en tu carpeta de skills **personales** de Cursor:

```text
~/.cursor/skills/guided-implement/SKILL.md
```

En Windows suele ser:

```text
C:\Users\<tu-usuario>\.cursor\skills\guided-implement\SKILL.md
```

### Opción A — Clonar el repo

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/Miguelit09/guided-implement.git ~/.cursor/skills/guided-implement
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.cursor\skills" | Out-Null
git clone https://github.com/Miguelit09/guided-implement.git "$env:USERPROFILE\.cursor\skills\guided-implement"
```

### Opción B — Copiar solo el archivo

1. Descarga o copia `SKILL.md` de este repositorio
2. Crea la carpeta `~/.cursor/skills/guided-implement/`
3. Coloca ahí el `SKILL.md`

### Verificar

Abre un chat nuevo en Cursor y menciona `guided-implement`. Si la skill está bien instalada, el agente debería seguir el flujo de tutorial (overview + pasos explicados).

> Nota: esta skill tiene `disable-model-invocation: true`, así que **no se activa sola**: hay que nombrarla.

## Estructura del repo

```text
guided-implement/
├── SKILL.md   # Instrucciones que sigue el agente
└── README.md  # Este archivo
```

## Licencia

Usa y adapta libremente en tus proyectos personales o de equipo.
