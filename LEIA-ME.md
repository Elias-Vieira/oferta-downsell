# Página de downsell independente: Aprenda a tocar e cantar ao mesmo tempo

## O que tem neste ZIP

- `index.html`: a página de downsell completa, para hospedar sozinha, em endereço próprio. Ela abre direto na tela de última oferta.
- `LEIA-ME.md`: este passo a passo.

## Oferta desta página

Downsell por R$ 29,99, com a justificativa do preço em destaque. Esta página é independente e não depende da página de upsell para abrir. Depois de publicar, coloque o endereço dela nos links de recusa da página de upsell, no lugar do marcador `COLE_AQUI_O_LINK_DA_PAGINA_DE_DOWNSELL`.

## Como hospedar no GitHub e no Cloudflare Pages

1. Descompacte o ZIP.
2. Crie um repositório no GitHub e envie o arquivo `index.html` para ele.
3. No Cloudflare Pages, crie um projeto conectado a esse repositório.
4. Use Framework preset: None.
5. Deixe Build command vazio.
6. Use Build output directory: /
7. Publique e teste o link no celular antes de usar.

## Antes de mandar tráfego

Os botões de aceitar e recusar são exibidos por uma única instância do widget Sales Funnel da Hotmart, na parte superior da página. O botão perto do final rola a página até esse widget. Configure e teste o funil e as ofertas correspondentes na Hotmart antes de publicar. O widget precisa de uma compra em andamento; abrir o HTML diretamente não inicia esse fluxo. Garantia e condições de acesso continuam marcadas na página como exemplos a confirmar.
