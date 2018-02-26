# Primeiros passos #

## O que é o pyenv? ##

Pyenv é um projeto muito legal que faz com que você consiga ter várias versões do Python na sua máquina e que eles coexistam em paz. Também torna mais fácil (absurdamente fácil) a instalação de QUALQUER distribuição do Python, inclusive as mais "exóticas" como o Anaconda, Miniconda, IronPython, Jython e o Pypy. Dentre estas versões possíveis também é possível instalar o Python 3.6.2 muito facilmente.

## Instalando pyenv ##

Se você usa Linux você vai começar instalando as dependências de um script que facilita a instalação do pyenv pra você. Este script depende de dois comandos git e curl, caso você não os tenha instalados, execute o comando abaixo (este comando você precisa executar como root ou com sudo):

```
#!shell
apt-get install curl git
```

Feito isso vamos prosseguir com instalação usando um script automatizado que a galera do pyenv fez. Execute como usuário normal (não root e sem sudo) o seguinte script abaixo:

```
#!shell
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
```

Ao terminar a execução deste script uma saída assim será exibida:

```
#!shell
WARNING: seems you still have not added 'pyenv' to the load path.

# Load pyenv automatically by adding
# the following to ~/.bash_profile:

export PATH="/home/<Nome_do_usuário>/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

Basicamente ao final da instalação conforme mostrado acima o pyenv-installer manda você adicionar as linhas que ele te mostra no seu arquivo `~/.bash_profile`, eu sinceramente não gosto de adicionar essas coisas no `~/.bash_profile` ao invés disso eu sempre adiciono ao `~/.bashrc`.

Fiz um comentário (linha em azul) apenas para informar que esta é a configuração do pyenv e manter as coisas organizadas. Feita esta configuração basta executar (como usuário normal não root nem sudo) o comando abaixo, para que seu ambiente seja "populado" com as novas variáveis da configuração que você fez:

```
#!shell
source ~/.bashrc
```
## Verificando as versões disponíveis para instalação ##

```
#!shell
$ pyenv install -l
```

## Instalando o Python 3.6.2 ##

No Debian (Ubuntu também usa os mesmos pacotes) você precisará instalar algumas dependências para que o pyenv compile o Python para você, como root ou usando sudo execute o comando abaixo:

```
#!shell
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev
```

Caso você esteja usando outro sistema operacional que não seja o Debian, você poderá consultar as dependências que precisará instalar neste link:

[https://github.com/yyuu/pyenv/wiki/Common-build-problems](https://github.com/yyuu/pyenv/wiki/Common-build-problems)

Depois de instalar as dependências necessárias, execute (como usuário normal sem root e sem sudo) o comando para instalação do Python 3.6.2 conforme mostrado abaixo:

```
#!shell
pyenv install 3.6.2
```

A saída será similar a esta:

```
#!shell
Downloading Python-3.6.2.tgz...
-> https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
Installing Python-3.6.2...
Installed Python-3.6.2 to /home/mdcg/.pyenv/versions/3.6.2
```

## Checando e mudando as versões: ##

```
#!shell
pyenv versions
* system (set by /home/mdcg/.pyenv/version)
  3.6.2
```

Você poderá mudar a versão utilizada usando o parâmetro global do pyenv desta maneira:

```
#!shell
pyenv global 3.6.2
pyenv versions
  system
* 3.6.2 (set by /home/mdcg/.pyenv/version)
```

### Links: ###

* [http://blog.abraseucodigo.com.br/instalando-qualquer-versao-do-python-no-linux-macosx-utilizando-pyenv.html](http://blog.abraseucodigo.com.br/instalando-qualquer-versao-do-python-no-linux-macosx-utilizando-pyenv.html)

* [https://www.linkedin.com/pulse/installing-virtualenv-pyenv-python-35-ubuntu-tiago-almeida](https://www.linkedin.com/pulse/installing-virtualenv-pyenv-python-35-ubuntu-tiago-almeida)