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

### 1. Terminal Kali
Registro inicial do terminal Kali utilizado no laboratório.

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

A captura atual mostra o host ativo e identifica serviços FTP, SSH, HTTP e SMB nas portas exibidas.

### 4. Auditoria FTP com Medusa
Comando registrado no laboratório:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

A evidência mostra a execução do teste de autenticação FTP e o resultado reportado pela ferramenta. As credenciais visíveis foram declaradas pelo responsável como dados fictícios de laboratório; não reutilize esses valores.

### 5. Acesso à aplicação DVWA
A captura registra a aplicação DVWA aberta no endereço local:

`http://192.168.56.102/dvwa`

**Limitação a registrar:** a tentativa automatizada com o módulo HTTP do Medusa apresentou avisos de parâmetros inválidos. Portanto, as mensagens `SUCCESS` dessa execução não devem ser tratadas como comprovação de autenticação automatizada. O acesso visual/manual à aplicação deve ser distinguido do resultado inconclusivo do teste automatizado.

### 6. Auditoria SMB com Medusa
A captura registra a execução do teste SMB e o retorno exibido pelo Medusa. O comando relatado durante o exercício foi:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2
```

As credenciais visíveis foram declaradas como dados fictícios de laboratório. Não publique wordlists nem reutilize essas credenciais.

### 7. Consulta de compartilhamentos SMB
Comando utilizado:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

A captura mostra a listagem dos compartilhamentos SMB apresentada pelo servidor. A listagem não comprova, por si só, permissões de leitura ou gravação em todos os compartilhamentos.

## Evidências

As sete capturas estão organizadas e numeradas em [evidencias/](evidencias/). O índice de arquivos e notas de interpretação está em [evidencias/README.md](evidencias/README.md).

| Nº | Evidência | Situação |
|---:|---|---|
| 01 | Terminal Kali | Publicada |
| 02 | Conectividade Ping | Publicada |
| 03 | Reconhecimento Nmap | Publicada |
| 04 | Auditoria FTP | Publicada |
| 05 | Acesso DVWA | Publicada |
| 06 | Auditoria SMB / Medusa | Publicada |
| 07 | Validação SMB / smbclient | Publicada |

## Recomendações de mitigação

- Substituir senhas fracas ou padrão por senhas longas, únicas e não reutilizadas.
- Aplicar limitação de tentativas de autenticação e monitorar falhas repetidas.
- Habilitar MFA sempre que disponível.
- Evitar FTP sem criptografia; preferir SFTP ou FTPS.
- Restringir o acesso às portas SMB (139/445), desabilitar SMBv1 e conceder somente as permissões necessárias.
- Desativar serviços legados ou desnecessários e manter os sistemas atualizados.

## Cuidados com a publicação

- Não publicar arquivos de wordlists.
- Não incluir senhas reais, cookies de sessão, PHPSESSID ou tokens CSRF.
- Os valores mostrados nas capturas FTP/SMB foram declarados pelo responsável como dados de teste, limitados ao laboratório.
- Diferenciar resultados observados, relatados e validados. A execução automatizada do DVWA permanece inconclusiva devido aos avisos de parâmetros inválidos.

## Checklist de entrega

- [x] Organizar e numerar as sete evidências.
- [x] Documentar conectividade, Nmap, FTP, DVWA, SMB e smbclient.
- [x] Registrar ressalvas de interpretação e recomendações de mitigação.
- [ ] Conferir se a instituição exige também uma captura do VirtualBox com as duas VMs ligadas ou outras evidências específicas do enunciado.

**Resultado:** documentação e conjunto de sete capturas organizados para revisão e envio. Verifique o enunciado original da atividade para confirmar se há exigências adicionais.
