#### Lab4 : Déploiement d'un serveur web 

    Tâches à réliser 

  - Créer un dossier lab4
  - Créer un vagrantfile afin de configurer la VM à partir des informations suivantes : 
     * Image de base : Centos 7 By Geerlingguy
     * CPU : 2
     * RAM : 2Go
     * IP fixe privée : 0.0.0.10

    ```
     On se servira du lab3
     vagrant init geerlingguy/centos7 -m
     nano Vagrantfile 
       IP = "10.0.0.10"
         on rajoute ici au niveau de (
         config.vm.network "private_network", ip: IP

      
     Lorsqu'on sort du fichier on exécute
     vagrant validate
     vagrant up  
    ```
   
  - Variabiliser les paramètres indiquées ci-dessus

   ``` 
      Ces la déclaration des variables 
      RAM = 2048
      CPU = 2
      IP = "10.0.0.10"
   ```
  
  - Connectez-vous en ssh
  
   ```
    ssh vagrant@10.0.0.10
   ```

  - Installer nginx

   ```
   sudo yum install nginx
   sudo systemctl start nginx
  
   ```  

 - Vérifier que vous avez accès à l'application depuis le PC local via https///10.0.0.10
  
   ```
    Taper l'IP privée sur la barre de recherche de notre ordinateur 
   ```

 - Arretez la VM puis supprimez la

   ```
    vagrant destroy -f
   ```
