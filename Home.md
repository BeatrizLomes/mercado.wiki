/*
 *  Define a estrutura do objeto PRODUTO
 *  Propriedades:
 *     - codigo 	 = codigo do produto
 *     - nome 		 = nome do produto
 *     - preco 		 = preço unitário do produto
 */
function Produto(codigo, nome, preco){
	this.codigo = codigo;
	this.nome = nome;
	this.preco = preco;
}

/*
 *  Define a estrutura do objeto PEDIDO
 *  Propriedades:
 *     - codigo 	 = codigo do pedido
 *     - produtos 	 = lista dos produtos comprados
 *     - quantidades = lista das quantidades compradas de cada produto
 *     - total 		 = valor total do pedido
 *  Métodos:
 *     - adicionarProduto()	= adiciona um novo produto no pedido
 *     - fechar()			= fecha o pedido e calcula o valor total
 *     - isVazio()			= verifica se foi comprado alguma coisa
 */
function Pedido(){
	if(lista_pedidos.length > 0){
		this.codigo = lista_pedidos.last().codigo + 1;
	}else{
		this.codigo = 1;
	}
	this.produtos = new Array();
	this.quantidades = new Array();
	this.total = 0.0;

	this.adicionarProduto = function(produto, quantidade){
		this.produtos.push(produto);
		this.quantidades.push(quantidade);
	};

	this.fechar = function(){
		this.total = 0.0;

		for (var i = 0; i < this.produtos.length; i++) {
			this.total += this.produtos[i].preco * this.quantidades[i];
		}

		return this.total;
	};

	this.isVazio = function(){
		if(this.produtos.length > 0){
			return false;
		}else{
			return true;
		}
	};
}


// Lista que contem todos os produtos disponíveis para venda
var lista_produtos = new Array();
// Lista que contem todos os pedidos
var lista_pedidos = new Array();
// Contador de itens do carrinho de compras
var numero_item_carrinho = 0;






/*
 *  Função para criar os produtos que serão mostrados para o usuário
 */
function criar_produtos(){
	/*  Defina a sua lista de Produto.
	 *  Use o seguinte exemplo:
	 *         lista_produtos.push(new Produto(1, 'Refrigerante', 4.00));
	 *
	 *  Crie quantos produtos achar necessário!
	 */

	 lista_produtos.push(new Produto(1, 'X-Humbertinho', 30.00));
	 lista_produtos.push(new Produto(2, 'X-Kariminha', 50.00));
	 lista_produtos.push(new Produto(3, 'X-Fabizinha', 49.99));
	 lista_produtos.push(new Produto(4, 'X-SACHATO', 0.001));
	 lista_produtos.push(new Produto(5, 'X-RE_BRIZADINHA', 20.00));

}




/*
 *  Função para gerar a lista de opções dos produtos:
 *       <option value="1">Coca-Cola</option>
 */
function imprimir_lista_opcoes_produto(){

	 for (var i = lista_produtos.length - 1; i >= 0; i--) {
	 	/*  Colocar os produtos dinâmicamente aqui com as funções de manipulação do DOM
	 	 *  Código : lista_produtos[i].codigo
	 	 *  Nome do produto : lista_produtos[i].nome
	 	 *
	 	 * Utilize a lista "lista_produtos" que contém os produtos criados para gerar as opções
	 	 *
	 	 *  1. Criar uma nova opção (OPTION) para lista de seleção
		 *  2. Adicionar o atributo VALUE com o código do produto na opcão criada (VALUE="3")
		 *  3. Adicionar o nome do produto na opção criada
		 *  4. Adicionar a opção criada na lista de seleção do HTML que tem o ID="cod_produto"
	 	 */
	  var opcao = document.createElement("option");
	 	 opcao.value = lista_produtos[i].codigo;
	 	 var nome_produto = document.createTextNode(lista_produtos[i].nome);
	 	 opcao.appendChild(nome_produto);
	 	 document.getElementById('cod_produto').appendChild(opcao);


	 }
}



