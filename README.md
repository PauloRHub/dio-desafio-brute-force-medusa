# Objetivo: 
Simulação de força bruta em ambiente controlado com Kali e Metasploitable 2
## Ambientes: 
VirtualBox (rede Host-Only), Kali Linux, Metasploitable 2 e Medusa.
## Cenários Testados:
- FTP: ![Resultado do Medusa no FTP](<Images/Ataque de força bruta tipo FTP com medusa.png>)
- Web: ![Resultado do Medusa no WEB](<Images/Images/Resultado no DVWA.png>)
- SMB: ![Resultado do Medusa no SMB](<Images/Comando de ataque password spraying em SMB com medusa.png>)
## Wordlist:
- Lista: ![Nomes de usuários](wordlists/users.txt)
- Lista: ![Nomes de Senha](wordlists/pass.txt)
- Lista: ![Nomes de usuários SMB](wordlists/smb_users.txt)
- Lista: ![Nomes de Senha-Spray]
## Comandos utilizados:
### Durante o cenário FTP:
- ```ping```, ```nmap -sV -p```, ```ftp```, ```echo -e "user/nmsfadmin/nadin/nroot,postgres,test">users.txt```,
- ```echo -e "123456,admin,teste,password,qwerty,msfadmin">pass.txt```, ```medusa -h -U users.txt -P pass.txt -M ftp -t 5```
### Durante o Cenário Web:
- ```medusa```, ```-h```, ```-U```, ```-P```, ```-M```, ```-m FORM```, ```-m FORM-DATA```, ```-m DENY-SIGNAL```, ```-t```
### Durante o cenário SMB:
- ```enum4linux -a```, ```tee```, ```echo -e```, ```medusa -h -U -P -M -t -T```, ```smbclient -L // -U```
## Proteção:
