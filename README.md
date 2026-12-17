# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido durante o **Bootcamp Santander – Cibersegurança do Zero à Prática (DIO)**.

O objetivo deste laboratório foi estudar e simular ataques de força bruta (*Brute Force*) e *Password Spraying*, utilizando diferentes serviços de rede em um ambiente controlado. Também foram realizadas atividades de reconhecimento, enumeração de usuários, validação de credenciais e análise de vulnerabilidades.

> [!IMPORTANT]
> Todos os testes foram realizados exclusivamente em ambiente de laboratório isolado (rede Host-Only), utilizando máquinas virtuais. Nenhum sistema de terceiros foi utilizado como alvo.

---

## 1. Ambiente de laboratório

| Componente | Descrição |
|---|---|
| Sistema atacante | Kali Linux |
| Virtualização | Oracle VirtualBox |
| Sistema alvo | Metasploitable 2 |
| IP do alvo | `192.168.56.102` |
| Configuração de rede | Host-Only Adapter |
| Ferramentas | Medusa, enum4linux, smbclient e FTP |

### Estrutura do repositório

```text
Cybersecurity-Bootcamp-Santander-DIO-Desafio-Brute-force/
│
├── images/
│   └── evidencias-gerais.png
│
├── outputs/
│   └── enum4_outpost.txt
│
├── wordlists/
│   ├── pass.txt
│   ├── user.txt
│   ├── smb_user.txt
│   └── senhas_spray.txt
│
└── README.md
```

---

## 2. Conceitos abordados

**Brute Force (Força Bruta)**

Técnica que consiste em testar diversas combinações de senhas contra uma conta ou serviço até encontrar uma credencial válida.

**Password Spraying**

Técnica que consiste em testar uma ou poucas senhas contra diversas contas diferentes, evitando concentrar muitas tentativas em um único usuário.

**Enumeração**

Processo de coleta de informações sobre um sistema, como usuários, grupos, serviços, compartilhamentos e configurações. Essas informações podem ajudar a identificar possíveis pontos de entrada.

---

## 3. Cenários executados

### 3.1. Força Bruta em FTP

**Objetivo:** Identificar credenciais válidas no serviço FTP do Metasploitable 2.

**Serviço:** vsFTPd 2.3.4.

**Ferramenta:** Medusa.

Comando utilizado:

```bash
medusa -h 192.168.56.102 -U wordlists/user.txt -P wordlists/pass.txt -M ftp
```

Parâmetros:
- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo a lista de usuários.
- `-P`: arquivo contendo a lista de senhas.
- `-M`: módulo do serviço que será testado (FTP).

**Validação de acesso:**

Após identificar uma credencial válida, foi realizada uma conexão direta ao serviço:

```bash
ftp 192.168.56.102
```

A autenticação com o usuário `msfadmin` foi confirmada pela resposta:

```text
230 Login successful.
```

**Resultado:** Autenticação bem-sucedida no serviço FTP.

---

### 3.2. Testes de autenticação em aplicação Web (DVWA)

**Objetivo:** Avaliar a possibilidade de automatizar tentativas de autenticação em uma aplicação web vulnerável.

**Aplicação:** Damn Vulnerable Web Application (DVWA).

**Endereço:**

```text
http://192.168.56.102/dvwa/index.php
```

Foi realizado o teste de autenticação na interface web, utilizando o ambiente DVWA.

**Resultado:** A autenticação foi validada com sucesso no painel principal da aplicação.

---

### 3.3. Enumeração e Password Spraying em SMB

**Objetivo:** Identificar usuários, compartilhamentos e configurações do serviço SMB, além de avaliar a autenticação utilizando listas de usuários e senhas.

**Serviço:** Samba 3.0.20-Debian.

**Ferramentas:** enum4linux, smbclient e Medusa.

#### Etapa 1 – Enumeração com enum4linux

Comando utilizado:

```bash
enum4linux -a 192.168.56.102 > outputs/enum4_outpost.txt
```

Parâmetros:
- `-a`: executa uma enumeração abrangente das informações disponíveis.
- `192.168.56.102`: endereço IP do alvo.
- `>`: redireciona a saída do terminal para um arquivo de texto.

O resultado completo está disponível em `outputs/enum4_outpost.txt`.

#### Etapa 2 – Análise dos resultados

Principais informações identificadas:

**Sessão nula (Null Session)**

O servidor permitiu estabelecer uma sessão SMB sem informar usuário ou senha.

Isso representa uma exposição de informações, pois pode permitir que usuários não autenticados obtenham dados sobre o sistema.

**Identificação de usuários**

Foram identificadas diversas contas, incluindo:

- `root`
- `msfadmin`
- `user`
- `service`
- `postgres`
- `mysql`
- `www-data`

**Compartilhamentos SMB**

Foram identificados os seguintes compartilhamentos:

