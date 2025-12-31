Deve ser instalada a biblioteca php-db pertencente a Pear, comando apt-get install php-db (no Debian e derivados), para conexão do Banco de Dados.

~~~
Por se tratar de uma versão antiga do PHP (5.6), não há mais suporte, acrescentei a biblioteca php-db, 
ela está "zipada" na pasta Banco (DB.zip), para instalação no ecossistema do XAMPP, deve ser descompactada 
dentro da pasta php/pear.
~~~

O arquivo "func_class/constantes.bkp.php" e um exemplo de configuração básica de algumas variáveis e você deve usá-lo para para criar outro no mesmo local, configurando de acordo com seu sistema, salvando como "constantes.php", a seguir a explicação de algumas constantes que estão neste script:
* DBUSER - Usuário de acesso ao banco de dados;  
* DBPASS - Senha de acesso ao banco de dados;
* SECTOR_QUANT - Quantidade de divisões geográficas da igreja. Ex. Sede e congregação 20 (Setor I), congregação 1, 2, 3 e 4 (Setor II);
* MSGCARTAO - Mensagem que aparecerá na parte frontal do cartão de membro; 
* PROVMISSOES - Percentual que será provisionado de  todas as contribuições relativas a missões, Ex. 0.4 (40%);
* DESPMISSOES - Código da conta de despesa da provisão de missões, valor zero para não ter o provisionamento;
* PROVCONVENCAO -Percentual que será provisionado de todas as contribuições, exemplo 0.1 (10%), exceto missões e receitas não operacionais, destinado a convenção estadual, valor zero para não ter o provisionamento;
* DESPCONVENCAO - Código da conta de despesa da provisão da Convenção estadual;  

Com o script Banco/BD_Install_[Ano]_[mês]_[dia].php você poderá criar o banco de dados e também o usuário 111.111.111-11 e senha 123, como usuário "desenvolvedor".  
As pastas "Igreja/img_membros/" e "Igreja/Banco/" devem ter permissão de escrita para o Apache(www-data).

<strong>Formatação de datas em português:</strong><br />
É utilizado a função **setlocale** e caso não funcione em seu ambiente,verifique em seu sistema, se está ativo o ISO-8859-1, que é o utilizado hoje atualmente neste sistema, logo em ambiente **Debian**,utilizando o usuário como **root**, você deverá remover comentário da linha, no arquivo '/etc/locale.gen', relativo a 'pt_PT ISO-8859-1' e para ativar imediatamente, após salvo, execute, também como **root**, o comando **locale-gen** e **service apache2 restart**.