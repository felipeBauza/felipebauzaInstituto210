Configuración de clave SSH y conexión a GitHub

1) Generamos la clave SSH
Se generó una clave SSH con el siguiente comando:
ssh-keygen -t ed25519 -C "bauzainstituto210@gmail.com"
Durante el proceso:

Se dejó la ubicación por defecto: /home/maquina2/.ssh/id_ed25519
Finalmente se generó correctamente la clave

2)Agregamos la  clave SSH a la cuenta de GitHub

Ejecutamos el comando: $ cat ~/.ssh/id_ed25519.pub
Copiamos lo que nos devuelve: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDnP1u+RiRLfAILXAQiYuecM56OyJS6Dyo4keHdVNDGd bauzainstituto210@gmail.com

3) Clonado del repositorio
git clone git@github.com:felipeBauza/felipebauzaInstituto210.git

Se solicitó la passphrase de la clave
El repositorio se clonó correctamente

4) RESULTADO FINAL: 
Clave SSH configurada ✔
Conexión con GitHub funcionando ✔
Repositorio clonado correctamente ✔
