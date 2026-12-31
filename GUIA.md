# Arquivo JW 1.3.0 para Windows

## Visita guiada

Na primeira abertura após instalar ou atualizar para a 1.1.3, escolha **Começar** para conhecer a aplicação em 12 passos. A visita usa exemplos e não altera as suas informações. Use **Anterior** e **Seguinte** ou as setas esquerda e direita. Use Tab para percorrer os botões e Enter para ativar o botão selecionado.

Escolha **Saltar visita** ou prima Esc para sair. Depois de sair ou concluir, a visita deixa de aparecer automaticamente neste perfil. Para repetir, abra **Ajuda → Visita guiada** no menu lateral.

## Primeira utilização

1. Abra **Instalar-ArquivoJW.exe** para instalar apenas para o seu utilizador. O assistente cria um atalho no menu Iniciar e pergunta se quer abrir a aplicação. O instalador ainda não tem assinatura digital.
2. Para experimentar sem instalar, abra **ArquivoJW.exe**. Noutro computador, extraia todo o ZIP antes de abrir o executável. Mantenha os ficheiros juntos.
3. Comece por **Novo item** ou **Importar e exportar → Importar documentos**. Esta versão começa vazia. 
4. A versão instalada e a versão extraída usam a mesma biblioteca do utilizador Windows. Não precisa de instalar o SDK ou o .NET. Precisa do Microsoft Edge WebView2 Runtime x64. A aplicação funciona sem ligação à Internet para a biblioteca, pesquisa e partilha local.

## Procurar e organizar

- Use Ctrl+F e escreva palavras ou o início das palavras. A lista é filtrada enquanto escreve. Prima Enter ou clique em Pesquisar para selecionar o primeiro resultado. Limpe o campo para voltar a ver os itens dos filtros atuais. «animo» encontra «ânimo». «Sal 34:18» também encontra «Salmo 34:18». Esta equivalência ainda não abrange todos os livros.
- A pesquisa inclui o título e o texto. No item aberto, as ocorrências ficam a amarelo e a atual aparece sublinhada em verde escuro. Use **Seguinte** ou **F3** para avançar e **Anterior** ou **Shift+F3** para recuar. Clique no contador para voltar à posição atual. A navegação recomeça no início depois da última ocorrência e funciona no modo de leitura.
- Selecione **Filtros**. Em cada grupo escolha se é suficiente corresponder a uma opção ou se é preciso corresponder a todas. Os dois grupos combinam-se com a pesquisa.
- Crie categorias em **Organizar**. Use uma barra para separar níveis, por exemplo Pastoreio/Encorajamento. A pesquisa por uma categoria existente inclui as suas subcategorias. Ao mover ou renomear uma categoria, as subcategorias acompanham a alteração.
- Use Ctrl+N para criar e Ctrl+S para guardar no editor. O rascunho local recupera campos de texto e formatação. Guarde antes de sair para preservar também imagens, ligações e classificações.
- Em **Imagens do item**, selecione vários ficheiros ou carregue um endereço direto de cada vez. Quando o site não autoriza a leitura, escolha uma cópia local. Arraste ou use Subir e Descer. **Tornar principal** não altera a sequência. Clique para ampliar, navegue com as setas e feche com Esc.
- Para relacionar itens, expanda **Itens relacionados** e procure o título. **Ver também** permite indicar outras áreas sem classificar o item nelas.
- No fim do item, use o livro para entrar no modo de leitura, a impressora para imprimir ou as duas folhas para copiar. O botão vermelho com o caixote do lixo pede confirmação antes de eliminar.
- A− e A+ ajustam a letra. A escala fica guardada. O modo de leitura oculta a navegação.

## Pesquisa avançada e organização

- Em Biblioteca, escreva `"paz interior"` para procurar uma frase exata num campo. Combine termos com **E** (todos), **OU** (qualquer) e exclua com `-termo` ou `-"frase"`. Os operadores em maiúsculas distinguem-se das palavras normais. Por exemplo: `ânimo OU esperança -desânimo`.
- Em **Pesquisas e recentes**, guarde a pesquisa atual com os filtros, ordenação e referência bíblica. Volte a abrir pesquisas e itens recentes ou limpe apenas o histórico. As preferências e o histórico são locais; os itens privados não aparecem na lista de itens recentes.
- Em **Organizar → Encontrar duplicados**, reveja candidatos por coincidência de conteúdo (texto, transcrição, imagem ou título coincidente), compare dois itens e escolha o que conservar quando os campos diferem. A união agrega classificações, favoritos, imagens e ligações, mantendo a identidade do primeiro item e a privacidade se qualquer um era privado. É criada uma cópia antes da alteração. Notas com origens diferentes ou revisões diferentes do JW Library não podem ser juntas automaticamente.
- Em **Organizar**, escolha **Cor e ícone** em cada categoria.

