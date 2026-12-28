<p align="center"><img src="docs/logo.svg" width="112" alt=""></p>
<h1 align="center">orquestador</h1>
<p align="center">Una terminal que manda cada tarea al especialista adecuado y, si un proveedor falla, sigue con otro.</p>
<p align="center">
  <a href="#instalar"><b>Instalar</b></a> ·
  <a href="#cómo-funciona">Cómo funciona</a> ·
  <a href="#órdenes-útiles">Órdenes</a> ·
  <a href="docs/referencia.md">Referencia técnica</a>
</p>

<p align="center"><img src="docs/cover.webp" alt="Un punto del que salen cinco vías, con una de ellas encendida"></p>

> **In English:** an agentic terminal that classifies each task, picks a skill and a model for it, and fails over across 24 LLM providers, many with a free tier. The interface is in Spanish.

<p align="center"><img src="docs/demo.webp" alt="Ocho tareas distintas y el especialista que recibe cada una"></p>
<p align="center"><sub>Las decisiones son las que toma de verdad su clasificador con esas ocho frases.</sub></p>

Le escribes lo que quieres. Decide si es cosa de Python, de SQL, de un Word o de una web, carga las instrucciones de ese especialista, elige un modelo y se pone a trabajar en tu carpeta.

<p align="center"><img src="docs/screenshot.png" width="820" alt="orquestador reconoce una tarea de Python, elige el especialista y crea el archivo"></p>

## Instalar

**Windows (PowerShell)**

```powershell
irm https://raw.githubusercontent.com/VortexJer/orquestador/main/install.ps1 | iex
```

**Linux y macOS**

```bash
curl -fsSL https://raw.githubusercontent.com/VortexJer/orquestador/main/install.sh | bash
```

Después, añade al menos una clave y arranca:

```bash
orquestador --config      # te las pide una a una
orquestador
```

Si usas [NovaChat](https://github.com/VortexJer/NovaChat-AI), `orquestador --account` trae las claves de tu cuenta.

## Cómo funciona

1. **Clasifica** la tarea en uno de sus 21 dominios.
2. **Elige especialista.** Hay 28: doce lenguajes, seguridad, infraestructura, webs, documentos de Office, depuración, tests, investigación…
3. **Elige modelo** según lo que pide la tarea, entre los proveedores que tengas configurados. Si uno falla o se queda sin cupo, pasa al siguiente.
4. **Trabaja** con herramientas para leer, escribir, buscar y comprobar el resultado.

## Órdenes útiles

| | |
|---|---|
| `orquestador -c` | Seguir con la última sesión |
| `orquestador -r` | Elegir una sesión anterior |
| `orquestador --diff` | Ver qué ha cambiado en tu carpeta |
| `orquestador --undo` | Deshacerlo |
| `orquestador --skill sql-specialist "…"` | Forzar un especialista |
| `orquestador --usage` | Ver los tokens gastados |
| `orquestador --doctor` | Comprobar la instalación |

`orquestador --help` enseña el resto.

## Qué puede tocar

- Lee y trabaja en la carpeta que elijas con `--workspace`. Para guardar fuera de ella te pregunta aparte, y nunca escribe en las carpetas del sistema.
- Pide confirmación antes de escribir, ejecutar o instalar paquetes. Con `--yes` no pregunta nada, tampoco para guardar fuera: úsalo con cuidado.
- Tus tareas y los archivos que lea se envían al proveedor del modelo que las resuelva.

## Si algo falla

- **No arranca o no encuentra modelos.** `orquestador --doctor` dice qué falta. Casi siempre es una clave: `orquestador --config`.
- **Ha elegido mal al especialista.** Dilo tú: `orquestador --skill go-specialist "…"`.
- **No te gusta lo que ha hecho.** `--diff` para verlo y `--undo` para deshacerlo.
- **Va lento o se corta.** Los planes gratuitos tienen límites por minuto. Con claves de dos o tres proveedores, salta de uno a otro.

## Estado

La terminal es la parte que se usa. El repositorio incluye también un servicio (`/v1/generate`) pensado para una GPU propia, en el que por ahora solo están activados dos especialistas. [Cómo levantarlo y cómo está hecho](docs/referencia.md).

## Pruebas

```bash
pip install -r requirements-dev.txt
playwright install chromium
pytest -q                               # unas 1.100 pruebas
python -m eval.scripts.eval_router      # exactitud del clasificador
```

El clasificador acierta los 117 casos de su evaluación, que se escribió para este proyecto. Si baja del 85 %, la orden termina con error.
