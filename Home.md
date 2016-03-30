Welcome to the games-backend wiki!

Roadmap

MVP1 -> Somente a engine do jogo (backend).

MVP2 -> Frontend para renderização do jogo.

Fluxo Backend.

1. Jogador realiza requisição para listar jogos existentes.
2. API retorna a lista de jogos existentes.
3. Jogador realiza requisição para detalhar regras e comandos disponíveis para um jogo específico.
4. API retorna os detalhes do jogo selecionado.
5. Jogador realiza requisição para iniciar uma partida informando o id do tipo de jogo.
6. API retorna id da partida, id do primeiro jogador e estado inicial do jogo.
7. Segundo jogador realiza requisição para entrar na partida.
8. API retorna id do segundo jogador e estado inicial do jogo.
9. Primeiro jogador realiza requisição com a ação desejada.
10. API retorna o estado do jogo após a ação ser executada.
11. Segundo jogador realiza requisição com o estado atual do jogo.
12. API retorna o estado do jogo.
13. Segundo jogador realiza requisição com a ação a ser executada.
14. API retorna o estado do jogo.

... continua nesse loop enquanto o estado do jogo for diferente de finalizado.

O estado do jogo deverá conter os seguintes campos por padrão:

1. Id do jogo.
2. Id da partida.
3. Id do jogador 1.
4. Id do jogador 2.
5. Estado da partida (iniciada, em andamento, finalizada, vencedor).
6. Jogador esperado.

Endpoints:

GET: /raiz/listar-jogos

GET: /raiz/{id-do-jogo}

POST: /raiz/{id-do-jogo}/iniciar-partida

POST: /raiz/{id-do-jogo/{id-da-partida}/entrar-na-partida

POST: /raiz/{id-do-jogo/{id-da-partida}/jogar

GET: /raiz/{id-do-jogo/{id-da-partida}