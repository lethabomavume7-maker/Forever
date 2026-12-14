FOREVER — Presente digital de Lenox para "nha pequena"
======================================================

O QUE ESTÁ INCLUÍDO
- Projeto Blazor WebAssembly em C#.
- Animação de pétalas e buquê.
- Carta personalizada.
- Layout adaptado a telemóveis/iPhone.
- Ficheiro _redirects para alojamento no Netlify.

REQUISITOS
- .NET 8 SDK ou superior com suporte ao target .NET 8.
- Visual Studio 2022 com a carga de trabalho ASP.NET e desenvolvimento Web,
  ou terminal com o SDK .NET instalado.

TESTAR NO COMPUTADOR
1. Extrai o ZIP.
2. Abre Forever.csproj no Visual Studio.
3. Restaura os pacotes NuGet.
4. Executa com F5.

Também podes abrir um terminal na pasta do projeto e executar:
    dotnet restore
    dotnet run

PUBLICAR PARA O IPHONE
1. Abre um terminal na pasta onde está Forever.csproj.
2. Executa:
    dotnet publish -c Release
3. Encontra a pasta publicada em:
    bin/Release/net8.0/wwwroot
4. Publica o CONTEÚDO dessa pasta (não a pasta do código-fonte)
   num alojamento de sites estáticos, como Netlify.
5. No Netlify, cria um novo site e carrega os ficheiros/pasta publicados.
   O ficheiro _redirects incluído ajuda a encaminhar rotas para index.html.
6. Abre o endereço HTTPS no Safari do iPhone para testar.

IMPORTANTE
- Este projeto é uma aplicação web; não é um ficheiro EXE nem uma aplicação
  nativa iOS.
- O iPhone abre o endereço no Safari. Pode adicionar o atalho ao ecrã principal
  através de Partilhar > Adicionar ao ecrã principal.
- Não é necessário enviar o ZIP do código à destinatária. Envia-lhe o link
  publicado.
- O primeiro publish pode precisar de ligação à internet para restaurar
  pacotes NuGet.
