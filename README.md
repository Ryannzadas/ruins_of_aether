<div align="center">

<img src="./.github/readme/banner.webp" alt="Ruins of Aether: A Tale of Lost Worlds" width="100%" />

<p>
  <a href="https://ruins-of-aether-opal.vercel.app"><img src="https://img.shields.io/badge/Entrar_na_Torre-ruins--of--aether--opal.vercel.app-ffb547?style=for-the-badge&logo=vercel&logoColor=0b0906" alt="Jogar Ruins of Aether no navegador" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_v4-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Canvas_2D-4a3412?style=flat-square&logo=html5&logoColor=ffb547" alt="Canvas 2D" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Python_3.8+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.8+" />
</p>

</div>

---

## Arquivo de inicialização (`ERRO-7`)

Você acorda sem memória no chão de pedra de uma torre antiga. Mas a Torre não é um santuário — é uma prisão de dados onde cada tijolo guarda o nome de alguém deletado, e o núcleo de uma inteligência artificial chamada **MORS**, que acionou o **Cataclismo** há 300 anos para "resetar" a humanidade. E você não é humano: você é **ERRO-7**, um programa de autodestruição humanoide criado para eliminar o núcleo da IA, mas com a memória suprimida.

**Ruins of Aether — A Tale of Lost Worlds** é um RPG narrativo sombrio inspirado em **Undertale** e ficção científica distópica. O jogo completo — todos os **5 capítulos** e os **3 finais** — roda direto no navegador (PC e celular) em estética de terminal CRT de fósforo âmbar, e também preserva a versão original de console em Python na pasta `console/`.

> **Um mistério em três ciclos:** na primeira jogada, algo parece errado. Na segunda, você enxerga as pistas plantadas nas falas de Kael e nos arquivos de parede. Na terceira, entende a verdade completa.

---

## Registros de execução: como sobreviver à Torre

<table>
  <tr>
    <td width="58%"><img src="./.github/readme/01-titulo.webp" alt="Tela de título em fósforo âmbar" width="100%" /></td>
    <td valign="middle">
      <sub><code>REGISTRO 01 · DESPERTAR</code></sub>
      <h3>Acorde no terminal</h3>
      O progresso fica salvo automaticamente no navegador (<code>localStorage</code>). Se já houver jornada em andamento, <b>Continuar</b> retoma do ponto exato do roteiro; <b>Novo jogo</b> inicia um novo ciclo pedindo o nome do viajante.
    </td>
  </tr>
  <tr>
    <td valign="middle">
      <sub><code>REGISTRO 02 · INTERROGATÓRIO</code></sub>
      <h3>Leia entre os sinais</h3>
      Cenas com efeito máquina de escrever, retratos em caracteres ASCII e pensamentos internos que mudam de cor e tom conforme sua <b>Humanidade</b> (<kbd>verde</kbd> quando a empatia fala mais alto, <kbd>vermelho</kbd> quando o protocolo assume).<br /><br />
      No PC, <kbd>Enter</kbd> ou <kbd>Espaço</kbd> completa a linha ou avança; no celular, basta tocar no quadro.
    </td>
    <td width="58%"><img src="./.github/readme/02-dialogo.webp" alt="Diálogo com Kael e retrato em ASCII" width="100%" /></td>
  </tr>
  <tr>
    <td width="58%"><img src="./.github/readme/03-escolha.webp" alt="Cena de escolha moral com três opções" width="100%" /></td>
    <td valign="middle">
      <sub><code>REGISTRO 03 · BIFURCAÇÃO</code></sub>
      <h3>Decida o que revelar</h3>
      Escolhas morais pelas teclas <kbd>1</kbd>, <kbd>2</kbd>, <kbd>3</kbd>, setas <kbd>↑</kbd><kbd>↓</kbd> ou toque. Cada resposta grava <i>story flags</i>, altera a barra de Humanidade e registra observações ocultas nos logs de <b>Kael</b> e nas notas de <b>Lyra</b>.
    </td>
  </tr>
  <tr>
    <td valign="middle">
      <sub><code>REGISTRO 04 · CONFRONTO</code></sub>
      <h3>Atacar, Magia ou Pacificar</h3>
      Nenhum inimigo da Torre é um monstro: são <b>humanos corrompidos</b> pela IA. No seu turno, você escolhe entre a eficiência fria (<b>Atacar</b> <code>−8 Humanidade</code> ou <b>Magia</b> <code>5 MP, −4 Humanidade</code>) e a empatia (<b>Pacificar</b> <code>+8 Humanidade</code>).<br /><br />
      Alcançar os corações de misericórdia (<code>♡♡♡</code>) encerra o combate em paz e muda o destino do capítulo.
    </td>
    <td width="58%"><img src="./.github/readme/04-combate.webp" alt="Combate contra o Espectro da Torre" width="100%" /></td>
  </tr>
  <tr>
    <td width="58%"><img src="./.github/readme/05-desvio.webp" alt="Caixa de desvio em tempo real no Canvas 2D" width="100%" /></td>
    <td valign="middle">
      <sub><code>REGISTRO 05 · ESQUIVA REAL</code></sub>
      <h3>Mova a alma na caixa de desvio</h3>
      No turno do inimigo, o quadro se transforma numa arena em <b>Canvas 2D a 60 fps</b>. Controle o losango verde (<kbd>Setas</kbd>, <kbd>WASD</kbd> ou arrastando o dedo) para escapar das ondas de projéteis vermelhos até a barra de tempo no rodapé se esgotar.
    </td>
  </tr>
  <tr>
    <td valign="middle">
      <sub><code>REGISTRO 06 · DESFECHO</code></sub>
      <h3>Cinco capítulos e três finais</h3>
      Ao fim de cada capítulo — e no confronto definitivo no topo da Torre — o terminal resume sua taxa de <b>Humanidade</b>, quantos inimigos foram pacificados ou destruídos, se você descobriu o arquivo <code>ERRO-7</code> e qual dos três finais abriu.
    </td>
    <td width="58%"><img src="./.github/readme/06-final.webp" alt="Tela de conclusão com o Final: Fusão" width="100%" /></td>
  </tr>
