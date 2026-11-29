# 1 como o projeto funciona

o projeto funciona na linguagem python junto a um SQlite puro e a extensão do SQlite Viewer sem
framework.
neste codigo é usado um `CRUD` que serve para fazer um sistema com a capacidade de criar,ler,atualizar
e remover/excluir informações em um banco de dados integrado ao python por meio de varias funções do
arquivo `app.py` que leem e avaliam as informações que o usuario colocou, como se o id é um digito e não
um texto por exemplo, junto ao arquivo `crud.py` que roda funções para o CRUD.

## como é usado o CRUD no programa

por meio deste CRUD será possivel cadastrar vagas de estagios, com o nome da empresa da vaga,
telefone dele com o DDD 19, porque o sistema apenas aceita este DDD e o título da vaga de estagio.
neste sistema também é possivel consultar as vagas já escritas por meio do ID,atualizar para os
cadastros que ja foram feitos anteriormente listar todas as vagas que ja haviam sido cadastradas e também
com a possibilidade de remover alguma vaga.

### Como que é o caminho que o dado percorre com um novo cadastro feito por um usuario do terminal até o arquivo`vagas.db`

Por meio das funções feitas no arquivo `app.py` podemos cadastrar uma vaga de forma completa e com
leituras delas para que não sejam
cadastrados vagas de forma errada.

Para cadastrar uma vaga o usuario deve excutar a função `cadastrar()` do programa em que nela os dados
escritos serão levados para uma outra função chamada `ler_dados()` que irá recebe-los pelos inputs do
usuario.

depois dessas duas funções novamente a função `cadastrar()` sera usada, agora para chamar a função
`criar_vaga` do arquivo `crud,py` que irá pegar os dados que o usuario colocou sobre a vaga e gravar
a nova vaga com um novo id que será gerado, isso acontece por meio do insert into na tabela do sql que se
chama vaga.

um id é gerado pelo AUTOINCREMENT é sempre um diferente dos outros registros do sqlite e um commit() que confirma os dados, após isso os dados ficam no `vagas.db`.

### Qual o papel de cada arquivo do programa

O `app.py` serve para apresentar as opções que o usuario pode utilizar,como o cadastrar,listar e
detalhar por exemplo,e cada opção apresenta uma função que chama as funções do arquivo `crud.py`
para podermos cadastrar uma nova vaga por exemplo.

o `crud.py` é o arquivo que apresenta as funções necessárias para rodar o CRUD, ou seja, pode cadastrar
listar,detalhar,atualizar ou remover no banco de dados do programa, as funções do crud.py são chamadas
pelas do app.py como a função `detalhar()` que nela chama a função `detalhar_vaga()` do crud.py, por
exemplo.

Os arquivos de script SQL funcionam para a definição da estrutura do banco de dados,criação de suas
tabelas e as restrições para as informações inseridos pelos usuarios, e alguns comandos do proprio SQl
 como o select.

`schema.sql` é responsavel pela criação da tabela caso ela não exista, além de colocar restrições como o
texto do nome da empresa ter no mínimo 3 letras e o text not null para que não tenha cadastros sem
titulo por exemplo.

`exercicios.sql` é um arquivo SQL que apresenta alguns exercicios de SQL, além de mostrar alguns
comandos como o insert into e o select.

`dados_exemplos.sql` é um arquivo SQL com alguns dados de exemplos para executar o arquivo app.py.

## 2 exemplo em execução

Para começar o exemplo prático primeiramente eu rodei o projeto no terminal por meio do:

python src/app.py

### Passo 1:Cadastro da primeira vaga

Este primeiro passo irá servir para inserir a primeira vaga de exemplo no banco de dados por meio do
crud.py utilizando as funções do cadastro sendo elas `cadastrar()`,`ler_dados()` do app.py e a função do
crud.py `criar_vaga()` após isso o programa irá mostrar o id e a vaga que foi cadastrada.

![Cadastro da primeira vaga](imagens/cadastro1.png)

### Passo 2:Cadastro da segunda vaga

Como a primeira este passo usa as mesma funções `cadastrar()`, `ler_dados()` do app.py e `criar_vagas()`
do crud.py para inserir no banco de dados o exemplo de cadastro e mostrar o id e a vaga cadastrada.

![Cadastro da segunda vaga](/imagens/cadastro2.png)

### Passo 3:Lista dos cadastros

agora por meio das opções eu irei listar todos os cadastros que foram feitos até o momento, isso
acontece por meio da função `listar()` do app.py que utiliza a variavel vagas e chama a função
`listar_vaga()` do arquivo crud.py que faz um select de todos os campos da tabela do banco de dados
retornando as vagas ordenadas pelo id por meio de um for que percorre as vagas.

![Lista dos cadastros do banco de dados](/imagens/listar_vaga.png)

### Passo 4:Atualizar um cadastro

Para este passo será usada a função `atualizar()` que chama a função `ler_id()` então o usuario digita o
id e se o id existir e for um digito a função `buscar_vaga()` do crud.py em que essa função faz um
select com o where sendo o id digitado e chama a função `atualizar_vaga()` também do crud.py que o
usuario colocará os novos dados e acontecerá um update pela função e uma função commit, dai a vaga será
atualizada.

![Atualizaçãode um dos cadastros](/imagens/atualizar_vaga.png)

### Passo 5:Remover um cadastro

este passo usa a função `remover()` que chama a função `ler_id()` que o usuario digita o id e se ele
existir for digito chama a função `remover_vaga()` do crud.py que utiliza um delete em que o where é o
id digitado pelo usuario após isso tera uma função commit e assim o cadastro é deletado.

![Remoção de um dos cadastros](/imagens/deletar_vaga.png)

## 3 explicação de uma função

tem a função `listar_vaga()` do crud.py que executa o comando do SQL `SELECT` e puxa os campos da tabela
sendo respectivamente o id,titulo,empresa e telefone ordenados pelo id e os dados selecionados voltam a
função listar do app.py que entram em uma variavel chamada vagas e após isso cada vaga é percorrida por
meio de um for que é `for vaga in vagas` e imprimido pelo `mostrar(vaga)` no terminal.

Os valores não podem ser colados como texto, pois isso deixa uma vulnerabilidade de ataque por meio de
SQL injection, por isso é usado o marcador `?` e passamos valores separados para evitar este tipo de
ataque.

## 4 encontrando o easter egg 🥚

### onde está o easter egg e como ele funciona no programa

na parte do campo da empresa da tabela do banco de dados no `schema.sql` tem o CHECK (length(empresa) >=
3) que faz com que o nome da empresa tenha pelo menos 3 letras, tem também na parte do numero da empresa
CHECK (telefone LIKE '19%') que apenas aceita os números que tenha 19 no começo deles.

### o que acontece se a regra da aplicação for violada

Se o usuario for cadastrar uma nova vaga e colocar apenas duas letras no nome da empresa por exemplo,
irá aparecer uma mensagem com o erro , no caso `CHECK constraint failed: length(empresa>=3` indicando
que o nome da empresa não tem três letras ou se ele não colocar o número da empresa sem o 19 no
começoirá aparecer a mensagem de erro  `CHECK constraint failed: telefone LIKE '19%'` que fala que o
 número não começa com 19.

### por que vale a pena ter esse tipo de regra no próprio banco?

é importante para manter essas restrições nos próprios bancos de dados, pois se um dado for inserido de
um programa externo o banco irá manter sua organização e impedir que dados que estiverem errados sejam
inseridos no banco de dados sendo também uma alternativa boa porque seria mais comum ter um erro no
código do app.py por exemplo do que no banco de dados.