## Aparência e pérola do dia

Em **Definições → Aparência e apresentação**, escolha o tema claro, escuro ou alto contraste. O botão **Ocultar menu/Mostrar menu** recupera a navegação. Na Biblioteca escolha **Lista**, **Cartões** ou **Tabela** e ajuste a largura das colunas. As preferências são deste computador. A pérola do dia usa uma nota pública com texto, mantém a escolha durante o dia e nunca mostra itens privados; pode desativá-la nas definições.

## Índice bíblico

O editor e as importações reconhecem referências em português, abreviaturas e intervalos, por exemplo `Jo 3:16, 18-21; Sal 34:18` ou `Mt 5-7`. Reveja as referências reconhecidas no editor. Cada item pode ter várias referências estruturadas.

Em Biblioteca, abra **Índice bíblico**. Selecione livro, capítulo e versículo ou escreva uma passagem para filtrar, em conjunto com os restantes filtros de pesquisa. O índice mostra contagens dos itens associados e intervalos; nos intervalos entre capítulos, estão visíveis os limites explícitos. Uma nota associada apenas a um capítulo não é tratada como referência a um versículo específico. Confirme referências incertas. Pode copiar as referências ou abrir o capítulo inicial no jw.org; a abertura direta na aplicação JW Library depende do suporte do sistema.

## Cópias de segurança automáticas

Em **Importar e exportar → Cópias de segurança**, ative o agendamento, escolha uma pasta protegida, periodicidade diária (24 horas) ou semanal (7 dias) e quantas cópias manter (1 a 100). A primeira execução e as cópias em atraso ocorrem após abrir a aplicação; o agendamento funciona apenas enquanto o Arquivo JW está aberto. Pode executar imediatamente e consultar o último sucesso ou erro. A aplicação só remove cópias automáticas próprias verificadas; não apaga cópias manuais nem ficheiros alterados ou de outros programas. As cópias incluem itens privados, imagens e anexos; são cifradas quando a proteção local estiver ativa.

## Modo de orador

Abra um item e escolha **Modo de orador**, ou selecione vários itens na Biblioteca para criar uma sessão temporária pela ordem dos resultados. A janela mostra o conteúdo sem alterar a biblioteca. Pode alternar o tema, o tamanho da letra e o ecrã inteiro, passar ao item anterior/seguinte, definir a duração (1–300 minutos), iniciar, pausar ou repor o cronómetro e ver o tempo restante ou excedido. Prima Esc para sair e recuperar o foco. A sessão não cria uma preparação persistente.

## Importar documentos

Em **Importar e exportar → Importar documentos**, escolha a categoria de destino e selecione uma pasta (opcionalmente com subpastas) ou um ou vários ficheiros. Pode misturar TXT, Word (.docx), PDF com texto selecionável, Markdown (.md/.markdown) e HTML (.html/.htm).

Cada ficheiro gera um item cujo título é o nome do ficheiro. Revise o texto e os erros na pré-visualização antes de confirmar. A aplicação extrai texto localmente, sem enviar os documentos, executar código HTML, carregar imagens externas ou modificar os originais. A formatação avançada e as imagens não são conservadas. Os PDFs digitalizados sem texto necessitam de OCR; documentos Word antigos (.doc) devem ser convertidos para .docx. Para documentos com páginas digitalizadas e texto misto, reveja as páginas que contêm imagens.

Para TXT, Markdown e HTML, pode escolher a codificação; a deteção automática tenta UTF-8 e depois Windows-1252. Limites: 4 MB por ficheiro de texto, 32 MB por DOCX/PDF, 4 milhões de caracteres extraídos por documento e 60 milhões por seleção. Para volumes maiores, escolha subpastas.

Textos iguais depois de uniformizar os espaços são ignorados. Pode acrescentar categorias aos itens existentes ou escolher importar os novos itens como privados. A gravação é transacional e cria uma cópia automática da biblioteca existente. Se cancelar, pode repetir sem duplicar.

## Partilha e segurança

**Exportar** permite escolher itens públicos, categorias, etiquetas, itens relacionados ou apenas a estrutura. Confirme a seleção. As imagens e anexos dos itens selecionados seguem no pacote. Os favoritos e os itens privados ficam excluídos. Um item público pode conter dados pessoais no texto ou na fotografia, pelo que deve rever o conteúdo.

