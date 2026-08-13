# Spark Lab · Entorno de prácticas

Entorno listo para ejecutar PySpark y ver el Spark UI (DAG, stages, tasks) sin
instalar nada en tu ordenador. Funciona igual en cualquier PC, incluidos equipos
de empresa o de aula sin permisos de administrador.

## Cómo empezar

1. Haz clic en el botón de abajo (necesitas una cuenta de GitHub, gratis).
2. Espera 1-2 minutos mientras se prepara el entorno.
3. Abre `sesion1-introspark/00-primer-contacto.ipynb` y ejecuta las celdas en orden.
4. Cuando aparezca el aviso de puerto **4040**, ábrelo — ahí está el Spark UI.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/javifepa/spark-lab-alumnos)

## Qué incluye
- Python + PySpark + Jupyter ya instalados y configurados
- Puerto 8888 → Jupyter Notebook
- Puerto 4040 → Spark UI (aparece al ejecutar cualquier acción de Spark)
- `sesion1-introspark/` → notebooks y datos de la primera sesión

## Elegir el entorno de Python (kernel) del notebook

⚠️ Esto puede pasar **aunque ya tuvieras el Codespace creado de antes** — la
selección de kernel no siempre se recuerda entre sesiones, así que
conviene revisarlo cada vez que abres el notebook (parecido a lo que pasa
con la visibilidad del puerto 4040 más abajo).

### Síntomas de que el kernel es el equivocado
Al ejecutar la primera celda puede pasar una de estas dos cosas:

- Un aviso en rojo: *"La ejecución de celdas con 'Python 3.12.3' requiere
  el paquete ipykernel. Crear un entorno de Python con los paquetes
  necesarios. O instale 'ipykernel' mediante el comando:
  `/usr/bin/python3 -m pip install ipykernel -U --user --force-reinstall`"*
- O, si ya tiene `ipykernel`, un `ModuleNotFoundError: No module named
  'pyspark'`.

**No sigas la solución rápida que sugiere ese aviso** (instalar
`ipykernel` con pip) — eso lo instalaría en el Python del sistema, que
sigue sin tener PySpark. El problema no es que falte un paquete, es que
está seleccionado el entorno equivocado.

### Por qué pasa
Al abrir un notebook por primera vez, VS Code puede seleccionar por
defecto el Python del sistema operativo del contenedor
(`Python 3.12.3` / `/usr/bin/python3`) en vez del entorno correcto. Este
Codespace usa la imagen `quay.io/jupyter/pyspark-notebook`, que instala
Python, PySpark y todas sus dependencias dentro del entorno **conda
`base`** (`/opt/conda/bin/python`) — no en el Python del sistema.

### Cómo elegir el kernel correcto
1. Arriba a la derecha del notebook verás el kernel actual, por ejemplo
   **"🐍 Python 3.12.3"** — haz clic ahí.
2. Se abre un desplegable **"Cambiar el kernel para
   `<nombre-del-notebook>.ipynb`"** con las opciones disponibles, por
   ejemplo:
   - `Python 3.12.3 /usr/bin/python3` ← el equivocado
   - **`base (Python 3.13.14) /opt/conda/bin/python`** ← elige este
   - `Seleccionar otro kernel...`
3. Elige la opción **`base (...) /opt/conda/bin/python`**.
4. Vuelve a ejecutar las celdas desde el principio.

(Los números de versión exactos —`3.12.3`, `3.13.14`— pueden variar según
cuándo se creó la imagen; lo que importa es elegir la ruta
`/opt/conda/bin/python`, no `/usr/bin/python3`.)

## Si el puerto 4040 se queda en "Connecting to the forwarded port..."
Es un problema conocido de los puertos privados de Codespaces, no del entorno.
Solución en dos clics:

1. Ve a la pestaña **PUERTOS** del panel inferior de VS Code.
2. Clic derecho sobre la fila del puerto **4040** → **Port Visibility** → **Public**.
3. Vuelve a abrir el puerto (icono del globo).

Se pierde al recrear el Codespace, así que hay que repetirlo cada vez que se
empieza de cero (no se puede dejar fijado de fábrica: `devcontainer.json`
permite declarar `visibility: public` en `portsAttributes`, pero VS Code
auto-detecta el puerto 4040 en caliente cuando Spark lo abre y esa detección
no siempre hereda la configuración declarada).

## Cuota gratuita
Cada alumno usa su propia cuenta de GitHub, que incluye gratis 120 core-hours/mes
(~60h de uso real) — de sobra para las sesiones de un curso.
