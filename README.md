# ARCA Fiscal Compliance Skill

Skill para asistentes de IA que guía el diseño, revisión e implementación de comprobantes fiscales argentinos bajo las reglas de AFIP/ARCA.

Cubre facturas, notas de crédito, notas de débito, emisión de CAE/CAEA, integración WSFE/WSAA, campos fiscales inmutables, comprobantes asociados (`CbtesAsoc`), bloqueo de formularios en frontend, validación backend, idempotencia, auditoría, y checklists de QA y compliance.

## ¿Qué es una Skill?

Una skill es un conjunto de instrucciones empaquetadas como archivos Markdown que un asistente de IA carga dinámicamente para mejorar su rendimiento en tareas especializadas. En lugar de explicar las reglas fiscales argentinas en cada conversación, la skill las tiene disponibles y las aplica automáticamente cuando son relevantes.

El formato sigue el estándar abierto [Agent Skills](https://agentskills.io), adoptado por Claude Code, Codex CLI, Cursor, Gemini CLI y otras herramientas.

## ¿Para quién es?

Para cualquier desarrollador o equipo que trabaje con facturación electrónica argentina, sin importar el stack tecnológico. La skill es **agnóstica a la tecnología** — aplica igual si el proyecto usa PHP, JavaScript, Python, Java, .NET, Ruby, Go, o cualquier otro lenguaje.

## Estructura

```
arca-fiscal-compliance-skill/
├── SKILL.md                            # Archivo principal de la skill
├── references/
│   └── arca-fiscal-rules.md            # Reglas detalladas, URLs oficiales, códigos, patrones
└── agents/
    └── openai.yaml                     # Metadata para integración con agentes OpenAI
```

## Instalación

### Claude.ai (web y desktop)

> Requiere que **Code execution and file creation** esté habilitado.

1. Descargá este repositorio como ZIP (botón verde **Code** → **Download ZIP**).
2. En Claude, andá a **Customize** → **Skills**.
3. Hacé clic en **"+"** → **"+ Create skill"**.
4. Subí el archivo ZIP.
5. La skill aparece en tu lista y se activa/desactiva con un toggle.

> **Nota:** Las custom skills que subís son privadas de tu cuenta. En planes Team/Enterprise, los owners pueden provisionar skills para toda la organización desde **Organization settings > Skills**. El sharing entre colegas está desactivado por defecto.

Para más detalles, consultá la [guía oficial de Skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code (terminal)

Las skills en Claude Code siguen el estándar [Agent Skills](https://code.claude.com/docs/en/skills) y se cargan automáticamente al inicio de sesión.

**Instalación personal** (disponible en todos tus proyectos):

```bash
# Clonar directo a tu carpeta de skills
git clone https://github.com/enzotrib/arca-fiscal-compliance-skill.git ~/.claude/skills/arca-fiscal-compliance
```

**Instalación por proyecto** (compartida con el equipo via git):

```bash
# Desde la raíz de tu proyecto
mkdir -p .claude/skills
git clone https://github.com/enzotrib/arca-fiscal-compliance-skill.git .claude/skills/arca-fiscal-compliance

# Commitear para que todo el equipo la tenga
git add .claude/skills/
git commit -m "Add ARCA fiscal compliance skill"
```

> Reiniciá Claude Code después de instalar. Podés verificar que se cargó con `/skills` en la terminal.

**Desinstalar:**

```bash
# Personal
rm -rf ~/.claude/skills/arca-fiscal-compliance

# Por proyecto
rm -rf .claude/skills/arca-fiscal-compliance
```

### Claude API

Las skills se pueden usar via la API con el tool de code execution. Usá los endpoints `/v1/skills` para subir skills custom a tu workspace (quedan disponibles para todos los miembros).

Documentación: [Agent Skills API](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

### Otros agentes compatibles (Codex CLI, Cursor, Gemini CLI, etc.)

La skill sigue el [estándar abierto Agent Skills](https://agentskills.io), por lo que es compatible con cualquier herramienta que soporte el formato `SKILL.md`. Copiá la carpeta al directorio de skills de tu herramienta.

## ¿Cómo funciona?

Una vez instalada, la skill se activa automáticamente cuando le pedís al asistente algo relacionado con facturación electrónica argentina. Por ejemplo:

- *"Revisá el flujo de notas de crédito de mi proyecto"*
- *"Implementá la validación backend para comprobantes asociados"*
- *"Armá un checklist de QA para la integración con ARCA"*
- *"Creá una nota de crédito a partir de esta factura autorizada"*

La skill guía al asistente para que:

- Derive los campos fiscales desde el comprobante original (no desde input del usuario).
- Bloquee campos heredados en el frontend y los valide en el backend.
- Use los códigos de tipo de comprobante correctos (Factura A → NC A, etc.).
- Persista las respuestas crudas de ARCA.
- Maneje idempotencia y reintentos de forma segura.
- Consulte `FECompUltimoAutorizado` antes de asignar números.

## Nota sobre la description

La `description` en el YAML frontmatter de `SKILL.md` tiene dos variantes según la plataforma:

- **Claude.ai:** El límite es de 200 caracteres. Si subís la skill a claude.ai y la description excede ese límite, puede ser truncada. En el `SKILL.md` se incluye una versión corta optimizada.
- **Claude Code:** No tiene límite estricto, pero se recomienda mantenerla concisa. La description larga está en un comentario dentro del archivo para quienes la prefieran.

## Documentación oficial de referencia

La skill apunta a fuentes oficiales verificadas. Las principales:

| Recurso | URL |
|---|---|
| Portal Web Services SOAP | https://www.afip.gob.ar/ws/ |
| WS Factura Electrónica — Manuales | https://www.afip.gob.ar/ws/documentacion/ws-factura-electronica.asp |
| Manual del desarrollador wsfev1 (PDF) | https://www.afip.gob.ar/ws/documentacion/manuales/manual-desarrollador-ARCA-COMPG-v4-0.pdf |
| Especificación técnica WSAA (PDF) | https://www.afip.gob.ar/ws/wsaa/especificacion_tecnica_wsaa_1.2.2.pdf |
| Tablas del sistema (tipos, IVA, monedas) | https://www.afip.gob.ar/fe/ayuda/tablas.asp |
| Homologación externa (testing) | https://www.afip.gob.ar/ws/documentacion/homologacion-externa.asp |

La lista completa está en [`references/arca-fiscal-rules.md`](references/arca-fiscal-rules.md).

## Seguridad

Como toda skill, esta incluye instrucciones que Claude ejecuta en un entorno con acceso al filesystem. Revisá siempre el contenido de `SKILL.md` y los archivos en `references/` antes de instalar. Solo instalá skills de fuentes en las que confiás.

Para más información sobre consideraciones de seguridad, consultá la [documentación de Anthropic sobre seguridad en code execution](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Contribuciones

Las reglas fiscales argentinas cambian. Si encontrás una URL rota, un código de comprobante nuevo, o una regla desactualizada, abrí un issue o un PR.

## Disclaimer

Esta skill no constituye asesoramiento legal ni contable. Verificá siempre contra la documentación oficial de ARCA antes de implementar cambios en producción.

## Licencia

MIT
