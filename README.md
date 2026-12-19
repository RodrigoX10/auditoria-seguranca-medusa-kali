# Auditoria de segurança em laboratório — Kali Linux e Metasploitable 2

Projeto acadêmico de reconhecimento de serviços e avaliação controlada de autenticação em máquinas virtuais próprias.

## Escopo e ambiente

Os testes documentados foram realizados em laboratório local autorizado, com Kali Linux, Metasploitable 2, DVWA, Medusa e smbclient. Não execute os procedimentos contra sistemas de terceiros sem autorização expressa.

| Componente | Configuração |
|---|---|
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramentas | Nmap, Medusa v2.3 e smbclient |
| Virtualização / rede | VirtualBox / Host-only |
| IP do alvo | 192.168.56.102 |

## Etapas documentadas

### 1. Preparação do laboratório no VirtualBox

A primeira captura registra o ambiente VirtualBox com as máquinas virtuais Kali e Metasploitable 2, conforme identificação confirmada pelo responsável pelo laboratório.

### 2. Teste de conectividade

Comando utilizado:

```bash
ping -c 3 192.168.56.102
```

A captura mostra três pacotes enviados, três recebidos e 0% de perda.

### 3. Reconhecimento de serviços com Nmap

Comando utilizado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

A captura corrigida mostra o host ativo e identifica serviços FTP, SSH, HTTP e SMB nas portas exibidas. O aviso de DNS reverso não impediu a identificação do host ou dos serviços mostrados.

### 4. Auditoria FTP com Medusa

Comando registrado no laboratório:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

A evidência mostra a execução do teste de autenticação FTP e o resultado reportado pela ferramenta. As credenciais visíveis foram declaradas pelo responsável como dados fictícios de laboratório; não reutilize esses valores.

### 5. Acesso à aplicação DVWA

A captura registra a aplicação DVWA aberta no endereço local:

`http://192.168.56.102/dvwa`

**Limitação:** a tentativa automatizada com o módulo HTTP do Medusa apresentou avisos de parâmetros inválidos. Portanto, as mensagens `SUCCESS` dessa execução não devem ser tratadas como comprovação de autenticação automatizada. O acesso visual/manual à aplicação deve ser distinguido do resultado inconclusivo do teste automatizado.

### 6. Auditoria SMB com Medusa

A captura registra a execução do teste SMB e o retorno exibido pelo Medusa. O comando registrado na captura inclui o módulo SMBNT e opções de execução. As credenciais visíveis foram declaradas como dados fictícios de laboratório. Não publique wordlists nem reutilize essas credenciais.

### 7. Consulta de compartilhamentos SMB

Comando utilizado:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A captura mostra a listagem dos compartilhamentos SMB apresentada pelo servidor. A listagem não comprova, por si só, permissões de leitura ou gravação em todos os compartilhamentos.

## Evidências publicadas

As sete capturas estão organizadas em [evidencias/](evidencias/). O índice e as notas de interpretação estão em [evidencias/README.md](evidencias/README.md).

| Nº | Evidência | Arquivo |
|---:|---|---|
| 01 | Laboratório VirtualBox | `01-virtualbox-laboratorio.jpg` |
| 02 | Conectividade Ping | `02-conectividade-ping.jpg` |
| 03 | Reconhecimento Nmap | `03-enumeracao-nmap.jpg` |
| 04 | Auditoria FTP | `04-auditoria-ftp.jpg` |
| 05 | Acesso DVWA | `05-dvwa-acesso.jpg` |
| 06 | Auditoria SMB / Medusa | `06-auditoria-smb.jpg` |
| 07 | Validação SMB / smbclient | `07-validacao-smbclient.jpg` |

## Recomendações de mitigação

- Substituir senhas fracas ou padrão por senhas longas, únicas e não reutilizadas.
- Aplicar limitação de tentativas de autenticação e monitorar falhas repetidas.
- Habilitar MFA sempre que disponível.
- Evitar FTP sem criptografia; preferir SFTP ou FTPS.
- Restringir o acesso às portas SMB (139/445), desabilitar SMBv1 e conceder somente as permissões necessárias.
- Desativar serviços legados ou desnecessários e manter os sistemas atualizados.

## Cuidados com a publicação

- Não publicar arquivos de wordlists.
- Não incluir senhas reais, cookies, PHPSESSID ou tokens CSRF.
- Os valores mostrados nas capturas FTP/SMB foram declarados pelo responsável como dados de teste, limitados ao laboratório.
- Diferenciar resultados observados, relatados e validados. A execução automatizada do DVWA permanece inconclusiva devido aos avisos de parâmetros inválidos.

## Revisão antes do envio

- [x] Sete imagens anexadas ao repositório.
- [x] Nomes padronizados e evidências organizadas na sequência do desafio.
- [x] Conectividade e reconhecimento de serviços documentados.
- [x] Ressalva do teste automatizado DVWA documentada.
- [ ] Confirmar se o enunciado da instituição exige evidências ou formato adicional.

**Status:** pacote documental e sete capturas publicados. A validação automatizada da DVWA permanece inconclusiva; não a apresente como teste concluído com sucesso.
