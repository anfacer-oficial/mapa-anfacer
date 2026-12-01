# Mapa das Empresas Anfacer

Site estático (HTML + JS, sem build) com o mapa interativo das empresas associadas à Anfacer.
Publicado no Cloudflare Pages (projeto `mapa-empresas-anfacer`) em https://empresas.anfacer.org.br e embedado no site da Anfacer (Webflow) por iframe com `?embed=1`.

**Cada push na branch `main` publica o site automaticamente.** Não há etapa de build: o que está no repositório é o que vai ao ar.

## Arquivos

| Arquivo | O que tem | Quando mexer |
|---|---|---|
| `data.js` | Lista `window.EMPRESAS`: uma linha por empresa | Quase sempre: catálogo, fotos, redes, produtos, contatos, empresa nova |
| `index.html` | Layout, estilos, lógica do mapa, filtros e popup | Mudanças visuais ou de comportamento |
| `_redirects` | Esconde do site os arquivos internos (README, CLAUDE.md) no Cloudflare Pages | Ao criar outro arquivo interno |
| `fotos/` | Fotos de destaque das empresas (`<id>-destaque.jpg`, 800x500) | Ao trocar ou incluir a foto de uma empresa |
| `produtos/` | Fotos dos cards de produtos (`<id>-<colecao>.jpg`, 400x300) | Ao incluir ou trocar coleções em destaque |
| `topo.js` | Contorno simplificado dos estados (reserva caso a API do IBGE falhe) | Nunca |

## Campos de cada empresa (`data.js`)

```js
{
  "id": "almeida",                 // único, minúsculo, sem acento; usado no link #empresa=almeida
  "name": "Almeida",
  "marcas": ["Almeida","Gaudi"],
  "grupo": "Grupo Almeida",
  "segmento": "Placas Cerâmicas",
  "tipos": ["revestimento","porcelanato"],   // revestimento | porcelanato | louca  (filtro "Tipo de produto")
  "producao": ["Via Seca","Via Úmida"],
  "selos": {"porcelanato":true, "sustentavel":false, "psq":true},  // certificados no popup
  "site": "https://...", "email": "...", "tel": "...",
  "logo": "arquivo.jpg",           // nome do arquivo na CDN do Webflow da Anfacer (LOGO_BASE no index.html)
  "foto": "fotos/almeida-destaque.jpg", // foto da fábrica ou destaque da marca, 800x500, na pasta fotos/ (aparece no popup)
  "social": {"whatsapp":"5519...", "instagram":"@usuario", "facebook":"pagina", "linkedin":"empresa"},
  "produtos": [{"titulo":"Coleção X","subtitulo":"Natureza morta","imagem":"produtos/almeida-colecao-x.jpg","url":"URL"}],  // até 3 aparecem no popup
  "catalogo": "",                  // URL do catálogo completo (vira um card em "Produtos" se houver menos de 3 produtos)
  "locais": [{"city":"Santa Gertrudes","uf":"SP","ibge":"3546702","lat":-22.457,"lon":-47.53}]
}
```

Campos vazios simplesmente não aparecem no popup.

### Produtos (cards no popup)
- `url` aponta sempre para uma **página** do site da empresa, nunca para download de PDF. Preferência: página da coleção/produto > página geral de produtos > página inicial da marca. Se não houver página, deixe sem produtos (aparece "Em breve").
- `imagem`: foto de ambiente da coleção, salva em `produtos/` (JPG 400x300, recorte 4:3). Não use link direto para a imagem do site da empresa.

### Adicionar uma cidade nova a uma empresa
`ibge` é o código do município no IBGE (consulte `https://servicodados.ibge.gov.br/api/v1/localidades/estados/{UF}/municipios`).
`lat`/`lon` são as coordenadas do centro da cidade. Sem o código IBGE certo, o município não é destacado ao aproximar o mapa.

## Regras

- Na interface, use sempre **"empresa"**, nunca "associado".
- Paleta: vermelho `#E20A17`, azul `#0078C1`, verde `#00894B`, amarelo `#FDC124`, laranja `#FD7217`. Fonte: Poppins.
- Cores das regiões: Sudeste verde, Sul azul, Nordeste laranja, Centro-Oeste amarelo, Norte vermelho.
- Cores dos tipos: Revestimento azul, Porcelanato verde, Louça laranja.
- Mantenha `data.js` válido: vírgula entre empresas, aspas duplas, sem vírgula depois da última.
- Antes de dar push, abra o `index.html` no navegador (ou rode `npx serve .`) e confira se o mapa carrega sem erro no console.