/*  
 *  Função para limpar a tabela Carrinho de Compras
 */
function limpar_carrinho_compras(pedido){
	/*
	 * Incluir código para limpar a tabela do carrinho de compras.
	 * Lembre de limpar apenas o corpo da tabela, ou seja, o cabeçalho não
	 * deve ser excluído.
	 * Para isso utilize o ID="carrinho-lista-produtos"
	*/

	var elementos_carrinho = document.getElementById('carrinho-lista-produtos');
	elementos_carrinho.innerHTML = "";



}


/*  
 *  Função para atualizar o valor total dos pedidos na tabela Lista de Pedidos
 *  Essa função recebe um único parâmetro:
 *  total = valor numérico real que representa o valor total dos pedidos
 */
function atualizar_total_pedidos(total){
	/*
	 *  1. Recupere a célula que contém o valor total da tabela Lista de Pedidos
	 *  2. Atualize o valor dessa célula para conter o total
	 */

	var  total_geral_vendas= document.getElementById('total-geral-vendas');
	total_geral_vendas.innerHTML = total;
	 



}


/*  
 *  Função para DESBLOQUEAR todos os campos do formulário
 *  para que o usuário possa inserir um novo produto no pedido.
 */
function desbloquear_formulario(pedido){
	/*
	 *  Incluir um código para DESBLOQUEAR todos os campos do formuário.
	 *  1. Produto: Caixa de seleção
	 *  2. Quantidade: Caixa de texo
	 *  3. Inserir Produto: botão
	 *  4. Finalizar Pedido: botão
	 */
	
	 	var produto = document.getElementById('cod_produto');
	 	produto.disabled = false;

	 	var quantidade = document.getElementById('quantidade');
	 	quantidade.disabled = false;

	 	var inderir_produto = document.getElementById('btn_inserir');
	 	inderir_produto.disabled = false;

	 	var finalizar_produto = document.getElementById('btn_fechar_pedido');
	 	finalizar_produto.disabled = false;
	


	 /*
	  *  Bloquear o botão "Inserir Novo Pedio" para que o usuário finalize 
	  *  o pedido ante de incluir um novo.
	  */


	  var iniciar_novo_pedido = document.getElementById('btn_iniciar_pedido');
	  iniciar_novo_pedido.disabled = true;



}



/*  
 *  Função para BLOQUEAR todos os campos do formulário
 *  para que o usuário NÃO possa inserir um novo produto no pedido.
 */
function bloquear_formulario(pedido){
	/*
	 *  Incluir um código para BLOQUEAR todos os campos do formuário.
	 *  1. Produto: Caixa de seleção
	 *  2. Quantidade: Caixa de texo
	 *  3. Inserir Produto: botão
	 *  4. Finalizar Pedido: botão
	 */
	 var produto = document.getElementById('cod_produto');
	 	produto.disabled = true;

	 	var quantidade = document.getElementById('quantidade');
	 	quantidade.disabled = true;

	 	var inderir_produto = document.getElementById('btn_inserir');
	 	inderir_produto.disabled = true;

	 	var finalizar_produto = document.getElementById('btn_fechar_pedido');
	 	finalizar_produto.disabled = true

	 /*
	  *  Desbloquear o botão "Inserir Novo Pedio" para que o usuário possa 
	  *  adicionar um novo.
	  */

	var iniciar_novo_pedido = document.getElementById('btn_iniciar_pedido');
	  	iniciar_novo_pedido.disabled = false;


}



/*  Função para gerar uma tabela com as informações do pedido
 *  Essa função recebe um único parâmetro:
 *  pedido = objeto Pedido com as informações do pedido
 */
