# 📄 Página: Cadastro de Peças

O cadastro de peças permite inserir novos produtos no estoque do sistema.

## 🔹 Como funciona?

O usuário escolhe a opção [1] Cadastrar Peça no menu principal.

O sistema solicita os seguintes dados:

Nome da peça

Quantidade

Tipo

Preço unitário

Código identificador (ID)

A peça é adicionada à lista em memória.

O sistema grava os dados no arquivo registroPecas.txt.

### 🔹 Estrutura salva no arquivo

Cada peça cadastrada é armazenada no formato:

Nome;Quantidade;Tipo;Preço;ID

---------------------------------------------------------------------------------------------------------------------------------------------------------
### Exemplo:

Filtro de Óleo;10;Motor;25,50;101
