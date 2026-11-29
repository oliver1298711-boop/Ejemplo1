### Iniciar el repositorio

Si tu archivo todavía no tiene un repositorio, inicialo con `git init .`.
Recuerda que el `.` significa "En el directorio que estoy ahora mismo".

### Clonar un repositorio

Si el proyecto ya existe en otro lugar (GitHub, GitLab, etc.), puedes descargarlo con todo su historial usando `git clone`. Esto crea una carpeta nueva con el repositorio listo para usar y el `remote` ya configurado.

## Comandos

`git clone https://github.com/usuario/repo.git` -> clona el repositorio por HTTPS en una carpeta nueva con el nombre del repo.
`git clone git@github.com:usuario/repo.git` -> clona el repositorio por SSH, necesitas tener tu llave SSH configurada en GitHub.
`git clone https://github.com/usuario/repo.git mi-carpeta` -> clona el repositorio en una carpeta con el nombre que elijas.

### Agregar archivos

Después de iniciar el repositorio, tienes que agregar los archivos para que Git los pueda trackear.
`git add` es el comando que hace eso.

## Comandos

`git add .` -> agrega todos los archivos en el directorio actual, si estás en `src/` agregará todo dentro de `src/`.
`git add archivo.txt archivo2.txt1 src/archivo3.txt` -> agrega los archivos uno por uno al repositorio.

### Ver el estado del repositorio

Antes de hacer un commit, conviene revisar qué archivos cambiaron, cuáles están listos para guardarse y cuáles Git todavía no trackea.

## Comandos

`git status` -> muestra los archivos modificados, los agregados (staged) y los que no están trackeados.
`git diff` -> muestra los cambios exactos que hiciste en los archivos que aún no has agregado.
`git diff --staged` -> muestra los cambios exactos de los archivos que ya agregaste con `git add`.

### Guardar los cambios finales

Después de agregar los archivos a git, para guardar esos cambios tienes que hacer un commit.

## Comandos

`git commit -m "titlo" -m "descripcion"` -> crea un commit con titulo y descripcion, la descripción es opcional.

### Ver el historial

Cada commit queda registrado. Puedes revisar quién cambió qué y cuándo.

## Comandos

`git log` -> muestra el historial completo de commits.
`git log --oneline` -> muestra el historial resumido, un commit por línea.

### Crear otra branch

Una branch (rama) es una línea de desarrollo independiente. Te permite trabajar en una función nueva o probar algo sin tocar el código principal (`main`). Cuando termines, puedes unir los cambios con un `merge`.

## Comandos

`git branch` -> lista las branches locales y marca en la que estás.
`git branch nombre` -> crea una branch nueva, pero no te cambia a ella.
`git switch nombre` -> te cambia a la branch indicada.
`git switch -c nombre` -> crea una branch nueva y te cambia a ella en un solo paso.
`git merge nombre` -> une los cambios de la branch `nombre` a la branch en la que estás.
`git branch -d nombre` -> borra una branch que ya fue unida.

### `pull` & `push`

`push` sube tus commits locales al repositorio remoto. `pull` descarga los commits nuevos del remoto y los une con tu branch actual. Haz `pull` antes de `push` para evitar conflictos.

## Comandos

`git push` -> sube tus commits a la branch remota que ya está configurada.
`git push -u origin nombre` -> sube una branch por primera vez y la vincula con el remoto, así luego basta con `git push`.
`git pull` -> descarga y une los cambios del remoto en tu branch actual.
`git fetch` -> descarga los cambios del remoto sin unirlos todavía.

### Manejar los `remote`s

Un `remote` es una versión de tu repositorio alojada en otro lugar (normalmente GitHub). Por convención, el principal se llama `origin`.

## Comandos

`git remote -v` -> lista los remotes configurados y sus URLs.
`git remote add origin https://github.com/usuario/repo.git` -> agrega un remote nuevo llamado `origin`.
`git remote add origin git@github.com:usuario/repo.git` -> agrega un remote nuevo llamado `origin` usando SSH.
`git remote set-url origin https://github.com/usuario/otro.git` -> cambia la URL de un remote existente.
`git remote remove origin` -> elimina el remote.

### Deshacer cambios

Si te equivocaste, Git tiene varias formas de volver atrás según el caso. Ten cuidado: algunos comandos borran cambios sin posibilidad de recuperarlos.

## Comandos

`git restore archivo.txt` -> descarta los cambios que hiciste en un archivo (no se pueden recuperar).
`git restore --staged archivo.txt` -> saca un archivo del staging, pero conserva los cambios.
`git commit --amend -m "nuevo titulo"` -> corrige el mensaje del último commit (no lo hagas si ya hiciste `push`).
`git revert <hash>` -> crea un commit nuevo que deshace los cambios de un commit anterior, sin reescribir el historial.

### Ignorar archivos

Algunos archivos no deben subirse al repositorio (dependencias, binarios, archivos de configuración con contraseñas). Se listan en un archivo llamado `.gitignore` en la raíz del proyecto.

## Comandos

`echo "node_modules/" >> .gitignore` -> agrega una carpeta al `.gitignore`.
`git rm --cached archivo.txt` -> deja de trackear un archivo que ya estaba en el repositorio, sin borrarlo del disco.

### Guardar cambios temporalmente

Si necesitas cambiar de branch pero no quieres hacer commit de un trabajo a medias, `git stash` lo guarda en un cajón aparte y deja tu directorio limpio.

## Comandos

`git stash` -> guarda los cambios actuales y limpia el directorio.
`git stash list` -> muestra los stashes guardados.
`git stash pop` -> recupera el último stash y lo elimina de la lista.
