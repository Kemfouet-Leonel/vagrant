### Lab9 : Installation de nginx à l'aide d'ansible

   Tâches à exécuter 

 1- Creer un dossier lab9
 2- Créer un vagrantfile afin de configurer 1 VMs à partir des informations suivantes 
      * Image de base : ubuntu/xenial64
      * CPU : 1
      * RAM : 1 Go
      * VM1 : Ib, ip: 10.0.0.10

 3- Écrivez un playbook s'appellant nginx.yaml qui permettra d'installer nginx et le démarrer

 4- Vous devrez vous baser ur ansible-local dans la doc pour que le playbook soit exécute dans la VM

 5- Vérifiez que la page par defaut de nginx est bien accessible via le navigateur 

 6- Arretez les VM puis supprimez les 
