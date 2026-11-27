# Sistema de Anotações

Aplicação web simples para **cadastrar, listar e excluir anotações pessoais**, feita para a disciplina de Programação Web (tema: armazenamento de dados no navegador). Os dados ficam salvos no `localStorage`, então continuam disponíveis depois de atualizar a página ou fechar o navegador.

## Funcionalidades

- Cadastro de anotações com título e descrição
- Identificador único para cada anotação (`Date.now()`)
- Listagem automática das anotações ao abrir a página
- Exclusão de uma anotação específica
- Mensagem "Nenhuma anotação cadastrada." quando a lista está vazia
- Persistência dos dados no navegador

## Tecnologias

- HTML5
- CSS3
- JavaScript (Web Storage API: `localStorage`, `JSON.stringify()` e `JSON.parse()`)

## Como usar

1. Baixe ou clone o repositório:
   ```bash
   git clone https://github.com/italocodess/sistema-de-anota-es.git
   ```
2. Abra o arquivo `index.html` no navegador (dois cliques nele).
3. Preencha título e descrição e clique em **Adicionar anotação**.
4. Use o botão **Excluir** para remover uma anotação.

Não precisa instalar nada nem rodar servidor.

## Como funciona

As anotações são guardadas como um array de objetos na chave `anotacoes` do `localStorage`:

```json
[
  { "id": 1764234120000, "titulo": "Estudar JavaScript", "descricao": "Revisar Storage e JSON" }
]
```

| Função | O que faz |
| --- | --- |
| `obterAnotacoes()` | Lê o JSON salvo e devolve o array (ou `[]` se não houver nada) |
| `salvarAnotacoes()` | Converte o array em JSON e grava no `localStorage` |
| `adicionar()` | Cria uma anotação com id único e salva |
| `excluir(id)` | Remove a anotação com o id informado usando `filter()` |
| `listar()` | Desenha as anotações na tela ou mostra a mensagem de lista vazia |

## Como conferir os dados salvos

1. Abra o DevTools com **F12**.
2. Vá em **Application** (Chrome/Edge) ou **Armazenamento** (Firefox).
3. Em **Local Storage**, selecione o endereço da página e veja a chave `anotacoes`.

## Observações

- Os dados ficam apenas no navegador usado e não são sincronizados entre dispositivos.
- O `localStorage` não deve ser usado para senhas ou informações confidenciais.

## Autor

Italo ([@italocodess](https://github.com/italocodess)) — Sistemas de Informação, IFMG – Campus São João Evangelista.
