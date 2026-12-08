# Guia para escrever o Capítulo 3 do trabalho de Novas Mídias

Este arquivo explica como escrever o **Capítulo 3** do trabalho final. Os capítulos 1 (CDN) e 2 (Cibersegurança) já estão prontos em `novas_midias.tex`, e o Capítulo 3 precisa seguir as mesmas regras de escrita, fontes e imagens para o trabalho ficar uniforme.

## 0. Antes de começar: qual é o tema?

**O tema do Capítulo 3 ainda não foi definido neste arquivo.** Antes de escrever qualquer linha, é preciso saber:

1. **Qual tema foi escolhido?** Ele precisa estar ligado a uma das palestras da equipe da Globo na disciplina e ser **diferente de CDN e de Cibersegurança**.
2. **Qual palestra originou o tema?** Existe algum material de apoio (slides, anotações, resumo, links indicados pelo palestrante)?
3. **Existe algum texto-base** já escrito, seu ou de outra pessoa? Se for de outra pessoa, ele serve só de ponto de partida: o texto final precisa ser reescrito com as próprias palavras e com as fontes originais (seção 4).
4. **Quem escreve?** Nome completo e DRE, para incluir na capa.

> **Se você é um assistente de IA usando este guia:** pergunte ao usuário as quatro coisas acima antes de pesquisar ou escrever. Não escolha o tema por conta própria nem comece com um tema provisório.

Com o tema definido:
- troque `\chapter{Tema a definir}` pelo título do tema, no fim de `novas_midias.tex`;
- atualize a linha `Capítulo 3: \textit{(tema a definir)}` na capa;
- acrescente nome e DRE no bloco `Grupo:` da capa.

## 1. O que a proposta exige

- Entrega até **10 de dezembro de 2026**, em **um único arquivo**, com **3 capítulos**. O Capítulo 3 entra no mesmo `novas_midias.tex`.
- Cada capítulo é uma pesquisa sobre um tema ligado a uma das palestras da equipe da Globo, e os três temas precisam ser diferentes.
- Capa com **nome completo e DRE** de todos os integrantes.
- É um trabalho de pesquisa: precisa de fundamentação teórica, análise crítica e referências.

## 2. Tamanho e estrutura do Capítulo 3

- Entre **10 e 15 páginas** por capítulo, contando as figuras e as referências.
- A estrutura que usamos (pode ser adaptada ao tema):
  1. **Introdução:** contexto, por que o tema importa e o que o capítulo vai cobrir. Se fizer sentido, ligue o tema à Globo ou à palestra.
  2. **Fundamentação:** conceitos, definições e funcionamento.
  3. **Aprofundamento:** casos reais, exemplos, mecanismos.
  4. **Análise crítica:** vantagens, problemas e a opinião do grupo.
  5. **Conclusão:** curta, sem repetir o capítulo inteiro.
  6. **Referências** do capítulo, no fim do próprio capítulo.

## 3. Regras de escrita

O texto precisa parecer escrito por gente, não por IA. Na prática:

- **Seja específico.** Troque frases genéricas por fatos concretos, como números, datas, nomes de empresas e casos reais (sempre com fonte).
- **Use palavras simples.** Prefira "é", "tem", "usa", "mostra" a "atua como", "conta com", "se configura como".
- **Evite as palavras e expressões típicas de IA:** "crucial", "fundamental", "vital", "robusto", "mergulhar", "panorama", "cenário em constante evolução", "não apenas X, mas também Y", "vale ressaltar que", "é importante notar que", "em suma".
- **Não termine frases com gerúndio** fazendo análise vazia ("..., destacando sua importância", "..., garantindo...").
- **Varie o ritmo.** Misture frases curtas e longas e parágrafos de tamanhos diferentes.
- **Tenha opinião.** Na análise crítica, o grupo se posiciona ("Na nossa avaliação...", "Discordamos um pouco dessa frase..."). A primeira pessoa do plural é permitida, sem exagero.
- **Use listas com moderação.** O padrão é prosa; use lista só quando houver itens de fato paralelos. Use pouco negrito e pouco travessão (—).
- **Termine seco.** Nada de parágrafo final de "desafios e perspectivas futuras" nem resumo que repete tudo.
- Termos técnicos em inglês vão em itálico: `\textit{cache}`, `\textit{phishing}`.

