# Bar da Virada 2027

Votação de oito drinks, até cinco opções por navegador. Parcial atualizada a cada 15 segundos.

## GitHub Pages
Em Settings > Pages, selecione Deploy from a branch, main, /(root). O HTML sozinho é uma prévia local, não sincroniza votos.

## Votação compartilhada (Google Apps Script)
1. Crie um projeto em https://script.google.com/.
2. Cole o conteúdo de Code.gs no arquivo de código.
3. Crie um arquivo HTML chamado Index e cole o conteúdo de index.html.
4. Implantar > Nova implantação > Aplicativo da Web. Executar como: Eu. Acesso: Qualquer pessoa, se disponível.
5. Autorize e compartilhe o endereço /exec da implantação. Teste em dois navegadores. Se desejar usar o endereço do GitHub Pages, substitua a página inicial por um link para a implantação.

O armazenamento compartilhado usa Script Properties. Não há login; cada navegador recebe um identificador aleatório. É possível alterar o voto, mas trocar de navegador ou limpar seus dados permite votar novamente. O servidor ainda precisa ser implantado. Ingredientes de paçoca são sugestão; a receita do licor da vaquinha ainda deve ser definida.
