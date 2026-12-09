# 📝 CRUD com JavaScript

Lista de itens feita com **HTML e JavaScript puro**, com as quatro operações básicas de um sistema:
**criar, ler, editar e apagar** (CRUD).

Os dados ficam salvos no **localStorage** do navegador, então continuam lá mesmo depois de fechar a página.

## ✨ Funcionalidades

- **Criar:** digite um texto e clique em **Criar**.
- **Ler:** todos os itens salvos aparecem na lista ao abrir a página.
- **Editar:** mude o texto direto no campo e clique em **Editar**.
- **Apagar:** clique em **Deletar** e confirme.

## 🧠 Como o código está organizado

O `index.js` foi dividido em três partes:

| Parte | O que faz |
| --- | --- |
| Funções de "API" (`apiGet`, `apiPost`, `apiPut`, `apiDelete`) | Leem e gravam os dados no localStorage, imitando os métodos HTTP GET, POST, PUT e DELETE |
| Funções de tela (`renderData`, `handleCreate`, `handleUpdate`, `handleDelete`) | Montam a lista na página e respondem aos cliques |
| Inicialização (`init`) | Liga os botões e carrega os dados quando a página abre |

As funções de "API" devolvem **Promises**, como um `fetch` faria. Assim, dá para trocar o localStorage por um
servidor de verdade mudando só essas quatro funções.

## 💻 Tecnologias

- HTML
- JavaScript (DOM, Promises, localStorage)

## ▶️ Como rodar

Baixe o projeto e abra o arquivo `index.html` no navegador. Não precisa instalar nada.

## 👤 Autor

**Felipe Luan**, estudante de Engenharia de Software na FIAP.
[GitHub](https://github.com/Feluan) · [LinkedIn](https://linkedin.com/in/luanndev)