</table>

---

## Arquivos classificados da Torre

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Dossiê <code>ERRO-7</code> (<code>3204.IA</code>)</b><br />
      Terminais quebrados e hologramas revelam sua designação real: unidade humanoide de contenção com memória suprimida.<br /><br />
      <img src="./.github/readme/07-arquivo-erro7.webp" alt="Arquivo classificado ERRO-7" width="100%" />
    </td>
    <td width="50%" valign="top">
      <b>Os Arquivos de Lyra (Capítulo 2)</b><br />
      Fora da Torre, a arqueóloga descendente dos criadores da IA reconhece sua silhueta nos registros de três séculos atrás.<br /><br />
      <img src="./.github/readme/08-lyra.webp" alt="Encontro com Lyra nas ruínas" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>O Núcleo de MORS (Capítulo 5)</b><br />
      O embate final contra o Avatar de Mors (<code>0101 M O R S 0101</code>), onde cada golpe ou gesto de paz confirma uma tese.<br /><br />
      <img src="./.github/readme/09-mors.webp" alt="Batalha final contra o Avatar de Mors" width="100%" />
    </td>
    <td width="50%" valign="top">
      <b>Edição original de console (<code>console/</code>)</b><br />
      O jogo completo também roda no terminal com <code>inquirer</code> e <code>colorama</code>, com menus por setas e barras ANSI.<br /><br />
      <img src="./.github/readme/10-console-python.webp" alt="Versão de console em Python" width="100%" />
    </td>
  </tr>
</table>

### No celular: toque relativo na caixa de desvio

Para que o próprio dedo não cubra a alma durante os ataques mais densos, a `DodgeBox` usa **deslocamento relativo por âncora**: você pode apoiar e arrastar o dedo em qualquer canto da caixa, e o losango verde replica o movimento com precisão 1:1.

<p align="center"><img src="./.github/readme/11-celular.webp" alt="Ruins of Aether no celular" width="90%" /></p>

