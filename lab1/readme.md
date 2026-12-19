## Lab1 : premiere VM ubuntu
 
 Les tâches réalisées

 - Création d'un dossier lab1

 - Initialisation de vagrant ( création du vagrantfile ) 
  ```
   vagrant init ubuntu/trusty64
  ```

 - Créer et démarrer une VM qu'on appelera lab1 
  ```
  vagrant up lab1
  ```

 - Voir le status de la VM crée 
  ```
   vagrant status
   vagrant global-status
  ```

 - Connection en ssh à la VM lab1 
 ```
  vagrant ssh lab1
 ```

 - Arrêt et suppression de la VM
 ```
  vagrant halt
  vagrant destroy  
 ```

