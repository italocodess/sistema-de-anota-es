# Web Storage — Etapas, Prática Guiada e Desafio

Projeto da disciplina de Programação Web (tema: armazenamento de dados no navegador). Em **um único arquivo HTML** (`index.html`) estão reunidos:

- as **Etapas 1 a 7** da aula (com botão para executar cada exemplo e ver a saída)
- o exemplo de **sessionStorage**
- a **Prática guiada** (lista de tarefas)
- o **Desafio** (sistema de anotações: cadastrar, listar e excluir)

Os dados ficam no `localStorage`, então continuam disponíveis depois de atualizar a página ou fechar o navegador.

## Conteúdo da página

| Seção | O que mostra |
| --- | --- |
| Etapa 1 | Salvar dados com `setItem()` |
| Etapa 2 | Recuperar dados com `getItem()` (e o retorno `null`) |
| Etapa 3 | Atualizar um valor (`setItem()` na mesma chave) |
| Etapa 4 | Remover dados com `removeItem()` e `clear()` |
| Etapa 5 | Converter com `JSON.stringify()` |
| Etapa 6 | Recuperar com `JSON.parse()` |
| Etapa 7 | Armazenar objetos |
| sessionStorage | Mesmos métodos, mas valendo só para a aba |
| Prática guiada | Lista de tarefas que persiste após recarregar |
| Desafio | Sistema de anotações com título, descrição e id único |

Um **painel fixo no rodapé** mostra em tempo real as chaves e valores do `localStorage`, igual à aba *Application → Local Storage* do DevTools.

## Funcionalidades do Desafio

- Cadastro de anotações com título e descrição
- Identificador único para cada anotação (`Date.now()`)
- Listagem automática ao abrir a página
- Exclusão de uma anotação específica (com `filter()`)
- Mensagem "Nenhuma anotação cadastrada." quando a lista está vazia
- Persistência após atualizar ou reabrir o navegador

## Tecnologias

- HTML5
- CSS3
- JavaScript (Web Storage API: `localStorage`, `sessionStorage`, `JSON.stringify()` e `JSON.parse()`)

## Como usar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/italocodess/sistema-de-anota-es.git
   ```
2. Abra o arquivo `index.html` no navegador (dois cliques nele).
3. Nas Etapas, clique em **Executar** em cada bloco, na ordem, e acompanhe a saída e o painel do rodapé.
4. Use a Prática guiada e o Desafio normalmente.

Não precisa instalar nada nem rodar servidor.

## Como funciona o Desafio

As anotações são guardadas como um array de objetos na chave `anotacoes`:

```json
[
  { "id": 1764234120000, "titulo": "Estudar JavaScript", "descricao": "Revisar Storage e JSON" }
]
```

| Função | O que faz |
| --- | --- |
| `obterAnotacoes()` | Lê o JSON salvo e devolve o array (ou `[]` se não houver nada) |
| `salvarAnotacoes()` | Converte o array em JSON e grava no `localStorage` |
| `adicionarAnotacao()` | Cria uma anotação com id único e salva |
| `excluirAnotacao(id)` | Remove a anotação com o id informado usando `filter()` |
| `listarAnotacoes()` | Desenha as anotações na tela ou mostra a mensagem de lista vazia |

## Observações

- Os dados ficam apenas no navegador usado e não são sincronizados entre dispositivos.
- O botão `clear()` da Etapa 4 apaga **todo** o `localStorage` da página, inclusive as anotações.
- No slide da Prática guiada as funções se chamam `adicionar()` e `listar()`; aqui foram renomeadas (`adicionarTarefa()`, `listarTarefas()`) para não conflitar com o Desafio na mesma página.
- O `localStorage` não deve ser usado para senhas ou informações confidenciais.

## Autor

Italo ([@italocodess](https://github.com/italocodess)) — Sistemas de Informação, IFMG – Campus São João Evangelista.
