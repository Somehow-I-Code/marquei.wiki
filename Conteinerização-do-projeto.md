Para rodar o nosso projeto, tudo o que você precisa é do docker instalado e a partir da raiz do projeto, executar um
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
