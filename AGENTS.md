# Instrucciones para agentes

Valen para cualquier agente, en cualquier máquina o entorno (local, nube, CI).

## Autoría de los commits (obligatorio)

El gráfico de contribuciones de Nayim (@nayimgr) debe reflejar solo su trabajo real.

**Pueden ir a su nombre** únicamente los commits de desarrollo hechos con Nayim
o a petición suya: funciones, interfaz (GUI), correcciones, configuración o
documentación.

**Nunca pueden ir a su nombre** los commits de datos ni los automáticos:
publicaciones de `gh-pages`, exportaciones, actualizaciones periódicas y todo lo
que lance un cron, un servicio, un bucle, un hook o CI. Van siempre, como autor
**y** como committer, a nombre del bot:

- Nombre: `github-actions[bot]`
- Email: `41898282+github-actions[bot]@users.noreply.github.com`

Reglas prácticas:

- No mezcles datos y código en un mismo commit.
- Los datos no van en `main`. Se publican en `gh-pages` solo con `publish.sh`,
  que ya fija la identidad del bot con `GIT_AUTHOR_*` y `GIT_COMMITTER_*`. No
  quites esas variables.
- Si creas otra automatización que haga commits, fija esa identidad en el propio
  script. No dependas de la configuración de git de la máquina ni la cambies.
- Antes de activar una automatización, haz una ejecución y comprueba la autoría:
  `git fetch origin && git log -1 --format='%an <%ae> | %cn <%ce>' origin/gh-pages`
- Si cambias `publish.sh`, haz `git pull` en la máquina que lo ejecuta. Hasta
  entonces seguirá usando la versión antigua.
- Si dudas de a nombre de quién va un commit, pregunta antes de hacerlo.

Motivo: entre octubre y diciembre de 2026 el cron publicó cada 30 minutos con la
identidad de Nayim y añadió unas 48 contribuciones falsas al día. El push
forzado a `gh-pages` no las quitó del gráfico; hubo que borrar y recrear el repo.
