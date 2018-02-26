## Instalando Docker e Docker Compose

Para rodar o projeto, fortemente aconselhamos que você utilize o Docker. Para a instalação e uso dessa ferramenta, acesse os seguintes links:

- [Get Docker CE for Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
- [Install Docker Compose](https://docs.docker.com/compose/install/)

## Iniciando o container

Após instalar o Docker, para inicializar o container, vá pasta raiz do projeto, onde estão os arquivos `Dockerfile` e `docker-compose.yml`, execute o seguinte comando:

```shell
$ sudo docker-compose up
```

Esse comando irá criar e inicializar os múltiplos containers do nosso projeto.

## Rodando os 'migrations' do Django com o Docker

Para rodar os migrations do Django, utilize os seguintes comandos:

```shell
$ docker exec -it evaaa_api_1 bash
$ python eva/manage.py makemigrations
$ python eva/manage.py migrate
``` 

Caso o primeiro comando não funcione, sugerimos que você utilize o comando `sudo docker ps` para descobrir o hash do container (localizado na coluna CONTAINER_ID), e utilizá-lo no lugar do `evaa_api_1`.


## Debuggando o código

Para debuggar o código utilizando o Docker, precisamos utilizar o comando **attach**. Como descrito anteriormente, precisamos primeiramente descobrir o hash do container que está rodando o servidor. Para isso, utilize `sudo docker ps`. Após encontrar o hash, execute o seguinte comando:

```shell
$ sudo docker attach <hash do container>
```