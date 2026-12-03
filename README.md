> **Implantação informada pelo organizador:** https://script.google.com/macros/s/AKfycbyK-1a5YwDtQgc1HLR2UxC4I2PYcZidEr5erF85ewcMmqCsaHpDM1I0UgnGipXNURzP/exec
> O arquivo `index.html` agora redireciona para o aplicativo oficial. A interface completa está preservada em `Index.source.html`. Para atualizar a interface no Apps Script, copie o conteúdo de `Index.source.html` para o arquivo `Index.html` do Google e publique nova versão da implantação. Não copie o index.html de redirecionamento.

# Bar da Virada 2027

24 opções de drinks, receitas completas por porção, referências fotográficas externas, gesto de arrastar com rotação, inspirado no Tinder, e botões de acessibilidade, qualquer quantidade de favoritos (1 a 24) por cédula, revisão e confirmação definitiva. Sugestões de receitas ou ingredientes ficam em uma lista para avaliação.

## GitHub Pages
Em Settings > Pages, selecione Deploy from a branch, main, /(root). O arquivo Index.source.html sozinho é uma prévia local: votos, sugestões e bloqueio dependem do navegador, não são compartilhados.

## Votação compartilhada (Google Apps Script)
1. Crie ou abra seu projeto em https://script.google.com/.
2. Cole o conteúdo atualizado de Code.gs no arquivo de código.
3. Crie ou atualize o arquivo HTML chamado Index com o conteúdo de Index.source.html.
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

## Versão 06 — ajustes de compras e registro individual
- O orçamento pode usar o total automático de votantes ou um número manual de pessoas; neste último caso, a opção por votos estima o grupo proporcionalmente aos votos registrados. É possível montar uma seleção manual antes de haver votos.
- Todos os ingredientes necessários começam incluídos. Desmarque itens, edite quantidades comerciais (garrafas, kg, embalagens) e preços. O preço editado na lista é o preço padrão usado em toda a simulação. As quantidades manuais prevalecem sobre as sugestões até restaurar a lista. A lista alerta quando há exclusões ou redução abaixo da quantidade sugerida.
- Os preços e ajustes de compra são locais ao navegador, não compartilhados. O submenu Preços permite editar individualmente, aplicar um percentual global e restaurar os valores originais. A lista copiada contém os itens incluídos, total e rateio.
- O armazenamento oficial de votos depende da implantação do Apps Script. Cada convite individual aceita apenas uma cédula, com 1 a 24 escolhas. Os registros persistem nas propriedades do projeto até serem removidos ou o projeto ser excluído. O ranking público mostra somente totais; o organizador deve manter a associação privada entre códigos e nomes.
- Para exportar uma cópia dos votos individuais, execute manualmente exportarVotos_ no editor Apps Script e autorize o acesso ao Google Sheets. O registro da execução mostra a URL de uma nova planilha privada. Cada linha inclui o código, as escolhas e colunas por drink. Não publique a planilha nem compartilhe os códigos; o export é um retrato do momento, não uma sincronização contínua.
