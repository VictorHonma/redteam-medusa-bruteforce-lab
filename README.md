# Lab de Força Bruta com Medusa — Red Team (DIO Bootcamp)

Projeto prático desenvolvido durante o bootcamp de Cybersecurity Red Team da DIO. O objetivo foi simular ataques de força bruta e password spraying contra serviços de rede comuns (SMB, FTP e aplicação web DVWA), usando o Kali Linux e a ferramenta **Medusa**, em um ambiente controlado e isolado.

## Objetivo

Exercitar na prática:
- Enumeração de serviços e usuários
- Ataques de força bruta e password spraying
- Validação de credenciais obtidas
- Identificação de falsos positivos em testes automatizados
- Medidas de mitigação e boas práticas de defesa

## Ambiente de Laboratório

| Componente | Detalhe |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable 2 (inclui DVWA) |
| Rede | Rede interna / host-only (`192.168.56.0/24`) |
| IP do alvo | `192.168.56.101` |

> ⚠️ Laboratório 100% isolado em rede host-only, sem acesso à internet nem a redes de produção. Todas as técnicas aqui descritas foram aplicadas apenas contra máquinas vulneráveis de propósito didático (Metasploitable 2 / DVWA).

## Reconhecimento inicial

Antes de qualquer ataque, foi feito um escaneamento de portas com `nmap` para identificar os serviços expostos no alvo:

```bash
nmap -v -sU 192.168.56.101 -p 21,22,23,445,3306
```

Serviços relevantes identificados: FTP (21), SMB (445), entre outros.

---

## Cenário 1 — Enumeração e Password Spraying em SMB

### Enumeração de usuários com enum4linux

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

![Enumeração SMB com enum4linux](screenshots/01_enum4linux.png)

O enum4linux identificou o domínio/workgroup (`WORKGROUP`) e um conjunto de nomes de usuários conhecidos/prováveis, usados na etapa seguinte.

### Criação das wordlists

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

Arquivos correspondentes neste repositório: [`wordlists/smb_users.txt`](wordlists/smb_users.txt) e [`wordlists/smb_pass.txt`](wordlists/smb_pass.txt).

### Password spraying com Medusa (módulo SMB)

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Password spraying SMB com Medusa](screenshots/02_medusa_smb_spray.png)

- `-U` / `-P`: wordlists de usuários e senhas
- `-M smbnt`: módulo SMB do Medusa
- `-t 2`: 2 tentativas simultâneas por host (evita travar o serviço)
- `-T 50`: até 50 hosts em paralelo (não relevante aqui, só 1 alvo)

### Validação de acesso

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Validação de acesso via smbclient](screenshots/03_smbclient_validacao.png)

