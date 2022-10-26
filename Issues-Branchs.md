# 1) Identificar la ISSUE

Es necesario que todas las modificaciones al codigo (design, frontend, backend) estén referenciadas a una issue. No se debe trabajar por fuera de las issues. Si no se puede identificar la issue hay dos alternativas: O bien crearla como nueva (si o si referida a una US-User Story existente, con el número de TK siguiente a las ya existentes en esa US) y cuidando de no generar issues duplicadas, o bien consultar en el grupo de WhatsApp.<br/>
Al momento de buscar las issues conviene hacerlo desde la vista del proyecto, empezando por la vista de [User Stories](https://github.com/users/marioG130/projects/2/views/2), y luego ir pasando por el [SPRINT1](https://github.com/users/marioG130/projects/2/views/4), luego el [SPRINT2](https://github.com/users/marioG130/projects/2/views/5) y luego el [SPRINT3](https://github.com/users/marioG130/projects/2/views/6). En todas estas vistas el orden es alfabetico (las US están ordenadas y las TK también), lo que facilita la búsqueda. Por otro lado en estas vistas están si o si todas las issues, independientemente de su estado o de sus etiquetas.

# 2) Ingresar a la issue elgida

Para ello hacer click en la issue del proyecto, ahi muestra un resumen, ir al link de la derecha "Open in new tab" y abrirá la issue completa en una neuva pestaña. En la issue, en el panel lateral, en "Development" hacer click en "Create a branch". Ahi propone un nomnbre automático, por ejemplo **Branch name = 56-tk03-2-estructura-general**, si se lo modifica no tocar la primera parte (el numero de issue para GitHub y el numero de issue para nosotros). Luego en **Repo destination = marioG130/ISPC-FullStack-2022** y hacer click en **[x] Checkout locally**, finalmente apretar el botón "Create branch". En ese momento se habrá creado una nueva rama para hacer los cambios deseados.

# 3) Trabajar sobre la rama

A continuación se describen los comandos para trabajar en consola. Cuando se empieza a trabajar en la issue es importante estar ubicados en la rama principal y hacer un **pull** antes de pasarse a la rama particular. Si se vuelve a trabajar otro dia en el mismo tema, antes de subir los cambios, igualmente conviene volver a traer la "main" por las dudas otro compañero haya hecho cambios que afecten en lo que estoy trabajando.

    $ cd <al directorio base donde se ubica el repo>
    $ git checkout main
    $ git pull
    $ git status
        En la rama main
        Tu rama está actualizada con 'origin/main'.
        nada para hacer commit, el árbol de trabajo está limpio

En lo que sigue se usa el ejemplo de la tarea "56-tk03-2-.....", eso será diferente en cada caso, igualmente verificar siempre que se está trabajando sobre la issue correcta, ya que en algún momento pueden hacer varias ramas particulares que estén activas.

    $ git branch
        * main
        56-tk03-2-estructura-general

    $ git checkout 56-tk03-2-estructura-general
        Rama '56-tk03-2-estructura-general' configurada para hacer seguimiento a la rama remota '56-tk03-2-estructura-general' de 'origin'.
        Cambiado a nueva rama '56-tk03-2-estructura-general'

    $ git status
        En la rama 56-tk03-2-estructura-general
        Tu rama está actualizada con 'origin/56-tk03-2-estructura-general'.
        nada para hacer commit, el árbol de trabajo está limpio

    $ git branch
        * 56-tk03-2-estructura-general
        main

Se hacen todos los cambios deseados en los archivos:

    $ git add ....     <-- para agregar archivos modificados
    $ git rm ....      <-- para borrar archivos
    $ git mv ....      <-- para cambiar de lugar archivos
    $ git add -A       <-- incorpora modif., agregados, borrados
    $ git status
         Cambios a ser confirmados:
         ....... verificar que todo esté bien
    $ git commit -m '......'

Se suben los cambios al repo (se puede subir mas de un commit)

  $ git push -u origin 56-tk03-2-estructura-general 
        Username for 'https://github.com': ...........
        Password for 'https://......@github.com':  ... PAT(Personal Access Token) ....

# 4) Hacer el merge con la rama principal "main"

Entar el [repo en Github](https://github.com/marioG130/ISPC-FullStack-2022) al tercer enlace superior "Pull requests". 



Finalmente, entar el [repo en Github](https://github.com/marioG130/ISPC-FullStack-2022) al enlace donde está la [cantidad de commits](https://github.com/marioG130/ISPC-FullStack-2022/commits/main) y verificar que con mi usuario aparezcan 2 commits: el primero con los cambios que hice (con el comentario que puse en el commit) y el segundo con el "Merge pull request". 


# 5) Para que nos quede bien en nuestra computadora local:

    $ cd <al directorio base donde se ubica el repo>
    $ git checkout main
    $ git pull                <-- debe traer los 2 commits del merge
    $ git status
