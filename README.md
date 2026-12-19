# Auditoria de autenticação com Kali Linux, Medusa e Metasploitable 2

> Projeto acadêmico de laboratório: reconhecimento de serviços e avaliação controlada de autenticação em máquinas virtuais próprias, isoladas em rede Host-only.

## Objetivo e escopo

Documentar um exercício prático com Kali Linux, Metasploitable 2, DVWA e Medusa. Todos os testes descritos destinam-se ao ambiente virtual local e autorizado; não utilize os procedimentos contra sistemas de terceiros.

## Ambiente

| Componente | Configuração |
|---|---|
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta | Medusa v2.3 |
| Rede | Host-only (VirtualBox) |
| IP do Kali | 192.168.56.101 |
| IP do alvo | 192.168.56.102 |

## Etapas e resultados

### 1. Conectividade

Comando registrado: `ping -c 3 192.168.56.102`. O resultado relatado foi de três pacotes recebidos, sem perda. A captura ainda precisa ser adicionada.

### 2. Reconhecimento de serviços

Comando de referência: `nmap -sV -p 21,22,80,445,139 192.168.56.102`. A captura Nmap ainda precisa ser adicionada. Confira que a execução não contenha avisos de resolução de host nem erros de sintaxe.

### 3. Auditoria FTP

Comando registrado: `medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6`. A captura foi recebida e organizada como `04-auditoria-ftp.jpg`, mas ainda não foi anexada ao GitHub. Os valores exibidos foram declarados pelo responsável como credenciais fictícias de teste, restritas ao laboratório.

### 4. DVWA

A aplicação foi acessada em `http://192.168.56.102/dvwa`. A captura `05-dvwa-acesso.jpg` mostra a página inicial autenticada como Admin; o arquivo foi recebido e organizado localmente, mas ainda não foi anexado ao GitHub.

**Ressalva do teste automatizado:** o Medusa exibiu avisos de parâmetros inválidos para os campos usados no módulo HTTP e retornou linhas `SUCCESS`. Esse resultado automatizado é inconclusivo até corrigir os parâmetros e validar a autenticação de forma independente. Um HTTP 302 isolado não comprova login bem-sucedido.

### 5. Auditoria SMB

A captura `06-auditoria-smb.jpg` registra o Medusa com módulo `smbnt` e retorno `ACCOUNT FOUND`. O arquivo foi recebido e organizado localmente, mas ainda não foi anexado ao GitHub. Os valores mostrados foram declarados como credenciais fictícias de teste.

### 6. Validação SMB

Comando registrado: `smbclient -L //192.168.56.102 -U msfadmin`. A captura `07-validacao-smbclient.jpg` mostra a listagem de compartilhamentos. O arquivo foi recebido e organizado localmente, mas ainda não foi anexado ao GitHub. A listagem confirma consulta aos compartilhamentos, não permissões de leitura ou gravação em todos eles.

## Evidências

Consulte [evidencias/README.md](evidencias/README.md) para a lista de arquivos recebidos e das capturas ainda pendentes.

| Nº | Evidência | Situação |
|---:|---|---|
| 01 | VirtualBox / VMs | Captura não disponível nesta sessão |
| 02 | Ping | Captura não disponível nesta sessão |
| 03 | Nmap | Captura não disponível nesta sessão |
| 04 | FTP / Medusa | Recebida; upload binário pendente |
| 05 | DVWA | Recebida; upload binário pendente |
| 06 | SMB / Medusa | Recebida; upload binário pendente |
| 07 | smbclient | Recebida; upload binário pendente |

## Boas práticas

- Não enviar wordlists com senhas reais ou reutilizáveis.
- Não publicar cookies, PHPSESSID, tokens CSRF ou credenciais reais.
- Não reutilizar credenciais de laboratório em outros ambientes.
- Distinguir resultados relatados, observados e efetivamente validados.

## Status

- [x] Etapas FTP, DVWA, SMB e smbclient documentadas.
- [x] Quatro capturas correspondentes recebidas e organizadas localmente.
- [ ] Anexar os quatro arquivos de imagem ao GitHub.
- [ ] Reenviar as capturas 01 (VirtualBox), 02 (ping) e 03 (Nmap).
- [ ] Revisar o teste automatizado do DVWA após corrigir os parâmetros inválidos.

---
Projeto educacional em ambiente isolado e autorizado.
