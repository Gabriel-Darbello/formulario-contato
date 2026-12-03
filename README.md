# Formulário de Contato Node.js

Projeto da atividade Aula 05 - Formulário de Contato Node.js. O formulário coleta os dados no navegador, envia as informações ao servidor Node.js usando `fetch`, valida os campos, verifica o reCAPTCHA, valida o email e envia a mensagem por SMTP usando Nodemailer.

## Estrutura do projeto

```text
formulario-contato-node-entrega/
├── public/
│   ├── app.js
│   ├── contactform.html
│   └── style.css
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── server.js
```

## Requisitos

- Node.js 20 ou superior.
- npm.

## Instalação

Abra o terminal na pasta do projeto e execute:

```bash
npm install
```

Crie o arquivo `.env` a partir do arquivo de exemplo.

No Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

No macOS ou Linux:

```bash
cp .env.example .env
```

## Configuração

1. No arquivo `.env`, preencha `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `EMAIL_FROM` e `EMAIL_TO` com as credenciais e os endereços fornecidos pelo serviço SMTP. O exemplo utiliza o host SMTP indicado no tutorial.
2. Crie as chaves do Google reCAPTCHA v2 com a opção “I'm not a robot Checkbox” e adicione `localhost` aos domínios permitidos durante o desenvolvimento.
3. No arquivo `public/contactform.html`, substitua `SUA_SITE_KEY` pela Site Key recebida do Google reCAPTCHA.
4. No arquivo `.env`, preencha `RECAPTCHA_SECRET_KEY` com a Secret Key recebida do Google reCAPTCHA.

Não publique o arquivo `.env`. O `.gitignore` já está configurado para ignorá-lo. No repositório, mantenha somente o `.env.example`, sem senhas, tokens ou chaves reais.

## Executar

Para iniciar o servidor em desenvolvimento:

```bash
npm run dev
```

Para iniciar o servidor normalmente:

```bash
npm start
```

Acesse no navegador:

```text
http://localhost:3200/
```

A porta pode ser alterada pela variável `PORT` no arquivo `.env`.

## Envio da atividade

A entrega deve ser publicada em um repositório público no GitHub. Envie todos os arquivos do projeto, incluindo `server.js`, `package.json`, a pasta `public/`, este `README.md` e o `.env.example`. Depois, copie o endereço do repositório público e envie o link na atividade do Teams.
