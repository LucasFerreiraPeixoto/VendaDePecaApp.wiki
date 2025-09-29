# 📄 Página: Arquivos do Sistema

O sistema utiliza dois arquivos para persistência dos dados.

## 🔹 registroPecas.txt

Armazena todas as peças cadastradas.

Cada linha segue o formato:

Nome;Quantidade;Tipo;Preço;ID

## 🔹 registroVendas.txt

Armazena todas as vendas realizadas.

Cada linha segue o formato:

Nome;Quantidade;Tipo;Preço;ID;Data

## 🔹 Criação automática

Se os arquivos não existirem, o sistema cria automaticamente ao iniciar.