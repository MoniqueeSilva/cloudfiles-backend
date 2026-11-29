# CloudFiles ☁️

**Projeto de Sistemas Distribuídos**

**Integrantes:** Monique da Silva Nascimento e Júlio Soares da Silva

## 1. Sobre o projeto

O **CloudFiles** é uma aplicação de armazenamento e gerenciamento de arquivos na nuvem, desenvolvida para demonstrar na prática a integração entre serviços de computação, armazenamento e distribuição de conteúdo da Amazon Web Services (AWS).

A aplicação permite enviar, listar, consultar, renomear, excluir e acessar arquivos por meio de uma interface web simples.

O projeto é dividido em duas partes:

- **Frontend:** desenvolvido com React, responsável pela interface e interação com o usuário.
- **Backend:** desenvolvido com Java e Spring Boot, responsável por disponibilizar a API REST, validar as requisições e gerenciar os arquivos armazenados na AWS.

O backend é executado em uma instância Amazon EC2, os arquivos são armazenados no Amazon S3 e sua distribuição é realizada pelo Amazon CloudFront.

## 2. Tecnologias e ferramentas

| Tecnologia | Utilização |
|---|---|
| Java 21 | Linguagem utilizada no backend |
| Spring Boot | Desenvolvimento da API REST |
| Maven | Gerenciamento de dependências e build |
| React | Desenvolvimento da interface frontend |
| Vite | Ambiente de desenvolvimento do frontend |
| JavaScript | Implementação das funcionalidades do frontend |
| AWS SDK for Java | Integração do backend com serviços AWS |
| Amazon EC2 | Hospedagem e execução do backend |
| Amazon S3 | Armazenamento dos arquivos |
| Amazon CloudFront | Distribuição e acesso aos arquivos |
| Git e GitHub | Controle de versão e colaboração |
| Postman / Insomnia | Testes das requisições HTTP |

## 3. Arquitetura do sistema

O CloudFiles utiliza diferentes serviços para separar as responsabilidades de processamento, armazenamento e distribuição dos arquivos.

### Fluxo de funcionamento

```text
              USUÁRIO
                 |
                 v
          FRONTEND (React)
                 |
                 v
       BACKEND (Spring Boot)
          AMAZON EC2
                 |
                 v
           AMAZON S3
        Armazenamento
                 |
                 v
         AMAZON CLOUDFRONT
        Distribuição dos arquivos
                 |
                 v
              USUÁRIO
```

### Serviços AWS utilizados

**Amazon EC2 — Computação**

O EC2 é responsável por hospedar e executar o backend desenvolvido em Spring Boot.

Ele funciona como um servidor virtual na nuvem, permitindo que a API fique disponível para receber requisições do frontend e de outros clientes.

No projeto, foi utilizada uma instância EC2 do tipo `t3.micro`, com Ubuntu 24.04 e Java instalado.

**Amazon S3 — Armazenamento**

O S3 é responsável por armazenar os arquivos enviados pelos usuários.

Quando o backend recebe um arquivo válido, ele realiza o envio para um bucket S3. Os objetos são identificados por chaves geradas pela aplicação.

**Amazon CloudFront — Distribuição**

O CloudFront é utilizado para disponibilizar os arquivos armazenados no S3.

O backend retorna ao frontend uma URL de distribuição do CloudFront, permitindo que o usuário acesse o arquivo sem precisar utilizar diretamente o endereço do bucket.

A integração utiliza Origin Access Control (OAC), permitindo que o CloudFront acesse o bucket conforme as permissões configuradas, mantendo o armazenamento privado.

## 4. Requisitos para execução

Para executar o projeto localmente, são necessários:

- Java JDK 21;
- Maven;
- Node.js e npm;
- Git;
- Conta AWS com os recursos necessários configurados;
- Credenciais AWS ou uma IAM Role com as permissões necessárias para acessar o S3.

## 5. Configuração e execução

### 5.1. Clonar os repositórios

O projeto possui dois repositórios independentes.

**Backend:**

