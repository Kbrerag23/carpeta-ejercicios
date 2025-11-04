# EJERCICIO FORTY

### Trabajo en local

1. Inicializa un nuevo repositorio Git en una carpeta llamada "forty" y agrega los archivos
   proporcionados en el aula virtual.

   ```bash
   $ mkdir forty
   cd forty
   git init
   ```
2. Renombra la rama master a main.

   ```bash
   $ git branch -M main
   ```
3. Haz que los ficheros README.txt , LICENSE.txt y passwords.txt sean ignorados por el control
   de versiones.

   ```bash
   $ touch .gitignore
   echo "README.txt" >> .gitignore
   echo "LICENSE.txt" >> .gitignore
   echo "passwords.txt" >> .gitignore

   ```
4. Crea el archivo passwords.txt . Comprueba que el control de versiones lo ignora

   ```bash
   $ echo "admin:1234" > passwords.txt
   git status
   ```
5. Crea una rama llamada "feature-content" . Muévete a esa rama. Cambia, en la línea 3477, el
   font-size por 1.5em en el archivo main.css . Confirma cambios y haz commit. Muestra los logs
   de la forma más gráfica posible.

   ```bash
   $ git checkout -b feature-content
   nano main.css 
   # Cambio el font-size por 1.5em en la línea 3477 
   git add main.css
   git commit -m "Cambiar font-size a 1.5em"
   git log --graph --oneline --decorate --all

   ```
6. Elimina el archivo "passwords.txt" en la carpeta forty . Verifica el estado del repositorio. ¿Hay cambios pendientes?

   ```bash
   $ rm passwords.txt
   git status

   ```
7. Crea un nuevo archivo llamado " about.html ", partiendo del archivo generic.html y agrégalo al repositorio, haz un nuevo commit.

   ```bash
   $ cp generic.html about.html
   git add about.html
   git commit -m "Agregar página about.html"

   ```
8. Cambia a la rama main . Examina los logs del repositorio de forma gráfica.

   ```bash
   $ git checkout main
   git log --graph --oneline --decorate --all
   ```
9. Modifica algo en el archivo generic.html , comprueba que hay cambios, y realiza otro commit .
   Examina los logs del repositorio de forma gráfica.

   ```bash
   $ nano generic.html 
   git add generic.html
   git commit -m "Modificar generic.html"
   git log --graph --oneline --decorate --all
   ```
10. Modifica algo en el fichero elements.html . Confirma los cambios, pero no hagas commit.

    ```bash
    $ nano elements.html
    ```
11. Mira las diferencias de elements.html . Los cambios no nos gustan, deshaz los cambios de
    elements.html . Comprueba que no hay cambios pendientes.

    ```bash
    $ git add elements.html
    git diff  
    git restore elements.html
    git status
    ```
12. Muestra las diferencias entre dos ramas.

    ```bash
    $ git diff main feature-content
    ```
13. Fusiona la rama "feature-content" con la rama principal (main). Muestra los logs del
    repositorio de una forma gráfica y completa.

    ```bash
    $ git checkout main
    git merge feature-content
    git log --graph --oneline --decorate --all
    ```
14. Crea una nueva rama llamada " hotfix " y en ella, corrige un error crítico en el archivo
    " index.html ". (Por ejemplo, añade el enlace a la nueva página about.html)

    ```bash
    $ git checkout -b hotfix
    nano index.html #añado en enlace a about.html 
    ```
15. Fusiona la rama "hotfix" con la rama principal y verifica el historial de commits de forma que se vean todas las ramas gráficamente. ¿Borrarías la rama hotfix ? ¿En qué caso? ¿Cómo?

    ```bash
    $ git add index.html
    git commit -m "Hotfix: añadir enlace a about.html"
    git checkout main
    git merge hotfix
    git log --graph --oneline --decorate --all
    ```

    Puedo borrar la rama ya que una rama hotfix se usa para **corregir un error urgente o crítico** directamente en producción y deberia borrarla después de fusionar con éxito hotfix en main y confirmar que todo funciona correctamente.

    ```bash
    $ git branch -d hotfix
    ```
16. Muestra el historial de cambios limitado a los últimos 3 commits.

    ```bash
    $ git log -3 --oneline
    ```
17. Etiqueta el commit actual como "v1.0" y muestra las etiquetas existentes.

    ```bash
    $ git tag v1.0
    git tag
    ```

### Trabajo en remoto

1. Sube al remoto los ficheros de tu repositorio local.

   ```bash
   $ git remote add origin https://github.com/Kbrerag23/forty.git
   git push -u origin main
   ```
2. En local, crea una rama 'feature-head'. Cambia el título en la sección head de index.html , borra los comentarios del head , o previos, también. Confirma y sube los cambios al remoto.

   ```bash
   $ git checkout -b feature-head
   nano index.html   # cambia el título en <head> y elimina comentarios
   git add index.html
   git commit -m "Actualizar head en index.html"
   git push -u origin feature-head
   ```
3. En remoto, crea una rama 'feature-articulo'. Duplica la página generic , nómbrala como
   articulo.html , y añade como contenido un artículo sobre Git. Confirma los cambios y realiza un commit. Muestra los commits del repositorio tal como se ven en GitHub.

   ![](assets/20251028_193321_image.png)
4. En el repositorio local examina los cambios. Actualiza el repositorio con el remoto. Fusiona en 'main' las dos ramas 'feature'. Crea la etiqueta 'v2.0'. Muestra los logs, commits, etiquetas y ramas actuales, en local y en remoto

   ```bash
   $ git fetch origin
   git checkout main
   git merge origin/feature-head
   git merge origin/feature-articulo
   git tag v2.0
   git log --graph --oneline --decorate --all
   git branch -a
   git tag
   ```
5. En tu copia local, crea una rama nueva . En la rama nueva, cambia los enlaces de la página
   index.html para que apunten correctamente a la nueva página articulo.html . Confirma los
   cambios.

   ```bash
   $ git checkout -b feature-links
   nano index.html   # actualizo los enlaces
   git add index.html
   git commit -m "Actualizar enlaces a articulo.html"
   ```
6. Muestra los logs de forma que se vean las ramas en tu copia local.

   ```bash
   $ git log --graph --oneline --decorate --all
   ```
7. Te gusta el resultado de los cambios. Incorpora los cambios de la rama nueva a la principal.

   ```bash
   $ git log --graph --oneline --decorate --all
   git checkout main
   git merge feature-links
   git branch -d feature-links
   ```
8. Sube los cambios al remoto borrando la rama nueva , si es necesario. Comprueba primero con un
   comando en local, las ramas que hay en el repositorio remoto.

   ```bash
   $ git push origin main --delete feature-links
   git push
   ```
9. Muestra en local los cambios en el archivo index.html entre la versión actual y la anterior.

   ```bash
   $ git diff HEAD~1 HEAD index.html
   ```
10. En el repositorio en GitHub, navega hasta el archivo index.html y selecciona la opción "History".


![](assets/20251028_193644_image.png)
