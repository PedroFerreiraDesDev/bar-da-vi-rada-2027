> **Implantação informada pelo organizador:** https://script.google.com/macros/s/AKfycbzttM73Smor1nwIvACIoaSpL2gP-q4HY1LJtqPNrA4hzTHWzzMqyOB-Y5-a2yt0JV5p/exec
> O arquivo `index.html` agora redireciona para o aplicativo oficial. A interface completa está preservada em `Index.source.html`. Para atualizar a interface no Apps Script, copie o conteúdo de `Index.source.html` para o arquivo `Index.html` do Google e publique nova versão da implantação. Não copie o index.html de redirecionamento.

# Bar da Virada 2027

**Versão atual: 13.** As instruções de convites manuais e confirmação editável das versões anteriores foram substituídas pelo fluxo abaixo.

24 opções de drinks, receitas completas por porção, referências fotográficas externas, gesto de arrastar com rotação, inspirado no Tinder, e botões de acessibilidade, qualquer quantidade de favoritos (1 a 24) por cédula, revisão e confirmação editável. Sugestões de receitas ou ingredientes ficam em uma lista para avaliação.

## GitHub Pages
Em Settings > Pages, selecione Deploy from a branch, main, /(root). O arquivo Index.source.html sozinho é uma prévia local: votos, sugestões e bloqueio dependem do navegador, não são compartilhados.

## Votação compartilhada — versão 07
1. Abra o projeto Apps Script existente. Substitua Código.gs pelo conteúdo atual de Code.gs e Index.html pelo conteúdo de Index.source.html (não index.html, que só redireciona).
2. Remova qualquer função pública temporária gerarConvites() ou exportarVotos() antes de publicar. Funções terminadas em underscore permanecem privadas.
3. Implantar > Gerenciar implantações > editar a implantação existente > Nova versão > Implantar. Mantenha o mesmo URL /exec e as permissões de acesso pretendidas.
4. Não é necessário distribuir códigos de convite. Cada navegador cria um identificador aleatório, salvo localmente. Após votar, o usuário pode guardar o código de recuperação opcional em privado. Códigos antigos continuam aceitos para recuperar votos existentes.
5. O novo voto substitui a cédula anterior do mesmo identificador; o total de votantes únicos não aumenta. Sem autenticação, outro navegador/dispositivo ou limpeza dos dados pode gerar nova identidade; recuperar a anterior evita isso. Não há garantia de uma pessoa física por voto.
6. Sugestões aparecem na aba Ideias e as três mais apoiadas na parcial. Apoios podem ser retirados e não entram na contagem oficial nem nas compras. O placar público é agregado.
7. Teste antes de divulgar: registre um voto, altere-o, verifique o total em outro aparelho, recupere o mesmo voto usando o código opcional e publique uma sugestão. Não divulgue os códigos.

## Orçamento
Por padrão, o cálculo usa todos os drinks com votos e três porções por participante por drink, com opções de top 3, top 5, top 10 ou seleção manual do cardápio final e cenário alternativo de três porções somente por eleitor de cada drink. Soma ingredientes compartilhados, arredonda embalagens para cima e divide o custo das compras pelo número de votantes únicos. É uma simulação de estoque, não recomendação de consumo. Preços editáveis ficam no aparelho; são estimativas e referências de varejo, não médias estatísticas nem cotação ao vivo. Não inclui entrega.

## Fotografias
Os cards usam links de imagens de sites externos e atribuição. Algumas imagens ilustram versões semelhantes, e o licor da vaquinha pode aparecer como garrafa. A disponibilidade e os direitos de uso dependem do fornecedor. O funcionamento visual no site publicado e a implantação do servidor devem ser verificados.

