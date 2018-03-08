h1. Exemplo Roteiro de Instalação

# Instalação de dependências:
<pre>
# apt-get update
# apt-get install git
</pre>
# Instalação do interpretador PHP
-Obs: Necessário ativar o contrib e non-free no source.list (ref: https://www.linode.com/docs/websites/apache/install-php-fpm-and-apache-on-debian-8)-
<pre>
# apt-get update
# apt-get install apache2 php7.0-fpm
</pre>
# Instalar dependência de bibliotecas PHP:
<pre>
# apt-get update
# apt-get install php7.0-xmlrpc php-token-stream php7.0-pgsql php7.0-mbstring php7.0-gd php7.0-xml php7.0-zip php7.0-curl
</pre>
# Habilitar os módulos necessários do servidor web:
<pre>
a2enmod rewrite ssl actions
</pre>
# Instalar pacote do banco de dados:
<pre>
# apt-get update
# apt-get install postgresql
</pre>
# Criar base de dados e usuário que poderá acessar a base (comandos executados dentro do console do Postgres):
<pre>
CREATE ROLE secretaria_user LOGIN ENCRYPTED PASSWORD 'secretaria_user' NOINHERIT VALID UNTIL 'infinity';
CREATE DATABASE secretaria_virtual WITH ENCODING='UTF8' OWNER=secretaria_user;
</pre>
# Instalar Conector SQL Server
<pre>
sudo apt-get install php7.0-sybase
</pre>
Note: That is correct, the MS SQL extension is in the “php5-sybase” package.
# Cria bloco de configuração para conexão com base do WebCef no arquivo /etc/freetds/freetds.conf:
<pre>
[webcef]
        host = 10.224.8.27
        port = 1433
        tds version = 8.0
        client charset = UTF-8

[webcef-hom]
        host = 10.224.36.146
        port = 1433
        tds version = 8.0
        client charset = UTF-8
</pre>
# Instalar Composer:
<pre>
# apt-get update
# apt-get install composer
</pre>
Verificar a instalação
<pre>
composer --version
</pre>
# Clonar o projeto no repositório git:
<pre>
# mkdir /opt/secretaria-escolavirtual
# cd /opt/secretaria-escolavirtual
# git clone https://gitlab.enap.gov.br/escolavirtual/secretariavirtual.git .
</pre>
# Instalar as dependências do projeto via Composer (iremos utilizar na versão nova do Debian - Strech):
Obs: O Composer irá buscar todas as dependências que estão descritas no arquivo composer.json, que está na raiz do projeto.
<pre>
# cd /opt/secretaria-escolavirtual
# composer install
</pre>
# Criar arquivo .env:
<pre>
# cd /opt/secretaria-escolavirtual
# cp  .env.example .env
</pre>
# Gerar a chave da aplicação:
Obs: Essa chave será utilizada para criar sessões de usuários e os se relacionar com os aspectos de criptografia do sistema.
<pre>
# php artisan key:generate 
</pre>
# Editar os seguintes parâmetros no arquivo .env:
<pre>
# vi .env
APP_URL=https://secretaria.escolavirtual.gov.br/
APP_TIMEZONE=America/Sao_Paulo
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=secretaria_virtual
DB_USERNAME=secretaria_user
DB_PASSWORD=secretaria_user

MAIL_DRIVER=smtp
MAIL_HOST=host
MAIL_PORT=port
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=noreply-secretariavirtual@enap.gov.br
MAIL_FROM_NAME="Secretaria Escola Virtual"

DB_HOST_WEBCEF=webcef-hom
DB_PORT_WEBCEF=1433
DB_DATABASE_WEBCEF=bdenap
DB_USERNAME_WEBCEF=usr_vw_bdenap
DB_PASSWORD_WEBCEF=Ad54A98r74

API_URL_MOODLE=https://mooc.hom.enap.gov.br
API_TOKEN_MOODLE=50abd1646f219c26557056a907fe4616
</pre>
# Ajustar as permissões das pastas e arquivos
<pre>
chown -R root.root /opt/secretaria-escolavirtual
chown root.www-data /opt/secretaria-escolavirtual
chown -R root.www-data /opt/secretaria-escolavirtual/{app,bootstrap,config,.env,public,resources,routes,vendor}
chown -R www-data.root /opt/secretaria-escolavirtual/storage
chown -R www-data.root /opt/secretaria-escolavirtual/bootstrap/cache
find /opt/secretaria-escolavirtual -type d -exec chmod 750 {} \;
find /opt/secretaria-escolavirtual -type f -exec chmod 640 {} \;
find /opt/secretaria-escolavirtual/storage -type d -exec chmod 700 {} \;
find /opt/secretaria-escolavirtual/storage -type f -exec chmod 600 {} \;
find /opt/secretaria-escolavirtual/bootstrap/cache -type d -exec chmod 700 {} \;
find /opt/secretaria-escolavirtual/bootstrap/cache -type f -exec chmod 600 {} \;
</pre>
# Criar as tabelas no SGBD
## Caso esteja sendo realizada a carga inicial das tabelas
<pre>
# php artisan migrate
</pre>
## Caso seja necessário criar uma tabela específica
<pre>
# php artisan migrate [nome_da_migration]
</pre>
## Caso seja necessário recriar toda estrutura do banco de dados
<pre>
# php artisan migrate:refresh
</pre>
# Configurar o pool do php7.0-fpm
## Criar arquivo de conf:
<pre>
# cd /etc/php5/fpm/pool.d/
# cp www.conf secretaria.escolavirtual.gov.br.conf
</pre>
# Instalar bibliotecas para geração de QRCode:
<pre>
# composer require milon/barcode
# composer update
# php artisan vendor:publish
</pre>
## Editar os seguintes parâmetros no arquivo secretaria.escolavirtual.gov.br.conf:
<pre>
# vi secretaria.escolavirtual.gov.br.conf
; Start a new pool named 'www'.
; the variable $pool can we used in any directive and will be replaced by the
; pool name ('www' here)
[secretaria.escolavirtual.gov.br.ssl]
;
;
;
; The address on which to accept FastCGI requests.
; Valid syntaxes are:
;   'ip.add.re.ss:port'    - to listen on a TCP socket to a specific IPv4 address on
;                            a specific port;
;   '[ip:6:addr:ess]:port' - to listen on a TCP socket to a specific IPv6 address on
;                            a specific port;
;   'port'                 - to listen on a TCP socket to all IPv4 addresses on a
;                            specific port;
;   '[::]:port'            - to listen on a TCP socket to all addresses
;                            (IPv6 and IPv4-mapped) on a specific port;
;   '/path/to/unix/socket' - to listen on a unix socket.
; Note: This value is mandatory.
listen = /var/run/php7.0-fpm.secretaria.escolavirtual.gov.br.ssl.sock
;
;
; Default Value: nothing is defined by default except the values in php.ini and
;                specified at startup with the -d argument
;php_admin_value[sendmail_path] = /usr/sbin/sendmail -t -i -f www@my.domain.com
;php_flag[display_errors] = off
;php_admin_value[error_log] = /var/log/fpm-php.www.log
;php_admin_flag[log_errors] = on
;php_admin_value[memory_limit] = 32M
php_admin_value[default_socket_timeout] = 360
</pre>
## Reiniciar o php7.0-fpm
<pre>
# /etc/init.d/php7.0-fpm restart
</pre>
# Configurar os virtual hosts do apache
<pre>
<VirtualHost *:80>

	ServerAdmin	bruno.pontes@enap.gov.br
	ServerName 	secretaria.escolavirtual.gov.br

	Redirect	/	https://secretaria.escolavirtual.gov.br/

	DocumentRoot /opt/secretaria-escolavirtual/public/

	<Directory /opt/secretaria-escolavirtual/public/>
		Options -Indexes 
		AllowOverride All
		Require all granted
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/secretaria.escolavirtual.gov.br-error.log

	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/secretaria.escolavirtual.gov.br-access.log combined

</VirtualHost>
</pre>
<pre>
<VirtualHost *:443>

	ServerAdmin	bruno.pontes@enap.gov.br
	ServerName 	secretaria.escolavirtual.gov.br

	DocumentRoot 	/opt/secretaria-escolavirtual/public
	
	<FilesMatch ".+\.ph(p[345]?|t|tml)$">
		SetHandler "proxy:unix:/run/php/php7.0-fpm.secretaria.escolavirtual.gov.br.ssl.sock|fcgi://localhost"
	</FilesMatch>

	<Directory /opt/secretaria-escolavirtual/public/>
	        Options -Indexes 
        	AllowOverride All
        	Require all granted
	</Directory>

	#   SSL Engine Switch:
	#   Enable/Disable SSL for this virtual host.
	SSLEngine on

	#   A self-signed (snakeoil) certificate can be created by installing
	#   the ssl-cert package. See
	#   /usr/share/doc/apache2.2-common/README.Debian.gz for more info.
	#   If both key and certificate are stored in the same file, only the
	#   SSLCertificateFile directive is needed.
	SSLCertificateFile      /etc/ssl/certs/ssl-cert-snakeoil.pem
	SSLCertificateKeyFile   /etc/ssl/private/ssl-cert-snakeoil.key

	ErrorLog ${APACHE_LOG_DIR}/secretaria.escolavirtual.gov.br-ssl-error.log

	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/secretaria.escolavirtual.gov.br-ssl-access.log combined

</VirtualHost>
</pre>