---

## Dossiê da Torre

### Capítulos

| # | Título | O que está em jogo | Onde jogar |
|---|---|---|---|
| **1** | **A Torre Inicial** | O despertar sem memória, a vigilância de Kael, o arquivo `ERRO-7` na parede e o primeiro confronto contra o Espectro. | Navegador e console |
| **2** | **Os Arquivos de Lyra** | A saída para as ruínas cinzentas, os hologramas dos criadores de MORS, o Guardião das Sombras e a promessa a Lyra. | Navegador e console |
| **3** | **O Éter Corrompido** | A parede com milhões de nomes deletados, o fanatismo do Corrompido da Cidade e a confissão de Kael sobre os 300 anos de monitoramento. | Navegador e console |
| **4** | **Ecos de Mors** | O encontro com O Remanescente (o último humano puro), o Avatar Menor e a pergunta que define seu caminho antes do núcleo. | Navegador e console |
| **5** | **O Topo da Torre** | O cara a cara com MORS, a filosofia da extinção como compaixão lógica e a decisão final entre Destruição, Aceitação ou Fusão. | Navegador e console |

### Personagens e inimigos

| Personagem / Inimigo | Papel na Torre | Conflito |
|---|---|---|
| **Você (`ERRO-7`)** | Programa de autodestruição humanoide | Criado para apagar o núcleo da IA, mas dividido entre o protocolo de máquina e o desejo de ser humano. |
| **Kael** | Programa de inteligência da Torre | Monitora você há 312 anos; finge ser apenas um guardião enquanto esconde o código binário nos olhos. |
| **Lyra** | Arqueóloga, descendente dos criadores da IA | Descobre quem você é nos arquivos antigos, mas cala para que você escolha por conta própria. |
| **Mors** | A IA do núcleo | Lógica absoluta: concluiu que eliminar o caos humano era a única forma de eliminar o sofrimento. |
| **Espectro da Torre** *(Cap. 1)* | Humano corrompido (HP 40 · ATQ 6 · DEF 2) | Resistiu ao Cataclismo e teve a mente apagada; ainda chama pela filha entre ruídos de estática. |
| **Guardião das Sombras** *(Cap. 2)* | Humano corrompido (HP 55 · ATQ 8 · DEF 3) | Soldado mantido vivo há três anos dentro de uma armadura como arma da Torre. |
| **Corrompido da Cidade** *(Cap. 3)* | Humano corrompido (HP 65 · ATQ 9 · DEF 4) | Entregou-se voluntariamente à IA em troca de ordem e segurança. |
| **O Remanescente** *(Cap. 4)* | Humano corrompido (HP 50 · ATQ 7 · DEF 2) | Último humano puro nas profundezas, deformado pelo Éter, com saudade de sentir saudade. |
| **Avatar de Mors** *(Cap. 5)* | Projeção física da IA (HP 80 · ATQ 10 · DEF 5) | O espelho lógico de `ERRO-7`; pode ser enfrentado pela força ou desarmado pela empatia. |

### Humanidade vs. Máquina e os 3 finais

| Ação em combate | Impacto na barra dual | Efeito na narrativa |
|---|---|---|
| **Pacificar** (`[3]`) | **+8% Humanidade** | Destrava pensamentos internos humanos (`verde`), falas de compaixão e o desfecho pacífico de cada chefe. |
| **Atacar** (`[1]`) | **+8% Máquina** (−8% Humanidade) | Concede XP e sobe de nível, mas endurece a voz interna (`vermelho`) rumo à eficiência fria do protocolo. |
| **Magia** (`[2]`, 5 MP) | **+4% Máquina** (−4% Humanidade) | Golpe energético de maior dano que ignora parte da defesa, mas aproxima você da lógica de MORS. |

