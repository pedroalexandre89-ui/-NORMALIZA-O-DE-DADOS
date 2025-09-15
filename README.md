-- Criação do Banco de Dados
CREATE DATABASE IF NOT EXISTS LojaPedidos;
USE LojaPedidos;

-- ==========================
-- TABELA CLIENTES
-- ==========================
CREATE TABLE Clientes (
    ClienteID INT PRIMARY KEY,
    NomeCliente VARCHAR(100) NOT NULL,
    EnderecoEntrega VARCHAR(200) NOT NULL
);

-- ==========================
-- TABELA PRODUTOS
-- ==========================
CREATE TABLE Produtos (
    ProdutoID INT PRIMARY KEY,
    NomeProduto VARCHAR(100) NOT NULL,
    PrecoUnitario DECIMAL(10,2) NOT NULL
);

-- ==========================
-- TABELA PEDIDOS
-- ==========================
CREATE TABLE Pedidos (
    PedidoID INT PRIMARY KEY,
    ClienteID INT NOT NULL,
    FOREIGN KEY (ClienteID) REFERENCES Clientes(ClienteID)
);

-- ==========================
-- TABELA ITENS DO PEDIDO
-- ==========================
CREATE TABLE ItensPedido (
    ItemPedidoID INT PRIMARY KEY AUTO_INCREMENT,
    PedidoID INT NOT NULL,
    ProdutoID INT NOT NULL,
    Quantidade INT NOT NULL,
    FOREIGN KEY (PedidoID) REFERENCES Pedidos(PedidoID),
    FOREIGN KEY (ProdutoID) REFERENCES Produtos(ProdutoID)
);

-- ==========================
-- INSERÇÃO DE DADOS
-- ==========================

-- CLIENTES
INSERT INTO Clientes (ClienteID, NomeCliente, EnderecoEntrega) VALUES
(101, 'João Silva', 'Rua A, 123'),
(102, 'Maria Souza', 'Rua B, 456'),
(103, 'Ana Lima', 'Rua C, 789');

-- PRODUTOS
INSERT INTO Produtos (ProdutoID, NomeProduto, PrecoUnitario) VALUES
(201, 'Livro A', 20.00),
(202, 'Livro B', 30.00),
(203, 'Livro C', 25.00);

-- PEDIDOS
INSERT INTO Pedidos (PedidoID, ClienteID) VALUES
(1, 101),
(2, 102),
(3, 103);

-- ITENS DO PEDIDO
INSERT INTO ItensPedido (PedidoID, ProdutoID, Quantidade) VALUES
(1, 201, 2),
(2, 202, 1),
(3, 203, 3);
