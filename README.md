# ADO 2 — Hospedagem da API REST Node.js

**Disciplina:** Aplicações Web em Camadas  
**Aluno:** Jadi Borges  
**Projeto utilizado:** Bella Massa — Sistema de Pizzaria  

---

## 1. Como a API rodava localmente

Durante o desenvolvimento do projeto Bella Massa, a API rodava localmente na minha máquina usando Node.js, Express e Prisma.

Para iniciar o servidor localmente, eu utilizava o comando:

```bash
npm run dev
```

Esse comando executava o Nodemon, que iniciava o arquivo:

```bash
src/server.js
```

No ambiente local, o arquivo `.env` possuía as seguintes chaves:

```env
DATABASE_URL=*****
JWT_SECRET=*****
```

A API local rodava na porta `3000`.

### Print do terminal com a API local rodando
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/ce7e2cf6-7dac-45ab-972e-4875e56b1a75" />


---

## 2. Opções de hospedagem gratuita para APIs Node.js

Antes de escolher a plataforma para hospedar minha API, pesquisei algumas opções gratuitas compatíveis com aplicações Node.js e Express.

### Railway

O Railway permite hospedar aplicações Node.js e também bancos de dados. O plano gratuito possui limite de uso mensal, mas é suficiente para testes e projetos acadêmicos.

Suporta Node.js com Express: Sim.

Escolhi o Railway porque eu já tinha hospedado o banco MySQL nele na ADO 1, então ficou mais fácil conectar a API ao banco remoto.

---

### Render

O Render também permite hospedar APIs Node.js de forma gratuita. No plano gratuito, a aplicação pode entrar em sleep após um tempo sem uso.

Suporta Node.js com Express: Sim.

Considerei uma boa opção, mas descartei porque o Railway já estava integrado ao meu banco de dados.

---

### Koyeb

O Koyeb é uma plataforma que permite hospedar aplicações web e APIs. Ele possui plano gratuito com limites de recursos e pode ser usado para aplicações Node.js.

Suporta Node.js com Express: Sim.

Descartei essa opção porque achei o processo do Railway mais simples para o meu projeto.

---

## 3. Deploy da API — passo a passo real

A plataforma escolhida para hospedar minha API foi o Railway.

### 1. Conectando o GitHub ao Railway

Primeiro, conectei o Railway ao meu GitHub e selecionei o repositório do projeto:

```txt
jadiborgees/projeto-pizzaria
```

Como meu backend estava dentro da pasta `api-pizzaria`, configurei o Root Directory no Railway como:

```txt
/api-pizzaria
```

### Print do repositório conectado no Railway
<img width="1917" height="852" alt="image" src="https://github.com/user-attachments/assets/fbdf09c5-b917-4935-8759-dd8dd74f984f" />


---

### 2. Configurando as variáveis de ambiente

Na aba `Variables` do Railway, configurei as variáveis necessárias para a API funcionar em produção:

```env
DATABASE_URL=*****
JWT_SECRET=*****
```

A variável `DATABASE_URL` recebeu a URL pública do banco MySQL hospedado na ADO 1.

### Print das variáveis de ambiente no Railway
<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/4c920f2d-805a-409a-bdce-c5d2a428e6a3" />


---

### 3. Configurando o comando de start

No `package.json` da API, adicionei o script de start para que o Railway soubesse como iniciar o servidor:

```json
"scripts": {
  "dev": "nodemon src/server.js",
  "start": "node src/server.js"
}
```

Também ajustei o `server.js` para usar a porta fornecida pelo ambiente de produção:

```js
const PORT = process.env.PORT || 3000

app.listen(PORT, () => {
  console.log(`Servidor rodando na porta ${PORT}`)
})
```

### Print do package.json com o script start
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/d3a9da7d-da73-4816-862f-aa7f71e4ec42" />


---

### 4. Deploy concluído

Depois de configurar o projeto, realizei o deploy da API no Railway.

O deploy foi concluído com sucesso e o serviço ficou online.

### Print do deploy concluído
<img width="1918" height="867" alt="image" src="https://github.com/user-attachments/assets/a87cf7c8-3493-450e-be81-50d3942313da" />


---

### 5. URL pública da API

Após o deploy, gerei um domínio público para acessar a API:

```txt
https://projeto-pizzaria-production.up.railway.app
```

Testei a rota principal:

```txt
GET /
```

Resposta:

```json
{"mensagem":"API da Pizzaria funcionando 🍕"}
```

### Print da rota principal funcionando
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/5d20344d-c44c-499d-a5a0-5c48d614782c" />


---

### 6. Teste da rota com banco remoto

Também testei a rota:

```txt
GET /produtos
```

Resposta:

```json
[]
```

Essa resposta mostra que a rota funcionou e que a API conseguiu consultar o banco remoto, mesmo sem produtos cadastrados.

### Print da rota /produtos funcionando
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/9dfeb993-d862-44d7-95fd-b361142c7189" />


---

## 4. Como a API se conecta ao banco hospedado

A API hospedada no Railway se conecta ao banco MySQL remoto através da variável de ambiente `DATABASE_URL`.

Essa variável aponta para o banco criado na ADO 1. Assim, quando a API precisa listar produtos, criar pedidos ou consultar usuários, ela utiliza o Prisma para acessar o banco remoto.

No ambiente local, essas informações ficavam no arquivo `.env`. Já em produção, elas ficam configuradas diretamente na plataforma Railway.

Isso acontece porque o arquivo `.env` não deve ser enviado ao GitHub, já que contém informações sensíveis como senhas, tokens e URLs de conexão.

Se o `DATABASE_URL` estiver errado, a API não consegue se conectar ao banco. Nesse caso, as rotas que dependem do Prisma podem retornar erro ou a aplicação pode falhar ao responder.

---

## 5. Erros encontrados e soluções

Durante o processo, encontrei alguns erros.

### Erro 1 — package.json inválido

No primeiro deploy, o Railway não conseguiu fazer o build porque o arquivo `package.json` estava com erro de sintaxe.

O erro indicava que havia um problema na configuração dos scripts.

Resolvi corrigindo o `package.json` e adicionando corretamente o script:

```json
"start": "node src/server.js"
```

---

### Erro 2 — porta da aplicação

Outro problema foi a configuração da porta. Localmente, minha API usava a porta `3000`, mas no Railway a aplicação precisava usar a porta definida pelo ambiente.

Resolvi alterando o `server.js` para usar:

```js
const PORT = process.env.PORT || 3000
```

---

### Erro 3 — erro de autenticação no banco

Também encontrei o erro:

```txt
P1000: Authentication failed against database server
```

Esse erro aconteceu porque o `DATABASE_URL` configurado na API estava com credenciais incorretas.

Resolvi copiando a URL correta do banco MySQL no Railway e atualizando a variável `DATABASE_URL` no serviço da API.

---

## 6. Conclusão

Com esta atividade, consegui hospedar minha API REST Node.js em produção usando Railway.

Também entendi melhor como uma API funciona fora do ambiente local, como configurar variáveis de ambiente em produção e como conectar uma aplicação Node.js a um banco de dados hospedado na nuvem.

A atividade foi importante para entender o funcionamento de uma aplicação em camadas, com front-end, back-end e banco de dados separados.
