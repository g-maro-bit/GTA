# Cidade X

Jogo 3D de navegador, de mundo aberto e inspirado em jogos de crime na cidade grande: você é um ladrão numa cidade com carros, motos, lojas e pedestres.

## 2 jogadores (um aparelho para cada)

1. No primeiro aparelho, toque em **👥 CRIAR SALA**. Aparece um código de 4 números.
2. No segundo, toque em **🔑 ENTRAR NA SALA**, digite o código e toque em ENTRAR. O jogo começa sozinho.
3. No primeiro, toque em **JOGAR**.

A cidade é uma só: o aparelho de quem criou a sala manda para o outro o trânsito, os pedestres e a hora do dia. Os dois veem os mesmos carros nos mesmos lugares. O amigo usa roupa azul, tem a placa AMIGO em cima e aparece no minimapa como uma seta azul. O carro que um está dirigindo fica trancado para o outro. Cada um tem a sua polícia, o seu dinheiro e as suas estrelas, mas você vê as viaturas que estão atrás do amigo.

**Instalar como aplicativo:** toque em **📲 INSTALAR APP** na tela inicial. No Android (Chrome) aparece o pedido de instalação. No iPhone/iPad (Safari) o botão explica o caminho: Compartilhar ⬆️ e depois Adicionar à Tela de Início.

Os aparelhos precisam de internet. A conexão é direta entre eles (WebRTC). O servidor público gratuito do PeerJS só serve para um aparelho achar o outro pelo código.

## Versão Brasília

**Tesourinhas:** a via entre as quadras não cruza o Eixo no nível da rua. Ela desce numa trincheira com muros de arrimo e passa por baixo dos viadutos do Eixão e dos dois Eixinhos. De cada lado do Eixão, duas rampas (uma ao norte, outra ao sul) sobem da trincheira e fazem a curva até o Eixinho, como as tesourinhas de Lucio Costa. As calçadas também passam por baixo, como as passagens de pedestres sob o Eixão. Os guarda-corpos impedem cair na trincheira.

A cidade agora é um trecho **inspirado na Asa Sul de Brasília** (não é cópia de nenhum lugar real), em escala real (1 unidade = 1 metro), com uns 620 x 620 m jogáveis:

- **Eixão** no meio: duas pistas de 3 faixas, sentido único cada uma, canteiro central com árvores e retornos nas pontas.
- **Eixinhos** W e L (2 faixas por sentido) e uma **via entre as quadras**, que cruza tudo.
- **4 superquadras** com cinturão de árvores, 12 blocos residenciais de 6 andares **sobre pilotis** (janelas em fita, faixas de pastilha, caixa de escada de **cobogó**), estacionamento e parquinho.
- **Comércio local** entre as quadras: blocos baixos com marquise, lojas no térreo e estacionamento na frente. As 20 lojas em que dá para entrar ficam aqui; as outras vitrines são de enfeite (padaria, farmácia...), com nomes genéricos.
- **6 residências** (Blocos A a F) nos prédios sobre pilotis, com a porta no núcleo do térreo: abre com lockpick.
- **Igreja modernista genérica** (abóbada de concreto, painel de azulejos e campanário) e a **praça** onde o ladrão começa.
- Ipês amarelos e rosas, gramado do cerrado e céu azul. Fora da faixa da polícia, mais superquadras de cenário.
- O trânsito, as viaturas e os pedestres seguem essa rede de vias: os carros respeitam a mão de cada pista, esperam nos cruzamentos e fazem curvas e retornos; a polícia calcula o caminho mais curto pelas vias até o ladrão e, quando chega perto, corta pelo gramado.

O traçado foi desenhado à mão, só com as ideias gerais da Asa Sul (sem dados do OpenStreetMap). O protótipo aprovado está em `prototipos/brasilia.html`.

- Pegue a arma (✋ PEGAR), renda pessoas na rua (🔫 RENDER): elas levantam as mãos, entregam o dinheiro e fogem.
- Botão da arma troca entre 👊 soco e 🔫 arma; 🏃 correr, 🧎 agachar, 🔓 abrir carro.
- Dirija carros em primeira pessoa (botão 👁 VISÃO troca a câmera).
- Lojas com interior: restaurantes, bancos, supercarros, motos, livraria, 4 de roupa, 2 de videogame, bugigangas, celulares, mercadinho e brinquedos. As lojas novas são em escala real (1 unidade = 1 metro).
- Loja de roupa: ✋ PEGAR no balcão compra roupa nova (R$ 60) e troca a cor da roupa do ladrão; com roupa nova a polícia para de procurar.
- Estrelas de procurado (★): cada assalto sobe uma estrela e as viaturas perseguem o ladrão pelas ruas. Se encostarem, ele é preso (perde o dinheiro e a arma). Longe da polícia, ou escondido numa loja, as estrelas vão caindo.
- Loja de videogame: os fliperamas funcionam (✋ PEGAR perto de um): jogo da cobrinha com setas na tela.
- 6 residências (Blocos A a F, prédios sobre pilotis) com porta trancada no térreo: perto da porta aparece 🔓 LOCKPICK. No minijogo, aperte 🔧 TENSOR e 🔑 GAZUA juntos quando a agulha passar na faixa verde (3 pinos abrem; 3 erros quebram a gazua). Lá dentro, ✋ PEGAR na cômoda pega o dinheiro, mas dispara o alarme (+1 estrela).
- No computador: L abre o lockpick, J e K são os dois botões.
- Estética realista: nada de peças de montar.

Nasceu da v11 de `g-maro-bit/super-herois` (sem os heróis).

## Créditos

Cidade (prédios, vias, texturas de fachada, cobogó, azulejos, gramado e placas): tudo desenhado por código no próprio `index.html`, sem imagens de terceiros.

Personagens humanos: Quaternius (https://quaternius.com), licença CC0 1.0 (domínio público), em `models/` com o texto da licença. three.js (MIT) em `vendor/`. PeerJS 1.5.4 (MIT, licença em `vendor/peerjs.LICENSE`) em `vendor/peerjs.min.js`, para o modo de 2 jogadores. Ícones (`icons/`) desenhados para a Cidade X por script (silhueta de prédios e um X), sem arte de terceiros.
