# Evidências do laboratório

Índice das capturas do desafio de auditoria em ambiente de laboratório.

## Lista de evidências

| Arquivo | Descrição |
|---|---|
| `IMG_20261219_014850.jpg` | 1ª captura do terminal Kali. |
| `01-laboratorio-virtualbox.jpg` | Laboratório no VirtualBox: Kali e Metasploitable 2. |
| `02-conectividade-ping.jpg` | Teste de conectividade com 0% de perda. |
| `03-enumeracao-nmap.jpg` | Identificação de portas e serviços com Nmap. |
| `04-auditoria-ftp.jpg` | Teste de autenticação FTP com Medusa. |
| `05-dvwa-acesso.jpg` | Acesso à aplicação DVWA. |
| `06-auditoria-smb.jpg` | Teste de autenticação SMB com Medusa. |
| `07-validacao-smbclient.jpg` | Listagem dos compartilhamentos com smbclient. |

## Situação dos arquivos

- **Recebido no GitHub:** `IMG_20261219_014850.jpg` (1ª captura do terminal Kali).
- **Capturas ainda aguardadas no GitHub:** as sete evidências listadas acima, exceto a primeira.
- A captura antiga do VirtualBox mostrava as máquinas cadastradas, mas desligadas. Para comprovar o laboratório em execução, prefira uma imagem com Kali e Metasploitable 2 ligadas.

## Cuidados antes de publicar

- Oculte senhas em texto aberto, cookies de sessão, PHPSESSID e tokens CSRF.
- Não publique wordlists ou arquivos com listas de credenciais.
- Mantenha comandos e saídas legíveis.
- Não remova avisos nem altere saídas para sugerir resultados que não ocorreram.
- Use capturas reais do laboratório.

## Observações técnicas

- **FTP:** comando registrado: `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`.
- **DVWA:** a tentativa com o módulo `http` e os parâmetros `PAGE`, `FORM` e `FAIL` apresentou avisos de parâmetros inválidos. Não trate mensagens `SUCCESS` como confirmação automatizada.
- **SMB:** o comando informado foi `medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt`.
- **Validação SMB:** a saída do `smbclient` deve mostrar a listagem real dos compartilhamentos acessíveis à conta de teste.
