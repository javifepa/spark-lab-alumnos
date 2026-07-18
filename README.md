# Spark Lab · Entorno de prácticas

Entorno listo para ejecutar PySpark y ver el Spark UI (DAG, stages, tasks) sin
instalar nada en tu ordenador. Funciona igual en cualquier PC, incluidos equipos
de empresa o de aula sin permisos de administrador.

## Cómo empezar

1. Haz clic en el botón de abajo (necesitas una cuenta de GitHub, gratis).
2. Espera 1-2 minutos mientras se prepara el entorno.
3. Abre `notebooks/00-primer-contacto.ipynb` y ejecuta las celdas en orden.
4. Cuando aparezca el aviso de puerto **4040**, ábrelo — ahí está el Spark UI.

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/javifepa/spark-lab-alumnos)

## Qué incluye
- Python + PySpark + Jupyter ya instalados y configurados
- Puerto 8888 → Jupyter Notebook
- Puerto 4040 → Spark UI (aparece al ejecutar cualquier acción de Spark)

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
