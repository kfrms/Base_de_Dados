# Template do Relatório — Bases de Dados 2026/2027 (LaTeX)

## Estrutura

```
main.tex                 Preâmbulo, dados do relatório e ordem dos capítulos
capitulos/00_capa.tex    Capa (nomes e números dos alunos)
capitulos/00_resumo.tex  Resumo e palavras-chave
capitulos/01_...07_*.tex Capítulos 1 a 7
capitulos/08_siglas.tex  Lista de Siglas e Acrónimos
capitulos/09_anexos.tex  Anexos
bibliografia.bib         Referências (estilo APA)
imagens/                 Logótipo e figuras do relatório
```

## Como preencher

1. Em `main.tex`, editar `\temasistema`, `\numerogrupo` e `\datarelatorio`.
2. Em `capitulos/00_capa.tex`, colocar os nomes e números dos alunos.
3. Escrever cada capítulo no ficheiro respetivo, substituindo os blocos
   `\begin{instrucoes} ... \end{instrucoes}` (texto cinzento em itálico)
   pelo conteúdo do relatório.
4. Há exemplos comentados de figura (cap. 2), tabela (cap. 3), Álgebra
   Relacional (cap. 5) e código SQL (cap. 6).

## Compilar

- **Overleaf:** fazer upload do `.zip` (New Project → Upload Project). O
  compilador por omissão (pdfLaTeX) funciona sem alterações.
- **Localmente (TeX Live / MacTeX / MiKTeX):**

  ```
  latexmk -pdf main.tex
  ```

  ou manualmente: `pdflatex main` → `biber main` → `pdflatex main` → `pdflatex main`.

A bibliografia usa `biblatex` com `biber` (estilo APA). Com XeLaTeX ou
LuaLaTeX, é usada a fonte NewsGotT do template original, se estiver
instalada; caso contrário, é usada a TeX Gyre Heros.