function gerar_info_pedido(pedido){
	/*
	 * Incluir código para gerar a tabela de itens comprados, valor unitário
	 * quantidade e valor total.
	 *
	 * A tabela deve ter o atributo class com o valor "table table-striped"
	 *        <table class="table table-striped"> ... </table>
	 *
	 *
	 *  1. Criar uma nova tabela (TABLE) para armazenar as informações do pedido
	 *  2. Criar uma nova linha (TR) para ser adicionada na tabela criada
	 *  3. Criar uma célula (TD) para conter um contador do item comprado (1, 2, 3, 4, 5, ....)
	 *  4. Criar uma célula (TD) para conter o código do produto comprado
	 *  5. Criar uma célula (TD) para conter o nome do produto comprado
	 *  6. Criar uma célula (TD) para conter o preço unitário do produto comprado
	 *  7. Criar uma célula (TD) para conter a quantidade que foi comprada do produto
	 *  8. Criar uma célula (TD) para conter o total comprado do produto (quantidade * preço unitário)
	 *  9. Incluir as células na linha
	 *  10. Adicionar a linha da tabela gerada
	*/

	//criação tabela
	var tabela = document.createElement('table');
	tabela.setAttribute("class","table table-striped");

	for(i in pedido.produtos){
		//criação linha
		var linha = document.createElement('tr');

		//coluna 1 contador do item comprado
		var col1 = document.createElement('td');
		var contador_item = document.createTextNode(i);
		col1.appendChild(contador_item);
		linha.appendChild(col1);

		//coluna 2 codigo produto comprado
		var col2 = document.createElement('td');
		var codigo_produto = document.createTextNode(pedido.produtos[i].codigo);
		col2.appendChild(codigo_produto);
		linha.appendChild(col2);

		//coluna 3 nome do produto comprado
		var col3 = document.createElement('td');
		var nome_produto = document.createTextNode(pedido.produtos[i].nome);
		col3.appendChild(nome_produto);
		linha.appendChild(col3);

		//coluna 4 preco unitario
		var col4 = document.createElement('td');
		var preco_unitario_produto = document.createTextNode(pedido.produtos[i].preco);
		col4.appendChild(preco_unitario_produto);

		//coluna 5 quantidade comprada produto
		var col5 =   document.createElement('td');
		var quantidade_comprada_produto =  document.createTextNode(pedido.quantidades[i]);
		col5.appendChild(quantidade_comprada_produto);
		linha.appendChild(col5);

		//coluna 6 total comprado do produto
		var col6 =   document.createElement('td');
		var total_comprado_produto = document.createTextNode(Number(pedido.produtos[i].preco)*Number(pedido.quantidades[i]));
		col6.appendChild(total_comprado_produto);
		linha.appendChild(col6);


		tabela.appendChild(linha);

	}
	







	/*  RETORNE a variável que contém o elemento da tabela que você criou
	 *  Exemplo:
	 *  return tabela_produtos_pedido;
	 */

	 return tabela;




}

/*  Função para criar uma linha da tabela Carrinho de Compras com
 *  o valor total da compra.
 *  Essa função recebe um único parâmetro:
 *  total = valor numérico real que representa o valor total do pedido
 */
function inserir_total_pedido_no_carrinho(total){
	/*  1. Criar uma nova linha (TR) para ser adicionada na tabela Carrinho de compras
	 *  2. Criar uma célula (TD) para conter o texto: "Total do Pedido"
	 *  3. Criar uma célula (TD) para conter o valor total do pedido
	 *  4. Incluir as células na linha
	 *  5. Adicionar a linha da tabela que está no código HTML
	 *
	 *
	 *  OBS: Não esqueça que o valor total deve ficar na última coluna da tabela!
	 *
	 */


	 //linha da 	
	 var linha = document.createElement('td');



}



/*  Função para criar as linhas da tabela CARRINHO DE COMPRAS
 *  Essa função recebe três parâmetros:
 *  numero_item = valor numérico inteiro que representa o contador do item comprado
 *  produto = objeto Produto com as informações do produto comprado
 *  quantidade = valor numérico inteiro que representa a quantidade que foi comprada do produto
 */
