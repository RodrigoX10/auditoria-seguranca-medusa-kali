# Evidências do laboratório

As sete capturas do desafio estão organizadas abaixo na ordem do relatório.

| Nº | Arquivo | Descrição |
|---:|---|---|
| 01 | `01-virtualbox-laboratorio.jpg` | Laboratório VirtualBox com as máquinas Kali e Metasploitable 2, conforme identificação confirmada pelo responsável. |
| 02 | `02-conectividade-ping.jpg` | Teste de conectividade para `192.168.56.102`; 3 respostas e 0% de perda. |
| 03 | `03-enumeracao-nmap.jpg` | Reconhecimento de serviços/versões no alvo com Nmap. |
| 04 | `04-auditoria-ftp.jpg` | Teste de autenticação FTP com Medusa. |
| 05 | `05-dvwa-acesso.jpg` | Acesso à aplicação web DVWA. |
| 06 | `06-auditoria-smb.jpg` | Teste de autenticação SMB com Medusa. |
| 07 | `07-validacao-smbclient.jpg` | Listagem de compartilhamentos SMB com smbclient. |

## Notas de leitura

- As capturas FTP e SMB mostram dados declarados pelo responsável como credenciais fictícias/de teste, limitadas ao laboratório isolado.
- A execução automatizada do Medusa contra DVWA apresentou avisos de parâmetros inválidos. Não interprete as mensagens `SUCCESS` daquela tentativa como prova conclusiva de autenticação.
- A captura Nmap usa a sintaxe corrigida; o aviso de DNS reverso exibido não impediu a identificação do host e dos serviços.
- A saída do smbclient demonstra a listagem apresentada para a conta utilizada, não necessariamente permissões de leitura/gravação em cada compartilhamento.

## Boas práticas

Não publique wordlists, senhas reais ou reutilizadas, cookies, PHPSESSID ou tokens CSRF. Mantenha as capturas originais e não altere saídas para sugerir resultados diferentes dos observados.
