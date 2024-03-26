# Visão geral

Essa mudança visa ser mais fácil executar nosso projeto e garante um ambiente de desenvolvimento igual a todos os desenvolvedores através de dois métodos:

1. Ao rodar o projeto com imagens docker, garantimos que todos usam a mesma versão de `node` nos containers.
2. Através do arquivo `.nvmrc` na raiz do projeto, todo mundo é automaticamente requerido de usar a mesma versão do `node`.

Depois do primeiro setup, o dia a dia de desenvolvimento vai precisar de apenas um simples `make run` para que todos os serviços sejam inicializados e você esteja pronto para codar.

Mas antes disso, vamos lidar com o setup.

# Setup

A primeira vez que você for rodar o projeto as seguintes coisas precisam ser feitas:
1. Configurar o arquivo `api/.env` para se conectar ao banco de dados corretamente.
2. As imagens precisam ser baixadas para que os containers possam ser executados.
3. Os containers devem ser executados.
4. Os modelos do Prisma devem ser gerados no projeto `api`.
5. As migrations devem ser executadas no projeto `api` para criar as tabelas no nosso banco de dados.

## Configurando o arquivo `.env`

Dentro da pasta `api` deveremos criar ou editar um arquivo de nome `.env`. Para que os nossos containers funcionem corretamente, esse arquivo deve conter a linha abaixo:

```txt
DATABASE_URL=postgresql://docker:docker@db:5432/marquei
```

