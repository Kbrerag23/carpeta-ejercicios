# Ejercicios Capítulo 2

1. ¿En qué directorio se encuentran los ficheros de configuración del sistema?

   Los ficheros de configuración se encuentran en /etc.
2. Para entrar en un sistema Linux hace falta a) nombre de usuario, contraseña y dirección IP, b) nombre de usuario y contraseña o c) únicamente una contraseña.

   Para entrar al sistema es la B.
3. Muestra el contenido del directorio actual.

   ```bash
   $ ls
   ```

   ![](assets/20251022_193013_image.png)
4. Muestra el contenido del directorio que está justo a un nivel superior.

   ```bash
   $ ls ..
   ```

   ![](assets/20251022_193132_image.png)
5. ¿En qué día de la semana naciste?, utiliza la instrucción cal para averiguarlo

   Nací el 2 de noviembre de 2006.

```bash
$ cal -1 11 2006
```

![](assets/20251022_193357_image.png)

6. Muestra los archivos del directorio /bin.

   ```bash
   $ ls /bin
   ```

   ![](assets/20251022_193506_image.png)
7. Suponiendo que te encuentras en tu directorio personal (/home/nombre), muestra un listado del contenido de /usr/bin a) con una sola línea de comando, b) moviéndote paso a paso por los directorios y c) con dos líneas de comandos.

   a)

   ```bash
   $ ls /usr/bin
   ```

   ![](assets/20251022_193741_image.png)

b)

```bash
$ cd ../../
cd usr/bin
ls
```

![](assets/20251022_193840_image.png)

c)

```bash
$ cd ../../usr/bin
ls
```

![](assets/20251022_193920_image.png)

8. Muestra todos los archivos que hay en /etc y todos los que hay dentro de cada subdirectorio, de forma recursiva (con un solo comando).

   ```bash
   $ ls -R /etc
   ```

   ![](assets/20251022_193958_image.png)
9. Muestra todos los archivos del directorio /usr/X11R6/bin ordenados por tamaño (de mayor a menor). Sólo debe aparecer el nombre de cada fichero, sin ninguna otra información adicional.

```bash
$ ls -lS /usr/X11R6/bin | awk '{print $9}
```

10. Muestra todos los archivos del directorio /etc ordenados por tamaño (de mayor a menor) junto con el resto de características, es decir, permisos, tamaño, fechas de la última modificación, etc. El tamaño de cada fichero debe aparecer en un formato “legible”, o sea, expresado en Kb, Mb, etc.

    ```bash
    $ ls -lhS /etc
    ```
    ![](assets/20251022_194336_image.png)
11. Muestra todos los archivos del directorio /bin ordenados por tamaño (de menor a mayor). Sólo debe aparecer el tamaño y el nombre de cada fichero, sin ninguna otra información adicional. El tamaño de cada fichero debe aparecer en un formato “legible”, o sea, expresado en Kb, Mb, etc.

    ```bash
    $ ls -Slh /bin
    ```
    ![](assets/20251022_194418_image.png)
12. Muestra el contenido del directorio raíz utilizando como argumento de ls una ruta absoluta.

    ```bash
    $ ls /
    ```
    ![](assets/20251022_194523_image.png)
13. Muestra el contenido del directorio raíz utilizando como argumento de ls una ruta relativa. Suponemos que el directorio actual es /home/elena/documentos.

    ```bash
    $ ls ../../../
    ```
    ![](assets/20251022_194601_image.png)
14. Crea el directorio gastos dentro del directorio personal.

    ```bash
    $ mkdir gastos
    ```
    ![](assets/20251022_194625_image.png)
15. ¿Qué sucede si se intenta crear un directorio dentro de /etc?

    ```bash
    $ cd /etc

    mkdir prueba
    mkdir: no se puede crear el directorio prueba: Permiso denegado.
    ```
    ![](assets/20251022_194740_image.png)
16. Muestra el contenido del fichero /etc/fstab.

    ```bash
    $ ls /etc/fstab
    ```
    ![](assets/20251022_194833_image.png)
17. Muestra las 10 primeras líneas del fichero /etc/bash.bashrc

    ```bash
    $  head /etc/bash.bashrc
    ```
    ![](assets/20251022_195036_image.png)
18. Crea la siguiente estructura de directorios dentro del directorio de trabajo personal:

    ![](assets/20251003_110326_image.png)

    ````bash
    $ mkdir multimedia
    cd multimedia
    mkdir musica imagenes video presentaciones
    cd imagenes
    mkdir personales otras

    ````
    ![](assets/20251003_111614_image.png)
19. Crea un fichero vacío dentro del directorio musica, con nombre estilos_favoritos.txt

    ````bash

    ```$ touch musica/estilos_favoritos.txt

    ````
    ![](assets/20251022_195444_image.png)

    ````bash
    $ nano musica/estilos_favoritos.txt

    ```
    ````
20. Utiliza tu editor preferido para abrir el fichero estilos_favoritos.txt e introduce los
    estilos de música que más te gusten. Guarda los cambios y sal.

    ````bash
    $ nano musica/estilos_favoritos.txt
    ````
    ![](assets/20251022_200013_image.png)

    ![](assets/20251022_200057_image.png)
21. Muestra todo el contenido de estilos_favoritos.txt

    ````bash
    $ cat musica/estilos_favoritos.txt
    ````
    ![](assets/20251022_200259_image.png)
22. Muestra las 3 primeras líneas de estilos_favoritos.txt

    ```bash
    $ head -n 3 musica/estilos_favoritos.txt

    ```
    ![](assets/20251022_200501_image.png)
23. Muestra la última línea de estilos_favoritos.txt

    ```bash
    $ tail -n 1 musica/estilos_favoritos.txt

    ```
    ![](assets/20251022_200610_image.png)
24. Muestra todo el contenido del fichero estilos_favoritos.txt excepto
    la primera línea. Se supone que no sabemos de antemano el número de líneas del fichero.

    ```bash
    $ tail -n +2 musica/estilos_favoritos.txt

    ```
    ![](assets/20251022_200705_image.png)