## Lista de supermercado
As compras são consolidadas por ingrediente antes do arredondamento. Destilados, vinhos e misturadores são exibidos por garrafa/embalagem e capacidade em litros; frutas a granel em kg, arredondados a cada 0,5 kg, com rendimento aproximado do maracujá (33%) e abacaxi (55%). Limão: peso estimado de 100 g/unidade. Cachaça: embalagem de 1 L; outras bebidas mantêm tamanhos comerciais específicos. Os preços de frutas são estimativas por kg editáveis, não cotação. A lista inclui subtotal por produto, total geral, rateio e cópia para compartilhar. A interação de cards usa Pointer Events e transformações CSS inspiradas na lógica de arraste do p5.js, sem dependência externa. A revisão permite selecionar todos, retirar ou incluir qualquer opção antes da confirmação editável.

## Versão 06 — ajustes de compras e registro individual
- O orçamento pode usar o total automático de votantes ou um número manual de pessoas; neste último caso, a opção por votos estima o grupo proporcionalmente aos votos registrados. É possível montar uma seleção manual antes de haver votos.
- Todos os ingredientes necessários começam incluídos. Desmarque itens, edite quantidades comerciais (garrafas, kg, embalagens) e preços. O preço editado na lista é o preço padrão usado em toda a simulação. As quantidades manuais prevalecem sobre as sugestões até restaurar a lista. A lista alerta quando há exclusões ou redução abaixo da quantidade sugerida.
- Os preços e ajustes de compra são locais ao navegador, não compartilhados. O submenu Preços permite editar individualmente, aplicar um percentual global e restaurar os valores originais. A lista copiada contém os itens incluídos, total e rateio.
- O armazenamento oficial de votos depende da implantação do Apps Script. Cada identificador aceita uma cédula editável, com 1 a 24 escolhas. Os registros persistem nas propriedades do projeto até serem removidos ou o projeto ser excluído. O ranking público mostra somente totais; o organizador pode exportar os identificadores e escolhas, sem nomes obrigatórios.
- Para exportar uma cópia dos votos individuais, execute manualmente exportarVotos_ no editor Apps Script e autorize o acesso ao Google Sheets. O registro da execução mostra a URL de uma nova planilha privada. Cada linha inclui o código, as escolhas e colunas por drink. Não publique a planilha nem compartilhe os códigos; o export é um retrato do momento, não uma sincronização contínua.

## Versão 08 — recuperação simplificada e administração
- Novos participantes recebem um identificador aleatório de 12 caracteres Crockford Base32, apresentado em três blocos de quatro. Identificadores anteriores de 16/32 caracteres continuam aceitos para não perder votos. A recuperação é opcional, e o código deve ficar privado.
- Nome ou apelido opcional na confirmação; aparece apenas para o próprio participante e no painel autenticado. Não há login obrigatório nem garantia de uma pessoa física por navegador.
- No editor Apps Script, abra Configurações do projeto (engrenagem) > Propriedades do script > Adicionar propriedade. Nome: ADMIN_PASSWORD; valor: senha privada de pelo menos 12 caracteres, preferencialmente aleatória e exclusiva. Nunca coloque a senha no GitHub, no HTML, em mensagens coletivas ou na URL. Salve.
- Substitua Código.gs e Index.html com as fontes atualizadas do repositório (Code.gs e Index.source.html). Em Implantar > Gerenciar implantações, edite a implantação vinculada ao GitHub e publique Nova versão. Não use index.html, que é apenas um redirecionamento. Desative implantações antigas desnecessárias, especialmente se contiverem funções públicas temporárias de geração de convites.
- Na interface, abra Administração no rodapé e informe a senha. A validação e as exclusões são feitas no servidor. O painel permite consultar votos, excluir individualmente com confirmação ou digitar ZERAR para remover todos os votos. Receitas, sugestões e apoios permanecem. Participantes removidos podem votar novamente; não há bloqueio permanente. A senha fica em memória apenas enquanto o painel está aberto e o servidor limita tentativas incorretas.
- Testes simulados: atualização de voto, recuperação do código formatado, rejeição de senha incorreta, exclusão individual, reset e preservação de sugestões. Falta validar a implantação real.

