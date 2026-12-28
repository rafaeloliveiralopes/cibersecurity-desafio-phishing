# Desafio DIO - Criando um Phishing com Kali Linux e Setoolkit (Ambiente Controlado)

## 📌 Descrição
Este repositório documenta a resolução do desafio prático da DIO utilizando a ferramenta `setoolkit` no Kali Linux para simular uma página de captura de credenciais em ambiente isolado de laboratório, bem como a análise técnica das defesas modernas que impedem o clone direto de páginas como o Facebook.

## 🎯 Objetivo Geral
Compreender o funcionamento de ataques de Engenharia Social / Phishing (vetor de coleta de credenciais via web) e como aplicações modernas se protegem contra clonagem e captura de sessão.

## 🛠️ Ferramentas Utilizadas
- **Kali Linux** (Máquina Virtual isolada)
- **Setoolkit** (Social-Engineer Toolkit)
- **Navegador Web** (ambiente de teste local)
- **Git e GitHub** para versionamento e documentação

## 🧪 Metodologia e Execução

### 1. Tentativa inicial: Clone do Facebook
Inicialmente, foi proposta a clonagem da página de login do alvo via `setoolkit` (`Social-Engineering Attacks > Website Attack Vectors > Credential Harvester Attack Method > Site Cloner`).

**Resultado:** A tentativa não obteve sucesso na captura devido às proteções do alvo:
- A página moderna do alvo é renderizada dinamicamente via JavaScript (React), não sendo capturada de forma funcional pelo clonador estático do Setoolkit.
- Cabeçalhos de segurança como **HSTS (HTTP Strict Transport Security)** e **CSP (Content Security Policy)** impedem o carregamento inseguro ou incorporação da página.
- Mecanismos anti-phishing do alvo e do navegador bloqueiam requisições para IPs locais/suspeitos.
- A autenticação exige tokens dinâmicos (CSRF) e validações adicionais (2FA).

### 2. Validação do conceito em laboratório isolado
Para validar o funcionamento do vetor de captura do `setoolkit` sem violar políticas de segurança ou afetar sistemas reais, o teste foi realizado em ambiente controlado (rede local/isolada), utilizando um template local/genérico de login.

Passos executados:
1. Inicialização: `sudo setoolkit`
2. Navegação: `1) Social-Engineering Attacks` → `2) Website Attack Vectors` → `3) Credential Harvester Attack Method` → `Site Cloner` / `Web Templates`.
3. Configuração do IP de retorno (`POST back`) para o IP local da VM Kali.
4. Acesso via navegador à página hospedada localmente e envio de credenciais fictícias de teste.
5. Verificação do log no terminal do Setoolkit confirmando a captura dos parâmetros HTTP POST no laboratório.

## 🖼️ Evidências
As capturas de tela estão organizadas na pasta [`/images`](./images):
- `01-kali-setoolkit-menu.png`: Menu do Setoolkit.
- `02-tentativa-clone-alvo.png`: Tentativa/bloqueio ao tentar clonar o alvo escolhido.
- `03-captura-credenciais-lab.png`: Captura de credenciais fictícias no ambiente isolado.

## 🛡️ Análise de Defesa e Mitigação
O insucesso do ataque direto demonstra a eficácia de controles de segurança modernos:
- **HSTS:** Força conexões HTTPS, impedindo downgrade ou páginas HTTP locais de se passarem pelo domínio.
- **CSP e X-Frame-Options:** Previnem clickjacking e carregamento de recursos não autorizados.
- **MFA / Passkeys:** Mesmo que uma senha seja capturada, a autenticação multifator ou chaves criptográficas (WebAuthn) bloqueiam o acesso.
- **Navegadores com Safe Browsing:** Alertam o usuário e bloqueiam páginas de phishing conhecidas.
- **Educação do usuário:** Verificação de URL e uso de gerenciadores de senhas são camadas essenciais.

## 📚 Aprendizados
- Funcionamento prático do fluxo de Engenharia Social no Setoolkit.
- Importância do ambiente isolado para testes de segurança.
- Limitações de clonadores estáticos frente a aplicações SPA (Single Page Applications) e proteções de borda.


## ⚠️ Aviso Legal
Todo o conteúdo e procedimento aqui documentados possuem finalidade exclusivamente educacional e foram executados em ambiente de laboratório isolado, sem coleta de dados reais de terceiros.
