# Automação de Matrículas e Boas-vindas

## Visão Geral

Este projeto implementa uma automação utilizando **n8n** para receber dados de novos alunos via **Webhook**, validar e tratar as informações, salvar os dados em um banco **PostgreSQL** e enviar um e-mail de confirmação ao aluno.

O fluxo foi construído com foco em:

- Validação de dados recebidos
- Padronização de informações
- Tratamento de erros
- Integração com banco de dados
- Envio de comunicação automatizada

---

# Tecnologias Utilizadas

- **n8n** – Orquestração da automação
- **PostgreSQL** – Banco de dados
- **Gmail** – Envio de e-mail transacional
- **Webhook HTTP** – Entrada de dados da aplicação

---

# Estrutura do Banco de Dados

Foram criadas duas tabelas no banco PostgreSQL:

- `matriculas_tech`
- `matriculas_biz`

Ambas possuem estrutura semelhante e armazenam os dados dos alunos matriculados em cada curso.

Exemplo de estrutura da tabela:

| Campo           | Tipo               |
| --------------- | ------------------ |
| id              | SERIAL PRIMARY KEY |
| nome            | TEXT               |
| email           | TEXT UNIQUE        |
| telefone        | TEXT               |
| data_nascimento | DATE               |
| curso           | TEXT               |

O campo **email possui constraint UNIQUE**, impedindo matrículas duplicadas.

---

# Estrutura do Fluxo no n8n

A automação foi organizada em etapas para manter o fluxo claro, modular e fácil de manter.

## 1. Recebimento de Dados (Webhook)

O fluxo inicia com um **Webhook POST** que recebe os dados de matrícula.

Exemplo de payload recebido:

```json
{
  "nome_completo": "john smith",
  "email": "john@email.com",
  "data_nascimento": "28/02/2020",
  "telefone": "(11) 99999-9999",
  "curso": "Tech"
}
```

---

# 2. Normalização do Payload

Foi criado um node responsável por padronizar os dados recebidos.

Isso é necessário porque o enunciado apresenta inconsistências nos nomes dos campos.

Exemplo no enunciado:

```
email_aluno
curso_escolhido
```

Exemplo no JSON:

```
email
curso
```

O node **Normalize Input** padroniza esses campos para garantir que o fluxo funcione corretamente independentemente do formato recebido.

Campos normalizados:

- nome_completo
- email
- telefone
- data_nascimento
- curso

---

# 3. Validação de Campos Obrigatórios

O fluxo verifica se todos os campos obrigatórios foram enviados.

Campos obrigatórios:

- nome_completo
- email
- telefone
- data_nascimento
- curso

Caso algum campo esteja ausente, o fluxo retorna erro.

Resposta HTTP:

```
Status Code: 400
```

Exemplo de resposta:

```json
{
  "status": "error",
  "message": "Verifique os campos obrigatórios"
}
```

---

# 4. Validação do Formato de Email e Telefone

Foi implementada uma validação utilizando **Regex** para garantir que o e-mail e telefone possuam formatos válidos.

Expressão utilizada:

```
Email: /^[^\s@]+@[^\s@]+\.[^\s@]+$/
Telefone: /^[0-9()\-\s]+$/
```

Caso o email ou telefone sejam inválidos:

```
Status Code: 422
```

Respostas:

```json
{
  "status": "error",
  "message": "O email informado não é válido."
}
```

```json
{
  "status": "error",
  "message": "O telefone informado não é válido."
}
```

---

# 5. Tratamento dos Dados

Após a validação, os dados passam por tratamento para padronização.

## Formatação do Nome

O nome é convertido para o formato com a primeira letra de cada palavra em maiúsculo.

Exemplo:

```
john smith
```

Resultado:

```
John Smith
```

---

## Limpeza do Telefone

São removidos caracteres especiais do telefone.

Exemplo:

```
(11) 99999-9999
```

Resultado:

```
11999999999
```

---

## Conversão de Data

A data de nascimento é convertida do formato brasileiro para o formato internacional.

Entrada:

```
DD/MM/YYYY
```

Saída:

```
YYYY-MM-DD
```

---

# 6. Lógica de Negócio