**Importar pacote** compara os identificadores e os conteúdos. Pode manter a versão local, usar a recebida, guardar ambas ou unir as associações. **Substituir toda a biblioteca** elimina também os itens privados da biblioteca ativa. Antes da alteração é criada uma cópia automática. Quando uma ligação aponta para um item que não foi enviado, pode ser resolvida numa importação posterior.

**Cópias de segurança** cria uma cópia completa incluindo privados. Guarde-a num destino protegido, de preferência noutro disco. Use **Recuperar biblioteca anterior** para a última cópia automática ou **Restaurar de ficheiro** para uma cópia escolhida. Os pacotes de partilha não têm cifragem. A cifragem de cópias completas depende da proteção local ou da opção portátil cifrada. Os hashes verificam integridade, não a identidade de quem enviou o ficheiro. Limites por pacote de 1 GiB descomprimido, 128 MiB de JSON e 20 mil entradas.

A pasta de dados é %LOCALAPPDATA%\ArquivoJW. Contém arquivo.db, Imagens, Copias, WebView e Retoma. Os rascunhos, modelos, pesquisas e preferências visuais são guardados no armazenamento local da biblioteca; preferências não sensíveis de interface e atualização permanecem no perfil WebView. A cache de voz pode conter transcrições e áudio de operações interrompidas. As cópias de biblioteca incluem o conteúdo guardado, sem cache e sem rascunhos. Revise periodicamente o espaço ocupado por Copias e Retoma. Não partilhe a pasta inteira.

## Multimédia e Ollama

- **Transcrever → Escolher ficheiro** aceita SRT ou VTT diretamente. Para vídeo e áudio instale FFmpeg e FFprobe no PATH. Prefira uma faixa de texto em português se estiver disponível. Faixas gráficas não são convertidas para texto.
- Para reconhecimento local de voz é preciso Python 3.10 a 3.14 com o comando python disponível no PATH, faster-whisper instalado nesse Python e o modelo Systran/faster-whisper-small já em cache. A aplicação executa Python em modo isolado. Não descarrega modelos automaticamente. Para retomar, escolha o mesmo ficheiro e idioma. Os blocos concluídos são reutilizados.
- Após processar, reveja as legendas. Guarde SRT ou VTT para os tempos, TXT para texto corrido ou **Criar item** para guardar a transcrição. As legendas com tempos são exportadas em separado.
- Para usar IA, inicie o Ollama e escolha um modelo local em **Definições**. A aplicação liga a 127.0.0.1 na porta 11434. Teste primeiro um excerto curto. Confira referências e traduções antes de aceitar. O botão de resumo está no editor. Pode usar a biblioteca e o reconhecimento de voz sem Ollama.

## Instalar e desinstalar no Windows

Feche o Arquivo JW antes de executar o instalador Inno Setup. Instala apenas para o utilizador atual, mantém os dados da biblioteca e atualiza o atalho no menu Iniciar.

Se usava uma versão até à 1.1.1, execute o novo instalador uma vez para registar a desinstalação em **Definições → Aplicações → Aplicações instaladas → Arquivo JW**. A atualização dentro da aplicação usa o ZIP e, por si só, não cria esse registo.

A desinstalação retira os ficheiros instalados pelo Inno Setup e o atalho. Conserva a biblioteca, as imagens e as cópias de segurança. Pastas de versões anteriores ou instaladas separadamente pelo atualizador podem permanecer. A versão portátil funciona sem registo.

## Atualizar a aplicação

