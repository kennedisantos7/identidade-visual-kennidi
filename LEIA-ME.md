# Identidade das redes — Kennidi Anderson

Uso interno. Tudo para criar posts no padrão do site kennidianderson.com.br,
à mão (Canva, Figma) ou pelo ChatGPT. Identidade **retrô zine** (12/2026):
papel creme, tinta quase preta e azul claro; títulos em Rubik Broken
Fax, etiquetas e botões em Special Elite.

## O que tem aqui

| Pasta / arquivo | O que é |
|---|---|
| `manual-identidade-visual.html` | O manual completo. Abra com duplo clique no navegador. |
| `01-chatgpt/` | Arquivos para montar o GPT de criação de posts. |
| `02-marca/` | Logo, monograma e assinatura em SVG e PNG, e a foto. |
| `03-mascote/bloco/` | O mascote atual, **Bloco**: poses em PNG e folha de poses. |
| `03-mascote/` (arquivos `iso-*` e `folha-do-mascote.png`) | Arquivo antigo: o mascote Iso **não é mais usado**. |
| `05-modelos/carrossel-servicos/` | Modelo de carrossel com o Bloco. |
| `05-modelos/png/` | As peças de exemplo exportadas em tamanho real. |
| `05-modelos/pecas-editaveis.html` | As mesmas peças, editáveis no navegador. |
| `04-cores-e-fontes/` | Paleta em CSS e JSON, e onde baixar as fontes. |

## Como montar o GPT no ChatGPT

1. ChatGPT → Explorar GPTs → Criar → aba **Configurar**.
2. **Nome:** Estúdio de Posts KA. **Descrição:** Cria posts no padrão visual
   do Kennidi Anderson.
3. **Instruções:** cole todo o conteúdo de `01-chatgpt/1-instrucoes-do-gpt.txt`.
4. **Conhecimento** (até 20 arquivos). Apague os arquivos antigos e envie estes:
   - `01-chatgpt/2-base-de-conhecimento.md`
   - `01-chatgpt/3-prompts-de-imagem.md`
   - de `05-modelos/png/`: `carrossel-1-capa`, `carrossel-2-miolo`,
     `carrossel-3-miolo-ilustracao`, `carrossel-4-fechamento`, `post-dado`,
     `post-solucao`, `post-frase`, `post-bastidor`, `story-enquete`,
     `capa-reels`
   - `02-marca/png/kennidi-anderson-monograma-branco-1024.png`
   - `03-mascote/bloco/bloco-folha-de-poses.png`
   - `05-modelos/carrossel-servicos/panorama-continuo.png`
5. **Recursos:** ligue **Geração de imagem**. Navegação na web é opcional,
   para buscar dados com fonte.
6. **Sugestões de conversa:**
   - Carrossel do pilar Entender sobre atendimento fora do horário
   - Post de solução da semana: Agente de Cobrança
   - 5 stories para esta semana, com enquete
   - Legenda e capa de reels sobre o meu dia de implantação
7. Salve como **Somente eu** (é de uso interno).

## Como tirar o melhor resultado

- O ChatGPT escreve o texto muito bem, mas na imagem às vezes troca uma letra.
  Confira o texto de toda arte antes de postar.
- Quando o texto precisa sair perfeito, peça ao GPT o texto slide a slide e
  monte a peça no Canva: título em Rubik Broken Fax, etiqueta e botão em Special Elite, corpo em Plus Jakarta Sans (número em Rubik Glitch, fita em Rubik 80s Fade). Outra opção é
  colar o texto em `05-modelos/pecas-editaveis.html` e exportar a imagem pelo
  Chrome (DevTools → clique direito no elemento → "Capture node screenshot").
- Fonte de efeito costuma sair com letra errada no gerador de imagem. Se o
  título sair torto, gere a arte sem o título e coloque-o no Canva.

## A foto de perfil

`02-marca/foto-perfil-provisoria.jpg` é um recorte da foto do site. Vale fazer
uma foto de rosto dedicada: de frente, fundo neutro, camiseta escura.