Após o tratamento dos dados, o fluxo verifica o curso escolhido utilizando um node **Switch**.

Regras:

```
Tech → salvar na tabela matriculas_tech
Business → salvar na tabela matriculas_biz
```

Caso o curso não seja reconhecido:

```
Status Code: 422
```

Resposta:

```json
{
  "status": "error",
  "message": "Curso não registrado"
}
```

---

# 7. Inserção no Banco de Dados

Os dados tratados são inseridos no banco PostgreSQL.

Exemplo de registro salvo:

| nome       | email                                   | telefone    | data_nascimento | curso |
| ---------- | --------------------------------------- | ----------- | --------------- | ----- |
| John Smith | [john@email.com](mailto:john@email.com) | 11999999999 | 2020-02-28      | Tech  |

---

# 8. Tratamento de Erros de Banco

Foram implementados tratamentos para erros comuns de banco de dados.

## Email duplicado

Se o email já existir na tabela:

```
Status Code: 409
```

Resposta:

```json
{
  "status": "error",
  "message": "Este email já está cadastrado para o curso solicitado"
}
```

---

## Erro interno do banco

Caso ocorra erro de conexão ou falha inesperada:

```
Status Code: 500
```

Resposta:

```json
{
  "status": "error",
  "message": "Erro interno ao salvar no banco"
}
```

---

# 9. Envio de Email de Confirmação

Após o registro ser salvo com sucesso, o fluxo envia um e-mail para o aluno utilizando Gmail.

Mensagem enviada:

```
Olá João, sua matrícula no curso Tech foi recebida com sucesso!
```

O e-mail é enviado em formato **HTML** para evitar problemas de formatação em diferentes clientes de e-mail.

---

# 10. Resposta Final da API

Após todo o processo ser concluído, o webhook retorna uma resposta de sucesso.

```
Status Code: 201
```

Resposta:

```json
{
  "status": "success",
  "message": "Matrícula realizada com sucesso"
}
```

---

# Desafio Oculto Identificado

Durante a implementação foi identificado um possível problema no enunciado.

A descrição do payload utiliza nomes de campos diferentes do JSON fornecido.

Descrição:

```
email_aluno
curso_escolhido
```

JSON de exemplo:

```
email
curso
```

Isso poderia causar falhas no fluxo caso não fosse tratado.

Para resolver esse problema foi criado um node de **normalização do payload**, garantindo que o fluxo funcione independentemente da variação dos nomes dos campos.

Além disso, foi implementada uma proteção contra **duplicidade de matrícula**, utilizando uma constraint UNIQUE no campo email.

---

# Prints do Projeto

## Estrutura do Banco de Dados PostgreSQL

<img src="images/tabela-tech.png" alt="Tabela tech" width="250"/>
<img src="images/tabela-biz.png" alt="Tabela business" width="250"/>

---

## Fluxo no n8n

## ![fluxo n8n](images/fluxo-n8n.png)

---

# Demonstração em Vídeo

Explicação completa do fluxo, decisões técnicas e funcionamento da automação.

Link do vídeo: [Teste 4blue Julio Cesar de Almeida](https://drive.google.com/file/d/1HJm3Id7pqQesxcb-QOZxeYSGSVV-GzDs/view?usp=sharing)

---

# Como Testar a Automação

Enviar uma requisição POST para o webhook.

Exemplo usando curl:

```bash
curl -X POST WEBHOOK_URL \
-H "Content-Type: application/json" \
-d '{
  "nome_completo": "John Smith",
  "email": "john@email.com",
  "data_nascimento": "28/02/2000",
  "telefone": "(11) 99999-9999",
  "curso": "Tech"
}'
```

---

# Resultado Esperado

Se os dados forem válidos:

- registro salvo no banco
- envio de e-mail de confirmação
- retorno HTTP 201

---

# Estrutura do Repositório

```
automacao-matriculas-n8n
│
├── README.md
│
└── images
    ├── fluxo-n8n.png
    ├── tabela-tech.png
    └── tabela-biz.png
```

---

# Autor

Projeto desenvolvido como parte de um desafio técnico de automação utilizando n8n.