```bash
git clone https://github.com/MoniqueeSilva/cloudfiles-backend.git
cd cloudfiles-backend
```

**Frontend:**

```bash
git clone https://github.com/MoniqueeSilva/cloudfiles-frontend.git
cd cloudfiles-frontend
```

### 5.2. Configuração do backend

Confira as propriedades utilizadas pela aplicação no arquivo:

```text
src/main/resources/application.properties
```

As configurações incluem:

```properties
server.port=8081

aws.region=${AWS_REGION}
aws.bucketName=cloudfiles-backend-julio

cloudfront.domain=${CLOUDFRONT_DOMAIN:d36r9035wj7gri.cloudfront.net}
```

Os valores devem corresponder aos recursos AWS configurados para o ambiente.

**Credenciais AWS:** a aplicação precisa de uma forma válida de autenticação para acessar o S3. Em ambientes AWS, recomenda-se utilizar uma IAM Role associada à instância EC2, com permissões mínimas necessárias. Para execução local, podem ser utilizadas as credenciais configuradas no ambiente AWS do desenvolvedor.

Não compartilhe chaves de acesso, senhas ou outros dados sensíveis no repositório.

### 5.3. Executar o backend

Na pasta do backend, execute:

```bash
mvn spring-boot:run
```

A API ficará disponível localmente em:

```text
http://localhost:8081
```

### 5.4. Executar o frontend

Na pasta do frontend, execute:

```bash
npm install
```

Depois:

```bash
npm run dev
```

O frontend ficará disponível em:

```text
http://localhost:5173
```

O frontend deve utilizar o endereço correto do backend. Durante o desenvolvimento local, pode ser utilizado `http://localhost:8081/api/arquivos`. Quando o backend estiver hospedado na EC2, deve ser utilizado o endereço de rede configurado para a API.

## 6. Endpoints da API

A API disponibiliza operações para gerenciamento dos arquivos.

| Método HTTP | Endpoint | Descrição |
|---|---|---|
| GET | `/health` | Verifica se a API está funcionando |
| POST | `/api/arquivos` | Envia um arquivo |
| GET | `/api/arquivos` | Lista os arquivos armazenados |
| GET | `/api/arquivos/{id}` | Consulta um arquivo pelo identificador |
| PUT | `/api/arquivos/{id}` | Renomeia um arquivo |
| DELETE | `/api/arquivos/{id}` | Exclui um arquivo |

### 6.1. Verificar a saúde da API

**Requisição:**

```http
GET /health
```

Status: `200 OK`.

### 6.2. Enviar arquivo

**Requisição:**

```http
POST /api/arquivos
```

A requisição deve utilizar `multipart/form-data`.

No Postman ou Insomnia:

1. Selecione o método POST.
2. Acesse a opção Body.
3. Selecione Multipart Form ou form-data.
4. Adicione o campo `arquivo`.
5. Altere o tipo do campo para File.
6. Selecione o arquivo e envie a requisição.

| Campo | Tipo | Obrigatório |
|---|---|---|
| arquivo | File | Sim |

Status `201 Created`.

### 6.3. Listar arquivos

**Requisição:**

```http
GET /api/arquivos
```

Não é necessário enviar corpo.

Status `200 OK`, contendo uma lista dos arquivos armazenados e seus respectivos dados.

### 6.4. Consultar arquivo por identificador

**Requisição:**

```http
GET /api/arquivos/{id}
```

Substitua `{id}` pelo identificador retornado no envio ou na listagem.

Status `200 OK`, com os dados do arquivo consultado.

### 6.5. Renomear arquivo

**Requisição:**

```http
PUT /api/arquivos/{id}
```

No Postman ou Insomnia, selecione Body → raw → JSON.

**Exemplo de corpo:**

```json
{
  "nome": "novo-nome.pdf"
}
```

Status `200 OK`, com os dados atualizados do arquivo.

A operação atualiza os metadados do objeto no S3, mantendo seu identificador.

### 6.6. Excluir arquivo

**Requisição:**

```http
DELETE /api/arquivos/{id}
```

Substitua `{id}` pelo identificador do arquivo que deseja excluir.

