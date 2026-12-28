# Simulação de Phishing em Ambiente de Laboratório

## 📌 Descrição
Projeto prático desenvolvido no contexto do desafio da DIO, utilizando o Social-Engineer Toolkit (SET) no Kali Linux para simular a captura de credenciais fictícias em ambiente de laboratório e analisar medidas de prevenção e mitigação contra phishing.

## 🎯 Objetivo Geral
Compreender os mecanismos de captura de credenciais em ataques de phishing e identificar controles de segurança aplicáveis à sua prevenção e mitigação.

## 🛠️ Ambiente e Ferramentas
- **Omarchy** (Arch Linux opinado)
- **Kali Linux** (VM servidora do laboratório). A consulta ao endereço da interface foi feita com `ifconfig`.
- **Windows** (VM cliente da simulação).
- **SET** (Social-Engineer Toolkit).
- **Python 3** (`http.server` para hospedar a página fictícia local).

## 🧪 Metodologia e Execução

### 1. Configurando o Phishing no Kali Linux

- Acesso root: `sudo su`
- Iniciando o setoolkit: `setoolkit`
- Tipo de ataque: `Social-Engineering Attacks`
- Vetor de ataque: `Web Site Attack Vectors`
- Método de ataque: `Credential Harvester Attack Method `
- Método de ataque: `Site Cloner`
- Obtendo o endereço da máquina: `ifconfig`
- URL para clone: `http://127.0.0.1:8080/index.html`
  
### 2. Tentativa inicial com a página-alvo externa
A tentativa inicial com uma página de login de um site real não obteve sucesso. Foram consideradas as seguintes hipóteses para a falha:
- Renderização dinâmica via JavaScript/React, que pode não ser reproduzida funcionalmente por um clonador estático.
- Cabeçalhos de segurança, como **HSTS** e **CSP**.
- Mecanismos anti-phishing.

**Observação:** as hipóteses apresentadas não foram confirmadas experimentalmente, não sendo possível determinar a causa exata da falha.

### 3. Validação do conceito em ambiente virtual controlado
Para validar o conceito, foi usada a página fictícia **DIO Lab Portal**. A página de origem foi hospedada temporariamente no Kali em `http://127.0.0.1:8080/index.html`. Em seguida, o SET foi utilizado na simulação de captura de credenciais fictícias. A VM Windows acessou o endereço da VM Kali, e não o `localhost`.

### 4. Resultado obtido
O SET capturou os campos de usuário e senha preenchidos com dados fictícios:

```text
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: username=paginadeteste
POSSIBLE PASSWORD FIELD FOUND: password=123456
```

Ao encerrar o teste, foi exportado um relatório em formato XML pelo SET.

## 🔍 Evidências
As capturas de tela estão na pasta [`images`](./images):
- [`portal-ficticio.png`](./images/portal-ficticio.png): página fictícia acessada pela VM Windows.
- [`execucao-do-laboratorio-set.png`](./images/execucao-do-laboratorio-set.png): execução do teste no laboratório.
- [`resultado-com-dados-de-teste.png`](./images/resultado-com-dados-de-teste.png): log confirmando a captura dos dados fictícios.
- [`relatorio-xml-gerado.png`](./images/relatorio-xml-gerado.png): confirmação da exportação do relatório XML.

Os endereços IP privados e o avatar do navegador foram mascarados nas evidências publicadas para minimizar a exposição de informações.

## 🛡️ Medidas de Mitigação e Defesa
- **HSTS:** exige conexões HTTPS ao domínio protegido após o estabelecimento da política; não impede a criação de páginas fraudulentas em outros domínios.
- **CSP:** restringe o carregamento e a execução de conteúdo conforme as diretivas configuradas.
- **X-Frame-Options:** restringe a incorporação da página em frames, contribuindo para prevenir clickjacking.
- **MFA:** reduz o risco de comprometimento decorrente da captura de senhas, mas nem todas as modalidades são resistentes a phishing.
- **Passkeys (WebAuthn/FIDO2):** oferecem autenticação resistente a phishing por meio de vinculação criptográfica ao domínio legítimo.
- **Filtros anti-phishing e Safe Browsing:** auxiliam na identificação e no bloqueio de páginas suspeitas.
- **Conscientização dos usuários e gerenciadores de senhas:** reduzem o risco de fornecimento de credenciais em páginas fraudulentas.

## ⚠️ Aviso Legal
A simulação de captura de credenciais foi realizada em ambiente virtual pessoal, utilizando exclusivamente dados fictícios, com finalidade educacional. Testes de segurança em sistemas de terceiros devem respeitar os limites de autorização e escopo definidos.
