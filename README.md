Aqui está o passo a passo mais simples e rápido, sem precisar de programação ou ferramentas complexas. Vamos criar um único arquivo de texto e arrastá-lo diretamente para o Cloudflare Pages.
## Passo 1: Criar o arquivo de redirecionamento

   1. Abra o Bloco de Notas (ou qualquer editor de texto) no seu computador.
   2. Cole a seguinte linha (substituindo pelo site que você deseja abrir):
   
   /*  https://site-de-destino.com  301
   
   3. Salve o arquivo com o nome exato de _redirects (atenção: remova a extensão .txt se o editor adicionar automaticamente).

## Passo 2: Criar o arquivo principal (Obrigatório)
O Cloudflare Pages exige pelo menos uma página real para funcionar.

   1. Abra um novo arquivo no Bloco de Notas.
   2. Cole este código simples:
   
   <!DOCTYPE html>
   <html>
   <head><title>A redirecionar...</title></head>
   <body><p>Se não for redirecionado, <a href="https://site-de-destino.com">clique aqui</a>.</p></body>
   </html>
   
   3. Salve este arquivo com o nome index.html.

## Passo 3: Organizar os ficheiros

   1. Crie uma nova pasta vazia no seu computador.
   2. Coloque os dois arquivos (_redirects e index.html) dentro dessa pasta.

## Passo 4: Enviar para o Cloudflare Pages

   1. Aceda ao painel da Cloudflare e clique em Workers & Pages.
   2. Clique no botão Create application (Criar aplicação) e escolha a aba Pages.
   3. Selecione a opção Upload assets (Carregar ativos diretamente).
   4. Escolha um nome para o seu projeto (este nome fará parte do link .pages.dev).
   5. Arraste e solte a pasta que criou com os dois arquivos para dentro da página.
   6. Clique em Deploy site (Implementar site).

Pronto! O seu link .pages.dev estará ativo em poucos segundos e vai redirecionar imediatamente quem o aceder.
Para o ajudar a refinar este processo, por favor partilhe mais detalhes:

* Prefere aprender a automatizar isto ligando o projeto a um repositório do GitHub?
* Precisa de configurar um domínio próprio (como ://seusite.com) neste redirecionamento?
* O redirecionamento deve manter os caminhos das páginas (ex: site.pages.dev/contacto ir para ://destino.com)?


