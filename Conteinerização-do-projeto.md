# Primeira execução

Para rodar o nosso projeto, tudo o que você precisa é do docker instalado.

Dentro da pasta `api`, você deve ter um arquivo `.env` com a seguinte chave:

```txt
DATABASE_URL=postgresql://docker:docker@db:5432/marquei
```

Atente-se ao `@db:5432` indicando que o serviço de `api` deve se conectar ao banco de dados no container chamado `db` (esse nome é dado lá no arquivo `docker-compose.yml`).

A partir da raiz do projeto, você deve executar um
```bash
make run
```

Se o comando acima falhar dizendo que comando `make` não foi encontrado, basta rodar um
```bash
sudo apt-get install make
```

Esse comando vai iniciar um container vai executar as seguintes operações em sequência:
- Vai iniciar um container de postgres e expor a porta 5432
- Vai iniciar um servidor para o prisma studio e expor a porta 5555
- Vai iniciar o nosso backend na porta 8080
- Vai iniciar nosso projeto web na porta 3001

Toda vez que a máquina for executada, um build vai ser feito e quaisquer dependências vão ser instaladas.

## Migrations do Prisma

Com os serviços rodando, precisamos garantir que as configurações do Prisma estão feitas e que as migrations foram executadas e criaram as tabelas no banco de dados.

```bash
# Acesse a pasta api pra podermos acessar seu container
cd api

# Acesse o container
make api

# De dentro do container crie as configs do Prisma
npx prisma generate

# Execute as migrations para criar as tabelas
npx prisma migrate dev
```

Agora você está todo configurado e um simples `make run` na raiz deve resolver seus problemas.

# Concertando problemas

Aqui vão algumas dicas pra resolver alguns dos problemas comuns nesse setup

## Portas já sendo usadas

No caso de tentar rodar o projeto e alguma porta já estar sendo usada, você pode listar os containers em execução e pará-los para evitar conflitos.
```
docker ps
# esse comando vai listar todos os containers em execução
# vamos considerar que esse comando mostrou um container com id 1234abcd

docker container stop 1234abcd
# esse comando para o container selecionado
```

Sem containers sendo executados você não tem mais nenhum processo bloqueando portas por causa de containers.
Agora basta garantir que não há `npm run dev` em execução no serviço da `api` nem no serviço da `web`.

## Instalação de pacotes

Esse modelo segue o setup simples de docker e node. Isso faz com que o gerenciamento desses containers seja feito sem nada mágico por trás para gerenciar os pacotes do `node_modules` mas, ao mesmo tempo, pode precisar de um trabalho extra pra fazer o gerenciamento dos pacotes.

Caso você precise instalar algum pacote com `npm` vc vai precisar fazer isso localmente e uma vez mais dentro do container. Assim você vai conseguir progredir com o desenvolvimento sem precisar pausar seus containers.

Aqui vai uma dica sobre como fazer isso.
Suponha que você queira instalar o pacote `zod` tanto no backend quanto no frontend. Os passos a seguir ilustram isso
```bash
# de dentro da pasta raiz do projeto, crie as imagens e inicie os containers
make run

# vamos instalar o zod no projeto da api primeiro
cd api

# npm direto na pasta pra instalar localmente
npm i zod

# execute o comando make a seguir pra entrar dentro do container da api
make api

# você vai ver um terminal um pouco diferente indicando que você está dentro do container
# repita a instalação
npm i zod

# saia do container de volta pro seu terminal
exit

# repita o processo pro projeto da web
cd ../web

# faça a instalação em ambos local e no container
npm i zod

# acesse o container
make web

# instale novamente
npm i zod

# saia do container
exit
```

## Novas migrations

Toda vez que o modelo for alterado por você, as migrations devem ser criadas de dentro do container.

```bash
cd api
make api

# Dentro do container criamos a migration
npx prisma migrate dev --name createUsersTable
```

Isso vai garantir que as migrations estejam corretamente definidas no modelo do Prisma e no banco de dados.

Quando essa nova migration for enviada para pull request e então mergeadas, tente sempre notificar o canal de `#merges` no slack que uma atualização nas migrations aconteceu e que quem for atualizar sua branch, deve executar o comando para executar a nova migration.

## Novas migrations após um pull da main

Quando você dá um pull na main e lá há novas migrations, você deve sempre acessar o container da `api` e executar as migrations baixadas.

```bash
make run
cd api
make api

# Executa as migrations
npx prisma migrate dev
```