| Compartilhamento | Resultado |
|---|---|
| print$ | Acesso negado |
| tmp | Listagem permitida |
| opt | Acesso negado |
| IPC$ | Serviço IPC identificado |
| ADMIN$ | Acesso negado |

O compartilhamento `tmp` permitiu acesso e listagem sem autenticação convencional.

**Política de senhas**

A enumeração também revelou configurações frágeis:

- Comprimento mínimo de senha identificado: 5 caracteres.
- Complexidade de senhas desabilitada.
- Ausência de limite de tentativas de autenticação.
- Histórico de senhas não configurado.

Essas configurações podem facilitar ataques de descoberta de credenciais.

#### Etapa 3 – Validação dos compartilhamentos

Comando utilizado:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Parâmetros:
- `-L`: lista os compartilhamentos disponíveis no servidor.
- `-U`: informa o usuário utilizado na autenticação.

**Resultado:** A listagem autenticada foi concluída com sucesso.

---

## 4. Reflexões e análise técnica

Durante a execução do laboratório, foi possível observar como informações aparentemente simples podem auxiliar na identificação de vulnerabilidades.

### 4.1. A importância da enumeração

A enumeração realizada com enum4linux foi uma das etapas mais importantes do exercício.

Antes mesmo de tentar validar credenciais, foi possível identificar usuários, compartilhamentos e configurações de segurança do servidor.

Isso demonstra que o reconhecimento é fundamental em um processo de análise de segurança, pois permite direcionar os testes com base em informações concretas, em vez de realizar tentativas aleatórias.

### 4.2. O risco das sessões nulas

A possibilidade de estabelecer sessões SMB sem autenticação representa um risco relevante.

Em um ambiente real, essa configuração poderia permitir que um agente mal-intencionado coletasse informações sobre usuários e recursos disponíveis na rede.

Esses dados poderiam ser utilizados em etapas posteriores de um ataque.

### 4.3. Políticas de senhas e ataques automatizados

A ausência de complexidade e de mecanismos de bloqueio de contas demonstra como configurações inadequadas podem aumentar a exposição de um sistema.

Também foi possível compreender a diferença entre Brute Force e Password Spraying: enquanto uma técnica concentra diversas tentativas em uma conta, a outra distribui as tentativas entre diferentes usuários.

Ambas podem ser dificultadas com políticas adequadas de autenticação e monitoramento.

### 4.4. O que aprendi com o desafio

- Utilização do Medusa para automatizar testes de autenticação.
- Utilização do enum4linux para reconhecimento e enumeração SMB.
- Identificação de usuários e compartilhamentos em servidores Samba.
- Interpretação de respostas de autenticação e permissões de acesso.
- Importância de políticas de senhas e mecanismos contra tentativas excessivas.
- Diferenças entre ataques de força bruta e password spraying.

---

## 5. Medidas de mitigação recomendadas

Com base nos resultados encontrados, algumas medidas poderiam reduzir significativamente os riscos identificados:

| Vulnerabilidade ou exposição | Mitigação |
|---|---|
| Senhas fracas | Exigir senhas fortes e únicas. |
| Ausência de bloqueio de contas | Implementar limitação de tentativas e bloqueios temporários. |
| Sessões SMB anônimas | Desabilitar sessões nulas e restringir autenticação. |
| Compartilhamentos expostos | Aplicar o princípio do menor privilégio. |
| Serviços desatualizados | Atualizar e substituir versões vulneráveis. |
| Autenticação sem segundo fator | Implementar MFA quando disponível. |

Outras medidas incluem:

- Monitoramento de tentativas de autenticação suspeitas.
- Centralização de logs para análise de eventos.
- Utilização de ferramentas como Fail2ban para reduzir tentativas automatizadas.
- Substituição do FTP convencional por SFTP ou FTPS.

---

## 6. Evidências

As evidências abaixo demonstram os resultados obtidos durante os testes no Metasploitable 2.

![Evidências dos testes de SMB, DVWA e FTP](images/evidencias-gerais.png)

A imagem reúne:
- Enumeração e identificação de compartilhamentos SMB.
- Autenticação no painel DVWA.
- Validação de acesso ao serviço FTP.

O relatório completo da enumeração SMB está disponível em:

[`outputs/enum4_outpost.txt`](outputs/enum4_outpost.txt)

---

## 7. Conclusão

O desafio proporcionou uma experiência prática com técnicas de reconhecimento, enumeração e testes automatizados de autenticação.

Mais do que executar ferramentas, o exercício permitiu compreender como configurações inadequadas de serviços e políticas de autenticação podem expor um ambiente a diferentes tipos de ataques.

Também reforçou a importância de interpretar os resultados obtidos e compreender quais medidas podem ser adotadas para prevenir ou reduzir esses riscos.

Este projeto representa mais uma etapa da minha jornada de aprendizado em **Cibersegurança**, com foco no desenvolvimento de conhecimentos práticos em redes, análise de vulnerabilidades e segurança defensiva.

---

**Projeto desenvolvido para fins educacionais – Bootcamp Santander / DIO.**
