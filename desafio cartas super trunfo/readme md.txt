# 🃏 Super Trunfo - Desafio

Este é um template para desenvolver o jogo **Super Trunfo**.

## 🚀 Como usar

1. Clone ou baixe este repositório.
2. Abra o `index.html` em um navegador ou rode em servidor local.
3. Edite o arquivo `cartas.json` para adicionar/remover cartas ou alterar atributos.
4. Implemente funcionalidades no `script.js`.
5. Altere o estilo em `styles.css` se quiser personalizar.

## 🎯 Regras básicas

- Duas cartas são sorteadas: uma para o jogador e outra para a máquina.
- O jogador escolhe um atributo da sua carta para competir.
- A carta da máquina tem o mesmo atributo comparado.
- Quem tiver maior valor no atributo vence a rodada.
- Mostra-se a carta da máquina e o resultado.

## 💡 Possíveis evoluções

- Modo multiplayer ou jogador vs jogador.
- Salvar pontuação ou progresso.
- Animações e efeitos visuais das cartas.
- Baralho customizável pelo usuário.

## 🧪 Exemplo de carta

```json
{
  "nome": "Goku",
  "imagem": "https://link-da-imagem.png",
  "atributos": {
    "forca": 100,
    "velocidade": 90,
    "inteligencia": 80
  }
}