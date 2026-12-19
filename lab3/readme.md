
### Lab3 : Création d'un vagrantfile

 Tâches à réaliser

 - Créer un dossier lab3 
 - Créer un vagrantfile afin de configurer la VM à partir des informations suivantes 
      -- Image de base : Centos 7 By Geerlingguy
      -- CPU : 2
      -- RAM : 2G0
  
  ```
   vagrant init geerlingguy/centos7 -m
   vi vagrantfile
  ``` 
  
    Dans le fichier vagrantfile on ajoute 
   
   ```
   RAM = 2048
   CPU = 2  

    config.vm.provider "virtualbox" do |v|
      v.memory = RAM
      v.cpus = CPU
    end
   ```
  
 - Valider les paramètres indiquées ci-dessus

  ```
    vagrant validate
  ```

 - Creer la VM 

  ```
   vagrant up 
  ```

 - Connectez-vous en ssh
  
  ``` 
   vagrant ssh
  ```

 - installer nginx
 
  ```
   sudo apt install nginx
   sudo systemctl status nginx
   sudo systemctl start nginx 
  ```

 - Arretez la VM puis supprimez la 

  ```
   vagrant destroy -f 
  ``
