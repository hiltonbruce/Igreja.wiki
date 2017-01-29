##Sistema para Igrejas Evangélicas  

A princípio a aplicação foi desenvolvida para funcionar a partir de um servidor de Web baseado no Linux Debian, PHP, MySQL e Apache2  

## Pré-Requisito  
Deve ser instalado a biblioteca php-db pertencente a Pear, comando apt-get install php-db (no Debian e derivados), para conexão do Banco de Dados  
O arquivo "func_class/constantes.bkp.php" e um exemplo de configuração básica de algumas variáveis e você deve usá-lo para para criar outro no mesmo local, configurando de acordo com seu sistema, salvando como "constantes.php", a seguir a explicação de algumas constantes que estão neste script:
* DBUSER - Usuário de acesso ao banco de dados;  
* DBPASS - Senha de acesso ao banco de dados;
* SECTOR_QUANT - Quantidade de divisões geográficas da igreja. Ex. Sede e congregação 20 (Setor I), congregação 1, 2, 3 e 4 (Setor II);
* MSGCARTAO - Mensagem que aparecerá na parte frontal do cartão de membro; 
* PROVMISSOES - Percentual que será provisionado de  todas as contribuições relativas a missões, Ex. 0.4 (40%);
* DESPMISSOES - Código da conta de despesa da provisão de missões, valor zero para não ter o provisionamento;
* PROVCONVENCAO -Percentual que será provisionado de todas as contribuições, exemplo 0.1 (10%), exceto missões e receitas não operacionais, destinado a convenção estadual, valor zero para não ter o provisionamento;
* DESPCONVENCAO - Código da conta de despesa da provisão da Convenção estadual;  

Na pasta Banco/Banco/BD_Install_[Ano]_[mês]_[dia].php você encontrará o script para criação do banco de dados que também criará o usuário 111.111.111-11 e senha 123, como usuário "desenvolvedor"