## 4. Regras de fontes (a mais importante)

1. **Toda informação factual tem fonte.** Número, data, definição, nome de caso ou afirmação técnica, sem exceção. Opinião e raciocínio do grupo não precisam de fonte, mas precisam estar claros como opinião.
2. **Nada de dado duvidoso.** Se não conseguir confirmar numa fonte confiável, **corte**. Antes de citar, abra a fonte e confira se ela diz exatamente o que o texto afirma.
3. **Nunca invente referência,** página, DOI ou link.
4. **Prefira fontes primárias e confiáveis:** RFCs, normas, documentação oficial (AWS, Cloudflare, Microsoft, Netflix), leis (Planalto), NIST, CERT.br, artigos acadêmicos, livros-texto e relatórios conhecidos (Verizon DBIR, por exemplo). Notícias valem para casos reais (Tecnoblog, Al Jazeera etc.).
5. **Entre 10 e 20 referências por capítulo.** Mantenha só as essenciais; se duas fontes dizem a mesma coisa, fique com uma.
6. **Toda referência listada precisa ser citada no texto,** e toda citação precisa estar na lista.
7. Se usar o material de outra pessoa ou de outro grupo como base, **reescreva com as próprias palavras** e cite as fontes originais, não o material.

### Formato ABNT que estamos usando

**Citação no texto (NBR 10520, sistema numérico):** um número entre parênteses, ex.: `(3)` ou `(3, 4)`. No LaTeX, basta usar `\cite{chave}`; o formato já está configurado.

**Lista de referências (NBR 6023):**
- Fica no final de cada capítulo, em `thebibliography`.
- Segue a **ordem da primeira citação** no texto: a referência (1) é a primeira citada, e assim por diante.
- Em fonte online, a URL aparece por extenso, seguida da data de acesso: `Disponível em: \url{...}. Acesso em: 8 dez. 2026.`
- Os meses são abreviados assim: jan., fev., mar., abr., **maio** (sem abreviar), jun., jul., ago., set., out., nov., dez.

Modelos:

```latex
% Página web
\bibitem{cf-cdn} CLOUDFLARE. \textbf{What is a CDN?} Disponível em: \url{https://www.cloudflare.com/learning/cdn/what-is-a-cdn/}. Acesso em: 9 maio 2026.

% Livro
\bibitem{kurose} KUROSE, J. F.; ROSS, K. W. \textbf{Computer Networking: A Top-Down Approach}. 7. ed. Hoboken: Pearson, 2017.

% Artigo em evento
\bibitem{mirai} ANTONAKAKIS, M. et al. Understanding the Mirai Botnet. In: \textbf{Proceedings of the 26th USENIX Security Symposium}. Vancouver: USENIX Association, 2017. p. 1093--1110. Disponível em: \url{...}. Acesso em: 8 dez. 2026.

% Lei
\bibitem{lgpd} BRASIL. \textbf{Lei nº 13.709, de 14 de agosto de 2018}. Lei Geral de Proteção de Dados Pessoais (LGPD). Disponível em: \url{...}. Acesso em: 8 dez. 2026.

% Notícia
\bibitem{tecnoblog-record} TECNOBLOG. \textbf{Título da matéria}. 17 out. 2022. Disponível em: \url{...}. Acesso em: 8 dez. 2026.
```

**Atenção:** as chaves de `\bibitem` precisam ser **únicas no documento inteiro**. Se o seu capítulo usar uma fonte que já aparece em outro capítulo, crie uma chave nova (ex.: `cf-ddos3`).

## 5. Regras de imagens

