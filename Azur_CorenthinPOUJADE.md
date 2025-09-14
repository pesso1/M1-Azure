# TP1 : Azure first steps

Pour certains vous l'avez déjà fait, pour les autres c'est nouveau.

Dans tous les cas, **ce premier TP est juste une remise dans le bain**, abattez-ça vite !

???+ tip

```
N'oubliez pas de détruire vos VMs en fin de TP pour pas consommer de crédits !  
Ptit `terraform destroy` et c'est ok une fois que vous l'utilisez.
```

Juste deux parties dans ce TP :

- [**I. Prérequis**](/it4lik/m1-az-104-2025/-/blob/main/docs/tp/1/1_prerequisites.md)

*[Agent SSH]: Un programme qui tourne en fond, auquel on peut ajouter nos clés SSH, qui seront ensuite utilisées automatiquement à chaque connexion SSH (sans préciser leur chemin ou le password pour les déverrouiller).
*[Resource Group] : Prérequis absolu pour créer des trucs dans Azure. Toute ressource sera ensuite attachée à un Resource Group. C'est lui qui détermine dans quelle datacenter sont physiquement placées les ressources. **Je vous recommande `uksouth` cpacher.** *[RSA]: [RSA](https://en.wikipedia.org/wiki/RSA_cryptosystem) est un algorithme de chiffrement très largement répandu qui tend à être abandonné

# [](#i-pr%C3%A9requis)I. Prérequis

## [](#1-starting-blocks)1. Starting blocks

➜ **Activez votre compte Azure for Students**

- en utilisant vos identifiants EFREI
- c'est [**ICI**](https://azure.microsoft.com/fr-fr/free/students)
- tu cliques sur le gros bouton vert et tu suis le guide Microsoft

