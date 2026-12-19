# Evidências do laboratório

Índice das capturas recebidas para o desafio de auditoria em ambiente de laboratório.

## Lista e situação

| Etapa | Arquivo | Evidência | Situação |
|---:|---|---|---|
| Complementar | `IMG_20261219_014850.jpg` | Primeira captura do terminal Kali | **Publicada no GitHub** |
| 01 | `01-laboratorio-virtualbox.jpg` | Cadastro/configuração das VMs Kali e Metasploitable 2 | Aguardando envio ao GitHub; a captura anterior mostra as máquinas desligadas |
| 02 | `02-conectividade-ping.jpg` | `ping -c 3 192.168.56.102`, com 3 respostas e 0% de perda | **Publicada no GitHub** |
| 03 | `03-enumeracao-nmap.jpg` | Identificação de serviços e portas com Nmap | **Publicada no GitHub** |
| 04 | `04-auditoria-ftp.jpg` | Teste FTP com Medusa | Aguardando envio ao GitHub |
| 05 | `05-dvwa-acesso.jpg` | Acesso à aplicação DVWA | Aguardando envio ao GitHub |
| 06 | `06-auditoria-smb.jpg` | Teste SMB com Medusa | Aguardando envio ao GitHub |
| 07 | `07-validacao-smbclient.jpg` | Listagem dos compartilhamentos com smbclient | Aguardando envio ao GitHub |

## Cuidados antes de publicar

- Oculte senhas em texto aberto, cookies de sessão, PHPSESSID e tokens CSRF.
- Não publique wordlists ou arquivos com listas de credenciais.
- Mantenha comandos e saídas legíveis.
- Não remova avisos nem altere saídas para sugerir resultados que não ocorreram.
- Use capturas reais do laboratório.

## Observações técnicas

- **Ping:** a captura mostra três respostas e nenhuma perda de pacotes.
- **Nmap:** a nova captura usa a sintaxe correta e mostra o host ativo, com FTP, SSH, HTTP e SMB identificados.
- **FTP:** comando registrado: `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`.
- **DVWA:** a tentativa anterior com o módulo `http` e parâmetros `PAGE`, `FORM` e `FAIL` apresentou avisos de parâmetros inválidos. Não trate mensagens `SUCCESS` como confirmação automatizada.
- **SMB:** o comando informado foi `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt`.
- **Validação SMB:** a saída do `smbclient` deve mostrar a listagem real dos compartilhamentos acessíveis à conta testada.