**As imagens são obrigatórias.** O Capítulo 3 precisa ter **pelo menos 4 figuras**, como os outros (o Capítulo 1 tem 6 e o Capítulo 2 tem 5). Elas deixam o texto menos árido e mais próximo de um trabalho feito à mão. Procure variar o tipo:
- **diagramas** que expliquem o funcionamento ou a arquitetura do tema;
- **fotos reais** (equipamentos, estúdios, data centers, produtos);
- **capturas de tela ou exemplos** concretos (uma interface, um caso real);
- **mapas ou gráficos** com dados, quando houver.

1. **Só use imagens que possam ser usadas:** licença livre (Wikimedia Commons com CC BY, CC BY-SA ou domínio público) ou figuras de documentação oficial, sempre com a fonte. Evite imagem tirada de blog ou de slide sem licença clara.
2. **Abra a imagem antes de usar** e confira se ela mostra mesmo o que a legenda diz.
3. Salve o arquivo na pasta **`figuras/`**, com um nome simples (ex.: `figuras/botnet.png`).
4. **Toda figura é citada no texto** antes de aparecer: "A Figura~\ref{fig:botnet} mostra...".
5. **Formato ABNT (NBR 14724):** título **acima** da imagem ("Figura 2.3 – título") e fonte **abaixo**, com autor, licença e link.
6. Para pegar a imagem do Wikimedia Commons em PNG (inclusive as SVG), use `https://commons.wikimedia.org/wiki/Special:FilePath/NOME_DO_ARQUIVO?width=1400`.

Modelo:

```latex
\begin{figure}[H]
 \centering
 \caption{Título descritivo da figura.}
 \label{fig:nome}
 \includegraphics[width=0.8\linewidth]{figuras/arquivo.png}
 \par\vspace{0.3em}
 {\small Fonte: Nome do Autor, Wikimedia Commons, licença CC BY-SA 3.0. Disponível em: \url{https://commons.wikimedia.org/wiki/File:Nome_do_arquivo.png}.\par}
\end{figure}
```

Os créditos das imagens do Commons ficam só na linha de fonte da figura, fora da lista de referências. Se a figura vier de uma fonte que já está nas referências (como a documentação da AWS), use `Fonte: Amazon Web Services \cite{aws-shield}.`

## 6. Parte técnica do LaTeX

- O trabalho inteiro está em `novas_midias.tex` (classe `report`). Cada tema é um `\chapter{...}`.
- O capítulo 3 já tem o lugar reservado no fim do arquivo (`\chapter{Tema a definir}`). Troque o título e escreva ali. Atualize também o título do capítulo 3 na capa.
- Use `\section`, `\subsection` e `\subsubsection` normalmente.
- Não use `\hspace` para recuar parágrafo; o recuo já está configurado.
- O caractere `%` dentro de URL precisa ser escrito como `\%` (ex.: `...Distribution_\%26_Core.svg`).
- Ao compilar no Overleaf, suba o `.tex` **e a pasta `figuras/`**.
- Compile duas vezes, para os números de figuras e citações aparecerem.

## 7. Checklist antes de entregar o Capítulo 3

- [ ] O tema foi confirmado, é diferente de CDN e Cibersegurança e está ligado a uma palestra da Globo?
- [ ] O título do capítulo foi atualizado no `\chapter` e na capa?
- [ ] Tem entre 10 e 15 páginas?
- [ ] Tem pelo menos 4 figuras?
- [ ] Toda informação factual tem `\cite`, e eu conferi na fonte que ela diz isso?
- [ ] Tirei qualquer dado que não consegui confirmar?
- [ ] Tem entre 10 e 20 referências, todas citadas no texto e em ordem de citação?
- [ ] As referências online têm URL por extenso e data de acesso?
- [ ] As chaves de `\bibitem` não repetem chaves de outros capítulos?
- [ ] As figuras têm título em cima, fonte embaixo e são citadas no texto?
- [ ] As imagens estão na pasta `figuras/` e têm licença que permite o uso?
- [ ] Reli o texto procurando cara de IA (palavras da seção 3, listas demais, conclusão repetitiva)?
- [ ] Meu nome e DRE estão na capa?
- [ ] Compilou sem erros?
