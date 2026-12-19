 #### lab5 : Déploiement d'un serveur Web 

 Tâches à exécuter 

  1- Créer un dossier lab5

  2- Créer un vagrantfile afin de configurer 3 VMs à partir des informations suivantes :

     * Image de base : ubuntu/xenial64
     * CPU : 1
     * RAM : 1 Go
     * VM1 : Ib, ip:10.0.0.10
     * VM2 : web1, ip: 10.0.0.11
     * VM3 : web2, ip: 10.0.0.12

     ```
      vagrant init ubuntu/xenial64 -m
      nano Vagrantfile
      
     ```
  3- Connectez-vous en ssh sur chacunes d'elles

  
  4- Arretez les VMs puis supprimez les  


