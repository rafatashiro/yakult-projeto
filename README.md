# Yakult, da fazenda ao frasco

Site do projeto final da disciplina **Tópicos em Engenharia de Produção na Indústria de Alimentos** (UFABC, Engenharia de Gestão), sobre o **Leite Fermentado Yakult tradicional (80 ml, pacote com 6)**.

**Professora:** Carolina Corrêa de Carvalho

**Grupo:** Caroline Araujo, Giovanna Gama, Glauber Carmo e Rafael Tashiro

**Site no ar:** https://yakult-projeto.vercel.app

O projeto é entregue em etapas. Cada etapa vira uma página nova do site.

| Etapa | Conteúdo | Status |
| --- | --- | --- |
| 1 | Cadeia produtiva, cadeia de suprimentos e cadeia de valor, com 3 diagramas, comparativo, insights para o engenheiro de gestão, limitações do estudo e fontes | Entregue |
| 2 | Beer Game: regras, estratégia, nível de serviço, estoques, demanda e custos por rodada, Learning Café e relação com a cadeia da Yakult | Entregue |
| 3 | KPIs ao longo da cadeia: mapa por fase, 8 KPIs (2 por ator) com tabela síntese e perguntas finais, levantamento de 66 indicadores, S&OP e PCP, lacunas e 26 fontes. Também há PDF para entrega | Entregue |

## Estrutura

```
index.html            página inicial (apresentação e lista de etapas)
etapa-1.html          conteúdo completo da Etapa 1
etapa-2.html          Etapa 2 (Beer Game)
etapa-3.html          Etapa 3 (KPIs e parâmetros de gestão)
etapa-4.html          Etapa 4 (tendências, desafios e sustentabilidade)
apresentacao.html     apresentação final (slides como imagens + PDF)
fechamento.html       fechamento da disciplina (aprendizados e atribuições)
assets/
  style.css           estilos de todo o site
  diagramas.js        fonte única dos diagramas (veja abaixo)
  header.js           abas, barra de progresso e cabeçalho recolhível (Etapas 1 e 2)
  milk.js             movimento (parallax) do fundo de leite ao rolar
  fonts/              fonte Inter hospedada junto com o site (licença OFL)
  yakult-frasco.webp  imagem do frasco usada no título e no cabeçalho
  learning-cafe.webp  foto do cartaz do Learning Café (Etapa 2)
  etapa-3.pdf         versão em PDF da Etapa 3 (gerada a partir da página, veja abaixo)
  etapa-4.pdf         PDF da Etapa 4 como entregue à professora
  apresentacao-final.pdf  PDF da apresentação final (sem as notas do orador)
  apresentacao/       slide-01.webp … slide-11.webp, imagens exibidas em apresentacao.html
  favicon.png, apple-touch-icon.png
```

Site estático: HTML, CSS e JavaScript puros, **sem build e sem dependências**. Para ver localmente, abra `index.html` no navegador. Para testar de forma mais fiel (fontes e scripts), rode `python3 -m http.server` na pasta e abra `http://localhost:8000`.

## Como editar

**Textos das etapas:** direto em `etapa-1.html` e `etapa-2.html`. Os números do Beer Game estão em tabelas no `etapa-2.html`; as barras são HTML/CSS (largura em %), então mudar um valor exige ajustar a largura da barra junto.

**Diagramas (Figuras 1, 2 e 3):** edite apenas `assets/diagramas.js`. Dele saem duas versões automaticamente: o desenho largo (SVG, telas a partir de 900 px) e uma lista vertical para celular e tablet. Mudou um texto lá, as duas versões mudam juntas. O arquivo tem um comentário no topo explicando os campos. Posição e tamanho das caixas valem só para o desenho largo. A legenda de cada figura fica no `<figcaption>` do `etapa-1.html`.

**Cores:** variáveis no início de `assets/style.css`. A paleta é única, tom de leite fermentado, e não muda com o modo escuro do aparelho.

**Nova etapa:** crie `etapa-2.html` com o mesmo cabeçalho, adicione um cartão em `index.html` e atualize a tabela acima. Evite alterar a Etapa 1 depois da entrega.

## PDF da Etapa 3

O PDF é gerado da própria página (`etapa-3.html`), usando o estilo de impressão do `style.css` (A4 paisagem). Para refazer depois de editar a página: abra no Chrome, **Imprimir → Salvar como PDF**, paisagem, ativando "Gráficos em segundo plano", e salve como `assets/etapa-3.pdf`.

## Publicação (Vercel)

O repositório está conectado à Vercel. A cada push na branch `main`, o site é publicado de novo no mesmo endereço. Para criar um projeto novo a partir deste repositório: em vercel.com, **Add New → Project**, importe o repositório e clique em **Deploy** (sem alterar configurações).

## Medição de acessos

O site usa o **Vercel Web Analytics** (script `/_vercel/insights/script.js` no `<head>` das páginas). Ele conta visitantes e páginas abertas sem cookies e sem identificar pessoas. Os números ficam no painel da Vercel, em **Analytics**. Só funciona no site publicado, não ao abrir o arquivo no computador.

## Fontes e limitações

As fontes de cada dado estão na seção **Fontes** da Etapa 1, e o que não foi possível afirmar com dados públicos está em **Limitações do estudo**. Os preços do produto tradicional são faixas observadas pelo grupo, não dados institucionais da empresa.

## Créditos

Fonte Inter, do The Inter Project Authors, sob licença SIL Open Font License (`assets/fonts/LICENSE-Inter.txt`). Yakult é marca de seus respectivos titulares. Trabalho acadêmico.
