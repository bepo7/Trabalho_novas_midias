# Trabalho de Novas Mídias

Trabalho final da disciplina de Novas Mídias, feito em LaTeX. Documento com três capítulos de pesquisa, cada um sobre um tema ligado às palestras da equipe da Globo.

## Capítulos

1. **Redes de Distribuição de Conteúdo (CDN)**
2. **Cibersegurança**
3. **Analytics: Inteligência Empresarial**

## Estrutura do repositório

```
.
├── novas_midias.tex          # Documento principal (capa e os três capítulos)
├── novas_midias.pdf          # PDF compilado
├── novas_midias_original.tex # Versão anterior do documento, mantida como referência
├── novas_midias_original.pdf # PDF da versão anterior
├── figuras/                  # Imagens usadas no texto
└── DIRETRIZES.md             # Guia do Capítulo 3: regras de escrita, fontes (ABNT) e imagens
```

## Como compilar

O documento usa a classe `report` e pacotes padrão do LaTeX, com idioma português (`babel`).

**Overleaf:** envie `novas_midias.tex` e a pasta `figuras/` para um projeto novo e compile.

**Linha de comando:**

```bash
pdflatex novas_midias.tex
pdflatex novas_midias.tex
```

Compile duas vezes para que as referências cruzadas, as figuras e as citações fiquem corretas.

## Regras de escrita

As regras de escrita, de citação (ABNT) e de uso de imagens estão em [DIRETRIZES.md](DIRETRIZES.md). Em resumo: entrega até 10 de dezembro de 2026, em um único arquivo; cada capítulo com 10 a 15 páginas, pelo menos 4 figuras e de 10 a 20 referências no fim do próprio capítulo.

## Integrantes

- Bernardo Brandão Pozzato Carvalho Costa (DRE 123289593)
- Alice Duarte Faria Ribeiro (DRE: 122058907)
- Leonardo Mira Marins (DRE: 121139823)
- Rafaella Lenzi Romano (DRE: 122042184)
- Bruna Salomé S Vidal de Araújo (DRE: 125376029)
