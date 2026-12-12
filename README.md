# ✨ NameForge

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-blue)
![Arquivo único](https://img.shields.io/badge/arquivo-%C3%BAnico-green)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-zero-brightgreen)
![Idioma](https://img.shields.io/badge/idioma-pt--BR-yellow)
![CI](https://github.com/allyxzs/nameforge/actions/workflows/ci.yml/badge.svg)

**Gerador de nomes para jogos**, direto no navegador: arquivo único, zero dependências, em pt-BR. É a peça que faltava na família Forge — o CharForge cria o personagem, o MapForge desenha o mundo, o ItemForge forja o item… e o NameForge **batiza tudo isso**: personagens, lugares, itens lendários, guildas e tavernas, gerados por cadeias de Markov treinadas em 10 estilos.

👉 **Use agora:** https://allyxzs.github.io/nameforge/

![Demonstração: levas de nomes em estilos diferentes](assets/demo.gif)

## Capturas

![Leva de personagens élficos com estatísticas e letras iniciais](assets/print-leva.png)

![Favoritos guardados com estrela, prontos para exportar](assets/print-favoritos.png)

![Treinar com meus nomes: o gerador aprende o sotaque da sua lista](assets/print-treinar.png)

## Como usar

1. **Escolha o estilo** — élfico, anão, orc/goblin, humano medieval, sombrio, fofo, sci-fi, pirata, japonês (romanizado) ou brasileiro/sertanejo divertido. Cada estilo tem um corpus próprio de 32 nomes de exemplo que treina uma cadeia de Markov de ordem 2: os nomes gerados são inventados, mas com o “sotaque” do estilo.
2. **Escolha a categoria** — personagem (com sobrenome e título opcionais: “Aerin Prata Viva, Guardiã da Floresta”), lugar (“Vila de…”, “Monte…”, “Rio…”), item lendário (nome + epíteto), guilda/grupo ou taverna/loja.
3. **Ajuste a leva** — quantidade de 1 a 50 (sem repetidos), tamanho mínimo/máximo do nome-base e, se quiser, a letra inicial.
4. **Seed determinística** — mesma seed + mesmas opções = mesma leva, sempre. Compartilhe a seed para outra pessoa gerar exatamente os mesmos nomes. O botão “Nova seed” sorteia outra.
5. **Favorite com a estrela** ⭐ — os favoritos ficam salvos no navegador, dá para copiar um nome ou a lista inteira e exportar em `.txt` ou JSON (e importar de volta, com validação).
6. **Treinar com meus nomes** 🧪 — cole uma lista sua (nomes da sua campanha, da sua família, do seu mundo) e o NameForge aprende o estilo dela e inventa nomes novos nesse sotaque. Com menos de 8 nomes ele avisa que o resultado fica repetitivo; com 15+ fica bem melhor.

Abaixo da leva você ainda vê estatísticas divertidas: nome mais longo e mais curto, média de letras e a distribuição das letras iniciais.

## Limites honestos

- **Markov inventa** — de vez em quando sai um nome estranho, engraçado ou impronunciável. Faz parte da graça; gere outra leva ou ajuste o tamanho.
- **Corpus de exemplo é genérico** — os 32 nomes de cada estilo foram escritos para o NameForge como ponto de partida, sem copiar franquias. Para um sotaque muito específico, use “Treinar com meus nomes”.
- **Favoritos e configurações ficam no `localStorage`** daquele navegador — limpar os dados do site apaga tudo. Exporte o JSON para guardar.
- **Sem garantia de unicidade no mundo real** — um nome gerado pode coincidir com o de uma pessoa, personagem ou obra existente. Confira antes de usar comercialmente.
- O tamanho mínimo/máximo vale para o **nome-base**; sobrenome, título e prefixos de lugar/item entram por cima.
- A letra inicial é respeitada por tentativa e erro: se o estilo quase não tem nomes começando com aquela letra, a leva pode vir menor que o pedido.

## Desenvolvimento

Arquivo único `index.html`, sem build e sem dependências — é só abrir no navegador. A verificação headless (`verify.py`, Playwright) cobre determinismo por seed, ausência de repetidos em 50 nomes, tamanho e letra inicial, formatos das 5 categorias, favoritos persistindo após reload, corpus próprio (letras e sotaque aprendidos, aviso de corpus pequeno), export/import com rejeições e layout a 390px: **35/35 checks, zero erros de JS**.
