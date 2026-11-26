# Distribuição Uniforme

Apresentação de Probabilidade e Estatística sobre a distribuição uniforme, discreta e contínua, feita em um único arquivo HTML, com animações e simulações interativas.

| Parte | Tema | Apresentação |
|---|---|---|
| 1 | Introdução | Victor |
| 2 | Distribuição uniforme discreta | Matheus |
| 3 | Distribuição uniforme contínua | Walison |
| 4 | Aplicações e demonstração | Kauã |

## Como rodar localmente

Não precisa instalar dependências.

### Opção 1: abrir o arquivo

Dê dois cliques em `index.html` para abrir no navegador.

### Opção 2: servidor local

Com Python instalado, na pasta do projeto:

```bash
python -m http.server 8000
```

Depois acesse http://localhost:8000.

Com Node.js instalado, também funciona:

```bash
npx serve .
```

As fontes são carregadas do Google Fonts. Sem internet, a apresentação funciona normalmente, mas com uma fonte substituta.

## Como apresentar

| Ação | Tecla |
|---|---|
| Próximo slide | Seta para a direita, espaço ou Page Down |
| Slide anterior | Seta para a esquerda ou Page Up |
| Primeiro e último slide | Home e End |
| Tela cheia | Botão "Tela cheia", no canto inferior direito |

## Interações

- **Sorteio da ordem das equipes:** sorteia as 10 equipes uma a uma.
- **Repetindo o sorteio:** mostra as frequências se aproximando de 10% conforme o número de sorteios cresce.
- **Densidade do ônibus:** controles para escolher o intervalo e calcular a probabilidade.
- **Simulação:** gera esperas com `Math.random()` e compara média e variância com a teoria.
- **Exercícios:** perguntas para a turma, com resposta escondida.
