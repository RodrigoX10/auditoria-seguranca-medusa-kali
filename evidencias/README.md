# Evidências do laboratório

As capturas são organizadas pela ordem das etapas do desafio. Os arquivos enviados diretamente ao GitHub são identificados no índice abaixo.

## Lista e situação

| Arquivo | Evidência | Situação |
|---|---|---|
| `IMG_20261219_014850.jpg` | **1ª imagem do terminal Kali** | **Recebida e identificada** |
| `01-laboratorio-virtualbox.jpg` | VirtualBox com Kali e Metasploitable 2 ligados, preferencialmente com a rede Host-only identificável | Captura anterior mostra as duas VMs cadastradas, mas desligadas; substituir por captura com as VMs ligadas |
| `02-conectividade-ping.jpg` | `ping -c 3 192.168.56.102` com 3 respostas e 0% de perda | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `03-enumeracao-nmap.jpg` | Resultado corrigido do Nmap, mostrando serviços e portas identificados | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `04-auditoria-ftp.jpg` | Comando Medusa no módulo FTP e resultado | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `05-dvwa-acesso.jpg` | DVWA aberta após acesso | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `06-auditoria-smb.jpg` | Execução do Medusa no serviço SMB e resultado | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `07-validacao-smbclient.jpg` | Comando `smbclient -L //192.168.56.102 -U msfadmin` e listagem de compartilhamentos | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |

## Cuidados antes de publicar

- Ocultar senhas em texto aberto, cookies de sessão, PHPSESSID e tokens CSRF.
- Não anexar wordlists como `users.txt`, `pass.txt`, `smb_users.txt` ou `senhas_spray.txt`.
- Manter comandos e saídas legíveis.
- Não remover avisos ou alterar saídas para sugerir um resultado que não ocorreu.
- Usar apenas capturas reais do laboratório.

## Observações sobre os comandos

- FTP: `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`.
- DVWA: a tentativa com o módulo `http` e parâmetros `PAGE`, `FORM` e `FAIL` gerou avisos de parâmetros inválidos. Documentar a limitação; não tratar mensagens `SUCCESS` como confirmação automatizada.
- SMB: o comando informado foi `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt`. Não acrescentar opções que não foram usadas.
- Validação SMB: a listagem real do `smbclient` comprova os compartilhamentos visíveis com a conta testada.
