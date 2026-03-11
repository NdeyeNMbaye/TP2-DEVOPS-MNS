### TP2-DEVOPS-MNS
TD2 - Déploiement d'une Application Web avec Vagrant
    ## Description
Ce projet consiste à déployer une application web Java en architecture 2 tiers en utilisant Vagrant et VirtualBox. Il s'agit de créer 2 machines virtuelles : une pour la base de données PostgreSQL et une pour le serveur d'application Tomcat avec Spring Boot.
Le projet déployé est ExamJavaM1GL — une application Spring Boot de gestion des Classes et Secteurs académiques avec une API RESTful.
    ## Prérequis
VirtualBox >= 6.1
Vagrant >= 2.3
Git
   ## Contenu du Vagrantfile
Le Vagrantfile définit 2 machines virtuelles :
srv-db (192.168.56.10)
Box : ubuntu/bionic64
RAM : 1024 MB
Installe PostgreSQL 10
Crée la base de données schooldb et l'utilisateur appuser
Configure PostgreSQL pour accepter les connexions distantes

srv-app (192.168.56.11)

Box : ubuntu/bionic64
RAM : 2048 MB, 2 CPUs
Installe JDK 8, JDK 11 et JDK 17 (JDK 17 par défaut)
Installe Maven 3.9
Installe Tomcat 9
Clone et compile le projet ExamJavaM1GL
Déploie l'application Spring Boot sur le port 8080
Installation et Démarrage
1. Cloner le projet
bashgit clone https://github.com/NdeyeNMbaye/TD2_DevopsMNS.git
cd TD2_DevopsMNS
2. Démarrer les VMs
bashvagrant up
 NB: Le premier démarrage peut prendre quelques minutes.
## Démarrage des VMs
avec la comande vagrant up
demarrage reussi 
<img width="1269" height="581" alt="image" src="https://github.com/user-attachments/assets/bc671c8d-4217-4e3b-8f58-1c3b8e9ab40c" />
## -srv-app

<img width="850" height="298" alt="image" src="https://github.com/user-attachments/assets/e22d1e24-bbca-4718-b23c-4f7c56a6fd56" />

## - srv-db
  
<img width="829" height="112" alt="image" src="https://github.com/user-attachments/assets/9b378fe0-56b9-4879-9fe3-9d92129167e0" />

## -Application accessible sur ce port http://localhost:8082/

<img width="1919" height="847" alt="image" src="https://github.com/user-attachments/assets/fb4d188c-d0da-4518-8473-5004efa72c42" />

## -Liste des secteurs 

<img width="1918" height="657" alt="image" src="https://github.com/user-attachments/assets/12a53d55-257d-42c1-b074-4cd11ae57770" />


## -ajout dun secteur 

<img width="1919" height="624" alt="image" src="https://github.com/user-attachments/assets/86196868-067f-496e-9fab-46261ba096a4" />

## -Modification 

<img width="1919" height="679" alt="image" src="https://github.com/user-attachments/assets/4271871e-7691-4fc3-8b20-f91e41e2e709" />

## -Suppression 

<img width="1905" height="724" alt="image" src="https://github.com/user-attachments/assets/5ac9e0ba-b346-41c0-96fd-9b60e597e77c" />



## -Liste des classes 

<img width="1918" height="783" alt="image" src="https://github.com/user-attachments/assets/73a83768-5c6c-4189-828a-28a16e4c8aee" />

## -Ajout secteurs 

<img width="1913" height="746" alt="image" src="https://github.com/user-attachments/assets/fd6bccb0-449f-4f47-b466-732de5449a81" />

## -Supprimer classe 

<img width="1902" height="679" alt="image" src="https://github.com/user-attachments/assets/03968b09-f9f3-43e6-8499-0a0c9d97aedc" />