[![Clique là](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/clique_la.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/clique_la.png)

➜ **Installer le Azure CLI `az` sur votre poste**

- [suivez la doc officielle](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest)

➜ **Installer Terraform sur votre poste**

- [suivez la doc officielle](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli)

[![Terraform](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/logo_terraform.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/logo_terraform.png)

???+ note

```
**Pour les Windowsiens**
Faites vot' tambouille j'veux pas le savoir
Powershell natif, ou WLS, ou une VM, i don't know vous êtes grands 🐈
```

## [](#2-une-paire-de-cl%C3%A9s-ssh)2. Une paire de clés SSH

On parle dans cette section uniquement de **votre paire de clés** à générer **depuis votre poste**, pour sécuriser vos connexions SSH

Ha et on va aussi **configurer un Agent SSH.**

ON VA BOSSER CORRECTEMENT QUOI 🌻

### [](#a-choix-de-lalgorithme-de-chiffrement)A. Choix de l'algorithme de chiffrement

🌞 **Déterminer quel algorithme de chiffrement utiliser pour vos clés**

```
RSA utilise un hachage vulnérable
```

https://www.golinuxcloud.com/sshd-ssh-rsa-algorithm-is-disabled-solved/ 

```
- L’algo **ED25519** est **recommandé** pour les connexions SSH
- d'après la doc il utilise de la cryptographie à courbes elliptiques
```

https://www.ethersys.fr/actualites/20241022-quelle-cle-ssh-generer/

### [](#b-g%C3%A9n%C3%A9ration-de-votre-paire-de-cl%C3%A9s)B. Génération de votre paire de clés

🌞 **Générer une paire de clés pour ce TP**

- la clé privée doit s'appeler `cloud_tp1`
  
  **
  
  ```
  ssh-keygen -t ed25519 -C "cloud_tp1"
  ```

- elle doit se situer dans le dossier standard pour votre utilisateur
  
  ```
  pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ ssh-keygen -t ed25519 -C "cloud_tp1"
  Generating public/private ed25519 key pair.
  Enter file in which to save the key (/home/pesso/.ssh/id_ed25519): 
  ```

- elle doit utiliser l'algorithme que vous avez choisi à l'étape précédente (donc, pas de RSA)

- elle est protégée par un mot de passe de votre choix

### [](#c-agent-ssh)C. Agent SSH

Afin de ne pas systématiquement saisir le mot de passe d'une clé à chaque fois qu'on l'utilise, **parce que c'est très très chiant**, on peut utiliser un **Agent SSH**.

Un programme qui tourne en fond, auquel on ajoute nos clés SSH, qui peuvent ensuite être utilisée dès qu'on fait une connexion SSH.

L'avantage est qu'on ne saisit le password qu'au moment de l'ajout de la clé SSH à l'agent !

???+ info

```
Oh et y'a moyen de le faire sous tous les OS. Comme d'hab, sous Linux/MacOS, moins relou :d  
Peu importe l'OS, ça finira par taper un ptit `ssh-add` pour ajouter votre clé à l'agent normalement !
```

🌞 **Configurer un agent SSH sur votre poste**

détaillez-moi toute la conf ici que vous aurez fait

```
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ ssh-add /home/pesso/.ssh/id_ed25519
Identity added: /home/pesso/.ssh/id_ed25519 (cloud_tp1)
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ nano /.zshrc
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ nano ~/.zshrc
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ sudo nano ~/.zshrc
[sudo] password for pesso: 
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ sudo nano ~/.bash_profile 
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ 
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ 
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ cat ~/.bash_profile 
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi

# User specific environment and startup programs
if ! pgrep -u "$USER" ssh-agent > /dev/null; then
    eval "$(ssh-agent -s)"
    ssh-add ~/.ssh/id_ed25519
fi
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ 
```

# [](#ii-spawn-des-vms)II. Spawn des VMs

Pour tous les TPs avec Azure, lorsqu'il s'agit de VM, je vous laisse le choix de l'OS (un Linux quand même). Ce sera pas le coeur de notre sujet.

On commence avec la WebUI Azure ! ~~berk~~

## [](#1-depuis-la-webui)1. Depuis la WebUI

➜ **Faites du cliclic partout dans la WebUI Azure pour créer une VM dans Azure.**

[![Clicking intensifies](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_clicks.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_clicks.png)

🌞 **Connectez-vous en SSH à la VM pour preuve**

- cette connexion ne doit demander aucun password : votre clé a été ajoutée à votre Agent SSH
  
  ```
  pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ ssh azureuser@20.77.43.131
  The authenticity of host '20.77.43.131 (20.77.43.131)' can't be established.
  ED25519 key fingerprint is SHA256:nXmuU3qC/z1HlqAQ6NmoX/oeXQv3c+Z9re2Kp2I583Y.
  This key is not known by any other names.
  Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
  Warning: Permanently added '20.77.43.131' (ED25519) to the list of known hosts.
  Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)
  
   * Documentation:  https://help.ubuntu.com
   * Management:     https://landscape.canonical.com
   * Support:        https://ubuntu.com/pro
  
   System information as of Fri Sep  5 09:51:23 UTC 2025
  
    System load:  0.16              Processes:             135
    Usage of /:   5.4% of 28.89GB   Users logged in:       0
    Memory usage: 1%                IPv4 address for eth0: 10.0.0.5
    Swap usage:   0%
  
  Expanded Security Maintenance for Applications is not enabled.
  
  0 updates can be applied immediately.
  
  Enable ESM Apps to receive additional future security updates.
  See https://ubuntu.com/esm or run: sudo pro status
  ```
  
  The list of available updates is more than a week old.
  To check for new updates run: sudo apt update
  
  The programs included with the Ubuntu system are free software;
  the exact distribution terms for each program are described in the
  individual files in /usr/share/doc/*/copyright.
  
  Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
  applicable law.
  
  To run a command as administrator (user "root"), use "sudo <command>".
  See "man sudo_root" for details.
  
  azureuser@AzurM1:~$ 

```
## [](#2-az--a-programmatic-approach)2. `az` : a programmatic approach

🌞 **Créez une VM depuis le Azure CLI**

- en utilisant uniquement la commande `az` donc

- je vous laisse faire vos recherches pour créer une VM avec la commande `az`

- vous devrez préciser :

- quel utilisateur doit être créé à la création de la VM
- le fichier de clé utilisé pour se connecter à cet utilisateur
- comme ça, dès que la VM pop, on peut se co en SSH !

???+ note
```

```
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ RESOURCE_GROUP="pesso"
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ VM_NAME="super_vm"
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ LOCATION="uksouth"
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ ADMIN_USER="corenthin"
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ SSH_KEY_PATH="$HOME/.ssh/id_ed25519.pub"

pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ az group create --name $RESOURCE_GROUP --location $LOCATION
{
 "id": "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/pesso",
 "location": "uksouth",
 "managedBy": null,
 "name": "pesso",
 "properties": {
 "provisioningState": "Succeeded"
 },
 "tags": null,
 "type": "Microsoft.Resources/resourceGroups"
}

pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ az vm create \
 --resource-group $RESOURCE_GROUP \
 --name $VM_NAME \
 --image Ubuntu2204 \
 --size Standard_B1s \
 --admin-username $ADMIN_USER \
 --ssh-key-values $SSH_KEY_PATH
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 if self.AZ_PREVIEW_INFO:
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
{
 "fqdns": "",
 "id": "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/pesso/providers/Microsoft.Compute/virtualMachines/super_vm",
 "location": "uksouth",
 "macAddress": "00-22-48-42-D3-21",
 "powerState": "VM running",
 "privateIpAddress": "10.0.0.4",
 "publicIpAddress": "20.162.213.117",
 "resourceGroup": "pesso",
 "zones": ""
}
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$
```

**Par exemple**, une commande simple pour faire ça, elle suppose qu'une clé publique SSH existe dans `~/.ssh/id_ed25519.pub`  

```bash
az group create --location uksouth --name meo
az vm create -g meo -n super_vm --image Ubuntu2204 --admin-username <ton nom de user ici> --ssh-key-values ~/.ssh/id_ed25519.pub
```

```
???+ tip
```

Je vous recommande d'utiliser le très stylé `az interactive` qui autocomplète vos commandes `az`.  
Il intègre même une doc ambulante des options et arguments, vraiment cool :)

```
🌞 **Assurez-vous que vous pouvez vous connecter à la VM en SSH sur son IP publique**
```

```
pesso@fedora:~/Documents/Efrei/cours/M1/Azur-104$ ssh corenthin@20.162.213.117
The authenticity of host '20.162.213.117 (20.162.213.117)' can't be established.
ED25519 key fingerprint is SHA256:17jfslSsTIVmr5pMb196SLUMflKf4HgzCT1ERQEdiNQ.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```

```
- une commande SSH fonctionnelle vers la VM sans password toujouuurs because Agent SSH

???+ warning
```

Pratique de pouvoir se connecter en utilisant une IP publique comme ça !  
En revanche votre offre *Azure for Students* ne vous donne le droit d'utiliser que 3 IPs publiques.  
**Pensez donc bien à supprimer les ressources au fur et à mesure du TP si besoin.**

```
🌞 **Une fois connecté, prouvez la présence...**

- **...du service `walinuxagent.service`**
```

```
corenthin@supervm:~$ sudo systemctl status walinuxagent.service
Warning: The unit file, source configuration file or drop-ins of walinuxagent.service changed on disk. Run 'sys>
● walinuxagent.service - Azure Linux Agent
 Loaded: loaded (/lib/systemd/system/walinuxagent.service; enabled; vendor preset: enabled)
 Drop-In: /run/systemd/system.control/walinuxagent.service.d
 └─50-CPUAccounting.conf, 50-MemoryAccounting.conf
 Active: active (running) since Fri 2025-09-05 12:18:58 UTC; 14min ago
 Main PID: 747 (python3)
 Tasks: 7 (limit: 1009)
 Memory: 47.5M
 CPU: 2.235s
 CGroup: /system.slice/walinuxagent.service
 ├─ 747 /usr/bin/python3 -u /usr/sbin/waagent -daemon
 └─1062 python3 -u bin/WALinuxAgent-2.14.0.1-py3.12.egg -run-exthandlers

Sep 05 12:19:08 supervm python3[1062]: 0 0 ACCEPT tcp -- * * 0.0.0.0/0 >
Sep 05 12:19:08 supervm python3[1062]: 0 0 ACCEPT tcp -- * * 0.0.0.0/0 >
Sep 05 12:19:08 supervm python3[1062]: 0 0 DROP tcp -- * * 0.0.0.0/0 >
Sep 05 12:19:09 supervm python3[1062]: 2025-09-05T12:19:09.190374Z INFO ExtHandler ExtHandler Looking for exist>
Sep 05 12:19:09 supervm python3[1062]: 2025-09-05T12:19:09.195113Z INFO ExtHandler ExtHandler [HEARTBEAT] Agent>
Sep 05 12:24:08 supervm python3[1062]: 2025-09-05T12:24:08.119617Z INFO CollectLogsHandler ExtHandler WireServe>
Sep 05 12:24:08 supervm python3[1062]: 2025-09-05T12:24:08.119781Z INFO CollectLogsHandler ExtHandler Wire serv>
Sep 05 12:24:08 supervm python3[1062]: 2025-09-05T12:24:08.119912Z INFO CollectLogsHandler ExtHandler Starting >
Sep 05 12:24:20 supervm python3[1062]: 2025-09-05T12:24:20.402451Z INFO CollectLogsHandler ExtHandler Successfu>
Sep 05 12:24:20 supervm python3[1062]: 2025-09-05T12:24:20.417333Z INFO CollectLogsHandler ExtHandler Successfu>
lines 1-24/24 (END)
```

???+ note

Ce service est spécifique à Azure. Il permet à Azure d'interagir avec la VM.

```
- **...du service `cloud-init.service`**

???+ note
```

`cloud-init` est un outil **très standard et répandu dans tous les environnements Cloud**.  
Il permet d'effectuer de la configuration automatiquement **au premier lancement de la VM**.  
C'est **lui qui a créé votre utilisateur et déposé votre clé pour se co en SSH !**  
Vous pouvez vérifier qu'il s'est bien déroulé avec la commande `cloud-init status`

```
## [](#3-terraforming-planets-infrastructures)3. Terraforming ~~planets~~ infrastructures

**Une dernière section pour jouer avec Terraform,** on se contente là encore de simplement créer une VM Azure.

???+ tip
```

Je vous donne en [section 4 juste en dessous](#4-exemple-dutilisation-azure-terraform) un exemple de setup pour les fichiers Terraform, setup que je vous recommande d'utiliser pour créer une VM dans Azure avec Terraform.  
Un simple déploiement de une VM prend déjà pas mal de lignes : on déclare **toutes les ressources Azure explicitement**.

```
🌞 **Utilisez Terraform pour créer une VM dans Azure**

- j'veux la suite de commande `terraform` utilisée dans le compte-rendu

???+ note
```

Vous pouvez couper un peu l'ouput de votre `terraform apply` pour le compte-rendu, il est immense :d

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat main.tf 
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
  required_version = ">= 1.3.0"
}

provider "azurerm" {
  features {}
  skip_provider_registration = true
}

resource "azurerm_resource_group" "rg" {
  name     = "rg-terraform-demo"
  location = "westeurope"
}

resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-demo"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet" "subnet" {
  name                 = "subnet-demo"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}

resource "azurerm_public_ip" "public_ip" {
  name                = "public-ip-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  allocation_method   = "Dynamic"
  sku                 = "Basic"
}

resource "azurerm_network_interface" "nic" {
  name                = "nic-demo"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.subnet.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.public_ip.id
  }
}

resource "azurerm_linux_virtual_machine" "vm" {
  name                = "vm-demo"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  size                = "Standard_B1s"
  admin_username      = "corenthin"
  network_interface_ids = [azurerm_network_interface.nic.id]
  disable_password_authentication = true

  admin_ssh_key {
    username   = "corenthin"
    public_key = file("~/.ssh/id_rsa.pub")
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }
}
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ az vm show \
  --resource-group rg-terraform-demo \
  --name vm-demo \
  --show-details \
  --query publicIps \
  --output tsv
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
  if self.AZ_PREVIEW_INFO:
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
  self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
172.201.171.158
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ^C
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh -i ~/.ssh/id_rsa corenthin@172.201.171.158

172.201.171.158
The authenticity of host '172.201.171.158 (172.201.171.158)' can't be established.
ED25519 key fingerprint is SHA256:wufRtjGplPU/jReMSpVUswKMqo9gGUzvp5BcYoOsb3Y.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '172.201.171.158' (ED25519) to the list of known hosts.
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Sep 13 11:13:15 UTC 2025

  System load:  0.02              Processes:             112
  Usage of /:   5.4% of 28.89GB   Users logged in:       0
  Memory usage: 29%               IPv4 address for eth0: 10.0.1.4
  Swap usage:   0%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

corenthin@vm-demo:~$
```

```
📁 **Fichiers à rendre**

- `main.tf`
- tout autre fichier utilisé par Terraform (je vous propose des fichiers de base plus bas)

🌞 **Prouvez avec une connexion SSH sur l'IP publique que la VM est up**

- toujours pas de password avec votre Agent SSH normalement 🐈

---

## [](#4-exemple-dutilisation-azure--terraform)4. Exemple d'utilisation Azure + Terraform

Parce que jui pas ~~trop~~ un animal, j'vous file un bon pattern de fichiers Terraform qui fait le job.

**Créez un dossier dédié** et déposez ces 3 fichiers :

### [](#a-cr%C3%A9ation-de-fichiers)A. Création de fichiers

#### [](#-maintf)➜ `main.tf`

`main.tf` : fait le job, il crée une par une toutes les ressources Azure nécessaires pour une VM fonctionnelle

??? example
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ az vm show \
  --resource-group rg-terraform-demo \
  --name vm-demo \
  --show-details \
  --query publicIps \
  --output tsv
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
  if self.AZ_PREVIEW_INFO:
/usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
  self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
172.201.171.158
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ^C
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh -i ~/.ssh/id_rsa corenthin@172.201.171.158

172.201.171.158
The authenticity of host '172.201.171.158 (172.201.171.158)' can't be established.
ED25519 key fingerprint is SHA256:wufRtjGplPU/jReMSpVUswKMqo9gGUzvp5BcYoOsb3Y.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '172.201.171.158' (ED25519) to the list of known hosts.
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Sep 13 11:13:15 UTC 2025

  System load:  0.02              Processes:             112
  Usage of /:   5.4% of 28.89GB   Users logged in:       0
  Memory usage: 29%               IPv4 address for eth0: 10.0.1.4
  Swap usage:   0%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.

corenthin@vm-demo:~$
```

# tp2--aller-plus-loing-aveceuh-azure)TP2 : Aller plus loing aveceuh Azure

# 

# [](#i-network-security-group)I. Network Security Group

## [](#1-ptite-intro)1. Ptite intro

Un **Network Security Group** ou ***NSG*** for short, c'est *un genre de firewall* géré par Azure.

On peut affecter un *NSG* à une interface réseau.

En configurant ce *NSG*, on pourra alors faire du filtrage réseau, comme par exemple : n'autoriser les connexions que sur un certain port.

???+ note

```
Pour rappel, on repart de ce que vous savez déployé avec le TP1.
```

[![Nasty Little Packets](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_nasty_little_packets.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_nasty_little_packets.png)

## [](#2-ajouter-un-nsg-au-d%C3%A9ploiement)2. Ajouter un NSG au déploiement

???+ danger

```
Si vous faites le TP à l'école, on parle donc de l'IP publique du routeur de l'école.  
Si c'est chez vous, ce sera celle de votre box.  
**Il serait bien avisé de masquer cette IP dans le compte-rendu de TP public que vous me remettez.**  
```

🌞 **[Ajouter un NSG à votre déploiement Terraform](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_group)**

- ```
  pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ curl -4 ifconfig.me
  104.28.252.53pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat network.tf 
  resource "azurerm_network_security_group" "nsg" {
    name                = "nsg-demo"
    location            = azurerm_resource_group.rg.location
    resource_group_name = azurerm_resource_group.rg.name
  
    security_rule {
      name                       = "AllowSSHFromMyIP"
      priority                   = 100
      direction                  = "Inbound"
      access                     = "Allow"
      protocol                   = "Tcp"
      source_port_range          = "*"
      destination_port_range     = "22"
      source_address_prefix      = "104.28.252.54"
      destination_address_prefix = "*"
    }
  }
  
  resource "azurerm_network_interface_security_group_association" "nsg_assoc" {
    network_interface_id      = azurerm_network_interface.nic.id
    network_security_group_id = azurerm_network_security_group.nsg.id
  }
  pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ 
  ```

  le trafic qui arrive sur l'interface réseau de la VM qui porte l'IP publique doit être filtré :

- n'autorise les connexions que sur le port 22 (pour SSH)
- n'autorise les connexions que depuis votre IP publique

- je vous recommande de créer un nouveau fichier `network.tf` à côté de votre `main.tf` et y mettre cette conf

???+ note

```
Aucun include nécessaire ou quoi.  
Si le fichier se termine par `.tf`, il sera lu par vos commandes `terraform`.
```

## [](#3-proofs-)3. Proofs !

🌞 **Prouver que ça fonctionne, rendu attendu :**

- la sortie du `terraform apply`

- une commande `az` pour obtenir toutes les infos liées à la VM
  
  - on doit y voir le *NSG*
  
  ```
  pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ tail -n 20 apply.log
  azurerm_resource_group.rg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo]
  azurerm_virtual_network.vnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo]
  azurerm_network_security_group.nsg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
  azurerm_public_ip.public_ip: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/publicIPAddresses/public-ip-demo]
  azurerm_subnet.subnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo/subnets/subnet-demo]
  azurerm_network_interface.nic: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo]
  azurerm_network_interface_security_group_association.nsg_assoc: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo|/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
  azurerm_linux_virtual_machine.vm: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]
  
  No changes. Your infrastructure matches the configuration.
  
  Terraform has compared your real infrastructure against your configuration
  and found no differences, so no changes are needed.
  pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ az vm show \
    --resource-group rg-terraform-demo \
    --name vm-demo \
    --show-details \
    --output jsonc
  /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
    if self.AZ_PREVIEW_INFO:
  /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
    self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
  {
    "additionalCapabilities": null,
    "applicationProfile": null,
    "availabilitySet": null,
    "billingProfile": null,
    "capacityReservation": null,
    "diagnosticsProfile": {
      "bootDiagnostics": {
        "enabled": false,
        "storageUri": null
      }
    },
    "etag": "\"1\"",
    "evictionPolicy": null,
    "extendedLocation": null,
    "extensionsTimeBudget": "PT1H30M",
    "fqdns": "",
    "hardwareProfile": {
      "vmSize": "Standard_B1s",
      "vmSizeProperties": null
    },
    "host": null,
    "hostGroup": null,
    "id": "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo",
    "identity": null,
    "licenseType": null,
    "location": "westeurope",
    "macAddresses": "7C-1E-52-70-5F-30",
    "managedBy": null,
    "name": "vm-demo",
    "networkProfile": {
      "networkApiVersion": null,
      "networkInterfaceConfigurations": null,
      "networkInterfaces": [
        {
          "deleteOption": null,
          "id": "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo",
          "primary": true,
          "resourceGroup": "rg-terraform-demo"
        }
      ]
    },
    "osProfile": {
      "adminPassword": null,
      "adminUsername": "corenthin",
      "allowExtensionOperations": true,
      "computerName": "vm-demo",
      "customData": null,
      "linuxConfiguration": {
        "disablePasswordAuthentication": true,
        "enableVmAgentPlatformUpdates": null,
        "patchSettings": {
          "assessmentMode": "ImageDefault",
          "automaticByPlatformSettings": null,
          "patchMode": "ImageDefault"
        },
        "provisionVmAgent": true,
        "ssh": {
          "publicKeys": [
            {
              "keyData": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQCgIssCn7ozRcYFSXsOuF+cLMyZD+SHtI0Yu9DyVyW4z1etaD6m4okaTj3YpouhyD04HU3OaAM62I3aOoGf4emEzQ1TMCZOg95B6Hk9EAX5D7CsJGXFZLU0y4yMtD6s28JSSrtUIba1aiXfu0AJPt5z9IG6BAdoXMsqSt8BuIhV9TrtJPvoOP5FxmhRES0Cc9MrRv8tcfz9NN62EpCzkPJIg14Hp6oJmJaiyopKBooLQrZfnAtnIq7niQGXHYd8LBE0yfliyT9r4qEzvexmSiMXqkb7TFtADyzDUdBMTor2L8KXaOB8hQ8CJEoXuCQIVLvCtUSzFXShcO05Td1a6XKfejGTgQvA6F7PILL5TgFuo/iM6W/ZyVKaNVvEIDBKzgOO6chRToMR0/E4tXLqFOUEqLiJOvh1BpRmlozDBSqhP0ri4Wv91APvEFoflx6qGkmeE6YeHzc141VA1CjBmFkzIoUGnCTXLGwcBHOEEN73+qkBuDGdg+erDz9tM2hzgbAVlA2B5ouSAznWhoBFV8BQ49yQJQ7Hm++9YB6nTODxGROxWrXKjArdUKbuL9Gl/wEOmU40j9IdYv7N9SJFAUjlf651QcYjzrP1KpA1oPSFCFFFT8+9p5Dkf0iCDhoHt2TjnlGvFr+Ll4V2GpXbhePyLDU6td/aOg6Msp35YpvyTw== corenthin@efrei.fr\n",
              "path": "/home/corenthin/.ssh/authorized_keys"
            }
          ]
        }
      },
      "requireGuestProvisionSignal": true,
      "secrets": [],
      "windowsConfiguration": null
    },
    "plan": null,
    "platformFaultDomain": null,
    "powerState": "VM running",
    "priority": "Regular",
    "privateIps": "10.0.1.4",
    "provisioningState": "Succeeded",
    "proximityPlacementGroup": null,
    "publicIps": "172.201.171.158",
    "resourceGroup": "rg-terraform-demo",
    "resources": null,
    "scheduledEventsPolicy": null,
    "scheduledEventsProfile": null,
    "securityProfile": null,
    "storageProfile": {
      "dataDisks": [],
      "diskControllerType": null,
      "imageReference": {
        "communityGalleryImageId": null,
        "exactVersion": "22.04.202507300",
        "id": null,
        "offer": "0001-com-ubuntu-server-jammy",
        "publisher": "Canonical",
        "sharedGalleryImageId": null,
        "sku": "22_04-lts",
        "version": "latest"
      },
      "osDisk": {
        "caching": "ReadWrite",
        "createOption": "FromImage",
        "deleteOption": "Detach",
        "diffDiskSettings": null,
        "diskSizeGb": 30,
        "encryptionSettings": null,
        "image": null,
        "managedDisk": {
          "diskEncryptionSet": null,
          "id": "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/disks/vm-demo_disk1_c6a2a4e6b26349caa21ef8a62b451d85",
          "resourceGroup": "rg-terraform-demo",
          "securityProfile": null,
          "storageAccountType": "Standard_LRS"
        },
        "name": "vm-demo_disk1_c6a2a4e6b26349caa21ef8a62b451d85",
        "osType": "Linux",
        "vhd": null,
        "writeAcceleratorEnabled": false
      }
    },
    "tags": {},
    "timeCreated": "2025-09-13T11:03:15.350739+00:00",
    "type": "Microsoft.Compute/virtualMachines",
    "userData": null,
    "virtualMachineScaleSet": null,
    "vmId": "014738d2-cc41-4d83-9ea5-ba3981552d64",
    "zones": null
  }
  ```

- une commande `ssh` fonctionnelle
  
  - vers l'IP publique de la VM
  
  - toujours sans mot de passe avec votre Agent SSH
    
    ```
    pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh corenthin@172.201.171.158
    Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)
    
     * Documentation:  https://help.ubuntu.com
     * Management:     https://landscape.canonical.com
     * Support:        https://ubuntu.com/pro
    
     System information as of Sat Sep 13 11:56:28 UTC 2025
    
      System load:  0.0               Processes:             112
      Usage of /:   5.5% of 28.89GB   Users logged in:       0
      Memory usage: 32%               IPv4 address for eth0: 10.0.1.4
      Swap usage:   0%
    
     * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
       just raised the bar for easy, resilient and secure K8s cluster deployment.
    
       https://ubuntu.com/engage/secure-kubernetes-at-the-edge
    
    Expanded Security Maintenance for Applications is not enabled.
    
    0 updates can be applied immediately.
    
    Enable ESM Apps to receive additional future security updates.
    See https://ubuntu.com/esm or run: sudo pro status
    ```

    The list of available updates is more than a week old.
    To check for new updates run: sudo apt update
    New release '24.04.3 LTS' available.
    Run 'do-release-upgrade' to upgrade to it.
    
    
    Last login: Sat Sep 13 11:56:29 2025 from 104.28.252.54
    To run a command as administrator (user "root"), use "sudo <command>".
    See "man sudo_root" for details.
    
    corenthin@vm-demo:~$ 
    
    ```

- changement de port :
  
  - modifiez le port d'écoute du serveur OpenSSH sur la VM pour le port 2222/tcp
  - prouvez que le serveur OpenSSH écoute sur ce nouveau port (avec une commande `ss` sur la VM)
  
  ```
  corenthin@vm-demo:~$ ss -tuln | grep 2222
  corenthin@vm-demo:~$ systemctl restart sshd
  ==== AUTHENTICATING FOR org.freedesktop.systemd1.manage-units ===
  Authentication is required to restart 'ssh.service'.
  Authenticating as: Ubuntu (corenthin)
  Password: 
  corenthin@vm-demo:~$ 
  corenthin@vm-demo:~$ 
  corenthin@vm-demo:~$ sudo systemctl restart sshd
  corenthin@vm-demo:~$ sudo systemctl status sshd
  ● ssh.service - OpenBSD Secure Shell server
       Loaded: loaded (/lib/systemd/system/ssh.service; enabled; vendor preset: enabled)
       Active: active (running) since Sat 2025-09-13 12:00:02 UTC; 5s ago
         Docs: man:sshd(8)
               man:sshd_config(5)
      Process: 1949 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
     Main PID: 1950 (sshd)
        Tasks: 1 (limit: 1070)
       Memory: 1.7M
          CPU: 25ms
       CGroup: /system.slice/ssh.service
               └─1950 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
  
  Sep 13 12:00:02 vm-demo systemd[1]: Starting OpenBSD Secure Shell server...
  Sep 13 12:00:02 vm-demo sshd[1950]: Server listening on 0.0.0.0 port 2222.
  Sep 13 12:00:02 vm-demo sshd[1950]: Server listening on :: port 2222.
  Sep 13 12:00:02 vm-demo systemd[1]: Started OpenBSD Secure Shell server.
  corenthin@vm-demo:~$ 
  corenthin@vm-demo:~$ 
  corenthin@vm-demo:~$ ss -tuln | grep 2222
  tcp   LISTEN 0      128          0.0.0.0:2222      0.0.0.0:*          
  tcp   LISTEN 0      128             [::]:2222         [::]:*          
  corenthin@vm-demo:~$ 
  ```

- prouvez qu'une nouvelle connexion sur ce port 2222/tcp ne fonctionne pas à cause du *NSG*
  
  ```
  pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh -v corenthin@172.201.171.158
  OpenSSH_9.9p1, OpenSSL 3.2.4 11 Feb 2025
  debug1: Reading configuration data /etc/ssh/ssh_config
  debug1: Reading configuration data /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
  debug1: Reading configuration data /etc/ssh/ssh_config.d/30-libvirt-ssh-proxy.conf
  debug1: Reading configuration data /etc/ssh/ssh_config.d/50-redhat.conf
  debug1: Reading configuration data /etc/crypto-policies/back-ends/openssh.config
  debug1: configuration requests final Match pass
  debug1: re-parsing configuration
  debug1: Reading configuration data /etc/ssh/ssh_config
  debug1: Reading configuration data /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf
  debug1: Reading configuration data /etc/ssh/ssh_config.d/30-libvirt-ssh-proxy.conf
  debug1: Reading configuration data /etc/ssh/ssh_config.d/50-redhat.conf
  debug1: Reading configuration data /etc/crypto-policies/back-ends/openssh.config
  debug1: Connecting to 172.201.171.158 [172.201.171.158] port 22.
  ```

```
📁 **Fichiers attendus**

- `main.tf`
- `network.tf`
- tout autre fichier Terraform utilisé

```

## 





## # II. Un ptit nom DNS

Waddabout donner un ptit nom DNS à notre VM ?

???+ note





**Repartez de vos fichiers existants** (`main.tf` et `network.tf`). Faites évoluer ou rajoutez des fichiers pour cette partie.  
**Pour tout le TP en fait**, le moins chiant -je pense- c'est de me livrer **un seul exemplaire du `main.tf`, et de tous les autres fichiers Terraform**, en fin de TP, que vous faites évoluer depuis le début.  
J'attends donc un seul exemplaire de vos fichiers Terraform, à côté de votre fichier Markdown de rendu !

```
## [](#1-adapter-le-plan-terraform)1. Adapter le plan Terraform

🌞 **Donner un nom DNS à votre VM**

- avec Terraform, [suffit d'ajouter une propriété `domain_name_label` sur la ressource `azurerm_public_ip`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/public_ip#domain_name_label-1)
- go `terraform apply` après !
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ nano outputs.tf 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform output
vm_public_ip = "172.201.171.158"
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform apply
azurerm_resource_group.rg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo]
azurerm_virtual_network.vnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo]
azurerm_public_ip.public_ip: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/publicIPAddresses/public-ip-demo]
azurerm_network_security_group.nsg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
azurerm_subnet.subnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo/subnets/subnet-demo]
azurerm_network_interface.nic: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo]
azurerm_network_interface_security_group_association.nsg_assoc: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo|/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
azurerm_linux_virtual_machine.vm: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]

Changes to Outputs:

- vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"

You can apply this plan to save these new output values to the Terraform state, without changing any real
infrastructure.

Do you want to perform these actions?
 Terraform will perform the actions described above.
 Only 'yes' will be accepted to approve.

Enter a value: yes

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"
vm_public_ip = "172.201.171.158"
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform output
vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"
vm_public_ip = "172.201.171.158"
```





[![TF apply](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_tf_apply.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_tf_apply.png)





🌞 **Un ptit output nan ?**

- créez un fichier `outputs.tf` à côté de votre `main.tf`

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat outputs.tf 
output "vm_public_ip" {
 value = azurerm_public_ip.public_ip.ip_address
}

output "vm_dns_name" {
 value = azurerm_public_ip.public_ip.fqdn
}
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$

pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform output
vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"
vm_public_ip = "172.201.171.158"
```



```
- doit afficher l'IP publique et le nom DNS de la VM

## [](#3-proooofs-)3. Proooofs !

🌞 **Proofs ! Donnez moi :**

- la sortie du `terraform apply` (ce qu'affiche votre `outputs.tf`)

- une commande `ssh` fonctionnelle vers le nom de domaine (pas l'IP)

  # apres avoir remis le port d'ecoute dans le network.tf sur 2222
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform apply
 azurerm_resource_group.rg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo]
 azurerm_public_ip.public_ip: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/publicIPAddresses/public-ip-demo]
 azurerm_network_security_group.nsg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
 azurerm_virtual_network.vnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo]
 azurerm_subnet.subnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo/subnets/subnet-demo]
 azurerm_network_interface.nic: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo]
 azurerm_network_interface_security_group_association.nsg_assoc: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo|/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
 azurerm_linux_virtual_machine.vm: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated
 with the following symbols:
 ~ update in-place

Terraform will perform the following actions:

```
# azurerm_network_security_group.nsg will be updated in-place
~ resource "azurerm_network_security_group" "nsg" {
      id                  = "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo"
      name                = "nsg-demo"
    ~ security_rule       = [
        - {
            - access                                     = "Allow"
            - destination_address_prefix                 = "*"
            - destination_address_prefixes               = []
            - destination_application_security_group_ids = []
            - destination_port_range                     = "22"
            - destination_port_ranges                    = []
            - direction                                  = "Inbound"
            - name                                       = "AllowSSHFromMyIP"
            - priority                                   = 100
            - protocol                                   = "Tcp"
            - source_address_prefix                      = "*"
            - source_address_prefixes                    = []
            - source_application_security_group_ids      = []
            - source_port_range                          = "*"
            - source_port_ranges                         = []
              # (1 unchanged attribute hidden)
          },
        + {
            + access                                     = "Allow"
            + destination_address_prefix                 = "*"
            + destination_address_prefixes               = []
            + destination_application_security_group_ids = []
            + destination_port_range                     = "2222"
            + destination_port_ranges                    = []
            + direction                                  = "Inbound"
            + name                                       = "AllowSSHFromMyIP"
            + priority                                   = 100
            + protocol                                   = "Tcp"
            + source_address_prefix                      = "*"
            + source_address_prefixes                    = []
            + source_application_security_group_ids      = []
            + source_port_range                          = "*"
            + source_port_ranges                         = []
              # (1 unchanged attribute hidden)
          },
      ]
      tags                = {}
      # (2 unchanged attributes hidden)
  }
```

Plan: 0 to add, 1 to change, 0 to destroy.

Do you want to perform these actions?
 Terraform will perform the actions described above.
 Only 'yes' will be accepted to approve.

```
Enter a value: yes
```

azurerm_network_security_group.nsg: Modifying... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
 azurerm_network_security_group.nsg: Modifications complete after 4s [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

Outputs:

vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"
 vm_public_ip = "172.201.171.158"
```



  -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh -p 2222 corenthin@vmcorenthin.westeurope.cloudapp.azure.com
 The authenticity of host '[vmcorenthin.westeurope.cloudapp.azure.com]:2222 ([172.201.171.158]:2222)' can't be established.
 ED25519 key fingerprint is SHA256:wufRtjGplPU/jReMSpVUswKMqo9gGUzvp5BcYoOsb3Y.
 This host key is known by the following other names/addresses:
 ~/.ssh/known_hosts:15: 172.201.171.158
 Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
 Warning: Permanently added '[vmcorenthin.westeurope.cloudapp.azure.com]:2222' (ED25519) to the list of known hosts.
 Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)

- Documentation: https://help.ubuntu.com
  
- Management: https://landscape.canonical.com
  
- Support: https://ubuntu.com/pro
  
  System information as of Sat Sep 13 12:12:09 UTC 2025
  
  System load: 0.0 Processes: 113
  Usage of /: 5.5% of 28.89GB Users logged in: 0
  Memory usage: 30% IPv4 address for eth0: 10.0.1.4
  Swap usage: 0%
  
- Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
  just raised the bar for easy, resilient and secure K8s cluster deployment.
  
  https://ubuntu.com/engage/secure-kubernetes-at-the-edge
  
  Expanded Security Maintenance for Applications is not enabled.
  
  0 updates can be applied immediately.
  
  Enable ESM Apps to receive additional future security updates.
  See https://ubuntu.com/esm or run: sudo pro status
  

The list of available updates is more than a week old.
 To check for new updates run: sudo apt update
 New release '24.04.3 LTS' available.
 Run 'do-release-upgrade' to upgrade to it.

Last login: Sat Sep 13 11:56:49 2025 from 104.28.252.54
 corenthin@vm-demo:~$
```



```
- vers le nom de domaine de la publique
- toujours sans mot de passe avec votre Agent SSH

???+ note
```

A partir de maintenant, vous n'utiliserez que le nom de domaine de la VM pour la contacter (plus l'IP publique).

```
📁 **Fichiers attendus**

- `outputs.tf`
- `main.tf`
- tout autre fichier Terraform utilisé



```







# III. Blob storage

## [](#1-intro)1. Intro

➜ **Azure propose du Blob Storage**.

Dans cette section, vous allez créer un *Azure Storage Container* pour profiter du Blob Storage Azure depuis votre VM.

La logique Azure est la suivante :

- il faut créer un *Storage Account*
- avec ce *Storage Account* vous pourrez créer des ***Storage Container***
- on peut accéder à ce *Storage Container* depuis nos VMs autorisées

➜ **Une fois qu'une VM a accès à un Storage Container, elle peut écrire/lire des fichiers arbitrairement dedans.**

Vous verrez qu'on peut **appliquer une politique d'accès et d'authentification** qui permet de définir qui peut accéder à notre Storage Container.

???+ note



C'est idéal pour y déposer les backups par exemple ! Ou partager des données avec d'autres VMs.

```
## [](#2-lets-go)2. Let's go

🌞 **Compléter votre plan Terraform pour déployer du Blob Storage pour votre VM**

- je vous recommande de créer un nouveau fichier `storage.tf` à côté de votre `main.tf`
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$

nano storage.tf 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat storage.tf 
resource "azurerm_storage_account" "storage" {
 name = "storcorenthin"
 resource_group_name = azurerm_resource_group.rg.name
 location = azurerm_resource_group.rg.location
 account_tier = "Standard"
 account_replication_type = "LRS"
}

resource "azurerm_storage_container" "container" {
 name = "backup"
 storage_account_name = azurerm_storage_account.storage.name
 container_access_type = "private"
}

data "azurerm_virtual_machine" "vm" {
 name = azurerm_linux_virtual_machine.vm.name
 resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_role_assignment" "vm_blob_access" {
 principal_id = data.azurerm_virtual_machine.vm.identity[0].principal_id
 role_definition_name = "Storage Blob Data Contributor"
 scope = azurerm_storage_account.storage.id

depends_on = [
 azurerm_linux_virtual_machine.vm
 ]
}
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ nano main.tf 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat main.tf 
terraform {
 required_providers {
 azurerm = {
 source = "hashicorp/azurerm"
 version = "~> 3.0"
 }
 }
 required_version = ">= 1.3.0"
}

provider "azurerm" {
 features {}
 skip_provider_registration = true
}

resource "azurerm_resource_group" "rg" {
 name = "rg-terraform-demo"
 location = "westeurope"
}

resource "azurerm_virtual_network" "vnet" {
 name = "vnet-demo"
 address_space = ["10.0.0.0/16"]
 location = azurerm_resource_group.rg.location
 resource_group_name = azurerm_resource_group.rg.name
}

resource "azurerm_subnet" "subnet" {
 name = "subnet-demo"
 resource_group_name = azurerm_resource_group.rg.name
 virtual_network_name = azurerm_virtual_network.vnet.name
 address_prefixes = ["10.0.1.0/24"]
}

resource "azurerm_public_ip" "public_ip" {
 name = "public-ip-demo"
 location = azurerm_resource_group.rg.location
 resource_group_name = azurerm_resource_group.rg.name
 allocation_method = "Dynamic"
 sku = "Basic"
 domain_name_label = "vmcorenthin"
}

resource "azurerm_network_interface" "nic" {
 name = "nic-demo"
 location = azurerm_resource_group.rg.location
 resource_group_name = azurerm_resource_group.rg.name

ip_configuration {
 name = "internal"
 subnet_id = azurerm_subnet.subnet.id
 private_ip_address_allocation = "Dynamic"
 public_ip_address_id = azurerm_public_ip.public_ip.id
 }
}

resource "azurerm_linux_virtual_machine" "vm" {
 name = "vm-demo"
 resource_group_name = azurerm_resource_group.rg.name
 location = azurerm_resource_group.rg.location
 size = "Standard_B1s"
 admin_username = "corenthin"
 network_interface_ids = [azurerm_network_interface.nic.id]
 disable_password_authentication = true

admin_ssh_key {
 username = "corenthin"
 public_key = file("~/.ssh/id_rsa.pub")
 }

identity {
 type = "SystemAssigned"
 }

os_disk {
 caching = "ReadWrite"
 storage_account_type = "Standard_LRS"
 }

source_image_reference {
 publisher = "Canonical"
 offer = "0001-com-ubuntu-server-jammy"
 sku = "22_04-lts"
 version = "latest"
 }
}
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform apply
azurerm_resource_group.rg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo]
azurerm_network_security_group.nsg: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
azurerm_public_ip.public_ip: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/publicIPAddresses/public-ip-demo]
azurerm_virtual_network.vnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo]
azurerm_subnet.subnet: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/virtualNetworks/vnet-demo/subnets/subnet-demo]
azurerm_network_interface.nic: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo]
azurerm_network_interface_security_group_association.nsg_assoc: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkInterfaces/nic-demo|/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Network/networkSecurityGroups/nsg-demo]
azurerm_linux_virtual_machine.vm: Refreshing state... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]# data.azurerm_virtual_machine.vm will be read during apply

# (depends on a resource or a module with changes pending)

<= data "azurerm_virtual_machine" "vm" {
 + id = (known after apply)
 + identity = (known after apply)
 + location = (known after apply)
 + name = "vm-demo"
 + power_state = (known after apply)
 + private_ip_address = (known after apply)
 + private_ip_addresses = (known after apply)
 + public_ip_address = (known after apply)
 + public_ip_addresses = (known after apply)
 + resource_group_name = "rg-terraform-demo"
 }

# azurerm_linux_virtual_machine.vm will be updated in-place

~ resource "azurerm_linux_virtual_machine" "vm" {
 id = "/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo"
 name = "vm-demo"
 tags = {}
 # (39 unchanged attributes hidden)

```
  + identity {
      + type = "SystemAssigned"
    }

    # (3 unchanged blocks hidden)
}
```

# azurerm_role_assignment.vm_blob_access will be created

- resource "azurerm_role_assignment" "vm_blob_access" {
  
  - id = (known after apply)
  - name = (known after apply)
  - principal_id = (known after apply)
  - principal_type = (known after apply)
  - role_definition_id = (known after apply)
  - role_definition_name = "Storage Blob Data Contributor"
  - scope = (known after apply)
  - skip_service_principal_aad_check = (known after apply)
    }
  
  # azurerm_storage_account.storage will be created
  
- resource "azurerm_storage_account" "storage" {
  
  - access_tier = (known after apply)
    
  - account_kind = "StorageV2"
    
  - account_replication_type = "LRS"
    
  - account_tier = "Standard"
    
  - allow_nested_items_to_be_public = true
    
  - cross_tenant_replication_enabled = true
    
  - default_to_oauth_authentication = false
    
  - dns_endpoint_type = "Standard"
    
  - enable_https_traffic_only = (known after apply)
    
  - https_traffic_only_enabled = (known after apply)
    
  - id = (known after apply)
    
  - infrastructure_encryption_enabled = false
    
  - is_hns_enabled = false
    
  - large_file_share_enabled = (known after apply)
    
  - local_user_enabled = true
    
  - location = "westeurope"
    
  - min_tls_version = "TLS1_2"
    
  - name = "storcorenthin"
    
  - nfsv3_enabled = false
    
  - primary_access_key = (sensitive value)
    
  - primary_blob_connection_string = (sensitive value)
    
  - primary_blob_endpoint = (known after apply)
    
  - primary_blob_host = (known after apply)
    
  - primary_blob_internet_endpoint = (known after apply)
    
  - primary_blob_internet_host = (known after apply)
    
  - primary_blob_microsoft_endpoint = (known after apply)
    
  - primary_blob_microsoft_host = (known after apply)
    
  - primary_connection_string = (sensitive value)
    
  - primary_dfs_endpoint = (known after apply)
    
  - primary_dfs_host = (known after apply)
    
  - primary_dfs_internet_endpoint = (known after apply)
    
  - primary_dfs_internet_host = (known after apply)
    
  - primary_dfs_microsoft_endpoint = (known after apply)
    
  - primary_dfs_microsoft_host = (known after apply)
    
  - primary_file_endpoint = (known after apply)
    
  - primary_file_host = (known after apply)
    
  - primary_file_internet_endpoint = (known after apply)
    
  - primary_file_internet_host = (known after apply)
    
  - primary_file_microsoft_endpoint = (known after apply)
    
  - primary_file_microsoft_host = (known after apply)
    
  - primary_location = (known after apply)
    
  - primary_queue_endpoint = (known after apply)
    
  - primary_queue_host = (known after apply)
    
  - primary_queue_microsoft_endpoint = (known after apply)
    
  - primary_queue_microsoft_host = (known after apply)
    
  - primary_table_endpoint = (known after apply)
    
  - primary_table_host = (known after apply)
    
  - primary_table_microsoft_endpoint = (known after apply)
    
  - primary_table_microsoft_host = (known after apply)
    
  - primary_web_endpoint = (known after apply)
    
  - primary_web_host = (known after apply)
    
  - primary_web_internet_endpoint = (known after apply)
    
  - primary_web_internet_host = (known after apply)
    
  - primary_web_microsoft_endpoint = (known after apply)
    
  - primary_web_microsoft_host = (known after apply)
    
  - public_network_access_enabled = true
    
  - queue_encryption_key_type = "Service"
    
  - resource_group_name = "rg-terraform-demo"
    
  - secondary_access_key = (sensitive value)
    
  - secondary_blob_connection_string = (sensitive value)
    
  - secondary_blob_endpoint = (known after apply)
    
  - secondary_blob_host = (known after apply)
    
  - secondary_blob_internet_endpoint = (known after apply)
    
  - secondary_blob_internet_host = (known after apply)
    
  - secondary_blob_microsoft_endpoint = (known after apply)
    
  - secondary_blob_microsoft_host = (known after apply)
    
  - secondary_connection_string = (sensitive value)
    
  - secondary_dfs_endpoint = (known after apply)
    
  - secondary_dfs_host = (known after apply)
    
  - secondary_dfs_internet_endpoint = (known after apply)
    
  - secondary_dfs_internet_host = (known after apply)
    
  - secondary_dfs_microsoft_endpoint = (known after apply)
    
  - secondary_dfs_microsoft_host = (known after apply)
    
  - secondary_file_endpoint = (known after apply)
    
  - secondary_file_host = (known after apply)
    
  - secondary_file_internet_endpoint = (known after apply)
    
  - secondary_file_internet_host = (known after apply)
    
  - secondary_file_microsoft_endpoint = (known after apply)
    
  - secondary_file_microsoft_host = (known after apply)
    
  - secondary_location = (known after apply)
    
  - secondary_queue_endpoint = (known after apply)
    
  - secondary_queue_host = (known after apply)
    
  - secondary_queue_microsoft_endpoint = (known after apply)
    
  - secondary_queue_microsoft_host = (known after apply)
    
  - secondary_table_endpoint = (known after apply)
    
  - secondary_table_host = (known after apply)
    
  - secondary_table_microsoft_endpoint = (known after apply)
    
  - secondary_table_microsoft_host = (known after apply)
    
  - secondary_web_endpoint = (known after apply)
    
  - secondary_web_host = (known after apply)
    
  - secondary_web_internet_endpoint = (known after apply)
    
  - secondary_web_internet_host = (known after apply)
    
  - secondary_web_microsoft_endpoint = (known after apply)
    
  - secondary_web_microsoft_host = (known after apply)
    
  - sftp_enabled = false
    
  - shared_access_key_enabled = true
    
  - table_encryption_key_type = "Service"
    
  - blob_properties (known after apply)
    
  - network_rules (known after apply)
    
  - queue_properties (known after apply)
    
  - routing (known after apply)
    
  - share_properties (known after apply)
    
  - static_website (known after apply)
    }
    
  
  # azurerm_storage_container.container will be created
  
- resource "azurerm_storage_container" "container" {
  
  - container_access_type = "private"
  - default_encryption_scope = (known after apply)
  - encryption_scope_override_enabled = true
  - has_immutability_policy = (known after apply)
  - has_legal_hold = (known after apply)
  - id = (known after apply)
  - metadata = (known after apply)
  - name = "backup"
  - resource_manager_id = (known after apply)
  - storage_account_name = "storcorenthin"
    }

Plan: 3 to add, 1 to change, 0 to destroy.

Do you want to perform these actions?
 Terraform will perform the actions described above.
 Only 'yes' will be accepted to approve.

Enter a value: yes

azurerm_linux_virtual_machine.vm: Modifying... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]
azurerm_storage_account.storage: Creating...
azurerm_linux_virtual_machine.vm: Still modifying... [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-...rosoft.Compute/virtualMachines/vm-demo, 00m10s elapsed]
azurerm_storage_account.storage: Still creating... [00m10s elapsed]
azurerm_linux_virtual_machine.vm: Modifications complete after 14s [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]
data.azurerm_virtual_machine.vm: Reading...
data.azurerm_virtual_machine.vm: Read complete after 2s [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Compute/virtualMachines/vm-demo]
azurerm_storage_account.storage: Still creating... [00m20s elapsed]
azurerm_storage_account.storage: Still creating... [00m30s elapsed]
azurerm_storage_account.storage: Still creating... [00m40s elapsed]
azurerm_storage_account.storage: Still creating... [00m50s elapsed]
azurerm_storage_account.storage: Still creating... [01m00s elapsed]
azurerm_storage_account.storage: Creation complete after 1m7s [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Storage/storageAccounts/storcorenthin]
azurerm_storage_container.container: Creating...
azurerm_role_assignment.vm_blob_access: Creating...
azurerm_storage_container.container: Creation complete after 1s [id=https://storcorenthin.blob.core.windows.net/backup]
azurerm_role_assignment.vm_blob_access: Still creating... [00m10s elapsed]
azurerm_role_assignment.vm_blob_access: Still creating... [00m20s elapsed]
azurerm_role_assignment.vm_blob_access: Creation complete after 27s [id=/subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourceGroups/rg-terraform-demo/providers/Microsoft.Storage/storageAccounts/storcorenthin/providers/Microsoft.Authorization/roleAssignments/d5db4136-a416-c1f9-8941-b49235aa3dff]

Apply complete! Resources: 3 added, 1 changed, 0 destroyed.

Outputs:

vm_dns_name = "vmcorenthin.westeurope.cloudapp.azure.com"
vm_public_ip = "172.201.171.158"
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$
```



```
📁 **Fichiers attendus**

- `main.tf`
- `storage.tf`
- tout autre fichier Terraform utilisé

## [](#help--exemple-de-fichier-terraform)Help : Exemple de fichier Terraform

??? example
```

Un fichier qui fait une bonne partie du taf :

```tf
# storage.tf

resource "azurerm_storage_account" "main" {
  name                     = var.storage_account_name
  resource_group_name      = azurerm_resource_group.main.name
  location                 = azurerm_resource_group.main.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_storage_container" "meowcontainer" {
  name                  = var.storage_container_name
  storage_account_id = azurerm_storage_account.main.id
  container_access_type = "private"
}

data "azurerm_virtual_machine" "main" {
  name                = azurerm_linux_virtual_machine.main.name
  resource_group_name = azurerm_resource_group.main.name
}

resource "azurerm_role_assignment" "vm_blob_access" {
  principal_id = data.azurerm_virtual_machine.main.identity[0].principal_id
  role_definition_name = "Storage Blob Data Contributor"
  scope                = azurerm_storage_account.main.id

  depends_on = [
    azurerm_linux_virtual_machine.main
  ]
}
```



## [](#3-proooooooofs)3. Proooooooofs

🌞 **Prouvez que tout est bien configuré, depuis la VM Azure**

- installez `azcopy` dans la VM (suivez [la doc officielle](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10?tabs=apt) pour l'installer dans votre VM Azure)
- `azcopy login --identity` pour vous authentifier automatiquement
- utilisez `azcopy` pour écrire un fichier dans le *Storage Container* que vous avez créé
- utilisez `azcopy` pour lire le fichier que vous venez de push

???+ note

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ ssh -p 2222 [corenthin@vmcorenthin.westeurope.cloudapp.azure.com](mailto:corenthin@vmcorenthin.westeurope.cloudapp.azure.com) Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.8.0-1031-azure x86_64)

- Documentation: [https://help.ubuntu.com](https://help.ubuntu.com)
  
- Management: [https://landscape.canonical.com](https://landscape.canonical.com)
  
- Support: [Ubuntu Pro | Ubuntu](https://ubuntu.com/pro)
  
  System information as of Sat Sep 13 12:22:40 UTC 2025
  
  System load: 0.08 Processes: 113
  Usage of /: 5.5% of 28.89GB Users logged in: 0
  Memory usage: 30% IPv4 address for eth0: 10.0.1.4
  Swap usage: 0%
  
- Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
  just raised the bar for easy, resilient and secure K8s cluster deployment.
  
  [Secure Kubernetes at the Edge | Ubuntu](https://ubuntu.com/engage/secure-kubernetes-at-the-edge)
  

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See [Ubuntu Expanded Security Maintenance | Security | Ubuntu](https://ubuntu.com/esm) or run: sudo pro status

The list of available updates is more than a week old.
To check for new updates run: sudo apt update
New release '24.04.3 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Last login: Sat Sep 13 12:12:10 2025 from 104.28.252.53
corenthin@vm-demo:~~$ corenthin@vm-demo:~~$ wget https://aka.ms/downloadazcopy-v10-linux tar -xvf downloadazcopy-v10-linux
sudo cp ./azcopy_linux_amd64_*/azcopy /usr/bin/
azcopy --version
--2025-09-13 12:22:46-- https://aka.ms/downloadazcopy-v10-linux Resolving aka.ms (aka.ms)... 2.20.153.252
Connecting to aka.ms (aka.ms)|2.20.153.252|:443... connected.
HTTP request sent, awaiting response... 301 Moved Permanently
Location: https://github.com/Azure/azure-storage-azcopy/releases/download/v10.30.1/azcopy_linux_amd64_10.30.1.tar.gz [following]
--2025-09-13 12:22:46-- https://github.com/Azure/azure-storage-azcopy/releases/download/v10.30.1/azcopy_linux_amd64_10.30.1.tar.gz Resolving github.com (github.com)... 140.82.121.4
Connecting to github.com (github.com)|140.82.121.4|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://release-assets.githubusercontent.com/github-production-release-asset/114798676/0a54d20f-7dc2-4743-9d0a-e5239f386ee9?sp=r&sv=2018-11-09&sr=b&spr=https&se=2025-09-13T13%3A16%3A48Z&rscd=attachment%3B+filename%3Dazcopy_linux_amd64_10.30.1.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2025-09-13T12%3A16%3A03Z&ske=2025-09-13T13%3A16%3A48Z&sks=b&skv=2018-11-09&sig=Wqh11ntT8Cfcub9tSnU2k7HMOyor7tiPemf16I1UGwo%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc1Nzc2NjQ2NiwibmJmIjoxNzU3NzY2MTY2LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.F7ymoO8A4O0FeYU6XpAFQ6j5E0o69MsJYq_yLvEXk7U&response-content-disposition=attachment%3B%20filename%3Dazcopy_linux_amd64_10.30.1.tar.gz&response-content-type=application%2Foctet-stream [following]
--2025-09-13 12:22:46-- https://release-assets.githubusercontent.com/github-production-release-asset/114798676/0a54d20f-7dc2-4743-9d0a-e5239f386ee9?sp=r&sv=2018-11-09&sr=b&spr=https&se=2025-09-13T13%3A16%3A48Z&rscd=attachment%3B+filename%3Dazcopy_linux_amd64_10.30.1.tar.gz&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2025-09-13T12%3A16%3A03Z&ske=2025-09-13T13%3A16%3A48Z&sks=b&skv=2018-11-09&sig=Wqh11ntT8Cfcub9tSnU2k7HMOyor7tiPemf16I1UGwo%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc1Nzc2NjQ2NiwibmJmIjoxNzU3NzY2MTY2LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.F7ymoO8A4O0FeYU6XpAFQ6j5E0o69MsJYq_yLvEXk7U&response-content-disposition=attachment%3B%20filename%3Dazcopy_linux_amd64_10.30.1.tar.gz&response-content-type=application%2Foctet-stream Resolving release-assets.githubusercontent.com (release-assets.githubusercontent.com)... 185.199.108.133, 185.199.109.133, 185.199.110.133, ...
Connecting to release-assets.githubusercontent.com (release-assets.githubusercontent.com)|185.199.108.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 23102827 (22M) [application/octet-stream]
Saving to: ‘downloadazcopy-v10-linux’

downloadazcopy-v10-linux 100%[===========================================>] 22.03M 125MB/s in 0.2s

2025-09-13 12:22:47 (125 MB/s) - ‘downloadazcopy-v10-linux’ saved [23102827/23102827]

azcopy_linux_amd64_10.30.1/
azcopy_linux_amd64_10.30.1/azcopy
azcopy_linux_amd64_10.30.1/NOTICE.txt
azcopy version 10.30.1
corenthin@vm-demo:~~$ azcopy login --identity
INFO: Login with identity succeeded.
corenthin@vm-demo:~~ echo "backup test" > backup.txt
corenthin@vm-demo:~ azcopy copy backup.txt "https://storcorenthin.blob.core.windows.net/backup/backup.txt" INFO: Scanning...
INFO: Autologin not specified.
INFO: Authenticating to destination using Azure AD
INFO: Any empty folders will not be processed, because source and/or destination doesn't have full folder support

Job 59e5f7c6-b568-4b4f-79e5-284bf8f256cf has started
Log file is located at: /home/corenthin/.azcopy/59e5f7c6-b568-4b4f-79e5-284bf8f256cf.log

100.0 %, 1 Done, 0 Failed, 0 Pending, 0 Skipped, 1 Total, 2-sec Throughput (Mb/s): 0

Job 59e5f7c6-b568-4b4f-79e5-284bf8f256cf summary
Elapsed Time (Minutes): 0.0335
Number of File Transfers: 1
Number of Folder Property Transfers: 0
Number of Symlink Transfers: 0
Total Number of Transfers: 1
Number of File Transfers Completed: 1
Number of Folder Transfers Completed: 0
Number of File Transfers Failed: 0
Number of Folder Transfers Failed: 0
Number of File Transfers Skipped: 0
Number of Folder Transfers Skipped: 0
Number of Symbolic Links Skipped: 0
Number of Hardlinks Converted: 0
Number of Special Files Skipped: 0
Total Number of Bytes Transferred: 12
Final Job Status: Completed

corenthin@vm-demo:~$ azcopy copy "https://storcorenthin.blob.core.windows.net/backup/backup.txt" ./downloaded.txt
cat downloaded.txt
INFO: Scanning...
INFO: Autologin not specified.
INFO: Authenticating to source using Azure AD
INFO: Any empty folders will not be processed, because source and/or destination doesn't have full folder support

Job fe2807da-c009-f14b-7d2d-63081363cf8d has started
Log file is located at: /home/corenthin/.azcopy/fe2807da-c009-f14b-7d2d-63081363cf8d.log

100.0 %, 1 Done, 0 Failed, 0 Pending, 0 Skipped, 1 Total, 2-sec Throughput (Mb/s): 0

Job fe2807da-c009-f14b-7d2d-63081363cf8d summary
Elapsed Time (Minutes): 0.0334
Number of File Transfers: 1
Number of Folder Property Transfers: 0
Number of Symlink Transfers: 0
Total Number of Transfers: 1
Number of File Transfers Completed: 1
Number of Folder Transfers Completed: 0
Number of File Transfers Failed: 0
Number of Folder Transfers Failed: 0
Number of File Transfers Skipped: 0
Number of Folder Transfers Skipped: 0
Number of Symbolic Links Skipped: 0
Number of Hardlinks Converted: 0
Number of Special Files Skipped: 0
Total Number of Bytes Transferred: 12
Final Job Status: Completed

backup test
corenthin@vm-demo:~$pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~
```

```

```

On peut facilement imaginer un service/script de backup qui tourne sur la VM.  
Il pourrait upload de façon sécurisé la backup résultante sur le Blob Storage de Azure.

```
🌞 **Déterminez comment `azcopy login --identity` vous a authentifié**

- une ptite short explication (t'façon c'est GPT qui va l'écrire non ?)
- juste que vous sachiez un minimum comment fonctionne le machin, y'a du JWT derrière notamment

# pas gpt quand meme xD mais la doc de microsoft : # https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-authorize-azure-active-directory
```

### D’après ce que j’ai compris MDR, quand je fais azcopy login --identity, ma VM utilise son identité intégrée pour prouver à Azure qu’elle est autorisée. Elle demande un jeton à l’adresse spéciale 169.254.169.254,

```
[![Didn't expect that](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_didnt_expect_that.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_didnt_expect_that.png)

🌞 **Requêtez un JWT d'authentification auprès du service que vous venez d'identifier, manuellement**

- depuis la VM
- avec une commande `curl`
- à priori ce sera une requête vers `169.254.169.254`
```



```
corenthin@vm-demo:~$ curl -H "Metadata: true" \
 "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2021-02-01&resource=https://storage.azure.com" \
 -s
 {"access_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6IkpZaEFjVFBNWl9MWDZEQmxPV1E3SG4wTmVYRSIsImtpZCI6IkpZaEFjVFBNWl9MWDZEQmxPV1E3SG4wTmVYRSJ9.eyJhdWQiOiJodHRwczovL3N0b3JhZ2UuYXp1cmUuY29tIiwiaXNzIjoiaHR0cHM6Ly9zdHMud2luZG93cy5uZXQvNDEzNjAwY2YtYmQ0ZS00YzdjLThhNjEtNjllNzNjZGRmNzMxLyIsImlhdCI6MTc1Nzc2NTg3NiwibmJmIjoxNzU3NzY1ODc2LCJleHAiOjE3NTc4NTI1NzYsImFpbyI6ImsyUmdZTGl0MWI3NTRsN2RSNWZVVnZSTSs2dCtGZ0E9IiwiYXBwaWQiOiJhN2I4YjNlOS0xMjE4LTQwOGEtODQ1NS1mODk4MmMxNTkxMTQiLCJhcHBpZGFjciI6IjIiLCJpZHAiOiJodHRwczovL3N0cy53aW5kb3dzLm5ldC80MTM2MDBjZi1iZDRlLTRjN2MtOGE2MS02OWU3M2NkZGY3MzEvIiwiaWR0eXAiOiJhcHAiLCJvaWQiOiIwM2I0N2E3Mi02OTgzLTQ5N2MtODFhOC1jMGYzMDc3MTJkNmEiLCJyaCI6IjEuQVRzQXp3QTJRVTY5ZkV5S1lXbm5QTjMzTVlHbUJ1VFU4NmhDa0xiQ3NDbEpldkVWQVFBN0FBLiIsInN1YiI6IjAzYjQ3YTcyLTY5ODMtNDk3Yy04MWE4LWMwZjMwNzcxMmQ2YSIsInRpZCI6IjQxMzYwMGNmLWJkNGUtNGM3Yy04YTYxLTY5ZTczY2RkZjczMSIsInV0aSI6Im02dkZaV0wtNzB1dFFMcnpxTkNHQUEiLCJ2ZXIiOiIxLjAiLCJ4bXNfZnRkIjoiMFV0eWJUY25BY1pkMGFTZ3V6MFp0U2lJLUVya0dadG1hMExrM3FDRHVsQUJaWFZ5YjNCbGQyVnpkQzFrYzIxeiIsInhtc19pZHJlbCI6IjcgMTIiLCJ4bXNfbWlyaWQiOiIvc3Vic2NyaXB0aW9ucy9iMjJmYzU4YS05YjBhLTRkODgtOGQwMy1jOWE2NGUzNTc0ZWEvcmVzb3VyY2Vncm91cHMvcmctdGVycmFmb3JtLWRlbW8vcHJvdmlkZXJzL01pY3Jvc29mdC5Db21wdXRlL3ZpcnR1YWxNYWNoaW5lcy92bS1kZW1vIiwieG1zX3JkIjoiMC40MkxsWUJKaXRCWVM0ZUFVRWxEcDliVmJ1ZTIyNzZRdjZib3ltazE2UUZFT0lZSEdaV3hQcm54ZTRUUmgyNkVObXA1Vkh3RSIsInhtc190ZGJyIjoiRVUifQ.Vr4PEQ0d8OxjwETDXLB-zPdGXuu5TOwjssikZQIsF7dLtPahWZbsOPvolqx1PsbVcCfXxUEEHxuNX2qnZGsxvDPeJLoLys6cra8y6-PmdrOxdnGADDKSlnIahia7d8EYvXzg0PjGXdW1LKDl_Xf3f1KsJEmGKQQW_Ifa_rE2PVC04ejtsBgwi_wG3rvIiZqHPTJCQKiBDDNy85UFdndUgc9VMRMrIOMu0hs3l2jTd9juClHbFR8xlxbQRQmq7WteTZKVklt9Xeoi8cI9jrd2IJy8IKNnYkKnP33h8_3m-WepG7RptfKhlHAsaICGsDVzSNRtBFo2lQM4NWWmDM92iA","client_id":"a7b8b3e9-1218-408a-8455-f8982c159114","expires_in":"86180","expires_on":"1757852576","ext_expires_in":"86399","not_before":"1757765876","resource":"https://storage.azure.com","token_type":"Bearer"}corenthin@vm-demo:~$ 
corenthin@vm-demo:~$
```



```
🌞 **Expliquez comment l'IP `169.254.169.254` peut être joignable**

- petit hint : table de routage de la VM !

```




## Azur ce fou créé une route tout seul comme un grand :

```
corenthin@vm-demo:~$ ip route | grep 169.254.169.254
169.254.169.254 via 10.0.1.1 dev eth0 proto dhcp src 10.0.1.4 metric 100 
corenthin@vm-demo:~$
```



# IV. Monitoring

## [](#1-introw)1. Introw

➜ **Alors le monitoring avec Azure.**.. euh c'est le bordel ! Ca a beaucoup évolué et le modèle est assez complexe.

On va aller sur quelque chose de simpliste : **monitoring CPU et RAM** déjà, avec des alertes par mail si ça dépasse un certain seuil.

Azure fournit toutes ces features, et on peut tout déployer avec Terraform, let's go :)

Vous pouvez utiliser un *[Logs Analytics Workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-workspace-overview)*, ou rester simple avec l'onglet Monitoring de la VM et les *[Platform Metrics](https://learn.microsoft.com/en-us/azure/azure-monitor/metrics/data-platform-metrics)*. Je vous laisse faire vos recherches !

???+ note

L'idée c'est que les *Platform Metrics* c'est un peu limité, et ça s'intègre mal à autre chose.  
Mais c'est suffisant pour ce que je vous demande ici.  
A l'inverse, le Logs *Analytics Workspace* répond à toutes les limites des Platform Metrics.  
Mais plus complexe à setup.

```
[![Monitoring Azure](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_azure_monitoring.png)](/it4lik/m1-az-104-2025/-/raw/main/docs/assets/img/meme_azure_monitoring.png)

## [](#2-une-alerte-cpu)2. Une alerte CPU

🌞 **Compléter votre plan Terraform et mettez en place une alerte CPU**

- je vous recommande de créer un nouveau fichier `monitoring.tf` à côté de votre `main.tf`
- si le % d'utilisation CPU monte au dessus de 70% une alerte doit être levée
- vous devez recevoir un mail
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ nano monitoring.tf
 pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ 
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ cat monitoring.tf 
resource "azurerm_monitor_action_group" "main" {
 name = "ag-rg-terraform-demo-alerts"
 resource_group_name = azurerm_resource_group.rg.name
 short_name = "vm-alerts"

```
email_receiver {
  name          = "admin"
  email_address = "ton.email@exemple.com"
}
```

}

resource "azurerm_monitor_metric_alert" "cpu_alert" {
 name = "cpu-alert-vm-demo"
 resource_group_name = azurerm_resource_group.rg.name
 scopes = [azurerm_linux_virtual_machine.vm.id]
 description = "Alert when CPU usage exceeds 70%"
 severity = 2

```
criteria {
  metric_namespace = "Microsoft.Compute/virtualMachines"
  metric_name      = "Percentage CPU"
  aggregation      = "Average"
  operator         = "GreaterThan"
  threshold        = 70
}

window_size   = "PT5M"
frequency     = "PT1M"
auto_mitigate = true

action {
  action_group_id = azurerm_monitor_action_group.main.id
}
```

}

resource "azurerm_monitor_metric_alert" "ram_alert" {
 name = "ram-alert-vm-demo"
 resource_group_name = azurerm_resource_group.rg.name
 scopes = [azurerm_linux_virtual_machine.vm.id]
 description = "Alert when available memory is less than 512MB"
 severity = 2

```
criteria {
  metric_namespace = "Microsoft.Compute/virtualMachines"
  metric_name      = "Available Memory Bytes"
  aggregation      = "Average"
  operator         = "LessThan"
  threshold        = 536870912
}

window_size   = "PT5M"
frequency     = "PT1M"
auto_mitigate = true

action {
  action_group_id = azurerm_monitor_action_group.main.id
}
```

}
 pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ terraform init
 terraform apply
```



```
📁 **Fichiers attendus**

- `main.tf`
- `monitoring.tf` (je vous file un exemple en dessous)
- tout autre fichier Terraform utilisé

---

## [](#help--exemple-de-fichier-terraform)Help : Exemple de fichier Terraform

➜ **OKOK voilà le code j'ai compris...**

???+ example
```

Ca c'est la version simple avec les *Platform Metrics* donc !

```tf
# monitoring.tf

resource "azurerm_monitor_action_group" "main" {
  name                = "ag-${var.resource_group_name}-alerts"
  resource_group_name = azurerm_resource_group.main.name
  short_name          = "vm-alerts"

  email_receiver {
    name          = "admin"
    email_address = var.alert_email_address
  }
}

# CPU Metric Alert (using platform metrics)
resource "azurerm_monitor_metric_alert" "cpu_alert" {
  name                = "cpu-alert-${azurerm_linux_virtual_machine.main.name}"
  resource_group_name = azurerm_resource_group.main.name
  scopes              = [azurerm_linux_virtual_machine.main.id]
  description         = "Alert when CPU usage exceeds 70%"
  severity            = 2

  criteria {
    metric_namespace = "Microsoft.Compute/virtualMachines"
    metric_name      = "Percentage CPU"
    aggregation      = "Average"
    operator         = "GreaterThan"
    threshold        = 70
  }

  window_size   = "PT5M"
  frequency     = "PT1M"
  auto_mitigate = true

  action {
    action_group_id = azurerm_monitor_action_group.main.id
  }
}
```

```
➜ Une fois que t'as déployé ça, tu peux voir dans la WebUI Azure :

- **un graphe de la métrique CPU récoltée :**

  - dans `Virtual Machines` > `TA_VM` > `Monitoring` > `Metrics` > Sélectionne `Percentage CPU`
  - ici, on voit les *Platform Metrics* donc

- **la liste des alertes qui ont été *fired***

  - "*fired*" ou "*triggered*" ou "déclenchées"
  - dans `Virtual Machines` > `TA_VM` > `Monitoring` > `Alerts`
  - ui c'est vide pour le moment

- **une alerte prête à *fire* (être déclenchée) si un seuil est dépassé**

  - dans `Virtual Machines` > `TA_VM` > `Monitoring` > `Alerts` > `Alert Rules`

???+ note
```

Avec un *Logs Analytics Workspace*, vous auriez eu des boutons similaires disponibles dans le Workspace créé (il porte un nom de votre choix).

```
## [](#3-alerte-m%C3%A9moire)3. Alerte mémoire

🌞 **Compléter votre plan Terraform et mettez en place une alerte mémoire**

- la "mémoire" ou "memory", c'est la RAM hein, pas le stockage (je précise au cas où, te sens pas insulté)
- s'il y a moins de 512M de RAM dispo, une alerte doit être levée
- vous devez recevoir un mail

  # dans le fichier monitoring.tf :
```

```
resource "azurerm_monitor_metric_alert" "cpu_alert" {
 name = "cpu-alert-vm-demo"
 resource_group_name = azurerm_resource_group.rg.name
 scopes = [azurerm_linux_virtual_machine.vm.id]
 description = "Alert when CPU usage exceeds 70%"
 severity = 2

```
criteria {
  metric_namespace = "Microsoft.Compute/virtualMachines"
  metric_name      = "Percentage CPU"
  aggregation      = "Average"
  operator         = "GreaterThan"
  threshold        = 70
}

window_size   = "PT5M"
frequency     = "PT1M"
auto_mitigate = true

action {
  action_group_id = azurerm_monitor_action_group.main.id
}
```

}

resource "azurerm_monitor_metric_alert" "ram_alert" {
 name = "ram-alert-vm-demo"
 resource_group_name = azurerm_resource_group.rg.name
 scopes = [azurerm_linux_virtual_machine.vm.id]
 description = "Alert when available memory is less than 512MB"
 severity = 2

```
criteria {
  metric_namespace = "Microsoft.Compute/virtualMachines"
  metric_name      = "Available Memory Bytes"
  aggregation      = "Average"
  operator         = "LessThan"
  threshold        = 536870912
}

window_size   = "PT5M"
frequency     = "PT1M"
auto_mitigate = true

action {
  action_group_id = azurerm_monitor_action_group.main.id
}
```
```



```
📁 **Fichiers attendus**

- `main.tf`
- `monitoring.tf`
- tout autre fichier Terraform utilisé

## [](#4-proofs)4. Proofs

### [](#a-voir-les-alertes-avec-az)A. Voir les alertes avec `az`

🌞 **Une commande `az` qui permet de lister les alertes actuellement configurées**

- on doit voir l'alerte RAM
- on doit voir l'alerte CPU
```

```
pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$ az monitor metrics alert list --resource-group rg-terraform-demo --output table
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:50: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 if self.AZ_PREVIEW_INFO:
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:51: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 self.group_kwargs['preview_info'] = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 if self.AZ_PREVIEW_INFO:
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
 AutoMitigate Description Enabled EvaluationFrequency Location Name ResourceGroup Severity TargetResourceRegion TargetResourceType WindowSize

---

True Alert when CPU usage exceeds 70% True PT1M global cpu-alert-vm-demo rg-terraform-demo 2 PT5M
 True Alert when available memory is less than 512MB True PT1M global ram-alert-vm-demo rg-terraform-demo 2 PT5M
 pesso@2a02-8424-5be1-7801-125c-0cbd-ac5c-0bd1:~$
```



### [](#b-stress-pour-fire-les-alertes)B. Stress pour *fire* les alertes

🌞 **Stress de la machine**

- installez le paquet `stress-ng` dans la VM

- utilisez la commande `stress-ng` pour :

- stress le CPU (donner la commande)

- stress la RAM (donner la commande)

```

  corenthin@vm-demo:~$ sudo apt install stress-ng
  Reading package lists... Done
  Building dependency tree... Done
  Reading state information... Done
  The following additional packages will be installed:
    libipsec-mb1 libjudydebian1 libsctp1
  Suggested packages:
    lksctp-tools
  The following NEW packages will be installed:
    libipsec-mb1 libjudydebian1 libsctp1 stress-ng
  0 upgraded, 4 newly installed, 0 to remove and 29 not upgraded.
  Need to get 3037 kB of archives.
  After this operation, 16.5 MB of additional disk space will be used.
  Do you want to continue? [Y/n] y
  Get:1 http://azure.archive.ubuntu.com/ubuntu jammy/universe amd64 libipsec-mb1 amd64 1.2-1 [826 kB]
  Get:2 http://azure.archive.ubuntu.com/ubuntu jammy/universe amd64 libjudydebian1 amd64 1.0.5-5 [94.6 kB]
  Get:3 http://azure.archive.ubuntu.com/ubuntu jammy/main amd64 libsctp1 amd64 1.0.19+dfsg-1build1 [9370 B]
  Get:4 http://azure.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 stress-ng amd64 0.13.12-2ubuntu1 [2107 kB]
  Fetched 3037 kB in 0s (27.8 MB/s)
  Selecting previously unselected package libipsec-mb1.
  (Reading database ... 62805 files and directories currently installed.)
  Preparing to unpack .../libipsec-mb1_1.2-1_amd64.deb ...
  Unpacking libipsec-mb1 (1.2-1) ...
  Selecting previously unselected package libjudydebian1.
  Preparing to unpack .../libjudydebian1_1.0.5-5_amd64.deb ...
  Unpacking libjudydebian1 (1.0.5-5) ...
  Selecting previously unselected package libsctp1:amd64.
  Preparing to unpack .../libsctp1_1.0.19+dfsg-1build1_amd64.deb ...
  Unpacking libsctp1:amd64 (1.0.19+dfsg-1build1) ...
  Selecting previously unselected package stress-ng.
  Preparing to unpack .../stress-ng_0.13.12-2ubuntu1_amd64.deb ...
  Unpacking stress-ng (0.13.12-2ubuntu1) ...
  Setting up libjudydebian1 (1.0.5-5) ...
  Setting up libipsec-mb1 (1.2-1) ...
  Setting up libsctp1:amd64 (1.0.19+dfsg-1build1) ...
  Setting up stress-ng (0.13.12-2ubuntu1) ...
  Processing triggers for man-db (2.10.2-1) ...
  Processing triggers for libc-bin (2.35-0ubuntu3.10) ...
  Scanning processes...                                                                                           
  Scanning linux images...                                                                                        

  Running kernel seems to be up-to-date.

  No services need to be restarted.

  No containers need to be restarted.

  No user sessions are running outdated binaries.

  No VM guests are running outdated hypervisor (qemu) binaries on this host. ```
- 

???+ tip

```

```
 corenthin@vm-demo:~$ stress-ng --cpu 1 --timeout 600
  stress-ng --vm 1 --vm-bytes 512M --timeout 600
  stress-ng: info:  [2941] setting to a 600 second (10 mins, 0.00 secs) run per stressor
  stress-ng: info:  [2941] dispatching hogs: 1 cpu
```

```
🌞 **Vérifier que des alertes ont été *fired***

- normalement t'as un mail
- tu le vois dans la WebUI Azure
- **dans le compte-rendu**, je veux une commande `az` qui montre que les alertes ont été levées
```

```
pesso@m1:~$ az monitor activity-log list \
 --resource-group rg-terraform-demo \
 --offset 6h \
 --query "[?status.value=='Succeeded'].{Time:eventTimestamp, Operation:operationName.value, Resource:resourceId}" \
 --output table
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:50: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 if self.AZ_PREVIEW_INFO:
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:51: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 self.group_kwargs['preview_info'] = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:132: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 if self.AZ_PREVIEW_INFO:
 /usr/lib/python3.13/site-packages/azure/cli/core/aaz/_command.py:133: FutureWarning: functools.partial will be a method descriptor in future Python versions; wrap it in staticmethod() if you want to preserve the old behavior
 self.preview_info = self.AZ_PREVIEW_INFO(cli_ctx=self.cli_ctx)
 Time Operation Resource

---

2025-09-13T12:44:03.9271004Z Microsoft.Insights/metricalerts/write /subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourcegroups/rg-terraform-demo/providers/Microsoft.Insights/metricalerts/ram-alert-vm-demo
 2025-09-13T12:44:03.2227261Z Microsoft.Insights/metricalerts/write /subscriptions/b22fc58a-9b0a-4d88-8d03-c9a64e3574ea/resourcegroups/rg-terraform-demo/providers/Microsoft.Insights/metricalerts/cpu-alert-vm-demo
```

## on voit les alertes : ram-alert-vm-demo & cpu-alert-vm-demo


???+ tip

Ca va être avec du `az monitor activity-log list` probablement :)



## 2. Do it !

🌞 **Compléter votre plan Terraform et mettez en place une *Azure Key Vault***

- je vous recommande de créer un nouveau fichier `keyvault.tf` à côté de votre `main.tf`

- ce fichier foit :
  
  - ajouter [une ressource](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/key_vault) pour créer un *[Azure Key Vault](https://learn.microsoft.com/fr-fr/azure/key-vault/general/basic-concepts)*
  - définir ensuite un *secret* aléatoire avec Terraform

    pesso@m1:~$ nano keyvault.tf
    pesso@m1:~$ 
    pesso@m1:~$ 
    pesso@m1:~$ nano outputs.tf 
    pesso@m1:~$ 
    pesso@m1:~$ cat keyvault.tf 
    data "azurerm_client_config" "current" {}
    resource "random_password" "vault_secret" {
      length           = 16
      special          = true
      override_special = "@#$%^&*()"
    }
    resource "azurerm_key_vault" "vault" {
      name                       = "kvcorenthin"
      location                   = azurerm_resource_group.rg.location
      resource_group_name        = azurerm_resource_group.rg.name
      tenant_id                  = data.azurerm_client_config.current.tenant_id
      sku_name                   = "standard"
      soft_delete_retention_days = 7
      purge_protection_enabled   = falseaccess_policy {
            tenant_id = data.azurerm_client_config.current.tenant_id
            object_id = data.azurerm_client_config.current.object_id
            secret_permissions = [
              "Get", "List", "Set", "Delete", "Purge", "Recover"
            ]
          }
    
          access_policy {
            tenant_id = data.azurerm_client_config.current.tenant_id
            object_id = azurerm_linux_virtual_machine.vm.identity[0].principal_id
            secret_permissions = [
              "Get", "List"
            ]
          }
        }
    
        resource "azurerm_key_vault_secret" "vault_secret" {
          name         = "super-secret"
          value        = random_password.vault_secret.result
          key_vault_id = azurerm_key_vault.vault.id
        }
        pesso@m1:~$ 
    
        

Encore une fois, en situation réelle, cette variable d'environnement pourrait ensuite être consommée par une application qui tourne sur la VM par exemple.  
On peut aussi facilement imaginer un templating de fichiers à partir d'un *secret* récupéré dans la *Azure Key Vault*.

```
📁 **Fichiers attendus**

- `main.tf`
- `keyvault.tf`
- tout autre fichier Terraform utilisé

???+ tip
```

Perso j'ai ajouté dans mon `output.tf` l'affichage du *secret*, pour vérifier que ça fonctionne bien pendant les tests.



[](#3-proof-proof-proof)3. Proof proof proof

🌞 **Avec une commande `az`, afficher le *secret***

- depuis votre poste, et votre compte Azure, vous avez les droits pour voir le *secret* normalement
- ça va se faire avec un `az keyvault secret show --name "<Le nom de ton secret ici>" --vault-name "<Le nom de ta Azure Key Vault ici>"`

```
## [](#help--exemple-de-fichiers-terraform)Help : Exemple de fichiers Terraform

- Il faut créer un *Azure Key Vault* et donner à votre VM les droits dessus
??? example
```

```
 pesso@m1:~$ az keyvault secret list --vault-name kvcorenthin --output table
  Name          Id                                                        ContentType    Enabled    Expires
  ------------  --------------------------------------------------------  -------------  ---------  ---------
  super-secret  https://kvcorenthin.vault.azure.net/secrets/super-secret                 True
  pesso@m1:~$ 
```

# 

- 🌞 **Depuis la VM, afficher le secret**

- il faut donc faire une requête à la Azure Key Vault depuis la VM Azure

- un ptit script shell ça le fait !

???+ note

```
corenthin@vm-demo:~$ nano get-secret.sh
corenthin@vm-demo:~$ 
corenthin@vm-demo:~$ chmod +x get-secret.sh
./get-secret.sh
adKB@41q@cSx&qcZ
corenthin@vm-demo:~$ 
corenthin@vm-demo:~$ 
corenthin@vm-demo:~$ 
corenthin@vm-demo:~$ 
corenthin@vm-demo:~$ cat get-secret.sh 
#!/bin/bash

ACCESS_TOKEN=$(curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2021-02-01&resource=https://vault.azure.net" \
  | jq -r .access_token)

curl -s -H "Authorization: Bearer $ACCESS_TOKEN" \
  "https://kvcorenthin.vault.azure.net/secrets/super-secret?api-version=7.3" \
  | jq -r .value
corenthin@vm-demo:~$ 
```
