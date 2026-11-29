# StrechtSimuladosSite

Site estático público https://strechtsimulados.com.br/ (GitHub Pages, `CNAME`, `.nojekyll`): simulados grátis de
certificação com questões comentadas, guias em PDF, baralhos Anki e páginas de comparação. Antigo repositório
`dstrecht/simulados` (renomeado em 27/11/2026; o GitHub redireciona o nome antigo).

## De onde vem o conteúdo

O site é **gerado**, não escrito à mão: `engajamento_udemy/site_seo.py` do repositório `StrechtSimulados` gera as
páginas a partir dos bancos de questões e faz `git add -A`, commit "site: N página(s) atualizada(s)" e push. Por isso:

- Correção de conteúdo, layout ou SEO vai no gerador (`StrechtSimulados/engajamento_udemy/site_seo.py`,
  `materiais.py`), não no HTML daqui; edição manual some na próxima geração.
- Até os arquivos fixos são gerados: `CNAME`, `robots.txt`, `sitemap.xml`, `404.html` e a verificação do Google
  (`site_seo.py`, dicionário `fixos`).
- Antes de qualquer commit manual, `git pull`: o robô empurra direto na `main`.

## Estrutura

`index.html`, uma pasta por página (`simulado-<codigo>/index.html`, `<a>-vs-<b>/`, categorias como `aws/`, `microsoft/`,
`seguranca/`), `materiais/` e `materiais-gratis/`, `img/`, `dados/`, `busca.json`, `.lastmod.json`, `.materiais.json`.
Sem build, sem dependências, sem testes; a validação de links e páginas fica no gerador.

## Cuidados

- Público: nada privado, nenhum token ou dado de aluno aqui.
- Mudar `CNAME` derruba o domínio próprio.
