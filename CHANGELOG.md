# Changelog — NameForge

## Não lançado

### Acessibilidade

- Botões só-ícone de copiar e remover um favorito ganharam `aria-label`
  ("Copiar favorito" / "Remover favorito"); antes só tinham `title`.

## 1.0.0

Versão atual descrita no README: gerador de nomes para jogos em pt-BR, em
arquivo único (`index.html`), sem dependências, direto no navegador.

### Adicionado

- 10 estilos (élfico, anão, orc/goblin, humano medieval, sombrio, fofo,
  sci-fi, pirata, japonês romanizado e brasileiro/sertanejo divertido), cada
  um com corpus próprio de 32 nomes treinando uma cadeia de Markov de ordem 2.
- 5 categorias: personagem (com sobrenome e título opcionais), lugar, item
  lendário, guilda/grupo e taverna/loja.
- Levas de 1 a 50 nomes sem repetidos, com tamanho mínimo/máximo do nome-base,
  letra inicial opcional e seed determinística (mesma seed e opções, mesma leva).
- Favoritos com estrela salvos no navegador, copiar um nome ou a lista inteira
  e exportar em `.txt` ou JSON, com importação validada.
- "Treinar com meus nomes": aprende o estilo de uma lista colada pela pessoa,
  com aviso quando o corpus tem menos de 8 nomes.
- Estatísticas da leva: nome mais longo e mais curto, média de letras e
  distribuição das letras iniciais.
- Verificação headless em `verify.py` (Playwright): 35/35 checks, zero erros
  de JS, conforme o README.
