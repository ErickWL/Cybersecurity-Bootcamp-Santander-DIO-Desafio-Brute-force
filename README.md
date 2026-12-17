# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o **Bootcamp Santander - Cibersegurança do Zero à Prática (DIO)**. O objetivo é simular ataques de força bruta e *password spraying* em ambiente controlado (FTP, Web/DVWA e SMB), documentando o reconhecimento, a validação de acessos e as medidas de mitigação recomendadas.

> **Aviso legal:** Todos os testes foram executados exclusivamente em ambiente de laboratório isolado (rede *Host-Only*), sem exposição à internet e sem alvos reais.

## Ambiente de Laboratório

* **Atacante:** Kali Linux (VirtualBox)
* **Alvo:** Metasploitable 2 (`192.168.56.102`)
* **Rede:** VirtualBox Host-Only Adapter
* **Ferramentas utilizadas:** `medusa`, `enum4linux`, `smbclient`, `ftp`

## Estrutura do Repositório

* `/wordlists`: listas de usuários e senhas criadas para os testes (`pass.txt`, `user.txt`, `smb_user.txt`, `senhas_spray.txt`).
* `/outputs`: saída completa da enumeração de rede (`enum4_output.txt`).
* `/images`: captura de tela validando os acessos nos três cenários.

## Cenários Executados

### 1. Força Bruta em FTP (`vsFTPd 2.3.4`)
* **Objetivo:** Identificar credenciais válidas no serviço FTP do Metasploitable 2.
* **Execução:** Utilizado o Medusa com as wordlists `wordlists/user.txt` e `wordlists/pass.txt` contra `192.168.56.102`:
  ```bash
  medusa -h 192.168.56.102 -U wordlists/user.txt -P wordlists/pass.txt -M ftp
  ```
* **Validação de acesso:** Conexão direta via `ftp 192.168.56.102` com usuário `msfadmin` confirmada (`230 Login successful.`).

### 2. Automação em Formulário Web (DVWA)
* **Objetivo:** Testar tentativas automatizadas de login na aplicação **Damn Vulnerable Web App (DVWA)**.
* **URL alvo:** `http://192.168.56.102/dvwa/index.php`
* **Validação de acesso:** Autenticação realizada com sucesso no painel principal da aplicação.

### 3. Enumeração e Password Spraying em SMB (`Samba 3.0.20-Debian`)
* **Objetivo:** Coletar usuários e compartilhamentos via enumeração SMB e validar credenciais com `wordlists/smb_user.txt` e `wordlists/senhas_spray.txt`.
* **Reconhecimento (`enum4linux`):**
  ```bash
  enum4linux -a 192.168.56.102 > outputs/enum4_output.txt
  ```
* **Principais achados da enumeração** *(detalhes completos em `outputs/enum4_output.txt`)*:
  * Servidor aceita **sessão nula** (sem usuário e sem senha).
  * Workgroup/Host: `WORKGROUP` / `METASPLOITABLE` (`Samba 3.0.20-Debian`).
  * Usuários identificados: `msfadmin`, `user`, `service`, `root`, `postgres`, `mysql`, entre outros.
  * Compartilhamentos listados: `print$`, `tmp` (acesso `Mapping: OK / Listing: OK`), `opt`, `IPC$` e `ADMIN$`.
  * Política de senhas fraca: complexidade desabilitada (`Password Complexity: Disabled`), tamanho mínimo `0`/`5` e **sem bloqueio de conta** (`Account Lockout Threshold: None`).
* **Validação de acesso:**
  ```bash
  smbclient -L //192.168.56.102 -U msfadmin
  ```
  Listagem autenticada concluída com sucesso, exibindo também o compartilhamento `msfadmin`.

## Evidências dos Testes

Captura reunindo a validação dos três cenários no Metasploitable 2 (`192.168.56.102`):

![Evidências de SMB, DVWA e FTP](images/evidencias-gerais.jpg)

* **Esquerda:** enumeração autenticada de compartilhamentos SMB via `smbclient`.
* **Superior direito:** sessão autenticada no painel do DVWA.
* **Inferior direito:** login validado no serviço FTP (`vsFTPd 2.3.4`).

## Medidas de Mitigação Recomendadas

* **Política de senhas fortes:** eliminar credenciais padrão (`msfadmin`, `123456`, `password`) e exigir tamanho mínimo e complexidade.
* **Bloqueio de conta e Rate Limiting:** configurar limite de tentativas consecutivas e bloqueio temporário (por exemplo, com **Fail2ban** em FTP/SMB/SSH e controle de requisições em aplicações web).
* **Autenticação Multifator (MFA):** adicionar segundo fator em painéis web e acessos administrativos.
* **Desabilitar sessões anônimas/nulas:** restringir acesso ao SMB apenas a usuários autenticados e aplicar o princípio do menor privilégio nos compartilhamentos.
* **Atualização e substituição de serviços inseguros:** atualizar versões antigas (como Samba 3.0.20 e vsFTPd 2.3.4) e substituir FTP em texto claro por **SFTP** ou **FTPS**.
