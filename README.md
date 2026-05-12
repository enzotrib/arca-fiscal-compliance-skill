# ARCA Fiscal Compliance Skill

Skill para asistentes de IA que guía el diseño, revisión e implementación de comprobantes fiscales argentinos bajo las reglas de AFIP/ARCA.

Cubre facturas, notas de crédito, notas de débito, emisión de CAE/CAEA, integración WSFE/WSAA, campos fiscales inmutables, comprobantes asociados (`CbtesAsoc`), bloqueo de formularios en frontend, validación backend, idempotencia, auditoría, y checklists de QA y compliance.

## ¿Qué es una Skill?

Una skill es un conjunto de instrucciones empaquetadas como archivos Markdown que un asistente de IA carga dinámicamente para mejorar su rendimiento en tareas especializadas. En lugar de explicar las reglas fiscales argentinas en cada conversación, la skill las tiene disponibles y las aplica automáticamente cuando son relevantes.

## ¿Para quién es?

Para cualquier desarrollador o equipo que trabaje con facturación electrónica argentina, sin importar el stack tecnológico. La skill es **agnóstica a la tecnología** — aplica igual si el proyecto usa PHP, JavaScript, Python, Java, .NET, Ruby, Go, o cualquier otro lenguaje.

## Estructura

```
arca-fiscal-compliance/
├── SKILL.md                            # Archivo principal de la skill
├── references/
│   └── arca-fiscal-rules.md            # Reglas detalladas, URLs oficiales, códigos, patrones
└── agents/
    └── openai.yaml                     # Metadata para integración con agentes OpenAI
```

## Instalación

### Claude.ai (web)

1. Descargá este repositorio como ZIP (botón verde **Code** → **Download ZIP**).
2. Abrí [claude.ai](https://claude.ai) → ícono de perfil → **Settings** → **Features** → **Skills**.
3. Asegurate de que **Code execution and file creation** esté activado.
4. Hacé clic en **"+"** → **"+ Create skill"** → subí el ZIP.
5. La skill aparece en tu lista y se activa/desactiva con un toggle.

> **Nota:** Las custom skills en claude.ai son individuales por usuario. En planes Team/Enterprise se pueden compartir con la organización.

### Claude Code (terminal)

**Instalación personal** (disponible en todos tus proyectos):

```bash
# Clonar directo a tu carpeta de skills
git clone https://github.com/TU_USUARIO/arca-fiscal-compliance.git ~/.claude/skills/arca-fiscal-compliance
```

**Instalación por proyecto** (compartida con el equipo via git):

```bash
# Desde la raíz de tu proyecto
mkdir -p .claude/skills
git clone https://github.com/TU_USUARIO/arca-fiscal-compliance.git .claude/skills/arca-fiscal-compliance

# Commitear para que todo el equipo la tenga
git add .claude/skills/
git commit -m "Add ARCA fiscal compliance skill"
```

> Reiniciá Claude Code después de instalar. Las skills se cargan al inicio de sesión.

### Claude API

Subí la skill como ZIP a través de la [Skills API](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). Las skills subidas por API están disponibles para todo el workspace.

### Otros asistentes compatibles con SKILL.md

La skill sigue el [estándar Agent Skills](https://agentskills.io), por lo que es compatible con cualquier herramienta que soporte el formato `SKILL.md` (Codex CLI, Cursor, Gemini CLI, etc.). Copiá la carpeta al directorio de skills de tu herramienta.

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

## Documentación oficial de referencia

La skill apunta a fuentes oficiales verificadas. Las principales:

| Recurso | URL |
|---|---|
| Portal Web Services SOAP | https://www.afip.gob.ar/ws/ |
| Manual del desarrollador wsfev1 (PDF) | https://www.afip.gob.ar/ws/documentacion/manuales/manual-desarrollador-ARCA-COMPG-v4-0.pdf |
| Especificación técnica WSAA (PDF) | https://www.afip.gob.ar/ws/wsaa/especificacion_tecnica_wsaa_1.2.2.pdf |
| Tablas del sistema (tipos, IVA, monedas) | https://www.afip.gob.ar/fe/ayuda/tablas.asp |
| Homologación externa (testing) | https://www.afip.gob.ar/ws/documentacion/homologacion-externa.asp |

La lista completa está en [`references/arca-fiscal-rules.md`](references/arca-fiscal-rules.md).

## Contribuciones

Las reglas fiscales argentinas cambian. Si encontrás una URL rota, un código de comprobante nuevo, o una regla desactualizada, abrí un issue o un PR.

## Disclaimer

Esta skill no constituye asesoramiento legal ni contable. Verificá siempre contra la documentación oficial de ARCA antes de implementar cambios en producción.

## Licencia

MIT
