## 📌 Descrição
Projeto prático do desafio da DIO utilizando o `setoolkit` no Kali Linux para simular a captura de credenciais em ambiente isolado de laboratório, documentando também as defesas modernas consideradas na análise da página-alvo externa.

## 🎯 Objetivo Geral
Compreender o funcionamento de ataques de Engenharia Social (Credential Harvester) e como aplicações reais se protegem contra clonagem e captura de credenciais.

## 🛠️ Ambiente e Ferramentas
- **Kali Linux** (VM atacante/servidor do laboratório — IP `<IP_DA_VM_KALI>`) A consulta ao endereço da interface foi feita com `ifconfig`.
- **Windows** (VM cliente/vítima do teste)
- **Setoolkit** (Social-Engineer Toolkit)
- **Python 3** (`http.server` para hospedar a página fictícia local)

## 🧪 Metodologia e Execução

### 1. Tentativa inicial com a página-alvo externa
A tentativa inicial com uma página de login de um site real não obteve sucesso. As causas da falha que foram consideradas como hipóteses:
- Renderização dinâmica via JavaScript/React, que pode não ser reproduzida funcionalmente por um clonador estático.
- Cabeçalhos de segurança como **HSTS** e **CSP**.
- Mecanismos anti-phishing

### 2. Validação do conceito em laboratório isolado
Para validar o conceito em laboratório, foi usada a página fictícia **DIO Lab Portal**. A página de origem foi hospedada temporariamente no Kali em [http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html). Em seguida, o Setoolkit foi usado para clonar essa página e servir o Credential Harvester no IP do Kali, em `http://<IP_DA_VM_KALI>/`. A VM Windows acessou esse endereço, e não o `localhost`.

O navegador na VM Windows exibiu o formulário em `http://<IP_DA_VM_KALI>/index.html`.

### Resultado obtido
O Setoolkit capiturou os campos de usuário e senha preenchidos com dados fictícios:

```text
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: username=paginadeteste
POSSIBLE PASSWORD FIELD FOUND: password=123456
```

Ao encerrar o teste, foi exportado um relatório em formato XML pelo Setoolkit.

## 🖼️ Evidências
As capturas de tela estão na pasta [`/images`](./images):
- `01-pagina-ficticia-windows.png`: Página fictícia acessada pela VM Windows.
- `02-setoolkit-captura-credenciais.png`: Log do Setoolkit confirmando a captura no laboratório.

## 🛡️ Medidas de Mitigação e Defesa
- **HSTS:** força HTTPS no domínio original e impede downgrade para HTTP; não impede, por si só, a clonagem da página em outro domínio.
- **CSP e X-Frame-Options:** restringem scripts/conteúdo não autorizados e bloqueiam incorporação via iframe no site original; não impedem clonagem isoladamente.
- **MFA / Passkeys (WebAuthn):** invalidam o uso da senha capturada de forma isolada.
- **Filtros anti-phishing e Safe Browsing:** alertam e bloqueiam páginas suspeitas.
- **Educação do usuário e gerenciadores de senhas:** evitam digitação de credenciais em URLs desconhecidas.

## ⚠️ Aviso Legal
Projeto executado exclusivamente em ambiente virtual isolado e com dados fictícios, com finalidade estritamente educacional.
