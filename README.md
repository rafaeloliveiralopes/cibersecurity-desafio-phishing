🎉 **Deu certo!** A captura foi realizada com sucesso no laboratório isolado.

No log do Kali apareceu exatamente o esperado:
```text
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: username=paginadeteste
POSSIBLE PASSWORD FIELD FOUND: password=123456
```

Agora faltam apenas 3 passos simples para encerrar o laboratório e entregar na DIO:

---

### 1. Encerrar o Setoolkit e gerar o relatório (opcional, mas ótimo para o projeto)
Ao encerrar o teste, o Setoolkit informou que exportou o relatório em formato XML para `/root/.set/reports/`.

Depois, no outro terminal do Kali, pare o servidor temporário com **`Ctrl+C`**.

---

### 2. Organizar as capturas de tela no repositório
No seu repositório do GitHub, crie a pasta `images/` e salve as capturas que você acabou de tirar, por exemplo:
- `images/01-pagina-ficticia-windows.png` (a tela do navegador no Windows com `192.168.122.209`)
- `images/02-setoolkit-captura-credenciais.png` (o terminal do Kali mostrando `WE GOT A HIT!` e `username=paginadeteste` / `password=123456`)
- `images/03-tentativa-pagina-alvo.png` (se tiver a captura da tentativa inicial com a página-alvo externa)

---

### 3. `README.md` final ajustado com o seu teste real

Substitua o conteúdo do seu `README.md` por este modelo já personalizado com o que você executou:

```markdown
# Desafio DIO - Criando um Phishing com Kali Linux e Setoolkit (Ambiente Controlado)

## 📌 Descrição
Projeto prático do desafio da DIO utilizando o `setoolkit` no Kali Linux para simular a captura de credenciais em ambiente isolado de laboratório, documentando também a análise técnica das defesas modernas consideradas na análise da página-alvo externa.

## 🎯 Objetivo Geral
Compreender o funcionamento de ataques de Engenharia Social (Credential Harvester) e como aplicações reais se protegem contra clonagem e captura de credenciais.

## 🛠️ Ambiente e Ferramentas
- **Kali Linux** (VM atacante/servidor do laboratório — IP `192.168.122.209`)
- **Windows** (VM cliente/vítima do teste)
- **Setoolkit** (Social-Engineer Toolkit)
- **Python 3** (`http.server` para hospedar a página fictícia local)

## 🧪 Metodologia e Execução

### 1. Tentativa inicial com a página-alvo externa
A tentativa inicial com uma página de login de um site real não obteve sucesso, segundo o relato do exercício. A causa da falha não foi confirmada nas evidências. Entre as proteções consideradas estão:
- Renderização dinâmica via JavaScript/React (o clonador estático não reproduz a página funcionalmente).
- Cabeçalhos de segurança como **HSTS** e **CSP**.
- Mecanismos anti-phishing e autenticação com tokens dinâmicos/2FA.

### 2. Validação do conceito em laboratório isolado
Para validar o conceito em laboratório, foi usada a página fictícia DIO Lab Portal. A página de origem estava em `http://127.0.0.1:8080/index.html`. O navegador na VM Windows exibiu o formulário em `http://192.168.122.209/`.


### Resultado obtido
O Setoolkit registrou os campos de usuário e senha preenchidos com dados fictícios no laboratório:
```text
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: username=paginadeteste
POSSIBLE PASSWORD FIELD FOUND: password=123456
```
Ao encerrar o teste, foi exportado um relatório em formato XML.

## 🖼️ Evidências
As capturas de tela estão na pasta [`/images`](./images):
- `01-pagina-ficticia-windows.png`: Página fictícia acessada pela VM Windows.
- `02-setoolkit-captura-credenciais.png`: Log do Setoolkit confirmando a captura no laboratório.

## 🛡️ Medidas de Mitigação e Defesa
- **HSTS:** força HTTPS e impede downgrade para HTTP.
- **CSP e X-Frame-Options:** bloqueiam incorporação e scripts não autorizados.
- **MFA / Passkeys (WebAuthn):** invalidam o uso da senha capturada isoladamente.
- **Filtros anti-phishing e Safe Browsing:** alertam e bloqueiam páginas suspeitas.
- **Educação do usuário e gerenciadores de senhas:** evitam digitação de credenciais em URLs desconhecidas.

## ⚠️ Aviso Legal
Projeto executado exclusivamente em ambiente virtual isolado e com dados fictícios, com finalidade estritamente educacional.
```

---

### 4. Enviar na DIO
Clique em **“Entregar Projeto”** na DIO e cole:
- **Link do repositório:** URL do seu repositório público no GitHub.
- **Breve descrição (dentro do limite de 350 caracteres):**
  > Desafio DIO: Phishing com Kali Linux e Setoolkit em laboratório isolado. Documenta a tentativa com uma página-alvo externa, proteções modernas (HSTS, CSP), validação prática de captura de credenciais com página fictícia local entre VMs Kali/Windows e medidas de mitigação.
