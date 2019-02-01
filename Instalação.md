Para Servidores Debian 8
Instalar:
Apache2 ->     apt-get install apache2
PHP5 ->        apt-get install php5 (Não está, ainda, Compatível com PHP 7)
               apt-get install php-db
MySQL ->       apt-get install mysql-server
PHPMyAdmin ->  apt-get install phpmyadmin (opcional)

Cria Banco de Dados
mysql -u root -p
mysql> CREATE DATABASE assembleia;
mysql> CREATE USER 'igreja'@'localhost' IDENTIFIED BY 'SuaSenha';
GRANT CREATE,DELETE,INSERT,SELECT,UPDATE ON assembleia.* TO igreja@localhost;
GRANT DROP ON assembleia.transcheck TO igreja@localhost;

mysql> quit;
mysql -u root -p assembleia < assembleia/Banco/BD_Install_2017_01_28.sql

nano assembleia/func_class/constantes.bkp.php
Salvar como assembleia/func_class/constantes.php
