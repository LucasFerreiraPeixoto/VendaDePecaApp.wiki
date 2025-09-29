Welcome to the VendaDePecaApp wiki!

🗂️ Estrutura do código

O sistema foi dividido em camadas:

Persistência → leitura e gravação dos arquivos de dados.

Dados (structs) → definição das entidades Peça e Venda.

Lógica de negócio → regras de cadastro, consulta, impressão e venda.

Interface com o usuário → menus interativos no console.
=========================================================================================================================================================

🖥️ Fluxo de uso

Ao iniciar, o sistema carrega (ou cria) os arquivos de registro.

O usuário acessa o menu principal, podendo:

Cadastrar peças

Realizar vendas

Consultar/excluir peças

Imprimir relatórios

Alterações ficam registradas automaticamente nos arquivos de texto.

Ao finalizar, o sistema exibe uma mensagem de encerramento.
