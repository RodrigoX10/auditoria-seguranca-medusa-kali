# Auditoria de autenticação com Kali Linux, Medusa e Metasploitable 2

> Projeto acadêmico de laboratório, realizado em máquinas virtuais próprias e em rede Host-only.

## Objetivo e escopo

Documentar o reconhecimento de serviços e os testes controlados de autenticação no Metasploitable 2 e no DVWA. O conteúdo destina-se exclusivamente ao laboratório local autorizado.

## Ambiente

| Componente | Configuração |
|---|---|
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta | Medusa v2.3 |
| Virtualização/rede | VirtualBox / Host-only |
| IP do Kali | 192.168.56.101 |
| IP do Metasploitable 2 | 192.168.56.102 |

## Procedimento e resultados

### 1. Preparação do laboratório

As máquinas virtuais Kali e Metasploitable 2 foram criadas no VirtualBox e configuradas para comunicação pela rede Host-only.

**Evidência atual:** a captura recebida mostra as duas VMs cadastradas, mas ambas aparecem desligadas. Ela comprova a configuração/cadastro das máquinas, não que estavam em execução durante os testes. Para uma evidência mais forte, substituir por uma captura com ambas ligadas.

### 2. Verificação de conectividade

Comando utilizado:

```bash
ping -c 3 192.168.56.102
```

**Resultado observado na captura:** 3 pacotes transmitidos, 3 recebidos e 0% de perda. A comunicação entre as máquinas foi confirmada.

### 3. Reconhecimento de serviços com Nmap

Comando que se pretendia executar:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

**Ressalva da captura atual:** a saída contém a mensagem `Failed to resolve "21,22,80,445,139"`. Portanto, apesar de listar serviços abertos, essa captura não comprova de forma confiável que a varredura ficou limitada às cinco portas indicadas. Reexecutar o comando, conferir que o hífen de `-p` é o caractere ASCII normal e salvar uma nova captura sem esse erro.

### 4. Auditoria FTP com Medusa

Foram criadas localmente as listas `users.txt` e `pass.txt`. Os arquivos de wordlist ficam fora do repositório, conforme o `.gitignore`, para não publicar listas de senhas.

Comando informado como utilizado:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

**Resultado relatado:** o Medusa indicou uma combinação válida para a conta `msfadmin`. Não registrar a senha em texto aberto no README. Anexar a captura do terminal e, caso tenha sido feita, a validação manual no cliente FTP.

### 5. Teste da aplicação DVWA

Endereço utilizado:

```text
http://192.168.56.102/dvwa
```

Comando apresentado/utilizado no exercício:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
-m PAGE:"/dvwa/login.php" \
-m FORM:"username=^USER^&password=^PASS^&Login=Login" \
-m "FAIL=Login failed" -t 6
```

**Resultado e limitação:** foi relatado acesso manual à aplicação com credenciais de teste do laboratório. Entretanto, na instalação do Medusa v2.3 utilizada, os parâmetros `PAGE`, `FORM` e `FAIL` foram rejeitados pelo módulo `http` e apareceram mensagens `SUCCESS` que não podem ser consideradas prova de autenticação. O status HTTP 302 observado no navegador, isoladamente, também não comprova sucesso. Assim, o acesso manual e o resultado automatizado devem ser descritos separadamente; o teste automatizado permanece inconclusivo até ser repetido com a sintaxe compatível com o módulo disponível.

### 6. Auditoria SMB com Medusa

Foram criadas localmente as listas `smb_users.txt` e `senhas_spray.txt`. Os arquivos não devem ser publicados.

**Comando informado como realmente utilizado:**

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt
```

**Correção importante:** o comando acima não contém a opção `-M smbnt`. Portanto, este relatório não atribui o módulo `smbnt` ao teste. O usuário relatou que a execução apresentou uma combinação como `SUCCESS`, mas a linha de comando transcrita não identifica explicitamente o módulo. A captura do terminal é necessária para registrar exatamente a saída e o contexto da execução. Não substituir o comando real por outro no relatório.

### 7. Tentativa de validação SMB

Comando informado:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

O objetivo foi consultar a lista de compartilhamentos SMB usando a conta indicada. A saída dessa execução precisa estar anexada para confirmar o resultado. Mesmo quando a listagem funciona, isso demonstra a consulta aos compartilhamentos; não comprova, por si só, permissão de leitura ou gravação em todos eles.

## Recomendações de mitigação

- Substituir senhas fracas ou padrão por senhas longas, únicas e não reutilizadas.
- Aplicar limitação de tentativas, atrasos progressivos e bloqueio temporário contra tentativas repetidas de autenticação.
- Habilitar MFA onde disponível e monitorar falhas de login.
- Evitar FTP sem proteção; preferir SFTP ou FTPS.
- Restringir o acesso às portas SMB (139/445), desabilitar SMBv1 e permitir compartilhamentos apenas a usuários/grupos necessários.
- Desativar serviços legados ou desnecessários e manter os sistemas atualizados.

## Situação das evidências

| Nº | Evidência | Situação nesta revisão |
|---:|---|---|
| 01 | VirtualBox / VMs | Recebida nesta conversa; ambas as VMs aparecem desligadas. Refazer com as VMs ligadas, se possível. |
| 02 | Conectividade / ping | Recebida e legível; comprova 0% de perda. |
| 03 | Nmap | Recebida, mas contém erro de resolução da lista de portas; refazer. |
| 04 | Medusa / FTP | Citada na organização anterior, mas o arquivo de imagem não consta no conteúdo atual do repositório; anexar. |
| 05 | Acesso / DVWA | Citada na organização anterior, mas o arquivo de imagem não consta no conteúdo atual do repositório; anexar. |
| 06 | Medusa / SMB | Citada na organização anterior, mas o arquivo de imagem não consta no conteúdo atual do repositório; anexar e preservar o comando sem `-M smbnt`. |
| 07 | smbclient | Citada na organização anterior, mas o arquivo de imagem não consta no conteúdo atual do repositório; anexar a saída real. |

## Estrutura atual do repositório

```text
.
├── .gitignore
├── README.md
└── evidencias/
    └── README.md
```

As capturas devem ficar na pasta `evidencias/`, usando os nomes listados em [evidencias/README.md](evidencias/README.md). Não enviar wordlists, senhas reais, cookies, PHPSESSID, tokens CSRF ou outros dados sensíveis.

## Checklist para concluir a entrega

- [x] Ambiente virtual e rede Host-only preparados.
- [x] Conectividade entre Kali e Metasploitable confirmada.
- [x] Testes FTP, DVWA, SMB e tentativa de validação SMB descritos conforme o relato.
- [x] Recomendações de mitigação incluídas.
- [ ] Substituir a captura 01 por uma imagem com as VMs ligadas.
- [ ] Refazer a captura 03 do Nmap sem erro na lista de portas.
- [ ] Adicionar ao repositório as imagens 04, 05, 06 e 07.
- [ ] Repetir/validar o teste automatizado do DVWA com parâmetros aceitos pelo módulo instalado.
- [ ] Anexar a saída real do `smbclient` e confirmar o resultado da listagem.

**Status:** a documentação está organizada, mas a entrega ainda não está completa enquanto as evidências pendentes e os dois pontos de validação (DVWA automatizado e saída do smbclient) não forem resolvidos.