function criar_item_tabela_carrinho_compras(numero_item, produto, quantidade){
	/*  1. Criar uma nova linha (TR) para ser adicionada na tabela Carrinho de Compras
	 *  2. Criar uma célula (TD) para conter um contador do item comprado 
	 *  3. Criar uma célula (TD) para conter o código do produto comprado
	 *  4. Criar uma célula (TD) para conter o nome do produto comprado
	 *  5. Criar uma célula (TD) para conter o preço unitário do produto comprado
	 *  6. Criar uma célula (TD) para conter a quantidade que foi comprada do produto
	 *  7. Criar uma célula (TD) para conter o total comprado do produto (quantidade * preço unitário)
	 *  8. Incluir as células na linha
	 *  9. Adicionar a linha no corpo da tabela que está no código HTML com ID="carrinho-lista-produtos"
	 */

	 var linha = document.createElement('tr');
	 //coluna 1 carrinho
	 var col1 = document.createElement('td');
	 var contador_item = document.createTextNode(numero_item);
	 col1.appendChild(contador_item);
	 linha.appendChild(col1);
	 //coluna 2 carrinho
	 var col2 = document.createElement('td');
	 var codigo_produto = document.createTextNode(produto.codigo);
	 col2.appendChild(codigo_produto);
	 linha.appendChild(col2);
	 //coluna 3 carrinho
	 var col3 = document.createElement('td');
	 var nome_produto = document.createTextNode(produto.nome);
	 col3.appendChild(nome_produto);
	 linha.appendChild(col3);
	 //coluna 4 carrinho
	 var col4 = document.createElement('td');
	 var valor_unitario_produto = document.createTextNode(produto.preco);
	 col4.appendChild(valor_unitario_produto);
	 linha.appendChild(col4);
	 //coluna 5 carrinho
	 var col5 = document.createElement('td');
	 var quantidade_comprada = document.createTextNode(quantidade);
	 col5.appendChild(quantidade_comprada);
	 linha.appendChild(col5);
	 //coluna 6 carrinho
	 var col6 = document.createElement('td');
	 var total_comprado_produto = document.createTextNode(Number(quantidade) * Number(produto.preco));
	 col6.appendChild(total_comprado_produto);
	 linha.appendChild(col6);


	 document.getElementById('carrinho-lista-produtos').appendChild(linha);



}


/*  Função para criar as linhas da tabela LISTA PEDIDOS
 *  Essa função recebe dois parâmetros:
 *  codigo = valor númerico inteiro que representa o código do pedido
 *  total = valor numérico real que representa o valor total do pedido
 */
function criar_item_tabela_lista_pedidos(codigo, total){
	/*  1. Criar uma nova linha (TR) para ser adicionada na tabela Lista de pedidos
	 *  2. Criar uma célula (TD) para conter o código do pedido
	 *  3. Criar uma célula (TD) para conter o valor total do pedido
	 *  4. Incluir as células na linha
	 *  5. Adicionar a linha da tabela que está no código HTML
	 *
	 *
	 *  A linha criada deve ter o seguinte código:
	 *
	 *  <tr><td><a data-toggle="modal" href="#modal-pedido-2">2</a></td><td>R$ 10.00</td></tr>
	 *
	 *  O número 2 representa o código do pedido que está na variável 'codigo'
	 *  que foi recebida por parâmetro.
	 *  O valor 10.00 representa o valor do pedido que está na variável 'total'
	 *  que foi recebida por parâmetro.
	 */
	 var linha = document.createElement('tr');
	 //coluna 1
	 var col1 = document.createElement('td');
	 var link = document.createElement('a');
	 link.setAttribute("data-toggle","modal");
	 link.setAttribute("href","#modal-pedido-2");
	 var codigo_pedido = document.createTextNode(codigo);
	 link.appendChild(codigo_pedido);
	 col1.appendChild(link);
	 linha.appendChild(col1);
	 // coluna 2
	 var col2 = document.createElement('tr');
	 var var_total_pedido = document.createTextNode(total);
	 col2.appendChild(var_total_pedido);
	 linha.appendChild(col2);


 document.getElementById('lista-pedidos').appendChild(linha);





}

