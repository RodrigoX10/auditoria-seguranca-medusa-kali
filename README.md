# Auditoria de autenticação com Kali Linux, Medusa e Metasploitable 2

> Projeto acadêmico de laboratório: reconhecimento de serviços e avaliação controlada de autenticação em máquinas virtuais próprias, isoladas em rede Host-only.

## Objetivo

Documentar um exercício prático de segurança da informação utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA. O foco é compreender a exposição de serviços, testar credenciais de laboratório e validar os resultados de forma controlada.

**Escopo e autorização:** todos os testes descritos foram realizados no ambiente virtual local do laboratório. Não utilize estes procedimentos contra sistemas de terceiros ou sem autorização expressa.

## Ambiente

| Componente | Configuração |
|---|---|
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta de auditoria | Medusa v2.3 |
| Rede | Host-only (VirtualBox) |
| IP do Kali | 192.168.56.101 |
| IP do Metasploitable 2 | 192.168.56.102 |

## Etapas realizadas

### 1. Verificação de conectividade

Foi verificada a comunicação entre as máquinas virtuais:

```bash
ping -c 3 192.168.56.102
```

O usuário relatou que os três pacotes enviados receberam resposta.

### 2. Reconhecimento de serviços

Foi realizada uma varredura de identificação de versões nos serviços selecionados:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

O resultado relatado indicou as portas consultadas como abertas. A captura de tela correspondente deve ser adicionada em `evidencias/`.

### 3. Auditoria de autenticação FTP

Foi testada a autenticação FTP com o Medusa e listas pequenas criadas para o exercício. O usuário relatou que a ferramenta identificou uma combinação de credenciais para o serviço FTP e que a autenticação foi testada no cliente FTP.

Comando de referência utilizado no laboratório:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

**Resultado:** combinação identificada pelo Medusa, conforme relato do exercício. Anexar a evidência do terminal e, se disponível, a validação manual. Não publicar senhas em texto aberto.

### 4. Teste de autenticação no DVWA

A aplicação DVWA foi acessada no navegador pelo endereço local:

`http://192.168.56.102/dvwa`

Foi observado no DevTools um envio de formulário com os campos de usuário, senha e botão de login. O usuário relatou ter conseguido acessar a aplicação manualmente com uma combinação de credenciais de laboratório.

Durante o teste com o Medusa, o comando apresentado em aula utilizou parâmetros `PAGE`, `FORM` e `FAIL` no módulo `http`. Nesta instalação, o Medusa exibiu avisos de parâmetros inválidos para esses campos e retornou várias linhas `SUCCESS`.

**Ressalva importante:** essas mensagens não comprovam que todas as combinações autenticaram. Como os parâmetros foram rejeitados, o resultado automatizado do teste web deve ser considerado inconclusivo até que a configuração seja corrigida e cada resultado relevante seja validado. O status HTTP 302, isoladamente, também não comprova autenticação bem-sucedida.

### 5. Auditoria de autenticação SMB

Foram criados arquivos de texto com nomes de usuários e senhas de laboratório para o exercício. O usuário relatou que o Medusa identificou uma combinação específica como sucesso no serviço SMB.

O comando anotado durante a aula foi:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt
```

**Nota de reprodutibilidade:** o comando acima é transcrito conforme o relato. Para repetir o teste, confirme no terminal qual módulo SMB foi selecionado e registre a linha completa utilizada (por exemplo, o módulo SMB NTLM disponível na instalação). Não presuma que a saída `SUCCESS` seja suficiente sem validação independente.

Em seguida, foi realizada a tentativa de listar os compartilhamentos SMB com:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

O cliente solicita a senha no terminal. A listagem bem-sucedida confirma que a conta conseguiu autenticar e consultar os compartilhamentos apresentados; não significa, por si só, que todos os compartilhamentos permitem leitura ou gravação.

## Evidências

As capturas devem ser adicionadas à pasta [evidencias](evidencias/). Sugestão de sequência:

1. Configuração das VMs e rede Host-only.
2. Teste de conectividade (ping).
3. Resultado da enumeração Nmap.
4. Resultado do teste FTP no Medusa.
5. Acesso manual ao DVWA (sem exibir senhas).
6. Resultado do teste SMB no Medusa.
7. Listagem de compartilhamentos com smbclient.

Consulte [evidencias/README.md](evidencias/README.md) para orientações de captura e anonimização.

## Estrutura do repositório

```text
.
├── README.md
├── .gitignore
└── evidencias/
    └── README.md
```

## Boas práticas para publicação

- Não enviar arquivos de wordlists que contenham senhas reais ou reutilizáveis.
- Não publicar cookies de sessão, valores de PHPSESSID, tokens CSRF ou credenciais.
- Ocultar dados pessoais e endereços externos que possam identificar terceiros.
- Manter as capturas legíveis, mostrando apenas o necessário para comprovar cada etapa.
- Distinguir resultados relatados, resultados observados e resultados efetivamente validados.

## Status do desafio

- [x] Preparação do ambiente virtual e rede Host-only.
- [x] Verificação de conectividade.
- [x] Reconhecimento inicial de serviços.
- [x] Teste de autenticação FTP (resultado relatado).
- [x] Acesso ao DVWA e inspeção da requisição de login.
- [x] Teste SMB com Medusa (resultado relatado).
- [x] Tentativa de validação SMB com smbclient.
- [ ] Adicionar capturas de tela sanitizadas.
- [ ] Confirmar e documentar a linha completa do módulo SMB utilizado.
- [ ] Revisar a interpretação dos resultados do Medusa no DVWA.

---

**Aviso:** este repositório tem finalidade educacional e documenta testes em ambiente isolado e autorizado.