## Versão 09 — preços oficiais e rendimento
- Preços oficiais são armazenados nas propriedades do servidor e disponibilizados no resultado compartilhado; somente adminSavePrices, autenticado pela senha ADMIN_PASSWORD, pode alterá-los. A aba Preços é somente leitura para participantes. Valores antigos editados localmente não são importados automaticamente.
- Lista de compras, inclusões, quantidades, número de pessoas e porções são pessoais, salvos no navegador. A lista considera os preços oficiais. Não é uma lista compartilhada.
- Rendimento: máximo isolado por receita e estimativa conjunta proporcional ao cardápio e limitada à meta planejada. Ingredientes compartilhados não são contados duas vezes. Excluídos e estoque doméstico não entram no cálculo; rendimentos de frutas são aproximados. O cálculo conjunto é conservador e pode deixar sobras.
- Cardápio passa a 27 opções (IDs 25–27): vodka com energético, gin com energético tropical e energético cítrico sem álcool. Evite misturar álcool e cafeína. Preços das latas são estimativas; fotografia de vodka é referência externa, duas novas opções ainda sem foto verificada.
- Substitua Código.gs e Index.html no projeto existente pelas fontes Code.gs e Index.source.html, e publique nova versão da implantação já vinculada ao GitHub. Testes simulados de permissão administrativa, preço inválido e votação nas três novas opções passaram; falta teste no aplicativo publicado.

## Versão 10 — orçamento total e diagnóstico administrativo
- Padrão de 5 copos totais por pessoa, editável, incluindo opções sem álcool; não é recomendação de consumo. O total é distribuído entre as receitas selecionadas, por votos ou igualmente, sem multiplicar pelo número de receitas. Quando o número de receitas cabe na meta por pessoa, reserva uma porção por pessoa de cada receita; caso contrário, uma por receita quando o total comporta. Restos são distribuídos por maiores frações.
- A migração inicia uma nova lista local de ajustes para evitar preservar quantidades infladas da versão anterior. Número de pessoas e preços oficiais são preservados; meta e distribuição usam novas chaves locais.
- Rendimento conjunto aloca primeiro as porções planejadas, sem duplicar ingredientes, e estima porções extras a partir do estoque restante em ordem de ranking. É uma estimativa factível, não uma otimização global.
- Administração mostra a versão da interface e do servidor, mensagens específicas para ADMIN_PASSWORD ausente ou curta, erros de chamada e acesso pelo botão na aba Preços. A senha permanece privada e deve ter ao menos 12 caracteres. Não altere ou remova a proteção.
- Publicar ambos os arquivos em nova versão da implantação vinculada. Teste real ainda necessário. Testes de alocação com 0–27 receitas, 0–20 pessoas e 1–8 copos por pessoa passaram nos dois modos.

## Versão 11 — votação e parcial compactas
- Banner oculto durante votação e na parcial; card e controles ajustados à altura da tela. Ranking e sugestões acessíveis em janelas separadas. Interface V11 compatível com servidor V10; orçamento e administração preservados.
- Atualize somente Index.html com Index.source.html e publique a versão. Validação visual no aplicativo publicado ainda necessária.

## Versão 12 — tutorial e ajuda
- Tutorial de cinco etapas no primeiro acesso deste navegador, com demonstrações animadas, navegação entre etapas, opção de pular e repetir. Não altera votos. Botão ? disponível em todas as abas; tutorial respeita preferência de movimento reduzido.
- Interface V12 mantém servidor V10. Atualize apenas Index.html (fonte Index.source.html), salve e publique nova versão. Sintaxe e IDs verificados; visual em produção ainda precisa de teste.

## Versão 13 — tutorial de todas as abas
- 12 etapas animadas, divididas em Votar, Parcial, Ideias e Compras. Ajuda contextual abre a etapa da aba/subaba atual; capítulos permitem navegar diretamente. O novo tutorial aparece uma vez por navegador, sem alterar votos, sugestões, preços ou simulações. Exemplos são ilustrativos e não registram interações reais.
- Atualizar somente Index.html com Index.source.html. Servidor V10 permanece compatível. Sintaxe JavaScript, 12 etapas e referências de IDs validadas; teste visual na implantação ainda necessário.
