
1. ID do Cliente (chave primária)
2. Nome
3. Sobrenome
4. Endereço
5. Cidade
6. Estado
7. CEP
8. Telefone
9. E-mail
10. Data de Nascimento

Estoque

1. ID do Estoque (chave primária)
2. ID da Peça (chave estrangeira)
3. Quantidade em Estoque
4. Localização no Estoque
5. Data de Entrada
6. Data de Saída
7. Preço de Custo
8. Preço de Venda

Peças

1. ID da Peça (chave primária)
2. Nome da Peça
3. Descrição da Peça
4. Categoria (chave estrangeira)
5. Preço de Custo
6. Preço de Venda
7. Fornecedor
8. Data de Fabricação

Categoria

1. ID da Categoria (chave primária)
2. Nome da Categoria
3. Descrição da Categoria

Pedidos

1. ID do Pedido (chave primária)
2. ID do Cliente (chave estrangeira)
3. Data do Pedido
4. Total do Pedido
5. Status do Pedido (pendente, enviado, entregue, etc.)
6. Forma de Pagamento

Pagamentos

1. ID do Pagamento (chave primária)
2. ID do Pedido (chave estrangeira)
3. Data do Pagamento
4. Valor do Pagamento
5. Forma de Pagamento (cartão de crédito, boleto, etc.)
6. Status do Pagamento (aprovado, recusado, etc.)

