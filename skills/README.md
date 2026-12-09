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

## Créditos

`/lesson`, `/video-lesson`, `/quiz` e `/arch-maps` são adaptações das [ganeko-skills](https://github.com/YudiG12/ganeko-skills), de **Yudi Ganeko**, publicadas sob licença MIT. `/spaced-repetition` foi escrita aqui, inspirada no mesmo formato.

Licença: [MIT](LICENSE).
