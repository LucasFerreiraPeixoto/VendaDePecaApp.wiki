# 📄 Página: Venda de Peças

A venda permite registrar a saída de produtos do estoque.

## 🔹 Passos de uma venda

O usuário escolhe a opção [2] Realizar Venda.

O sistema solicita:

Nome da peça

Quantidade a ser vendida

O estoque é verificado:

Se não houver quantidade suficiente → o sistema informa.

Se houver → a venda é concluída e o estoque é atualizado.

## 🔹 Estrutura salva no arquivo

Cada venda é registrada no arquivo registroVendas.txt no formato:

Nome;Quantidade;Tipo;Preço;ID;Data

---------------------------------------------------------------------------------------------------------------------------------------------------------

### Exemplo:

Filtro de Óleo;2;Motor;25,50;101;2025-09-29 11:45:00

## 🔹 Saída no console

Ao concluir uma venda, o sistema exibe:

Venda de 2 unidade(s) do produto "Filtro de Óleo" realizada com sucesso!
Valor da venda atual de peças: R$ 51,00
Valor acumulado de vendas de peças: R$ 320,00