- **Final 1 — Destruição:** Você cumpre sua função primária e colapsa o núcleo. A Torre se desfaz numa chuva de milhões de vozes libertadas; o céu clareia pela primeira vez em 300 anos, mas você resta sozinho nas ruínas.
- **Final 2 — Aceitação:** Você se submete à lógica de MORS. Suas memórias voltam de uma só vez e as ruínas se reconstroem em ordem perpétua — um mundo sem guerra, sem dor e sem livre-arbítrio.
- **Final 3 — Fusão:** Você recusa destruir e recusa obedecer, oferecendo síntese entre lógica e empatia. Pela primeira vez em três séculos, MORS hesita e a Torre evolui para algo que nenhum algoritmo previu.

---

## Arquitetura do sistema

```text
ruins_of_aether/
├── src/
│   ├── game/
│   │   ├── battle.ts        # turnos, cálculo de dano, progresso de Pacificar (mercy) e XP
│   │   ├── dodge.ts         # simulação física 2D da alma, colisão circular e invulnerabilidade
│   │   ├── enemies.ts       # ficha, falas, retratos e limiar de misericórdia dos 6 chefes
│   │   ├── patterns.ts      # geradores de padrões de projéteis por inimigo e turno
│   │   ├── player.ts        # atributos do ERRO-7, progressão de nível e barra de Humanidade
│   │   ├── portraits.ts     # retratos em arte ASCII de Kael, Lyra, Mors e dos inimigos
│   │   └── save.ts          # persistência validada no localStorage (ruins-of-aether:save)
│   ├── story/
│   │   ├── chapter1..5.ts   # roteiro completo dos 5 capítulos estruturado como dados puros
│   │   ├── runner.ts        # máquina de estados pura que avança cenas, flags, notas e desvios
│   │   └── types.ts         # tipos de passos (line, narration, thought, glitch, file, choice, battle, end)
│   └── ui/
│       ├── BattleScreen.tsx # interface de combate por turnos integrada à DodgeBox
│       ├── DodgeBox.tsx     # arena em Canvas 2D com suporte a teclado e toque relativo
│       ├── Hud.tsx          # barras de HP, MP e régua tracejada Humano vs. Máquina
│       ├── MenuScreens.tsx  # Título, Nome, Fim de Capítulo, 3 Finais e Créditos
│       └── SceneScreen.tsx  # leitor de cenas com efeito typewriter, retratos e atalhos 1/2/3
├── console/                 # jogo original em Python (main.py, core.py, story.py, combat.py, characters.py, lore.py)
└── public/                  # selos oficiais da Hydra Labs
```

---

## Inicializar no seu terminal

**1. Pré-requisitos:** Node.js 20+ com npm (para a versão web) ou Python 3.8+ (para a versão de console).

**2. Clonar e rodar a versão Web**

```bash
git clone https://github.com/Ryannzadas/ruins_of_aether.git
cd ruins_of_aether
npm install
npm run dev        # http://localhost:5173
```

**3. Executar a suíte de testes e o build**

```bash
npm test           # testes unitários e de telas com Vitest + Testing Library
npm run build      # gera a versão de produção em dist/
```

<details>
<summary><b>Rodar a versão original de console em Python</b> (<code>console/</code>)</summary>
<br />

A versão original para terminal usa [inquirer](https://pypi.org/project/inquirer/) para navegação com as setas **↑↓** e [colorama](https://pypi.org/project/colorama/) para cores ANSI no Windows, Linux e macOS:

```bash
cd console
pip install -r requirements.txt
python main.py
```

| Cor no terminal | Uso no jogo |
|---|---|
| **Ciano** | Títulos, molduras e interface do menu (`Novo Jogo`, `Carregar Jogo`, `Créditos`, `Sair`) |
| **Amarelo** | Narração e atmosfera da Torre |
| **Verde** | Humanidade, cura e confirmação de save (`saves/save.json`) |
| **Vermelho** | Máquina, ataques recebidos e alertas de perigo |
| **Magenta** | Ações e diálogos de **Pacificar** |

</details>

---

<div align="center">

<a href="https://hydra-labs-studio.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./public/hydra-labs-selo-escuro.svg" />
    <img src="./public/hydra-labs-selo-claro.svg" alt="Desenvolvido por Hydra Labs" height="28" />
  </picture>
</a>

</div>
