Se describen a continuación todos los comandos necesarios para trabajar el en repo grupal, para hacerlo via linea de comandos (otra forma sería hacerlo via VisualStudio). Las instrucciones son para trabajar modificando la rama principal "main". Sin embargo, desde el comienzo del SPRINT2 se decide trabajar en ramas separadas, generadas desde las issues para luego hacer "merge" a la rama principal.

# 1) Tareas Iniciales

    $ git config -l    
        para verificar que git está instalado y tiene configurado el usuario correcto
        
    $ cd <al directorio base donde se ubica el repo>
    
    $ git clone https://github.com/marioG130/ISPC-FullStack-2022.git
    $ cd ISPC-FullStack-2022
    $ git branch
        * main
    $ git status
        En la rama main
        Tu rama está actualizada con 'origin/main'.
        nada para hacer commit, el árbol de trabajo está limpio

        
# 2) Realizar cambios en rama principal "main"

    --> hacer los cambios que se quieran a los archivos
    --> agregar nuevos archivos (luego git add ...)
    --> git mv viejo-nombre nuevo-nombre                             <-- para cambiar nombre archivos
    --> git mv vieja-ubicacion-relativa nueva-ubicacion-relativa     <-- para mover archivos de lugar
    --> git add -A                                                   <-- incorpora todo: modif., nuevos, borrados
    
    $ git status
         Cambios a ser confirmados:
         ....... verificar que todo esté bien
         
    $ git commit -m "...mensaje..."

    
# 3) Subir a remoto en rama principal "main"

    $ git push -u origin main    
        Username for 'https://github.com': ..........
        Password for 'https://......@github.com':  ... PAT(Personal Access Token) ....

Para ver como generar ese token PAT ver https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token


