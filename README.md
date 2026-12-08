# Portfólio Everton Lima — v1.6

Site estático em pt-BR, com `index.html` único, CSS e JavaScript inline e arquivos auxiliares/ativos locais.

## Estrutura
- `index.html`: conteúdo, metadados, JSON-LD, CSS e JavaScript.
- `assets/`: fotografias WebP, variantes responsivas AVIF/WebP, fontes locais e imagem Open Graph.
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `site.webmanifest`: ícones e instalação.
- `robots.txt`, `sitemap.xml`, `llms.txt`: descoberta e metadados para crawlers.

## Changelog

### v1.6
- Inclusão da estimativa de cerca de 20 anos de experiência com web, conforme informação fornecida.
- GitHub adicionado ao hero, contato, redes, JSON-LD e `llms.txt`.
- Cargos de Eleva Leader, Desejo Atendido e Virtual Market preenchidos.
- Removidos os placeholders de headcount, usuários da extensão, e-mail e métricas de cases; textos reescritos sem depender desses números.
- Cases passam a apresentar contexto, contribuição e foco qualitativo, sem alegar resultados não comprovados.

### v1.4
- Reorganização do CSS em tokens, base, layout, componentes, utilitários e media queries.
- Metadados Open Graph/Twitter e JSON-LD atualizados; sitemap com `lastmod`.
- Retrato responsivo em AVIF/WebP, preload com `imagesrcset`, ícones e social card.
- Meta strip com campos pendentes; cases da Cuponomia estruturados em problema, contribuição e resultado.
- Seções e navegação alinhadas; redes incorporadas à seção pessoal.
- Melhorias de acessibilidade, foco, menu, links externos, reduced motion e reveal progressivo.
- Remoção dos ativos não utilizados `cave`, `old-home`, `rock`, `snorkel` e `trail`.

### v1.3
- Atualização dos quatro links individuais dos artigos do LinkedIn e reforço visual dos cards.

## Dados pendentes
Não há placeholders de dados pendentes nesta versão. Os cases usam descrições qualitativas para não sugerir métricas que não foram fornecidas.

## Assets gerados nesta versão
- `assets/portrait-400.webp`, `portrait-700.webp`, `portrait-1000.webp`
- `assets/portrait-400.avif`, `portrait-700.avif`, `portrait-1000.avif`
- `assets/og-image.png` (1200 × 630)
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `site.webmanifest`
- `assets/fonts/cantarell-variable.otf` (texto, variável) e `noto-serif-regular.ttf` (display)

## Imagens que precisam de revisão manual
- `assets/coffee.webp`: contém artefatos da interface do Instagram (dots de carrossel); recortar ou substituir.
- `assets/waterfall.webp`: contém artefato da interface do Instagram (ícone de avatar); recortar ou substituir.
- As variantes de retrato devem ser regeneradas se `assets/portrait.webp` for substituído.

## Auditoria automatizada local
HTML parseado, JSON-LD parseado como JSON, sitemap validado como XML, JavaScript verificado com `node --check`, âncoras internas e referências de imagem verificadas. Lighthouse e Schema Markup Validator online não foram executados neste ambiente sem acesso externo/CLI.


## Revisão v1.6
- Corrigidos os caminhos relativos de fontes e imagens do hero para funcionar também na abertura local do `index.html`.
- Reposicionada a área “Também estou por aqui” dentro do contêiner principal da seção.
- Removido o caractere literal `\n` que aparecia antes da galeria.
- Revisados posicionamento, contenção e overflow dos cards e efeitos de hover.
- Mantidos paleta, tipografia, conteúdo e direção visual da v1.5.


## Revisão v1.7
- Restauradas as animações de entrada durante o scroll no estilo da v1.3.
- Elementos surgem com fade e deslocamento vertical sutil ao entrar na área visível.
- Itens da linha do tempo recebem atraso progressivo para uma entrada em sequência.
- Mantido IntersectionObserver como mecanismo principal, com fallback sem animação quando não há suporte ou o usuário prefere movimento reduzido.


## Revisão v1.8
- Criado favicon autoral em monograma EL, usando a paleta verde-grafite, areia e terracota.
- Atualizados favicon SVG, PNG 32×32 e ícone Apple Touch 180×180.
- Adicionada uma faixa discreta de tecnologias com ícones vetoriais monocromáticos: HTML, CSS, JavaScript, Vue.js, Chrome, Git e TypeScript.
- Incluído um marcador tipográfico USP ao lado da formação, sem estilizar ou alterar o logotipo institucional.


## Revisão v1.9
- Removido o `\n` literal que ainda aparecia antes da galeria.
- Ampliado o contexto histórico e pessoal do iMasters InterCon.
- Registradas as participações em 2008, 2009, 2010 e 2013 (InterCon Dev).
- Incluídos outros eventos listados no perfil: FAAP (2009), Encontro de Design e Tecnologia Digital (2010), EcommerceVale (2011) e Encontro de Profissionais de Internet (2014).
- Adicionado o logotipo oficial do iMasters, servido pelo domínio institucional.
- Mantidos sem logotipo os demais centros de ensino quando não foi possível confirmar um arquivo institucional adequado.


## v2.0 — otimização técnica (08/12/2026)

- Fontes locais convertidas para WOFF2, mantendo famílias, pesos e aparência.
- Preload das duas fontes utilizadas na primeira dobra.
- Recompressão das imagens históricas BombaNet e iMessenger sem alterar dimensões.
- `llms.txt` foi intencionalmente omitido deste pacote para preservar a versão que já foi atualizada diretamente no GitHub.
- Nenhuma alteração de layout, conteúdo, navegação ou estrutura de seções.
