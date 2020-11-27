Dueño y creador: Ing. Humberto Enoch Garza de Cos
# Pasos para realizar modificaciones al proyecto:
Requisitos:
1. Cuenta de github
2. Aplicación gitbash 

A traves de la aplicacion gitbash se clona el repositorio de manera local con el comando git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY, el url lo puedes obtener debajo del boton Code en la parte http del poryecto.
Para crear un branch bajo cualquier branch se usa el comando de gitbash git checkout -b BRANCHINFERIOR BRANCHSUPERIOR Para que el branch se guarde use el comando git push --set-upstream origin BRANCHINFERIOR. 

Para subir el codigo se utilizan los siguientes comandos git add --all; git commit; git push; deberas escribir un comentario en el editor Vimm y guardar con el comando :wq.

Para realizar un pull request, se elige el branch al que se realizaran los cambios dentro de la pagina de github y despues compararlo con el branch que contiene el codigo. Si existe algun error de compatibilidad aparecera la opcion para editar el codigo.
Despues se da clic a la opción merge y listo.
Cuando termines de llenar los branches, realizas los pull request y esto es mas facil realizarlo a traves de la pagina web de github seleccionando todos los branches, pull request en el branch elegido y eliges compararlo con el branch develop. Si se presenta algun error puedes editar el codigo siguiendo las indicaciones para realizar el merge.