A versão 1.0.0 exige uma última atualização manual. Feche a aplicação e instale a [versão mais recente](https://github.com/carlosqrib/arquivo-jw-releases/releases/latest). Se usar a edição portátil, extraia o novo ZIP completo numa pasta separada e abra ArquivoJW.exe. A biblioteca fica no perfil do Windows e continua disponível.

A partir da 1.0.1, **Definições → Atualizações** permite ligar ou desligar a consulta diária ao GitHub, ativa por defeito. A consulta usa a ligação à Internet e não envia os itens da biblioteca. Se a verificação falhar, a aplicação tenta novamente uma hora depois enquanto estiver aberta. Também pode escolher **Verificar atualizações** em Definições ou Acerca de.

Quando surgir um aviso, escolha **Mais tarde** para o ocultar ou **Atualizar agora**. Guarde primeiro as legendas em edição. Depois da confirmação, a aplicação descarrega o ZIP Windows x64, compara o tamanho e o SHA-256 com os dados do GitHub e confere a versão. Cria uma cópia local da biblioteca antes de reiniciar. Esta verificação de integridade não substitui uma assinatura digital.

Na edição instalada, a aplicação atualiza o atalho no menu Iniciar. Na edição portátil, passe a usar o executável da nova pasta indicada na confirmação. A pasta antiga fica disponível para regressar à versão anterior, exceto quando a cifragem local está ativa: versões anteriores à 1.3.0 não conseguem abrir a biblioteca cifrada.

## Remoção

Feche a aplicação antes de instalar outra versão. O instalador usa pastas de versão em %LOCALAPPDATA%\Programs\ArquivoJW e atualiza o atalho no menu Iniciar. Para retirar a aplicação, remova o atalho e essa pasta de programas. A biblioteca fica separada. Não elimine a pasta de dados se pretender conservar a biblioteca.

## Organizar vários itens

No editor, escolha uma ou mais categorias em **Onde deve aparecer?** e etiquetas em **Temas**. Use **Ver também** para criar uma ligação sem mudar a classificação. Na biblioteca, clique numa categoria ou etiqueta do item para filtrar.

Use **Selecionar vários** e clique nos cartões ou nas caixas. Também pode começar com **Ctrl + clique**. Com o teclado, use Tab e Espaço. Em **Ações em lote → Tornar privado**, reveja os itens e confirme. Os itens privados ficam excluídos das próximas partilhas. Pode selecionar os visíveis ou todos os resultados. Mudar os filtros limpa a seleção. Reveja a pré-visualização antes de confirmar. Mover retira apenas a categoria de origem. Retirar de uma categoria mantém o item na biblioteca. Eliminar apaga o item e as ligações para ele.

Durante a pesquisa, ordene por **Mais ocorrências** ou **Menos ocorrências**. O total inclui o título e os restantes campos pesquisáveis. Ao clicar num endereço, confirme o domínio e o endereço completo antes de abrir o navegador. Também pode copiar o endereço ou cancelar.

## Importar notas bíblicas

1. Em **Importar e exportar → Notas do JW Library**, escolha uma cópia de segurança .jwlibrary de esquema 14 ou 16. O ficheiro original permanece intacto.
2. Reveja as notas novas associadas a versículos, selecionadas inicialmente. Consulte também as notas de capítulo e as referências a confirmar. Verifique a referência antes de importar. As notas vazias são ignoradas.
3. Escolha categorias e etiquetas. A opção de associar etiquetas vem marcada. A aplicação reutiliza as existentes e cria as que faltam. Desmarque a opção para ignorar as etiquetas da origem. Por defeito as notas ficam privadas, excluídas dos pacotes de partilha. As cópias de segurança incluem dados privados e devem ser protegidas.
4. Confirme a seleção. A aplicação cria uma cópia de segurança antes de gravar. Ao repetir a importação, as notas idênticas são ignoradas. Compare as versões antes de substituir uma nota alterada, pois pode perder edições locais do texto. Uma nota ausente na nova cópia mantém-se na biblioteca.

## Editor formatado e modelos

Em **Novo item** ou **Editar item**, selecione texto e use negrito, itálico, sublinhado, realce colorido, títulos, alinhamento, listas ou tabela. Alterne para **Texto simples** se preferir. O texto simples correspondente à formatação continua pesquisável. Use Desfazer/Refazer no editor. O rascunho de texto é guardado automaticamente; **Guardar item** confirma a edição completa, incluindo imagens, anexos, ligações e classificações. Os rascunhos e modelos são locais; não são enviados nos pacotes nem incluídos nas cópias completas da biblioteca.

Em **Versões anteriores do texto**, pode pré-visualizar e restaurar uma versão para o rascunho antes de guardar. Mantém até 10 versões e até dois milhões de caracteres por item; não é uma cópia integral de imagens ou classificações. As versões anteriores não seguem nos pacotes públicos. Em **Modelos de item**, insira uma estrutura de ilustração ou pérola, ou crie, edite e elimine os seus próprios modelos de texto.

## Itens por passagem e autoria

Abra um item com referências e expanda **Outros itens e ilustrações associados às passagens**. Escolha uma passagem; as associações usam referências e intervalos guardados, não uma pesquisa externa. Itens privados estão excluídos por defeito, podendo ser incluídos apenas nesta consulta local. O editor tem campos **Autor original** e **Fonte original ou origem documental**: preencha quando conhecidos; o nome do ficheiro importado é uma indicação documental, não uma identificação automática do autor.

## Anexos PDF e excertos

Arraste documentos suportados para a aplicação para os analisar antes de importar. No editor, arraste PDFs, ou use **Anexos PDF**; ficam associados ao item e integram as cópias e, para itens públicos selecionados, os pacotes de partilha. A aplicação valida o PDF sem abrir conteúdo ativo. Limites: 8 anexos por item, 16 MB por PDF, 48 MB e 512 ficheiros na biblioteca; também há um limite total de JSON para manter a cópia segura. Para guardar uma cópia externa de um anexo privado, confirme o aviso: o ficheiro externo não está cifrado.

Em Transcrever, arraste um ficheiro multimédia ou escolha-o como antes. Depois de obter legendas, defina o início e fim do excerto pelas linhas e escolha guardar como item. O nome do original e os tempos ficam associados, sem copiar o vídeo ou áudio. Revise o texto antes de guardar.

## Exportar preparação e partilhar por data

Abra um item, selecione vários itens na Biblioteca ou utilize o modo de orador, e escolha **Exportar preparação**. Escolha o título e PDF ou Word (.docx). Exporta texto, referências, autor e fonte, descrições de imagens, nomes de anexos e indicação de excertos, sem incorporar as imagens, ficheiros ou formatação visual avançada. Não cria uma preparação persistente. O PDF usa uma fonte do Windows para português; perante caracteres não suportados, use Word. Limite de 500 itens e 500 mil caracteres. Por defeito exclui privados; a inclusão de privados exige escolha e confirmação, porque ambos os ficheiros são externos e não cifrados.

Na partilha, **Itens novos ou alterados desde** aplica a data local inclusive aos itens e aos relacionados. Só itens públicos são elegíveis. Alterações do conteúdo ou classificações contam; marcar favorito não conta. Para itens anteriores a esta versão usa a data existente. A estrutura de categorias é independente da data.

## Cifragem local opcional

Em **Importar e exportar → Cópias de segurança → Proteção local da biblioteca**, ative a proteção se quiser cifrar dados locais. A aplicação usa AES-GCM com a chave protegida pela conta Windows (DPAPI), cifra a biblioteca inteira, incluindo privados, anexos, imagens e preferências protegidas, e cria o índice de pesquisa em memória. A ativação exige primeiro criar e verificar uma cópia portátil cifrada por palavra-passe. Guarde-a e a palavra-passe em locais seguros, separados. Depois da ativação, versões antigas não conseguem abrir a biblioteca cifrada.

Com a proteção ativa, as cópias normais e agendadas são cifradas e exigem a conta Windows original. Para mudar de computador use **Guardar cópia portátil cifrada**; a palavra-passe não fica guardada na aplicação. As cópias antigas continuam legíveis e não são apagadas automaticamente. A opção **Guardar cópia compatível sem cifra** exige confirmação, inclui privados e deve ser guardada apenas num destino protegido. Se perder a chave Windows, conserve a pasta de dados original e use a cópia portátil e palavra-passe numa biblioteca nova. Ative também a proteção local no novo perfil; enquanto estiver desativada, os dados restaurados ficam em texto legível no disco. As cópias incluem os itens guardados, não rascunhos, modelos, histórico de pesquisa ou outras preferências locais.

A cifragem não bloqueia a aplicação nem impede o acesso por quem utiliza a mesma conta Windows. Não protege originais, ficheiros exportados, cópias antigas, cache de retoma da transcrição, memória ou vestígios anteriores no disco. Para proteção adicional utilize a segurança da conta e cifragem integral do disco. Se a migração ficar incompleta, conserve a cópia de recuperação, liberte espaço e volte a abrir a aplicação; nunca substitua a chave ou apague a biblioteca sem uma cópia verificada.

## Sugestões e pesquisa em linguagem natural (Ollama)

Com o Ollama local iniciado e um modelo local instalado, use **Sugestões de organização** no editor. Reveja o título, as etiquetas e categorias sugeridos e selecione o que quer aplicar. A biblioteca só muda ao guardar. Em Biblioteca, utilize **Pesquisa em linguagem natural** para formular uma pergunta; a aplicação procura candidatos na biblioteca e permite abrir os itens originais. A IA não cria citações nem afirma que os candidatos são conteúdo bíblico oficial. Os excertos, referências e fontes apresentados vêm dos itens guardados; confira-os na origem.

A pesquisa IA é limitada a um conjunto de candidatos locais, não substitui a pesquisa normal, e não guarda a pergunta no histórico. O acesso utiliza apenas o endpoint local e tenta excluir modelos remotos. Conteúdo privado permanece excluído por defeito; a sua inclusão requer autorização explícita por pedido. Não utilize um Ollama ou modelo de origem não confiável. A qualidade das sugestões depende do modelo e deve ser revista.
