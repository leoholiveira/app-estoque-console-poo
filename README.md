# Aplicação de gestão de estoque (console)

Aplicação de linha de comando em Ruby para **cadastrar produtos**, **consultar o inventário** e **registrar retiradas de estoque**, organizada em camadas (apresentação, domínio e infraestrutura) e com persistência em arquivo.

## Requisitos

- **Ruby** 3.4.4 (definido no `Gemfile`)
- **Bundler** (para instalar dependências)

## Instalação

Na raiz do projeto:

```bash
bundle install
```

Isso instala a gem `terminal-table`, usada para formatar tabelas no console.

## Como executar

Na raiz do projeto (o mesmo diretório em que está o `init.rb`):

```bash
ruby init.rb
```

O programa inicia o menu interativo e aguarda entrada pelo teclado (`stdin`).

## Funcionalidades

| Opção | Descrição |
|-------|-----------|
| **1** | **Cadastro de produtos** — pede nome, descrição, preço e quantidade em estoque; gera um identificador numérico (`id`) com base no tempo e grava o registro. |
| **2** | **Lista de produtos** — mostra todos os produtos em uma tabela (ID, nome, descrição, preço, quantidade). |
| **3** | **Retirada do estoque** — lista produtos, pede o ID e a quantidade a retirar e atualiza o estoque; permite repetir a busca se o ID não existir. |
| **4** | **Sair** — encerra a aplicação. |

Mensagens e menus usam cores ANSI no console (quando suportado) e limpeza periódica da tela (`clear` em Unix/macOS, `cls` no Windows).

## Estrutura do projeto

```
app_estoque_console_poo/
├── init.rb                 # Ponto de entrada: carrega módulos e chama iniciar_menu
├── Gemfile / Gemfile.lock  # Dependências Ruby
├── db/
│   ├── produtos.csv        # Dados usados pela aplicação (CSV)
│   └── produtos.json       # Exemplo alternativo (JSON; ver repositórios)
├── display/                # Camada de apresentação (console)
│   ├── menu.rb
│   ├── operacoes_de_tela.rb
│   └── servicos/
│       ├── cadastrar_produto.rb
│       ├── listar_produtos.rb
│       └── retirar_estoque.rb
├── dominio/
│   ├── entidades/produto.rb      # Entidade Produto (atributos: id, nome, descrição, preço, quantidade)
│   └── servicos/produto_servico.rb  # Orquestra leitura/gravação via repositório
└── infraestrutura/
    ├── csv_repositorio.rb
    └── json_repositorio.rb
```

## Documentação técnica

### Fluxo geral

1. **`init.rb`** faz `require_relative` dos arquivos necessários e invoca `iniciar_menu` (definido em `display/menu.rb`).
2. O **menu** encaminha cada opção para as funções em `display/servicos/`, que pedem dados ao usuário e chamam **`ProdutoServico`** com um repositório concreto e o caminho do arquivo.
3. **`ProdutoServico`** (`dominio/servicos/produto_servico.rb`) converte dados em instâncias de **`Produto`** e delega leitura/gravação a **`CsvRepositorio`** ou **`JsonRepositorio`**.

### Persistência

- Por padrão, o código das telas usa **`CsvRepositorio`** com **`db/produtos.csv`**.
- Há linhas comentadas que alternam para **`JsonRepositorio`** e **`db/produtos.json`**: para usar JSON, descomente essas linhas e comente as equivalentes ao CSV nos arquivos `cadastrar_produto.rb`, `listar_produtos.rb` e `retirar_estoque.rb`.

Formato lógico de cada produto (campos):

- `id` — inteiro  
- `nome`, `descricao` — texto  
- `preco` — número  
- `quantidade` — inteiro (estoque)

### Dependências externas

- **`terminal-table`** — tabelas alinhadas no console (`listar_produtos`, `retirar_estoque`).
- Bibliotecas da stdlib: **`csv`** e **`json`** nos repositórios correspondentes.

---

Projeto educativo (OOP e separação em camadas), adequado a exercícios de Ruby e gestão de dados em arquivo.
