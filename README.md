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
- Lista: ![Nomes de Senha-Spray](wordlists/pass_spray.txt)
## Comandos utilizados:
### Durante o cenário FTP:
- ```ping```, ```nmap -sV -p```, ```ftp```, ```echo -e "user/nmsfadmin/nadin/nroot,postgres,test">users.txt```,
- ```echo -e "123456,admin,teste,password,qwerty,msfadmin">pass.txt```, ```medusa -h -U users.txt -P pass.txt -M ftp -t 5```
### Durante o Cenário Web:
- ```medusa```, ```-h```, ```-U```, ```-P```, ```-M```, ```-m FORM```, ```-m FORM-DATA```, ```-m DENY-SIGNAL```, ```-t```
### Durante o cenário SMB:
- ```enum4linux -a```, ```tee```, ```echo -e```, ```medusa -h -U -P -M -t -T```, ```smbclient -L // -U```
## Proteção:
- Contra FTP: Reforçar autentificação por meio de multifator, trocar as senhas fracas pelas as fortes, restrigir as tentativas de login com bloqueio de IP temporário apos falhas consecutivas, troque o FTP clássico por SFTP ou FTPS para criptografar autenticação e transferência de arquivos.
- Contra WEB: CAPTCHA exija um desafio visual ou comportamental apenas depois de 2 ou 3 tentativas incorretas, barrando bots. Tokens Anti-CSRF, scripts simples que disparam requisições POST diretas sem ler e renovar o token falham imediatamente. Autentificação multifator não deixando acessar sem o segundo fator. Bloqueio de conta àpos varias tentativas.
- Contra SMB: Uso de senhas fortes em vez de senhas comuns e auditorias que busquem maneiras de precaver através de ferramentas de ataque como o medusa, bloqueio por IP de origem como o password spraying parte geralmente do mesmo IP falhando em vários usuários diferentes em sequência. Monitoramento inteligente por algoritimo de comportamento, meio da segmentação da rede para os serviços internos não devem ser exposto, restrinja quais contas podem autenticar via SMB  para contas de serviço ou administrativas que não precisam acessar compartilhamentos.
