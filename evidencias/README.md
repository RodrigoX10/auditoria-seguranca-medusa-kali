# Evidências do laboratório

As capturas são organizadas pela ordem em que as etapas foram realizadas. Os arquivos recebidos diretamente pelo GitHub são mantidos com o nome original até a etapa ser identificada, evitando classificar uma imagem incorretamente.

## Lista e situação

| Arquivo | O que deve mostrar | Situação |
|---|---|---|
| `IMG_20261219_014850.jpg` | Primeira imagem enviada diretamente ao repositório | **Recebida no GitHub**; confirmar qual etapa representa para renomear corretamente |
| `01-laboratorio-virtualbox.jpg` | VirtualBox com Kali e Metasploitable 2 ligados, preferencialmente com a rede Host-only identificável | Captura anterior mostra as duas VMs cadastradas, mas desligadas; substituir se possível |
| `02-conectividade-ping.jpg` | `ping -c 3 192.168.56.102` com 3 respostas e 0% de perda | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `03-enumeracao-nmap.jpg` | Resultado do comando Nmap com as portas selecionadas e identificação de versões | Captura corrigida recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `04-auditoria-ftp.jpg` | Comando real do Medusa no módulo FTP e resultado informado | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `05-dvwa-acesso.jpg` | DVWA aberta após acesso, sem mostrar senha, cookie ou token | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `06-auditoria-smb.jpg` | Comando SMB realmente utilizado e sua saída completa | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |
| `07-validacao-smbclient.jpg` | Comando `smbclient -L //192.168.56.102 -U msfadmin` e resultado efetivamente exibido | Captura recebida na conversa; ainda não consta como arquivo separado no GitHub |

## Cuidados antes de publicar

- Não mostrar senhas em texto aberto.
- Ocultar cookies de sessão, PHPSESSID e tokens CSRF.
- Não anexar os arquivos de wordlist `users.txt`, `pass.txt`, `smb_users.txt` ou `senhas_spray.txt`.
- Manter o terminal legível e incluir o comando completo e a saída relevante.
- Não editar a saída para esconder avisos ou transformar uma tentativa inconclusiva em sucesso.
- As imagens de referência encontradas na internet não substituem capturas do próprio laboratório.

## Observações sobre a fidelidade dos comandos

- FTP: registrar `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`.
- DVWA: o comando usado com o módulo `http` e parâmetros `PAGE`, `FORM` e `FAIL` gerou avisos de parâmetros inválidos nesta instalação. Documentar essa limitação; não tratar as linhas `SUCCESS` como confirmação automatizada.
- SMB: o comando informado foi `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt`. Não acrescentar `-M smbnt`, pois essa opção não constava no comando relatado.
- Validação SMB: anexar a saída real do `smbclient`; a linha de comando isolada não comprova o resultado.
