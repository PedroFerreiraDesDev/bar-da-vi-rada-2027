# Bar da Virada 2027

24 opções de drinks, receitas completas por porção, referências fotográficas externas, gesto de arrastar com rotação, inspirado no Tinder, e botões de acessibilidade, qualquer quantidade de favoritos (1 a 24) por cédula, revisão e confirmação definitiva. Sugestões de receitas ou ingredientes ficam em uma lista para avaliação.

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
Por padrão, o cálculo usa todos os drinks com votos e três porções por participante por drink, com opções de top 3, top 5, top 10 ou seleção manual do cardápio final e cenário alternativo de três porções somente por eleitor de cada drink. Soma ingredientes compartilhados, arredonda embalagens para cima e divide o custo das compras pelo número de votantes únicos. É uma simulação de estoque, não recomendação de consumo. Preços editáveis ficam no aparelho; são estimativas e referências de varejo, não médias estatísticas nem cotação ao vivo. Não inclui entrega.

## Fotografias
Os cards usam links de imagens de sites externos e atribuição. Algumas imagens ilustram versões semelhantes, e o licor da vaquinha pode aparecer como garrafa. A disponibilidade e os direitos de uso dependem do fornecedor. O funcionamento visual no site publicado e a implantação do servidor devem ser verificados.

## Lista de supermercado
As compras são consolidadas por ingrediente antes do arredondamento. Destilados, vinhos e misturadores são exibidos por garrafa/embalagem e capacidade em litros; frutas a granel em kg, arredondados a cada 0,5 kg, com rendimento aproximado do maracujá (33%) e abacaxi (55%). Limão: peso estimado de 100 g/unidade. Cachaça: embalagem de 1 L; outras bebidas mantêm tamanhos comerciais específicos. Os preços de frutas são estimativas por kg editáveis, não cotação. A lista inclui subtotal por produto, total geral, rateio e cópia para compartilhar. A interação de cards usa Pointer Events e transformações CSS inspiradas na lógica de arraste do p5.js, sem dependência externa. A revisão permite selecionar todos, retirar ou incluir qualquer opção antes da confirmação definitiva.
