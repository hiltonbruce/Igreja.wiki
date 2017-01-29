##Sistema para Igrejas Evangélicas  

A princípio a aplicação foi desenvolvida para funcionar a partir de um servidor de Web baseado no Linux Debian, PHP, MySQL e Apache2  

## Pré-Requisito  
Deve ser instalado a biblioteca php-db pertencente a Pear, comando apt-get install php-db (no Debian e derivados), para conexão do Banco de Dados  
O arquivo "func_class/constantes.bkp.php" e um exemplo de configuração básica de algumas variáveis e você deve usá-lo para para criar outro no mesmo local, configurando de acordo com seu sistema, salvando como "constantes.php", a seguir a explicação de algumas constantes que estão neste script:
* DBUSER - Usuário de acesso ao banco de dados;  
* DBPASS - Senha de acesso ao banco de dados;
* SECTOR_QUANT - Quantidade de divisões geográficas da igreja. Ex. Sede e congregação (Setor I), congregação 1, 2, 3 e 4 (Setor II);

