Welcome to the CODEMATC84 wiki!

Documentação realizada em um Debian 11, com objetivo de auxilia na instalação e configuração do git via pacote.

```
lsb_release -a

Distributor ID:	Debian
Description:	Debian GNU/Linux 11 (bullseye)
Release:	11
Codename:	bullseye


lsb_release - imprime informações sobre a distribuição

-a, --all 
       Mostra todas as informações.
```
---

#Instalação e configuração
---
Com privilégio de root execute as atualizações do sistema e a instalação do git:

1. ```apt update; apt upgrade; apt install git```
1. Verifique a versão do git instalado:
   1. ```git --version```
1. Crie um diretório no local de sua preferência para iniciar o git
   1. ```mkdir /home/user/Documentos/MATC84```
1. Navegue até o diretóro
   1. ```cd /home/user/Documentos/MATC84```
1. inicie o git:
   1. ```git init```
1. Faça as configurações do usuário:
   1. ```git config --global user.name "seuUser"```
   1. Configure seu e-mail (Cadastrato no servidor GIT)
   1. ```git config --global user.email "seuEmail@ufba.br"```
   1. Confirme a configuração executando:
      1. ```cat ~/.gitconfig```
      1. ```git config --list```
---

