# Desafio DIO — Simulação de phishing em laboratório com Kali Linux

## Descrição

O desafio demonstra como um formulário de login pode expor os dados digitados nele. O teste foi realizado em um ambiente virtual isolado, com o Kali Linux, o Social-Engineer Toolkit (SET) e o **DIO Lab Portal**, uma página fictícia criada para o exercício.

## Página-alvo e ambiente de teste

O relato original menciona uma tentativa com uma **página-alvo externa** que não teve sucesso. As capturas disponíveis registram o teste com o portal fictício e não permitem confirmar a causa do resultado da tentativa inicial.

A página de origem do **DIO Lab Portal** estava em `http://127.0.0.1:8080/index.html` na VM Kali Linux. A captura do navegador na VM Windows mostra o formulário exibido no endereço interno `http://192.168.122.209/`.

## Resultado observado

1. O navegador exibiu o formulário do **DIO Lab Portal** com o usuário de teste `paginadeteste` e o campo de senha mascarado.
2. O terminal do Kali Linux registrou o recebimento dos campos de usuário e senha com os dados fictícios do exercício.
3. Ao encerrar o teste, o terminal confirmou a exportação de um relatório em formato XML.

## Medidas de prevenção

- **Verificação do domínio:** conferir o endereço antes de inserir credenciais, principalmente ao abrir links recebidos por mensagem.
- **Gerenciadores de senhas:** o preenchimento automático associado ao domínio ajuda a identificar páginas em endereços inesperados.
- **Passkeys e chaves de segurança (WebAuthn):** vinculam a autenticação ao domínio do serviço e oferecem resistência a phishing.
- **Filtros antiphishing e denúncia:** avisos do navegador e canais de denúncia ajudam a identificar páginas suspeitas.

## Escopo

O resultado apresentado corresponde a um teste educacional em laboratório isolado, com página e dados fictícios.
