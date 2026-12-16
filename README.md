<h1 align="center">Mateus Oliveira</h1>
<p align="center">
  <strong>Desenvolvedor Full Stack</strong><br>
  TypeScript · React · Next.js · PHP · Laravel · C# · .NET · PostgreSQL
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/mateus-oliveira-a290552b5/">LinkedIn</a> ·
  <a href="mailto:mateusoliiveira000@gmail.com">E-mail</a> ·
  <a href="https://github.com/mateusoliiveiira?tab=repositories">Todos os repositórios</a>
</p>

Desenvolvo lojas virtuais, painéis administrativos e APIs. Na Zer01, o pedido e a baixa de estoque fazem parte da mesma transação. No Vendinha, um projeto em dupla, a API e o aplicativo desktop compartilham as regras de negócio.

Curso **Ciência da Computação na Unimar**, tenho formação técnica em **Análise e Desenvolvimento de Sistemas pelo SENAI** e busco uma oportunidade em desenvolvimento full stack.

## Projetos em destaque

### [Zer01 Conceito](https://github.com/mateusoliiveiira/zero1-loja) · Loja virtual de streetwear

O cliente filtra produtos por tamanho, cor e preço, monta o carrinho e envia o pedido pelo WhatsApp. A loja acompanha os pedidos e gerencia o estoque pelo painel administrativo.

- **Checkout** — O servidor valida os dados com Zod e consulta os preços no PostgreSQL antes de calcular o total.
- **Estoque** — A criação do pedido e a baixa dos itens ocorrem na mesma transação. Se um item estiver indisponível, o banco desfaz a operação inteira.
- **Administração** — O painel usa NextAuth e permite atualizar o catálogo, acompanhar o estoque mínimo e alterar o status dos pedidos.

`Next.js 16` `React 19` `TypeScript` `PostgreSQL` `Prisma 7` `Docker` `Vercel`

[Visitar a loja](https://zero1-loja-nextjs.vercel.app) · [Ver rota de checkout](https://github.com/mateusoliiveiira/zero1-loja/blob/main/src/app/api/checkout/route.ts) · [Examinar a transação de estoque](https://github.com/mateusoliiveiira/zero1-loja/blob/main/src/lib/repositories/orders.ts)

### [Vendinha](https://github.com/mateusoliiveiira/vendinha) · Controle de vendas a prazo

Projeto acadêmico que desenvolvi em dupla com Carlos Heinrich na Unimar. O sistema organiza as contas em aberto por cliente e exibe primeiro quem deve mais. Uma nova dívida só pode ser registrada depois da quitação da anterior.

A API REST e o aplicativo Windows Forms usam a mesma camada de serviços em C#. O Entity Framework Core faz a persistência no PostgreSQL.

`C#` `.NET 8` `Entity Framework Core` `PostgreSQL` `Windows Forms`

[Ver regras de negócio](https://github.com/mateusoliiveiira/vendinha/tree/main/Vendinha/Services) · [Explorar a API](https://github.com/mateusoliiveiira/vendinha/tree/main/Vendinha.Api)

### [NexusDash](https://github.com/mateusoliiveiira/nexus-dashboard) · Painel de criptoativos

Painel responsivo para consultar saldos, filtrar usuários e simular movimentações. O login, os depósitos e os saques são simulados localmente. As cotações vêm da **API da CoinGecko**.

- O conversor aguarda uma pausa na digitação, cancela consultas pendentes e reutiliza cotações por 60 segundos para reduzir chamadas à API.
- A lista de usuários alterna entre tabela no computador e cartões no celular, com busca, filtros e paginação.

`React` `TypeScript` `Vite` `Tailwind CSS` `Context API`

[Abrir demonstração do NexusDash](https://crypto-three-drab.vercel.app)

### [API de gestão esportiva](https://github.com/mateusoliiveiira/api-trabalho) · Back-end em PHP

API REST com rotas para modalidades, treinadores, competidores e locais. No cadastro de modalidades, o controlador valida os campos, persiste os dados com Eloquent e retorna JSON com o status HTTP correspondente, como `201` na criação e `404` quando a consulta não encontra o registro.

`PHP` `Laravel` `Eloquent` `REST`

[Ver rotas](https://github.com/mateusoliiveiira/api-trabalho/blob/main/routes/api.php) · [Ver controlador de modalidades](https://github.com/mateusoliiveiira/api-trabalho/blob/main/app/Http/Controllers/SportController.php)

## Atividade no GitHub

[Contribuições](https://github.com/mateusoliiveiira?tab=overview) · [Repositórios públicos](https://github.com/mateusoliiveiira?tab=repositories&type=public)

<details>
  <summary>Ver estatísticas, linguagens e sequência de contribuições</summary>
  <p align="center">
    <img src="https://github-readme-stats.vercel.app/api?username=mateusoliiveiira&amp;show_icons=true&amp;theme=github_dark&amp;hide_border=true&amp;locale=pt-br" width="460" alt="Estatísticas de Mateus Oliveira no GitHub">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mateusoliiveiira&amp;layout=compact&amp;theme=github_dark&amp;hide_border=true&amp;locale=pt-br" width="330" alt="Linguagens mais presentes nos repositórios públicos">
  </p>
  <p align="center">
    <img src="https://streak-stats.demolab.com/?user=mateusoliiveiira&amp;theme=github-dark-blue&amp;hide_border=true" width="460" alt="Sequência de contribuições de Mateus Oliveira">
  </p>
</details>
