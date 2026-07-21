# Ideação a partir de notícias do nicho

Processo detalhado para quando o usuário pede sugestões/ideias de conteúdo
partindo do zero (ver gatilho em `SKILL.md`). O objetivo é ancorar a sugestão
principal em algo real e atual do setor, não em uma dica genérica atemporal.

## 1. Buscar (`WebSearch`)

Monte buscas a partir da área de atuação descrita em `profile.md` — não use
uma palavra-chave só. Para o perfil jurídico atual (LGPD, governança de
dados, segurança digital, direito e processo do trabalho empresarial,
compliance), exemplos de busca:

- "LGPD ANPD decisão 2026"
- "compliance trabalhista notícias"
- "segurança digital empresas vazamento dados"
- "direito do trabalho empresas mudança 2026"
- "governança de dados empresas Brasil"

Rode buscas suficientes para reunir cerca de 5 notícias **distintas** (não 5
matérias sobre o mesmo fato em veículos diferentes) e razoavelmente recentes.

**Filtre por domínio antes de filtrar por conteúdo.** Um advogado constrói
autoridade citando fonte confiável — citar um blog pessoal desconhecido em
vez de um veículo jurídico reconhecido enfraquece o post, mesmo que o
conteúdo seja o mesmo. Ao olhar os resultados da busca, priorize (nessa
ordem): (1) órgãos oficiais (`gov.br`, ANPD, TST, MTE), (2) publicações
jurídicas/de negócios reconhecidas no Brasil (ex: Conjur, Migalhas, JOTA,
Valor Econômico), (3) grandes veículos de notícia generalistas (G1, Folha,
Estadão) quando cobrirem o tema. Só recorra a um blog ou site menos conhecido
se nenhuma fonte das categorias acima tiver coberto a notícia — e, nesse
caso, avise no resultado final que a fonte não é de um veículo estabelecido,
para o usuário decidir se quer usá-la mesmo assim.

## 2. Ler (`WebFetch`, com fallback se falhar)

Para cada uma das ~5 candidatas, tente buscar o conteúdo real da matéria (não
só o snippet do resultado de busca) com um prompt tipo "resuma o que
aconteceu, a data, e por que isso importaria para uma empresa que precisa se
adequar à LGPD/compliance". Isso evita escolher uma notícia pelo título
chamativo que, lida por completo, não tem substância ou já está desatualizada.

`WebFetch` pode falhar ou estar bloqueado dependendo do ambiente (ex: erro
403 mesmo em sites triviais). Se isso acontecer em 1-2 tentativas, não insista
tentando repetidamente — assuma que não vai funcionar nessa sessão, siga o
processo usando apenas os resumos que o `WebSearch` já trouxe, e diga isso
com transparência no resultado final (ver seção 4), para o usuário saber que
a leitura não foi feita na íntegra e possa conferir a fonte antes de citar.

## 3. Decidir

Escolha UMA notícia com base em, na ordem de importância:

1. **Relevância direta para empresas** — o público-alvo do perfil. Uma
   decisão da ANPD que muda obrigação de empresas vale mais que uma notícia
   internacional sem efeito prático aqui.
2. **Potencial de virar conteúdo educativo/de autoridade** — dá para explicar
   o que mudou e o que a empresa deveria fazer? Notícias puramente
   factuais/sem desdobramento prático rendem menos.
3. **Atualidade** — prefira a mais recente entre as candidatas relevantes;
   notícia de meses atrás já foi comentada por todo mundo do nicho.
4. **Segurança ética** (ver `profile.md`, seção OAB) — prefira notícias sobre
   normas, decisões de órgãos reguladores, tendências de mercado ou
   movimentos regulatórios. Evite escolher uma notícia que exija comentar o
   mérito de um processo concreto de uma empresa/pessoa identificável, ou que
   te levaria a especular sobre o resultado de um caso de terceiros — isso
   foge do papel de conteúdo educativo geral para parecer opinião sobre caso
   alheio.

Se, depois de ler as 5, nenhuma for boa o suficiente (todas fracas, repetidas
ou antigas), diga isso ao usuário em vez de forçar uma escolha ruim, e
ofereça seguir com uma ideia atemporal do nicho como alternativa.

## 4. Apresentar

Formato de abertura da resposta (sempre nessa ordem):

```
Vamos falar sobre: [tema resumido em uma linha]

[1-2 frases de contexto: o que aconteceu e por que importa para empresas]

Fonte: [nome do veículo] — [link]

Por que essa entre as 5: [1 frase]
```

Se o `WebFetch` não funcionou e a escolha se baseou só no resumo do
`WebSearch`, adicione uma linha curta logo após a fonte, ex: "(não consegui
abrir a matéria na íntegra nessa sessão — resumo baseado na busca, vale
conferir a fonte antes de usar)". Se a fonte escolhida não for de um veículo
estabelecido (por falta de opção melhor, ver seção 1), avise isso também.

Depois disso, continue normalmente com o ângulo de post sugerido (formato,
gancho) e, se pedido, expanda para legenda/hashtags/roteiro seguindo o resto
da skill.
