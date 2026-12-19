### Lab6 : Plugin :
  
  Tâches à réaliser :

  1- Créer un dossier lab6
 
  2- Créer un vagrantfile afin de configurer 3 VMs à partir des informations suivantes : 
      - Image de base : ubuntu/xenial64
      - CPU : 1
      - RAM : 1 Go
      - VM1 : Ib, ip: 10.0.0.10
      - VM2 : web1, ip: 10.0.0.11
      - VM3 : web2, ip: 10.0.0.12
  
   ```
    vagrant init
    puis copier le vagrantfile du lab5
   ```

  3- Installer et utiliser le plugin 'vagrant-hostsupdater' afin que le fichier hosts de chaque machine corresponde à la réalité de leur nom et de leur Ip malgré les actions UP, RESUME, et RELOAD (Lisez la Doc pour mieux comprendre son utilité)
 

   ``` 
    voir ( https://github.com/agiledivider/vagrant-hostsupdater  )
    vagrant plugin install vagrant-hostsupdater
   ``` 
 
  4- Lors du vagrant up, vérifier que le plugin est bien appelé
 
   ``` 
    vagrant up
   ``` 

  5- Connectez vous en ssh sur chacunes d'elles
 
   ```
    vagrant ssh lb
    vagrant ssh web1   
   ```
   
  6- Arretez les VM puis supprimez les 
 
   ```
    vagrant destroy -f
   ```
