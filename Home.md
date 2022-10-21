## Comandos básicos 
Para inicializar un repositorio local -> **git init**

Listar ramas -> **git branch**

Crear una rama nueva -> **git checkout -b rama**
> Siempre crear una rama nueva para trabajar cualquier asignación, tanto local como online

Eliminar una rama -> **git branch -r rama**

Realizar un commit -> **git commit -m "[Mensaje]"
> Formato de mensaje: [TALLER/LABORATORIO] Cambio realizado

## Con respecto al repositorio online
Clonar el repositorio -> **git clone [enlace]**
> Si no les deja la rama remota puesta, hacer el próximo comando

Para conectarse por primera vez -> **git remote add origin [enlace]** 

Consultar ramas remotas -> **git remote -v**

Conectarse a una rama remota desde una local -> **git push --set-upstream origin rama**
> La rama debe existir en el repositorio remoto para que la rama local pueda conectarse

## Proceso para un flujo de trabajo exitoso
Luego de terminar los cambios correspondiente a lo que se este haciendo se debe realizar **commit** local y luego **push** a la rama de trabajo
utilizando **git push [origin/rama-remota] [rama-local]**. Posteriormente realizar **merge** de forma local para evitar dejar cambios antiguos anteriores a lo mas reciente del repositorio -> **git merge [rama de trabajo] main** 

Una vez enviado el o los **commits** mediante el **push** se procede a realizar un nuevo **pull request** en GitHub comparando la rama de trabajo y el main. Se procede a detallar los cambios en los comentarios del pull request a medida que se realicen nuevos push hasta que la asignación esté lista. 

Terminado el trabajo en cuestión se procede a realizar **merge** desde el **pull request**
> **OJO: SE DEBE ESTAR 100% SEGURO QUE NO QUEDAN CAMBIOS PENDIENTES POR REALIZAR**

Para finalizar, se elimina la rama de trabajo tanto local como remotamente y se realiza **pull** utilizando **git pull origin main** para tener la última versión del respositorio.

### **FIN**