Esses valores não são aleatórios e vamos descrevê-lo para que você possa entendê-lo melhor.
- `DATABASE_URL` é o valor de uma variável de ambiente (env var) que o **Prisma** vai procurar para que saiba onde se encontra o banco de dados em que ele deve se conectar.
- `postgresql` indica que o banco de dados ao que vamos nos conectar é um banco de dados `Postgres`.
- o primeiro `docker` é o nome de usuário desse banco de dados como configurado no arquivo [`docker-compose.yml`](https://github.com/Somehow-I-Code/marquei/blob/main/docker-compose.yml) na raiz do projeto.
- o segundo `docker` indica a senha para se concetar nesse banco de dados e também é configurado no arquivo [`docker-compose.yml`](https://github.com/Somehow-I-Code/marquei/blob/main/docker-compose.yml).
- `@db` indica o endereço IP no qual esse banco de dados se encontra. Nesse caso, `db` é o nome do serviço descrito no arquivo [`docker-compose.yml`](https://github.com/Somehow-I-Code/marquei/blob/main/docker-compose.yml) e seu nome é convertido em endereço IP. Da mesma maneira que um `@localhost` é convertido para `@127.0.0.1`, `@db` é convertido para o endereço IP que o docker criou quando o serviço foi inicializado.
- `:5432` indica a porta na qual esse serviço vai estar disponível. Essa é a porta exposta pelo container.
- `marquei` indica o nome do banco de dados ao qual vamos nos conectar.

### Docker networks

Explicando um pouco mais sobre como os nossos containers conhecem uns aos outros, temos as redes. Os nossos containers são executados através do `docker compose` e redes são criadas automaticamente para cada um dos serviços.

Os containers podem se ligar diretamente a cada um deles e o endereço IP do servidor é mapeado via DNS (domain name system) para o nome de cada um dos serviços.

DNS nada mais é do que um sistema de mapeamento entre nomes e números. Pra que você não tenha que saber qual o número de IP do Google, você digita `https://google.com` e o sistema de DNS que existe no seu provedor faz a conversão automaticamente para você.

De uma maneira similar aqui, quando você digita o endereço `web` dentro de qualquer um dos nossos containers, o docker faz automaticamente a tradução para o endereço de IP desse serviço.

A imagem abaixo mostra em verde que o serviço `api` acessa o serviço `db` sempre que usar o endereço de `db`. Da mesma maneira, quando quisermos fazer uma chamada do serviço `web` para executar uma chamada em um dos nossos endpoints dentro do serviço `api` a gente deve chamar `http://api:8080/resources`, por exemplo. Isso porque o serviço `web` conhece o serviço `api` através desse nome e a porta de conexão que é exposta pelo serviço `api` é a `8080`.

![image](https://github.com/Somehow-I-Code/marquei/assets/8589984/cf9807a4-78b8-4928-872f-749a6a669674)

Já quando queremos acessar esses serviços diretos da nossa máquina host, devemos usar `localhost` para acessar os serviços nas portas que foram expostas e mapeadas de acordo com o arquivo [`docker-compose.yml`](https://github.com/Somehow-I-Code/marquei/blob/main/docker-compose.yml).
- [`http://localhost:8080`](http://localhost:8080): a porta `8080` foi mapeada para se conectar ao serviço `api`. Você pode usar aplicativos como o Postman pra fazer chamadas aos endpoints.
- [`http://localhost:3001`](http://localhost:3001): a porta `3001` foi mapeada para se conectar ao serviço `web`. Você pode usar qualquer browser como o Chrome para visualizar as páginas web.
- [`http://localhost:5555`](http://localhost:5555): a porta `5555` foi mapeada para se conectar ao serviço `prisma-studio`. Você pode usar qualquer browser para acessar o Prisma Studio.
- [`http://localhost:5432`](http://localhost:5432): a porta `5432` foi mapeada para se conectar ao serviço `db`. Você pode usar qualquer serviço de conexão a banco de dados como DBeaver, por exemplo, se quiser ver o banco de dados puro e executar SQL nele.

## Baixando imagens e executando os containers

Por padrão, basta rodar um simples comando no terminal a partir da raiz do projeto.

```bash
make run
```

### O que esse comando faz?
Por baixo dos panos, esse comando vai executar o comando `docker compose up --build`. Esse comando vai procurar pelo arquivo de nome `docker-compose.yml` na pasta atual do seu terminal e vai executar todos os serviços listados nele, se necessário, imagens serão baixadas. Por isso, é importante que esse comando seja executado da raiz do projeto.

No nosso projeto, temos os seguintes serviços sendo executados.

1. O serviço `db` roda um container com um banco de dados `Postgres`.
2. O serviço `api` roda um container com `Node` onde temos nosso endpoints.
3. O serviço `web` roda um container com `Node` onde temos nosso projeto web.
4. O serviço `prisma-studio` roda um container com `Node` ond temos acesso ao Prisma Studio para visualizar nosso banco de dados no navegador.

### Comando `make` não encontrado

Se ao rodar o comando `make run` você tiver um erro dizendo que o comando não foi encontrado, basta fazer a instalação desse programa no seu WSL. Você pode fazer isso com:

```bash
sudo apt-get install make
# vai ser pedido que você entre com a senha que foi usada no momento da instalação do WSL
# na dúvida, tenta alguma das senhas que você costuma usar
```

Feito isso, rode um `make run` novamente que tudo deve funcionar corretamente.

### Portas já estão em uso

**Importante:** você só vai identificar esse erro se ler os logs no terminal. É importante que você se acostume a fazer isso. Esse é parte integral de se tornar um desenvolvedor competente.

Aqui vão as dicas para liberar as portas que podem estar ocupadas.

- Se alguma das portas `3001`, `8080` ou `5555` estiverem ocupadas você pode garantir que não haja nenhum terminal rodando algum dos nossos scripts de execução. Mas se mesmo assim o erro persistir, você pode usar o comando `kill` para encerrar o processo na porta.

```bash
# mata o processo na porta 3001
kill -9 $(lsof -t -i:3001)

# mata o processo na porta 8080
kill -9 $(lsof -t -i:8080)

# mata o processo na porta 5555
kill -9 $(lsof -t -i:5555)
```

- Se a porta em uso for a `5432`, provavelmente é devido a um container em execução. Pra encerrar esse container você deve encontrá-lo e então pará-lo.

```bash
docker ps

# uma lista dos containers ativos vai ser mostrada. Exemplo abaixo.

CONTAINER ID   NAME                COMMAND
1234abcd       nome-do-container   "sh entripoi..."

# execute o comando para parar o container
docker container stop 1234abcd
```

Feito isso, rode um `make run` novamente que tudo deve funcionar corretamente.

## Gerar modelos e executar migrations do Prisma

Com seus containers rodando precisamos criar os modelos e gerar as migrations do Prisma. Isso é feito no projeto `api`. Os modelos precisam ser gerados tanto localmente quanto dentro do container.
- Localmente, para que o VSCode e os linters configurados consigam ter acesso aos modelos corretamente.
- No container, para que o projeto consiga mapear o modelo onde de fato o projeto é executado.

Já as migrations precisam ser executadas apenas dentro do container pois é lá que temos acesso à rede do Docker e podemos conectar o Prisma com o banco de dados.

Para atingir esses objetivos vamos executar es passos a seguir.

```bash
# a partir da raiz do projeto
cd api
npm install
npx prisma generate

# vamos acessar o container e executar os comandos dentro do container
make api
npx prisma generate
npx prisma migrate dev
exit
```

Explicando um pouco mais os comandos executados aqui:

- `cd api` acessa a pasta `api`.
- `npm install` para garantir que temos todas as dependências instaladas localmente.
- `npx prisma generate` para gerar os modelos do Prisma localmente e disponibilizarmos as validações para que os linters funcionem corretamente.
- `make api` executa o comando `docker compose exec api sh` por baixo dos panos. O que nos permite acessar nosso container do serviço `api` e executar comandos dentro do nosso container.
- `npx prisma generate` pra gerar os modelos do Prisma novamente só que dessa vez dentro do container. Isso é feito pra que o nosso código funcione corretamente já que ele é executado de verdade dentro do container.
- `npx prisma migrate dev` executa as migrations e cria as nossas tabelas no nosso banco de dados. Esse comando precisa ser executado dentro do nosso container pelo fato de que é o nosso serviço (container) `api` que se comunica com nosso container de banco de dados `db`.
- `exit` pra retornar ao nosso terminal convencional.

# Uso contínuo

Uma vez que você fez o primeiro setup, passamos a ter que usar nossos containers para codar diariamente.

A partir daqui você vai encontrar dicas do que fazer para atuar nas problemáticas que podem aparecer no seu dia a dia.

## Instalar pacotes `npm`

Esse setup de projetos node usa uma versão simplificado para manter a sincronia e um `node_modules` válido para ambos host e container. Por conta disso, toda vez que um pacote `npm` for instalado, ele precisará ser instalado tanto no host quanto no cantainer.

Na verdade, se for algo que funcione apenas para facilitar sua vida como dev (prettier, por exemplo) basta fazer a instalação no host. Mas na dúvida, instalar tanto no host quanto no container não fará nenhum mal.

### Instalando pacotes no projeto `web`

No exemplo a seguir, vamos mostrar como a instalação do pacote `zod` aconteceria para o projeto `web`.

```bash
# da raiz do projeto
cd web
npm install zod

# acessa o container web
make web
npm install zod
```

### Instalando pacotes no projeto `api`

No exemplo a seguir, vamos mostrar como a instalação do pacote `zod` aconteceria para o projeto `api`.

```bash
# da raiz do projeto
cd api
npm install zod

# acessa o container web
make api
npm install zod
```