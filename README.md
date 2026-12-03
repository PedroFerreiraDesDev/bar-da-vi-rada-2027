# Bar da Virada 2027

24 opções de drinks, receitas completas por porção, referências fotográficas externas, navegação lateral, até cinco favoritos por cédula, revisão e confirmação definitiva. Sugestões de receitas ou ingredientes ficam em uma lista para avaliação.

## GitHub Pages
Em Settings > Pages, selecione Deploy from a branch, main, /(root). O HTML sozinho é uma prévia local: votos, sugestões e bloqueio dependem do navegador, não são compartilhados.

## Votação compartilhada (Google Apps Script)
1. Crie ou abra seu projeto em https://script.google.com/.
2. Cole o conteúdo atualizado de Code.gs no arquivo de código.
3. Crie ou atualize o arquivo HTML chamado Index com o conteúdo de index.html.
4. No editor, execute manualmente gerarConvites_ como proprietário e autorize. O registro de execução exibirá 30 códigos individuais. Se necessário, altere a quantidade na função antes de executá-la. Não publique os códigos no repositório ou em mensagem coletiva.
5. Implantar > Nova implantação (ou gerenciar implantação existente e selecionar nova versão) > Aplicativo da Web. Executar como: Eu. Acesso: Qualquer pessoa, se disponível.
6. Compartilhe o endereço /exec e envie um código exclusivo a cada participante, em privado. Teste o mesmo código em dois navegadores: após confirmar, a segunda tentativa deve retornar a cédula já registrada, sem adicionar votos. Para compartilhar o endereço GitHub Pages, substitua a entrada por um redirecionamento ao /exec após a implantação.

O bloqueio é aplicado no servidor por código individual com LockService. A segurança depende de entregar exatamente um código por pessoa, sem compartilhar códigos. Não há autenticação de identidade. Votos anteriores da mesma implantação continuam armazenados e aparecem no ranking; se já houver votos sem códigos, concilie-os antes de iniciar a votação com convites para evitar dupla participação. Não há exclusão automática de votos anteriores.

## Orçamento
Por padrão, o cálculo usa os três drinks mais votados e três porções por participante por drink, com opção de top 5 ou todos os votados e cenário alternativo de três porções somente por eleitor de cada drink. Soma ingredientes compartilhados, arredonda embalagens para cima e divide o custo das compras pelo número de votantes únicos. É uma simulação de estoque, não recomendação de consumo. Preços editáveis ficam no aparelho; são estimativas e referências de varejo, não médias estatísticas nem cotação ao vivo. Não inclui entrega.

## Fotografias
Os cards usam links de imagens de sites externos e atribuição. Algumas imagens ilustram versões semelhantes, e o licor da vaquinha pode aparecer como garrafa. A disponibilidade e os direitos de uso dependem do fornecedor. O funcionamento visual no site publicado e a implantação do servidor devem ser verificados.
