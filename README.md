# Estudo de Caso: Casa Oliveira


### Itens Levantados
* Estoque
* Funcionário
* Vendas
* Itens Vendidos
* Pagamento
* Cliente
* Produtos

## Modelo Conceitual
<img src="modeloconceitual.png">

## Normalizações do banco de dados Casa Oliveira

### 1ª Normalização:
<img src="1-normalizacao-casa-oliveira.png">

### 2ª Normalização:
<img src="2-normalizacao-casa-oliveira.png">

### 4ª Normalização:
<img src="4-normalizacao-casa-oliveira.png">

## Modelo Lógico


<img src="modelo-logico-casa-oliveira.png">

## Modelo Lógico
### Modelo de Entidade Relacional(MER)

<img src="modelo-logico-mer.png">

## Modelo Físico de Banco de Dados
### scripit que gera o banco de dados
#### Formato SQL-Structure Query Language

#### Criação e seleção do banco de dados
    ```sql
    -- Comando para criar banco de dados. Utilizaremos o  cmando CREATE DATABASE
    create database casaoliveira;
    -- O comando USE, seleciona o banco de dados que deseja trabalhar 
    use casaoliveira;
    ```

#### Criação das tabelas do banco de dados
    ```sql
    -- Criação da tabela Clientes
    create table Cliente(
    id_clientes int auto_increment primary key not null,
    nome_completo varchar(150) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    telefone char(20),
    data_nascimento date not null,
    email varchar(100)
    );

    create table Funcionario(
    id_funcionario int auto_increment primary key not null,
    nome_funcionario varchar(100) not null,
    cpf int unique not null,
    endereco varchar(200) not null,
    telefone char(30)not null,
    estado_civil enum('Casado(a)','Solteiro(a)','Viuvo(a)','União Estável','Outros'),
    data_nascimento date not null,
    dependentes int not null,
    cargo char not null,
    turno int not null,
    salario decimal(7,2) not null,
    email varchar(100)
    );

    create table Produto(
    id_produto int auto_increment primary key not null,
    nome_produto varchar(50) not null,
    preco_custo decimal(8,2) not null,
    preco_venda decimal(6,2) not null,
    tipo_produto varchar(40) not null,
    marca varchar(40) not null,
    fornecedor varchar(255) not null
    );

    create table Estoque(
    id_estoque int auto_increment primary key not null,
    lote int not null,
    data_entrada date default current_timestamp not null,
    quantidade int not null,
    setor varchar(40) not null
    );

    create table Venda(
    id_venda int auto_increment primary key not null,
    data date default current_timestamp not null,
    cliente int not null, 
    funcionario int null,
    total decimal(8,2) not null
    );

    create table Item_Vendido(
    id_item_vendido int auto_increment primary key not null,
    quantidade int default 1 not null,
    venda int not null,
    codigo_produto int not null,
    desconto decimal(5,2),
    subtotal decimal(6,2) not null
    );

    create table Pagamento(
    id_pagamento int auto_increment primary key not null,
    bandeira varchar(20),
    forma_pagamento enum('Pix','Dinheiro','Crédito','Débito','Alimentação','Refeição'),
    data_hora datetime default current_timestamp not null,
    troco decimal(5,2),
    venda int not null
    );

    create table Lote(
    id_lote int auto_increment primary key not null,
    produtos int not null,
    data_de_validade date not null,
    data_de_fabricacao date not null
    );
    ```

#### Alteração das tabelas; Criação dos relacionamentos 
    ```sql
        /*
    Vmaos criar os relacionamentos enteras as tabelas .
    Começamos com  a tabela estoque, que faz relação com a tabela de lotes os dados trocados entre o campos de lotes(tabela primária) e  ido_lotes(tabela lotes).

    Alteramos a estrutura da tabelka estoque para adicionar uma chave estrangeira e, também uma restrição com um nome para o identificador do relacionamento.
    O comando 'add constraint' indica a adição da restrição do relacionamento seguido pelo nome da  restrição. 
    Veja que o foi adatado o padrão fk-> para identificar chave estrangeira e pk-> para identificar a chave primária, o comando 'foreing key' diz qual´o campo é chave estrangerira
    e  o comando 'references' indica qual é a tabela e o campo que é chave primaria
    */
    alter table estoque
    add constraint `fk_estoque_pk_lote`
    foreign key etsoque(`lote`)
    references lote(`id_lote`);


    ALTER TABLE venda
    ADD CONSTRAINT `fk_venda_pk_cliente`
    FOREIGN KEY venda(`cliente`)
    REFERENCES cliente(`id_clientes`);

    ALTER TABLE venda
    ADD CONSTRAINT `fk_venda_pk_funcionario`
    FOREIGN KEY venda(`funcionario`)
    REFERENCES funcionario(`id_funcionario`);

    ALTER TABLE item_vendido
    ADD CONSTRAINT `fk_item_vendido_pk_venda`
    FOREIGN KEY item_vendido(`venda`)
    REFERENCES venda(`id_venda`);

    /*
    Esse comando SQL faz o seguinte, de forma resumida:

    * **ALTER TABLE item\_vendido**: modifica a tabela chamada `item_vendido`.

    * **ADD CONSTRAINT `fk_item_vendido_pk_produto`**: 
    Adiciona uma restrição (constraint) com o nome `fk_item_vendido_pk_produto`.

    * **FOREIGN KEY (`codigo_produto`)**: 
    Define que a coluna `codigo_produto` da tabela `item_vendido` será uma **chave estrangeira**.

    * **REFERENCES produto(`id_produto`)**: 
    Essa chave estrangeira faz referência à coluna `id_produto` da tabela `produto`.

    📌 **Resumo**: Esse comando cria uma chave estrangeira na tabela `item_vendido`, 
    ligando a coluna `codigo_produto` à coluna `id_produto` da tabela `produto`, 
    garantindo integridade referencial entre as duas tabelas.

    */
    ALTER TABLE item_vendido
    ADD CONSTRAINT `fk_item_vendido_pk_produto`
    FOREIGN KEY item_vendido(`codigo_produto`)
    REFERENCES produto(`id_produto`);

    ALTER TABLE pagamento
    ADD CONSTRAINT `fk_pagamento_pk_venda`
    FOREIGN KEY pagamento(`venda`)
    REFERENCES venda(`id_venda`);

    ALTER TABLE lote
    ADD CONSTRAINT `fk_lote_pk_produto`
    FOREIGN KEY lote(`produtos`)
    REFERENCES produto(`id_produto`);
    ```

