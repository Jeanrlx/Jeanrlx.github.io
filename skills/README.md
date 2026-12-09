# jean-skills

Skills de estudo para agentes de IA. Cada uma faz uma coisa só.

| Skill | Para quê |
|---|---|
| [`/lesson`](lesson/SKILL.md) | Aula visual em HTML sobre um conceito, do problema real até o nome técnico. |
| [`/video-lesson`](video-lesson/SKILL.md) | Vídeo narrado de ~4 minutos, com capítulos, a partir de um tema, link ou PDF. |
| [`/quiz`](quiz/SKILL.md) | Perguntas socráticas, uma por vez, com correção comentada. |
| [`/spaced-repetition`](spaced-repetition/SKILL.md) | Revisão espaçada em 1, 3, 7, 15 e 30 dias, com perguntas novas a cada rodada. |
| [`/arch-maps`](arch-maps/SKILL.md) | Mapas de arquitetura e fluxos, prontos para a documentação. |

Fluxo sugerido: **/lesson** para aprender, **/quiz** para testar e **/spaced-repetition** para não esquecer.

## Instalação

Copie a pasta da skill que quiser para a pasta de skills do seu agente. No Claude Code, por exemplo:

```bash
git clone --depth 1 https://github.com/Jeanrlx/Jeanrlx.github.io
cp -r Jeanrlx.github.io/skills/lesson ~/.claude/skills/
```

Ou peça direto ao seu agente: *"Instale as skills da pasta skills/ de https://github.com/Jeanrlx/Jeanrlx.github.io"*.

`/video-lesson` e `/arch-maps` baixam os scripts e templates do repositório original na primeira execução.

## Créditos e o que mudou

Todas as skills partem das [ganeko-skills](https://github.com/YudiG12/ganeko-skills), de **Yudi Ganeko** (licença MIT). O que mudou aqui:

| Skill | Mudanças em relação ao original |
|---|---|
| `/lesson` | Guia de estilo (STYLE.md) embutido no arquivo; salva a aula no Second Brain quando ele está conectado. |
| `/video-lesson` | Mesmo fluxo; os scripts e o motor de vídeo continuam vindo do repositório original. |
| `/quiz` | Fontes (SOURCES.md) embutidas; novo modo `--entrevista` para treinar entrevistas. |
| `/spaced-repetition` | Reescrita: escada fixa de 1, 3, 7, 15 e 30 dias, cartões numa tabela em Markdown no Second Brain, sem script (o original usa FSRS e `sr.py`). |
| `/arch-maps` | Guias LLD.md e README-IMAGES.md embutidos; os templates continuam vindo do repositório original. |

Cada SKILL.md mantém um aviso de origem no topo. Licença: [MIT](LICENSE), com o copyright do Yudi preservado.
