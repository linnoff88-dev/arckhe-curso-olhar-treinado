# Olhar Treinado v6.2 â€” Gosto Visual e EstÃ©ticas

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


Curso aberto e gratuito: quatro mÃ³dulos, 12 aulas de aproximadamente 15 minutos.
Observe referÃªncias, descreva escolhas e produza estudos prÃ³prios para a feira fictÃ­cia Bairro Vivo.

[Abra o curso](https://inematds.github.io/curso-olhar-treinado/).

As ilustraÃ§Ãµes didÃ¡ticas foram geradas exclusivamente com Codex image_gen. O formato segue o estilo OSWork v6.2.
As prÃ¡ticas podem ser feitas com fotos prÃ³prias, recortes autorizados ou desenhos. NÃ£o exigem uma ferramenta paga.

## Fontes e montagem

`context/conteudo-base.json` e `context/aulas-editoriais.json` contÃªm o conteÃºdo autoral.
`python3 montar.py` gera as aulas e invoca o montador oficial INEMA v6.
`assets/aula.css` e `assets/curso.js` sÃ£o cÃ³pias do motor oficial sem alteraÃ§Ãµes.
`context/imagens-codex.json` registra os prompts e originais; `context/leitor-*.md` registra revisÃµes simuladas.
NÃ£o hÃ¡ publicaÃ§Ã£o de vÃ­deos, transcriÃ§Ãµes ou imagens do acervo privado de terceiros.

## Mais no INEMA.CLUB

- [Ficha do curso](https://www.inema.club/cursos/285-olhar-treinado-v6-2-gosto-visual-e-esteticas/)
- [Guia para aprender IA](https://www.inema.club/aprender-inteligencia-artificial/)
- [CatÃ¡logo](https://www.inema.club/cursos/)

## English / EspaÃ±ol

[English](https://inematds.github.io/curso-olhar-treinado/en/) Â· [EspaÃ±ol](https://inematds.github.io/curso-olhar-treinado/es/)

Textos traduzidos com GPT-6 Luna por subagentes nativos da assinatura Codex, sem API externa. IlustraÃ§Ãµes originais compartilhadas; progresso e anotaÃ§Ãµes separados por idioma.

ApÃ³s montar o portuguÃªs, reaplique os catÃ¡logos salvos:

```sh
python3 scripts/i18n_local.py build .
python3 scripts/verify_i18n.py .
node scripts/check_i18n_browser.cjs . /tmp/curso-i18n-checks
```

Requer Python/BeautifulSoup e os pacotes locais Babel/Playwright indicados nos scripts. A montagem nÃ£o chama modelos nem redes. MudanÃ§as na fonte PT exigem revisar os catÃ¡logos `i18n/`. O motor oficial `assets/curso.js` Ã© preservado; a proteÃ§Ã£o de importaÃ§Ã£o Ã© gerada em `assets/curso-i18n.js` e nas ediÃ§Ãµes traduzidas.

EvidÃªncias em `context/validacao-i18n.md`. RevisÃµes por agentes sÃ£o simuladas, nÃ£o testes com alunos reais.

<!-- inema-backlink:v1 -->
## Mais no INEMA.CLUB

- [Ficha completa deste curso](https://www.inema.club/cursos/285-olhar-treinado-v6-2-gosto-visual-e-esteticas/)
- [Guia: como aprender inteligÃªncia artificial](https://www.inema.club/aprender-inteligencia-artificial/)
- [Todos os cursos](https://www.inema.club/cursos/)
<!-- /inema-backlink:v1 -->

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>