Não é necessário enviar corpo.

Status `204 No Content`.

## 7. Regras de validação dos arquivos

O backend realiza validações antes de armazenar os arquivos no S3.

**Formatos permitidos:**

- PDF (`.pdf`);
- JPEG (`.jpg` e `.jpeg`);
- PNG (`.png`);
- Microsoft Word (`.doc` e `.docx`).

**Limite de tamanho:**

- Máximo de 10 MB por arquivo.

**Exemplos de situações rejeitadas:**

- Requisição sem o arquivo obrigatório;
- Tipo de arquivo não permitido;
- Arquivo acima do limite de tamanho.

O backend retorna respostas de erro apropriadas conforme a validação realizada.

## 8. Integração entre frontend e backend

O frontend React realiza as requisições HTTP para a API Spring Boot.

Durante o desenvolvimento local:

| Aplicação | Endereço |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:8081` |

O backend possui configuração de CORS para permitir a comunicação entre as aplicações.

A configuração contempla os métodos HTTP utilizados pelo sistema:

- GET;
- POST;
- PUT;
- DELETE;
- OPTIONS.

A origem permitida deve corresponder ao endereço do frontend. Em outros ambientes, a configuração deve ser ajustada para os domínios efetivamente utilizados.

## 9. Implantação do backend na EC2

O backend é hospedado em uma instância Amazon EC2 com Ubuntu 24.04.

Para gerar o pacote de implantação, execute na raiz do backend:

```bash
mvn clean package
```

O arquivo JAR é gerado no diretório:

```text
target/api-0.0.1-SNAPSHOT.jar
```

Para transferir o pacote para a EC2, utilize o procedimento de acesso configurado para a instância:

```bash
scp -i CAMINHO_DA_CHAVE.pem \
target/api-0.0.1-SNAPSHOT.jar \
ubuntu@IP_OU_DNS_DA_EC2:~/
```

Conecte-se à instância:

```bash
ssh -i CAMINHO_DA_CHAVE.pem ubuntu@IP_OU_DNS_DA_EC2
```

Após transferir o JAR, execute a aplicação utilizando Java:

```bash
nohup java -jar api-0.0.1-SNAPSHOT.jar > log.txt 2>&1 &
```

Para consultar os registros:

```bash
cat log.txt
```

A instância deve possuir Java compatível, autenticação AWS configurada e regras de rede apropriadas para permitir o acesso à API.

**Observação:** os comandos de implantação devem utilizar os dados reais do ambiente, sem inserir chaves privadas ou credenciais no repositório.

## 10. Testes da aplicação

As funcionalidades podem ser testadas utilizando Postman ou Insomnia.

| Teste | Resultado esperado |
|---|---|
| GET `/health` | API funcionando — 200 |
| POST `/api/arquivos` com arquivo permitido | Arquivo enviado — 201 |
| GET `/api/arquivos` | Listagem retornada — 200 |
| GET `/api/arquivos/{id}` | Dados do arquivo — 200 |
| PUT `/api/arquivos/{id}` | Nome atualizado — 200 |
| DELETE `/api/arquivos/{id}` | Arquivo excluído — 204 |
| POST sem arquivo | Requisição rejeitada |
| POST com formato não permitido | Arquivo rejeitado |
| POST com arquivo acima de 10 MB | Arquivo rejeitado |

## 11. Objetivo acadêmico

O CloudFiles foi desenvolvido como atividade prática da disciplina de **Sistemas Distribuídos**, com o objetivo de demonstrar a construção de uma aplicação distribuída utilizando serviços de computação em nuvem.

Por meio do projeto, foram trabalhados conceitos como:

- Comunicação entre aplicações por meio de API REST;
- Separação entre frontend, backend e armazenamento;
- Hospedagem de aplicações em máquinas virtuais na nuvem;
- Armazenamento de objetos em serviços distribuídos;
- Distribuição de conteúdo por meio de CDN;
- Integração de diferentes serviços da AWS.

---

**CloudFiles — Seus arquivos, em um só lugar.**
