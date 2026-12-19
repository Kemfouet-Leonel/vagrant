## Lab2 : Création d'une vbox

  Tâches à réaliser 

 - Création d'un dossier lab2
 
 - Aide à la commande 
  ```
   vagrant init ubuntu/trusty64 -h
  ```
 
 - Initialisation de vagrant en utilisant la version 20190425.0.0 ubuntu/trusty64
  ```
   vagrant init ubuntu/trusty64 --box-version=20190425.0.0
  ```

 - Demarrage de la VM
  ```
   vagrant up 
  ```

  - Connection en ssh
  ```
   vagrant ssh
  ```

  - Installation nginx
  ```
    apt-get install nginx
  ```

   - Démarrer le service et activer son démarrage au lancement de la VM
   ```
     systemctl start nginx 
     systemctlc unable nginx
   ```

    - Création d'une vbox à partir de cette VM
   ```
    vagrant box add nom
   ```

    - Création d'un compte sur vagrant cloud
   ```
    
   ```
  
    - Publiez votre vbox sur vagrant cloud sous le nom <username>/nginx en version v1
    ```
  
    ```