O `smbclient` confirmou o acesso, listando os compartilhamentos disponíveis no servidor (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`), validando que a credencial testada realmente autenticava no serviço.

![Histórico de comandos executados](screenshots/04_bash_history.png)

---

## Cenário 2 — Força Bruta em FTP

### Wordlists

```bash
echo -e "msfadmin\nuser\nftp\nadmin" > ftp_users.txt
echo -e "msfadmin\n123456\npassword\nftp" > ftp_pass.txt
```

Arquivos correspondentes: [`wordlists/ftp_users.txt`](wordlists/ftp_users.txt) e [`wordlists/ftp_pass.txt`](wordlists/ftp_pass.txt).

### Ataque com Medusa (módulo FTP)

```bash
medusa -h 192.168.56.101 -U ftp_users.txt -P ftp_pass.txt -M ftp -t 2
```

![Força bruta FTP com Medusa](screenshots/05_medusa_ftp_sucesso.png)

**Resultado:** o Medusa encontrou duas combinações válidas:
- `msfadmin : msfadmin`
- `ftp : msfadmin`

### Validação manual do acesso

```bash
ftp 192.168.56.101
```

![Validação manual de login FTP](screenshots/06_ftp_validacao_manual.png)

Login efetuado com sucesso (`230 Login successful`) com a credencial `msfadmin:msfadmin`, e o comando `ls` confirmou acesso de leitura ao diretório remoto — validando que a credencial encontrada pelo Medusa é um acesso real e funcional, não um falso positivo.

---

## Cenário 3 — Tentativa de Automação em Formulário Web (DVWA)

Esta seção documenta uma tentativa real de ataque automatizado ao formulário de login do DVWA, incluindo um problema encontrado no processo — que por si só é um aprendizado relevante sobre como validar corretamente os resultados de uma ferramenta de força bruta.

### Verificação do estado do DVWA

```bash
curl -I http://192.168.56.101/dvwa/login.php
```

![Verificação de estado do DVWA via curl](screenshots/07_dvwa_curl_security_high.png)

A resposta revelou o cookie `security=high`, ou seja, o DVWA estava com o nível de segurança **alto**, que ativa proteção por token CSRF no formulário de login — isso impede que uma ferramenta de automação simples (sem tratar o token) consiga autenticar de fato.

### Tentativa com Medusa (módulo web-form)

```bash
medusa -h 192.168.56.101 -u admin -P ftp_pass.txt -M web-form \
-m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" \
-m DENY-SIGNAL:401 -T 2
```

![Tentativa de brute force no DVWA via Medusa](screenshots/08_dvwa_medusa_falso_positivo.png)

**Resultado:** a ferramenta retornou `ERROR: ... error code 404` em todas as tentativas, e um teste anterior (antes da correção do caminho da URL) chegou a marcar `ACCOUNT FOUND` para combinações sem sentido (ex: usuário `123456`), caracterizando um **falso positivo**.

### Diagnóstico — por que isso aconteceu

1. **Erro inicial de digitação:** o primeiro teste usou o caminho `/dvma/login.php` (typo) em vez de `/dvwa/login.php`, causando erro 404 — servidor não encontra o recurso.
2. **Falso positivo no módulo `web-form`:** quando o parâmetro `-m FORM:"..."` (que define onde está o formulário, quais campos preencher e qual texto indica falha) não é informado corretamente, o Medusa não tem como identificar uma tentativa de login malsucedida, e passa a marcar `SUCCESS` indiscriminadamente — mesmo para credenciais inválidas.
3. **Nível de segurança do DVWA em "high":** mesmo corrigindo o caminho da URL, o nível `security=high` ativa proteção CSRF, exigindo um token dinâmico a cada requisição — o que invalida testes de automação simples sem tratamento de sessão/token.

### Lição aprendida

Esse cenário reforça um ponto central em testes de segurança ofensivos: **todo resultado "positivo" de uma ferramenta automatizada precisa ser validado manualmente** antes de ser reportado como uma vulnerabilidade real. Um módulo mal configurado, um parâmetro ausente ou um código de erro HTTP ignorado podem gerar falsos positivos que, se não forem checados, levam a conclusões erradas em um relatório de pentest.

A correção correta para viabilizar esse teste seria:
1. Ajustar o DVWA para `security=low` (reduzindo a proteção CSRF, conforme o propósito didático do ambiente vulnerável).
2. Capturar o cookie de sessão válido e reutilizá-lo na requisição.
3. Garantir que a string de falha (`F=...`) no parâmetro `FORM` corresponda exatamente ao texto exibido pela aplicação quando o login falha.
4. Validar manualmente qualquer "sucesso" reportado, tentando o login de fato no navegador.

---

## Recomendações de Mitigação

| Risco identificado | Recomendação |
|---|---|
| Contas com senhas fracas/padrão (SMB e FTP) | Política de senhas fortes, bloqueio de contas após N tentativas falhas, desabilitar contas padrão não utilizadas |
| Serviço FTP sem criptografia | Substituir por SFTP/FTPS, ou restringir acesso por VPN/firewall |
| Exposição de usuários via enumeração SMB (RID cycling, null session) | Desabilitar sessões nulas (`RestrictAnonymous`), restringir enumeração de usuários via SMB |
| Ausência de rate limiting em formulários de login | Implementar CAPTCHA, bloqueio progressivo (lockout) e MFA |
| Falta de monitoramento de tentativas de login | Centralizar logs de autenticação (SIEM) e alertar sobre múltiplas tentativas falhas em curto intervalo |
| Dependência de validação automatizada sem confirmação manual | Sempre validar manualmente achados de ferramentas de brute force antes de reportar como vulnerabilidade confirmada |

## Ferramentas utilizadas

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://foofus.net/goons/jmk/medusa/medusa.html)
- `enum4linux`
- `smbclient`
- `curl`
- Metasploitable 2 / DVWA

## Aviso Legal

Este projeto foi realizado exclusivamente em ambiente de laboratório isolado (rede host-only, sem acesso externo), utilizando máquinas virtuais vulneráveis criadas para fins didáticos (Metasploitable 2 e DVWA). As técnicas aqui descritas **não devem ser aplicadas contra sistemas sem autorização explícita**.

---

Projeto desenvolvido como parte do bootcamp **Cybersecurity Red Team** da [DIO](https://www.dio.me/).
