# Changelog

As versões do projeto, da mais nova para a mais antiga.

Cada entrada diz o que mudou, por que mudou e o impacto real.

## [Unreleased]

### Modificado

- **O modo compacto liga só com 640 px de altura ou menos.** Antes, ligava com 700 px. Em uma tela de 1920 × 1080 com o Windows a 125%, a barra de favoritos do navegador fazia a altura cair abaixo de 700 px. O logo encolhia e a interface ficava apertada, e só o zoom de 90% resolvia. Medido em 641 px: a página não rola e o logo fica com 48 px. A tela de 1280 × 633 continua no compacto. É o mesmo limite do Workpad Engine e do Calendar Engine.
- **O branco do logo é o `#e4e4e4` em todo lugar.** No tema escuro, o logo da barra do topo, o favicon, o cartão de Download e os ícones do app usam a cor do texto. É o mesmo branco do Workpad Engine e do Calendar Engine. O logo da barra era `#ffffff`, e os ícones do app eram `#fafafa`.
- **Nos diagramas da Arquitetura, o laranja fica só no Download do fluxo do Quine.** O bloco Quine perde a borda laranja nos componentes e no ciclo de vida. As setas e o painel do ciclo de vida passam ao cinza. Segue a decisão D-0077 do repositório de referência. Pedido do dono.

## [29.15.0] - 2026-12-01

As abas do Visual Builder ganham os nomes da tela principal, e os textos dizem o que cada ajuste faz. O nome de outro projeto do autor sai do changelog e de todo o histórico.

Teste do Export User (`AGENTS.md`, seção 5): o `exportuser.py` da referência exportou as cópias Admin e User no Edge 158 e as abriu por `file://`: 12 PASS e 0 FAIL. A User abriu sem erro no console e sem o painel de administração.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência (28 PASS). O Visual Builder foi conferido no Edge, no Chrome, no Firefox e no WebKit, em 4 tamanhos, sem nada que role ou corte. O `validate.sh` completo deu 35 PASS e 0 FAIL, com 48 testes de fluxo nos 4 navegadores.

### Modificado

- **As abas do Visual Builder têm os nomes da tela principal: Interface, Identificação, Exportação e Histórico (D-0238).** A aba dos campos "Quem" e "O que" chamava-se Histórico, a dos ajustes do PDF chamava-se Captura, e a limpeza das sessões ficava em Manutenção. Para quem administra, cada ajuste fica na aba com o nome da parte da tela que ele muda. A imagem do Visual Builder no README foi gerada de novo.
- **O subtítulo e as descrições do Visual Builder dizem o que cada ajuste faz.** O subtítulo passa a "Preferências da ferramenta", porque o painel ajusta também o PDF e o histórico. O "Texto inicial" e o "Texto em destaque" dizem que são a primeira e a segunda parte do título, como o "Texto final" já dizia. A "Dimensão máxima" diz que o limite é em pixels.
- **A imagem do editor no README segue a ordem do uso.** O 1 é a ferramenta Seta, o 2 é a seta desenhada, e o 3 passa do Descartar para o Aplicar alterações. A linha do 2 sai reta até a ponta da seta. A do 3 liga o título ao número, pela regra nova do gerador da referência (D-0075 de lá).

### Removido

- **O nome de outro projeto do autor sai do changelog e de todo o histórico (D-0237).** Sete linhas do changelog e frases de versões antigas do README, do `AGENTS.md` e de comentários do HTML citavam um projeto irmão. O histórico foi reescrito com as datas de antes, e todos os commits e tags mudaram de código. Os 5 códigos de commit citados no changelog e no `AGENTS.md` passam aos novos. Para quem usa, nada muda: o arquivo de cada release é o mesmo.

### Corrigido

- **O controle da "Qualidade do PDF" fica na cor principal.** Ele saía azul, a cor do navegador, porque não tinha o `accent-color`. Agora segue a cor principal, como as caixas de marcação, e acompanha a cor que quem administra escolher. Medido: 3,19:1 sobre o fundo claro e 5,22:1 sobre o escuro, acima dos 3:1 da WCAG 2.2.
- **A "Limpeza automática" do Visual Builder diz que conta o tempo sem uso.** O texto dizia "sessões mais antigas", mas a limpeza apaga a sessão pela última mudança: uma sessão antiga, mexida ontem, fica. O README já dizia "sem uso". A descrição passa também do infinitivo para a terceira pessoa, como as outras.
- **Os círculos de cor do Visual Builder mostram o foco do teclado.** O seletor de cor fica invisível dentro do círculo, e o Tab chegava a ele sem nada à vista (WCAG 2.2, critério 2.4.7). Agora o círculo ganha o contorno de foco dos outros controles. (F-0270)
  - Teste do `fluxos.py` nos 4 navegadores.

## [29.14.2] - 2026-11-30

O painel do Visual Builder fica parado ao trocar de aba, diz qual aba está aberta e dá nome a cada campo para o leitor de tela. A tipografia passa aos tokens, e o código tem uma instrução por linha.

Auditoria de 30 de novembro de 2026, com os achados F-0262 a F-0269. A auditoria executou o `validate.sh` e mediu as telas em 4 navegadores, 4 tamanhos e 2 temas. Testou também o HTML de fora no visualizador e o teclado. O F-0264 e o F-0265 ficaram em "Pendentes".

Teste do Export User (`AGENTS.md`, seção 5): o `exportuser.py` da referência exportou as cópias Admin e User no Edge 158 e as abriu por `file://`: 12 PASS e 0 FAIL. A User abriu sem erro no console e sem o painel de administração.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência (28 PASS). O `validate.sh` completo deu 35 PASS e 0 FAIL, com 44 testes de fluxo nos 4 navegadores.

### Modificado

- **O código tem uma instrução por linha em todo o script (F-0267, D-0236).** A D-0203 tinha separado só as 24 funções mais longas, e 707 blocos continuavam em uma linha. Agora cada instrução tem a sua linha, também dentro de um `if` e de uma função de seta, e um erro no console aponta a instrução certa. O arquivo passa de 578 743 para 610 065 bytes, e o teto do `validate.sh` sobe de 600 000 para 650 000. Para quem usa, nada muda.
  - Os tokens do JavaScript ficaram iguais, conferidos com o acorn em todos os scripts do arquivo, e o resto do HTML ficou igual, byte a byte.
- **O texto do `design-tokens.md` e do `AGENTS.md` sai sem travessão (referência D-0073).** Os 18 travessões do texto corrido viram dois-pontos, vírgula ou parênteses, e a nota "não é um título, é um nome de arquivo" diz só o que o campo mostra. As duas decisões antigas com travessão (D4 e D7) ficam como estão, e as tabelas mantêm o travessão como célula vazia.
- **Os pesos de letra, as entrelinhas e o espaçamento entre letras usam tokens.** Eram 39 pesos, 13 entrelinhas e 8 espaçamentos escritos com número, também nos atributos `style` e no atalho `font`. Os pesos usam os nomes do Tailwind, e os outros valores, um nome de papel. A fonte genérica do texto da anotação (D-0159) virou o token `--font-annotation`. Nenhum valor mudou. (F-0263)
  - Prova de zero pixels: 112 capturas (Edge, Firefox e WebKit; 1536 × 777 e 390 × 844; claro e escuro), comparadas em RGB, sem nenhum pixel diferente.
- **O código HEX das cores usa a fonte monoespaçada do token `--font-mono`**, a mesma do visualizador de texto. Os dois campos escreviam `monospace`. No Edge, no Chrome e no Firefox nada muda; no WebKit, o campo HEX do Visual Builder passa à Consolas, como nos outros. (F-0263)

### Corrigido

- **A barra das abas do Visual Builder fica parada ao trocar de aba.** O painel ficava centrado na tela, e cada aba tem outra altura. A barra mudava de lugar até 145 px no notebook e 205 px no telefone, e o clique seguinte caía fora da aba. Agora o painel fica preso perto do topo, e só a altura muda, para baixo. (F-0259)
  - Teste do `fluxos.py` nos 4 navegadores, em 1536 × 777, 1280 × 633, 390 × 844 e 360 × 800.
- **As abas do Visual Builder dizem qual está aberta.** Elas tinham o papel de aba, mas não o estado: um leitor de tela não dizia qual estava aberta, e as setas não trocavam a aba (WCAG 4.1.2). Agora cada aba tem o `aria-selected` e aponta para o painel dela. As setas, o Home e o End trocam a aba, e só a aba aberta fica na ordem do Tab. (F-0260)
  - Teste do `fluxos.py` nos 4 navegadores. Não foi testado com um leitor de tela.
- **O campo "Texto final" do Visual Builder não fica estreito no telefone.** Com a descrição ao lado, ele ficava com 76 px em 390 × 844 e 64 px em 360 × 800. Agora cada campo de texto do painel tem pelo menos 96 px. (F-0261)
  - Teste do `fluxos.py` nos 4 navegadores, em 4 tamanhos: a largura dos campos, o rótulo coberto e a rolagem para o lado.
- **O passo da tag em "Fechar uma versão" pede CONFIRMO**, como o modelo da referência. (F-0268)
- **A página de entrada do site usa a pilha de fontes do app**, a do GitHub, e não `system-ui`. Ela só aparece quando o redirecionamento para o `capture-engine.html` falha. (F-0269)
- **Os campos e as cores do Visual Builder têm nome para o leitor de tela.** O "Texto final" era anunciado só como "campo de texto", e três campos diziam só o conteúdo, como "Engine". Agora 7 campos e 5 seletores de cor dizem o título da linha (WCAG 2.2, critérios 1.3.1 e 4.1.2). Os campos são as duas cores em HEX, as três partes do nome, o rodapé e a qualidade do PDF. Nada muda na tela. (F-0262)
  - Teste do `fluxos.py` nos 4 navegadores: nenhum campo do Visual Builder sem nome, nas 4 abas. Não foi testado com um leitor de tela.
- **A descrição da "Qualidade do PDF" escreve a percentagem como o valor ao lado**: "(92% recomendado)", sem o espaço antes do sinal. (F-0266)

## [29.14.1] - 2026-11-29

As imagens anotadas do README ficam nítidas em qualquer tela e em qualquer zoom, e a imagem do editor fica no lugar do GIF.

Teste do Export User (`AGENTS.md`, seção 5): o `exportuser.py` da referência exportou as cópias Admin e User no Edge 158 e as abriu por `file://`: 12 PASS e 0 FAIL. A User abriu sem erro no console e sem o painel de administração; a Admin mostra a versão 29.14.1.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência (28 PASS). Só a versão mudou no HTML.

### Modificado

- **As imagens anotadas do README ficam nítidas em qualquer tela e em qualquer zoom (D-0235).** A visão geral, o Visual Builder e a imagem nova do editor saem em SVG vetorial, pelo gerador da referência (D-0071 de lá). A imagem do editor, com a seta desenhada, fica no lugar do GIF, que a referência tirou do método (D-0072 de lá). Impacto: as 6 imagens têm de 241 KB a 470 KB cada uma, cerca de 2,2 MB no total, contra 800 KB dos PNG e dos GIF. O `validate.sh` completo precisa do `pymupdf`, e não mais do `ffmpeg`.

## [29.14.0] - 2026-11-26

Áudio e vídeo tocam no visualizador, o espaço vazio tem um menu só para adicionar, e arquivos de muitos formatos aparecem com o nome e a visualização certos.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o painel de administração. A Admin teve só o aviso do CORS do Quine, e por `http` saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência (28 PASS). Os formatos foram conferidos com 91 amostras no Edge, no Chrome, no Firefox e no WebKit do Playwright.

### Adicionado

- **Áudio e vídeo tocam no visualizador (D-0234).** Antes, um MP3 ou um MP4 em Documentos só tinha o download. Agora eles abrem no player do próprio navegador, como o PDF, e o menu do arquivo ganha "Abrir". Medido no Edge, no Chrome e no Firefox: MP3, WAV, OGG, M4A, MP4, WEBM e MOV tocam, e fechar o visualizador para o som. O WebKit para Windows não toca mídia e mostra o aviso de download.

### Modificado

- **Um menu só no espaço vazio (D-0232).** O clique direito no espaço vazio de Imagens abria só "Adicionar imagem", e o de Documentos, outro menu. Agora os dois abrem "Adicionar arquivo" e "Adicionar nota de texto". Cada imagem escolhida vai para Imagens, e o resto para Documentos.

- **O ✓ fecha a nota nova (D-0233).** Ao criar uma nota pelo menu, o ✓ grava o texto e fecha a nota, em vez de voltar para a leitura. Uma nota já feita, aberta pelo "Editar", continua voltando para a leitura.

- **O Desfocado termina com a borda suave (D-0230).** A borda era um corte nítido. Agora a forma desenhada fica toda desfocada, e o desfoque se esfuma para fora dela, em meio bloco: 10 px em uma foto de 1600 px. Na borda da forma, o desfoque ainda cobre 98%. A máscara é a sombra da forma, que o Safari também desenha.

### Corrigido

- **Toda imagem sai com a extensão do seu formato (F-0254).** Um ICO, um APNG e um JPEG XL que o navegador desenha entravam em Imagens com o nome .jpg. Agora a extensão vem do tipo da imagem: .ico, .apng e .jxl. No Safari, o mesmo vale para o TIFF e o HEIC.

- **Um texto abre como texto, qualquer que seja a extensão (F-0255).** YAML, INI, TOML, SQL, Python, PowerShell, TypeScript, C, Java, RTF, e-mail e um arquivo sem extensão apareciam como "sem visualização". O app olhava só a extensão e o tipo que o sistema informa, e esse tipo muda de um computador e de um navegador para outro. Agora ele também olha o conteúdo: sem byte zero e com letras válidas, é texto. Uma imagem binária, como um PPM, continua sem visualização. O menu do arquivo ganha "Abrir", "Editar" e "Copiar texto".

- **Um arquivo sem extensão não mostra mais ".OCTET-STREAM" (F-0256).** O visualizador mostrava o fim do tipo do arquivo no lugar da extensão. Agora mostra "Sem extensão".

- **Os acentos de um texto antigo aparecem certos (F-0257).** Um texto salvo em Windows-1252, comum em programas antigos do Windows, mostrava "�" no lugar dos acentos. Agora o app lê assim o arquivo que não é UTF-8. Ao editar e gravar, o texto passa a UTF-8.

- **Um pacote sem lista mostra o aviso (F-0258).** Um RAR que o app não consegue ler mostrava uma lista vazia, sem explicação. Agora mostra "Lista não disponível", como o 7z. Testado com uma amostra que tem só a assinatura do RAR.

- **Um SVG abre no visualizador e sai com o nome .svg (F-0253).** Um SVG entrava em Imagens com o nome .jpg, e o download também saía .jpg. Sem largura e altura próprias, só com o viewBox, ele aparecia com 0 × 0 no visualizador. O editor e o PDF o desenhavam com 150 px, ou 300 px no Firefox. Agora o nome é .svg, e esse SVG recebe o tamanho do viewBox no próprio arquivo. O resto do arquivo não muda, e um SVG com tamanho entra igual, byte a byte. Medido com o logo Quatro módulos no Edge, no Chrome, no Firefox e no WebKit: 384 × 384 no visualizador e no editor.

- **A bandeja aberta não troca no caminho até ela (D-0231).** Com a bandeja do Retângulo aberta, ir rápido até o Desfocado, que fica acima do Círculo, passava pelo Círculo e abria a bandeja dele. O clique escolhia o Círculo. Agora, subindo em direção à bandeja aberta, a ferramenta do caminho só troca a bandeja depois de 300 ms parado sobre ela. De lado, pela barra, a troca continua na hora. Medido em 4 caminhos até o Desfocado, no Edge, no Chrome, no Firefox e no WebKit: antes, 3 erros em 4; agora, nenhum.

- **O rodapé do modo compacto fica legível (F-0252).** Nas telas baixas, como 1280 × 633 (Windows a 150%), o rodapé ficava com opacidade 0,3. O texto de 10 px tinha 1,67:1 no tema escuro e 1,48:1 no claro, abaixo dos 4,5:1. Reabre o F-0161, que tirou a opacidade do rodapé nas outras telas e deixou a do modo compacto. Agora ele tem a cor de sempre, como em 1536 × 777, com a mesma altura e a mesma margem do modo compacto. Medido no Edge, nos dois temas: 6,66:1 no escuro e 4,88:1 no claro.

## [29.13.4] - 2026-11-22

Uma versão interna: a regra que dá nome às capturas fica em um lugar só, e nada muda na tela.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o painel de administração. A Admin teve só o aviso do CORS do Quine, e por `http` saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência. Os nomes foram testados no Edge, no Firefox e no WebKit do Playwright, com um roteiro de 22 passos que deu os mesmos nomes antes e depois.

### Modificado

- **O arrasto pelo nome de um documento entra na edição do nome, agora com a decisão escrita (D-0229).** É como na miniatura de uma imagem: a edição fica a um clique. O arrasto que reordena começa pelo selo do tipo.
- **O nome livre de uma captura segue uma regra só.** A regra (nota, nota-1, nota-2) estava copiada em 8 funções: capturar, restaurar, renomear e duplicar imagens e documentos. Uma função faz isso agora, e os nomes não mudam.

## [29.13.3] - 2026-11-22

O texto em edição acompanha a foto quando a janela muda de tamanho, e o "Remover" funciona quando o navegador não grava as capturas.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o painel de administração. A Admin teve só o aviso do CORS do Quine, e por `http` saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): os itens de arrasto, zoom, telas estreitas e downloads passaram no Edge 158 do Playwright, com o `secao5.py` da referência. As três correções foram testadas no Edge, no Chrome, no Firefox e no WebKit do Playwright, e no Chrome do dono.

### Corrigido

- **O campo de um texto em edição acompanha a foto quando a janela muda de tamanho (F-0249).** Ele ficava no lugar antigo, longe da foto, até ser fechado. Já era assim na 29.12.0. Agora o app reposiciona o campo e o ✕ como faz no zoom, também quando a foto só se desloca. Medido no Edge, no Chrome, no Firefox e no WebKit: de 50% para 80% da largura da foto antes; agora, 50% nos dois tamanhos.
- **O "Remover" tira a imagem quando o navegador não grava as capturas (F-0250).** Com "Não gravado" na barra, a imagem ficava na grade, porque o app esperava uma gravação que nunca terminava. Uma imagem que nunca foi gravada passa agora aos "Removidos" sem a base. Medido no WebKit do Playwright; no Edge, o "Remover" já funcionava.
- **Dois avisos usam aspas retas, e dois textos dizem "em um" (F-0251).** O nome de uma imagem que não entra no PDF vinha entre aspas angulares, e o aviso dos formatos e a dica do ZIP diziam "num".

## [29.13.2] - 2026-11-22

O ✕ de uma anotação fica redondo, em coluna com a alça de girar. No topo da foto, a alça e o ✕ de um texto descem juntos, em vez de a alça ficar cortada.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o painel de administração. A Admin teve só o aviso do CORS do Quine, e por `http` saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): a lista foi feita no Edge 158 do Playwright, que ficou com o arrasto, o zoom, as telas estreitas e os downloads. A seleção nova foi testada também no Chrome e no Firefox do Playwright e no Chrome do dono. A lista inteira no Chrome do dono foi feita na 29.13.1, horas antes, e só a seleção mudou desde então.

### Modificado

- **O ✕ de uma anotação é redondo e fica entre a caixa e a alça de girar (D-0228).** Na 29.13.1, ele era quadrado e ficava ao lado da alça. Agora os dois ficam em coluna, no meio da borda, e o ✕ não cobre um texto girado. Em uma forma, o ✕ fica no mesmo lugar.

### Corrigido

- **No topo da foto, a alça de girar de um texto aparece embaixo dele, junto com o ✕ (F-0248).** A alça é desenhada dentro da foto e ficava cortada em cima, enquanto o ✕ descia sozinho. Agora a alça, o ✕ e o clique na alça usam o mesmo lado. Medido no Edge e no Chrome.

## [29.13.1] - 2026-11-22

O editor de anotação fica mais limpo: a seleção encosta na anotação, e o ✕ sai do canto para o lado da alça de girar. O Desfazer depois do Girar 90° devolve as anotações ao lugar, o Espaço sem zoom não desenha mais, e o traço livre não cresce ao soltar o botão.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): a lista inteira foi feita pelo agente, no Chrome do dono, por `http` local, e no Edge 158 do Playwright. O Playwright ficou com o arrasto em vários passos, o zoom, as telas de 360 e 375 px, a reordenação e os downloads. Tudo passou, menos a reordenação por toque, que não foi feita, sem tela de toque. O tema escuro sem piscar foi conferido no código: o script do tema é o primeiro elemento do `<body>`.

Revisão: um subagente revisou o diff e achou 3 casos da seleção nova, corrigidos antes da versão. Eram o arrasto pelo meio de uma forma pequena, o ✕ sobre um texto girado a 270° e o ✕ fora da tela.

### Modificado

- **A seleção de uma anotação fica colada a ela, e o ✕ sai do canto (D-0226).** As 4 alças ficam na borda do traço, ou do fundo do texto, sem a folga de antes. O ✕ fica ao lado da alça de girar de um texto, no sentido do texto, ou acima de uma forma. Quando não cabe na tela, vai para o outro lado. Ele cobria a alça de cima à direita, que agora também redimensiona. Em uma anotação pequena, cada alça pega no máximo um terço da caixa, e o arrasto pelo meio move.

### Corrigido

- **O menu do clique direito aberto pelo mouse não marca mais o primeiro item (F-0241, D-0224).** Em uma área vazia e no visualizador, o primeiro item abria com o anel laranja de foco. Agora nada fica marcado até a pessoa usar uma seta. Pelo teclado, o primeiro item continua marcado.
- **O desfazer depois do Girar 90° devolve as anotações ao lugar delas (F-0242).** Com duas anotações ou mais, depois de girar, o Desfazer e o Refazer mostravam as de antes do giro em outro lugar, giradas e às vezes fora da foto. O Girar 90° girava também os passos guardados do desfazer, que já tinham a rotação deles. Medido no Edge: o retângulo voltava em x 478 a 680, e não em x 178 a 480.
- **A Limpeza automática diz "Eliminar sessões mais antigas que o período selecionado" (F-0243, D-0225).** Dizia "Remover", a palavra do que vai para os "Removidos" e pode voltar. A limpeza apaga a sessão para sempre, com as imagens, os documentos e os removidos dela.
- **A barra de estado diz "Não gravado" quando o navegador não grava uma captura (F-0244).** Dizia "Só nesta aba", e "aba" é uma palavra do Brasil, contra o português neutro da interface (D-0187). O texto novo combina com "Gravado" e com a faixa "Capturas não gravadas".
- **A lista de testes do `AGENTS.md` e o `design-tokens.md` dizem que a miniatura tem cantos arredondados (F-0245).** Os dois diziam "cantos retos", mas a moldura tem 6 px de raio desde a V19 e corta a imagem. Medido no Edge.
- **O Espaço + arrastar sem zoom não desenha mais um traço (F-0246, D-0227).** Com zoom, o gesto já movia a imagem sem desenhar; sem zoom, o Espaço era ignorado, e o arrasto desenhava. No editor, o Enter aciona os botões, e o Espaço fica para esse gesto.
- **O traço livre não cresce mais ao soltar o botão (F-0247).** Com o botão apertado, o fim do traço ficava atrás do ponteiro, por causa da suavização, e o trecho que faltava aparecia ao soltar. Agora a tela mostra o traço até o ponteiro, igual ao que fica gravado. Medido no Edge, em um zigue-zague: 4 362 px antes de soltar e 4 553 depois; agora, 4 553 nos dois.

## [29.13.0] - 2026-11-21

Os menus do clique direito ganham as ações de cada lugar: o estilo de um texto, o preenchimento de uma forma, a foto do editor e os "Removidos". Os avisos e as faixas do topo ficam curtos e com um ícone, e um clique duplo em um texto pequeno não o apaga mais.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 158, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Teste no navegador (`AGENTS.md`, seção 5): a lista inteira foi feita pelo agente, no Chrome do dono, por `http` local, e no Edge 158 do Playwright. O Playwright ficou com o arrasto em vários passos, o zoom, as telas de 360 e 375 px e os downloads. Tudo passou, menos a reordenação por toque, que não foi feita, sem tela de toque.

### Adicionado

- **"Editar texto" no clique direito de um texto (D-0204)**, em qualquer ferramenta. Antes, só o clique duplo reabria um texto, e só no Texto e no Selecionar.
- **O negrito, o itálico, o fundo e o tamanho no clique direito de um texto (D-0210)**, sem abrir o texto, e cada mudança com o desfazer. Cada item diz o que faz, como "Tirar negrito" e "Pôr fundo". O − e o + do tamanho deixam o menu aberto.
- **"Preencher", "Desfocar" e a espessura no clique direito de uma forma (D-0211).**
- **O Ctrl+B e o Ctrl+I em um texto selecionado (D-0212)**, sem abrir o texto.
- **Um menu na foto do editor, fora de uma anotação (D-0213):** "Selecionar tudo", "Desfazer" e "Refazer".
- **Um menu nos "Removidos" (D-0214):** "Abrir", "Restaurar" e "Download".
- **"Desmarcar todos" no menu dos itens marcados (D-0215).**
- **"Copiar texto" em um documento de texto (D-0216)**, pelo menu ou pelo Ctrl+C.

### Modificado

- **O menu do navegador só com o Shift (D-0217).** Fora dos menus do app e dos campos, o clique direito não o abre mais, e o "Recarregar" dele perdia as anotações não aplicadas. O Shift + clique direito o abre em qualquer lugar, e os campos o mantêm.
- **Os avisos do fundo da tela têm o ícone do resultado (D-0218):** ✓ no sucesso, ✕ na falha e ⓘ na informação, na cor do texto. "Texto copiado" e os outros de uma frase não têm mais ponto final.
- **As faixas vermelhas do topo ficaram curtas (D-0219).** Cada uma tem o ícone de aviso, o título com dois-pontos e o que fazer, como "Armazenamento cheio: exporte e limpe o Histórico". O botão de fechar usa o `x` do app. Uma base aberta por uma versão mais nova pede para abrir a versão nova. Qualquer outro bloqueio pede para liberar os dados do site (F-0235, D-0222).
- **Um texto no editor fica mais fácil de clicar (D-0220).** O clique pega o texto até 8 px da tela em volta dele, em qualquer foto. Antes, em uma captura de iPhone, era preciso acertar as letras. O clique duplo usa a mesma área (F-0238).
- **Todo documento tem um selo de 40 px (D-0205)**, e os nomes ficam alinhados. Um tipo sem cor mostra a extensão em um selo vazado; sem extensão, ou com uma longa, mostra a folha.
- **O texto em edição tem a linha da seleção (D-0206)**, sem as alças, ao escrever e ao reabrir. Antes, nada marcava a edição.
- **A seleção do texto em edição é azul, com a letra branca (D-0207).** O laranja translúcido sumia no vermelho, no laranja e no amarelo.
- **O "Abrir" do clique direito tem o olho da miniatura (D-0209)**, só com a pálpebra de cima. Antes, o menu mostrava um olho fechado, diferente.
- **Em uma captura de tela de telefone, o texto e o traço nascem maiores (D-0208).** Em um iPhone, o texto começa com 64 px, e não com 28. Conta como telefone uma captura de até 1440 px de largura, com a altura entre 1,9 e 2,6 vezes a largura (F-0234, D-0221). As fotos e as capturas de computador não mudam, a não ser uma página de notebook curta, como 1366 × 3000.
- **O aviso de autoria do HTML (D-0200)** tem 3 linhas: o copyright, o endereço do repositório e a licença.
- **O fim do README (D-0200)** passa a se chamar "Licença". O nome do autor é o link para o site, com o link do GitHub ao lado, e a frase da licença aponta para o `LICENSE`.
- **O `LICENSE`** diz "Copyright (c) 2026 Diogo Carvalho", sem o perfil.
- **As falhas do desfazer e do refazer (F-0229, D-0202)** aparecem no console, assim como as da leitura de uma sessão; antes, sumiam sem rastro.
- **O código tem uma instrução por linha (F-0226, D-0203).** As 24 funções escritas em uma linha só foram separadas, sem mudar nenhum token do programa.
- **Os estilos escritos no script passaram para o CSS (F-0230).** São 12, nas miniaturas, nos Removidos e no documento sem prévia, com 0 pixels diferentes nos dois temas.
- **A abertura de um documento (F-0227)** decide menos sozinha: a complexidade da função cai de 29 para 16, e o documento sem prévia tem a sua própria função.
- **A busca da imagem aberta no editor (F-0225)** é uma função só, no lugar de 13 cópias.
- **O código perdeu 4 duplicações (F-0221 a F-0224).** Nada muda para quem usa. O desfazer e o refazer são uma função só. O arrasto com o mouse e o toque longo levantam o item pela mesma função. As cores do Visual Builder usam uma função para cada tarefa, e a trava da rolagem dos modais é uma linha. O arquivo tem 3 946 bytes a menos. As linhas repetidas do script caem de 209 para 140, e os blocos clonados, de 27 linhas para 0. Os menus novos também perderam 3 cópias: a lista das extensões de texto, o desenho de um botão da barra e o registro da falha do desfazer (F-0239).

### Corrigido

- **O segundo documento com um nome que começa por ponto (F-0228, D-0201)** vira `.env-1`, e não `-1.env`. Renomear `.env` para `.env2` dá `.env2`, e não `.env2.env`.
- **No telefone, o texto em edição aparecia grande e cortado**, e ficava pequeno ao salvar. A regra de 16 px dos campos, que evita o zoom do iPhone, pegava também o campo da anotação. Agora o texto em edição tem o tamanho do texto salvo.
- **O quadro do recorte depois do giro (F-0232)** é desenhado de novo na escala certa quando a imagem girada muda de tamanho na tela. Antes, ficava com a espessura da imagem de antes do giro.
- **O clique duplo na parte direita de um texto pequeno apagava o texto (F-0240, D-0223).** O primeiro clique mostrava o ✕ em cima do texto, e o segundo caía nele. Agora o clique duplo reabre o texto, no mouse e no toque.
- **O círculo ao lado do conta-gotas (F-0233)**, sem cor escolhida, é o arco-íris sem o anel branco, como o círculo "Outra cor" da barra. Com uma cor, continua igual.

Auditoria de 20 de novembro de 2026: cada mudança passou pelo `validate.sh` completo (35 PASS) e por um teste diferencial. O teste executa o mesmo roteiro no arquivo de antes e no de depois, no Chromium e no Firefox do Playwright, e compara 73 estados.

Mudanças de 21 de novembro de 2026: cada uma passou pelo `validate.sh` completo (35 PASS) e por um teste no navegador. O campo do telefone e a escala foram testados no WebKit e no Chromium do Playwright, com um iPhone 14 Pro emulado. As correções F-0234 a F-0240 foram reproduzidas antes e depois no Edge do Playwright, pelo caminho de quem usa; a F-0235 também no Firefox.

## [29.12.0] - 2026-11-19

O botão do topo passa a se chamar "Nova sessão", e o primeiro clique direito em uma anotação, vindo de uma ferramenta de desenho, só a seleciona. O rodapé usa o ponto médio. As verificações do projeto passam a executar do repositório de referência.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. As duas mostram "Nova sessão" e o rodapé novo. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: o clique direito foi testado no Chromium, no Firefox e no WebKit do Playwright. O primeiro clique vindo do Retângulo só seleciona, o segundo abre o menu, e no Selecionar o primeiro já abre. No Firefox e no WebKit do Playwright, o arrasto com o botão direito abre o menu, como já fazia na 29.11.9. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores.

### Modificado

- **O botão do topo diz "Nova sessão" (D-0197):** o nome antigo, "Atualizar", não dizia que o botão começa uma sessão em branco. A seta circular continua.
- **O primeiro clique direito só seleciona (D-0198):** vindo de uma ferramenta de desenho, o clique direito em uma anotação que não está selecionada a seleciona, sem abrir o menu. O menu abre em uma anotação já selecionada ou no Selecionar. Arrastar com o botão direito continua movendo. No touchpad, o menu abria a cada clique direito para selecionar.
- **O rodapé usa o ponto médio (D-0199):** o texto padrão passa a `© {YEAR} CAPTURE ENGINE · DIOGO CARVALHO`. Uma cópia já exportada guarda o texto dela.
- **As verificações executam do repositório de referência (D-0196):** o `AGENTS.md` manda executar `bash ../referencia/projetos/capture-engine/validate.sh .`, na pasta do projeto, e aponta os testes de fluxo para `projetos/capture-engine/fluxos.py` de lá.
- **O `AGENTS.md` declara as opções do catálogo:** o foco é a opção B (D-0192), e os botões parados, a opção A (D-0179). A cor escolhida com anel é a opção A (D-0193), e a cor de sucesso, a B, com a exceção do texto (D-0191). Os ícones são a opção A, com as exceções já registradas (D-0190).
- **A primeira linha do `.gitattributes`** diz o que o arquivo faz, igual ao modelo do repositório de referência.

### Removido

- **O `validate.sh` e o `.stylelintrc.json` saem da raiz (D-0196):** o script vive no repositório de referência, e o stylelint usa o modelo de lá, sem cópia. A árvore do README perde as duas linhas.

## [29.11.9] - 2026-11-16

Ao abrir "Outra cor" sem uma cor própria, a bandeja mostra o espectro e o campo vazio, em vez da cor da paleta em uso.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a bandeja foi testada no Edge 157, no Firefox 150 e no WebKit 26.4, sem e com uma cor própria. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores. Os commits saíram fora da janela de horário, com a autorização do dono.

### Corrigido

- **"Outra cor" abre com o espectro e o campo vazio (D-0195):** sem uma cor própria escolhida, a bandeja mostrava a cor da paleta em uso, como o vermelho `#EF4444`. Agora o círculo mostra o espectro, e o campo fica vazio, com o exemplo `#RRGGBB`. Com uma cor própria escolhida, a bandeja mostra essa cor, como antes. Medido no Edge 157, no Firefox 150 e no WebKit 26.4.

## [29.11.8] - 2026-11-16

O verde fica mais vivo, o foco do teclado tem uma linha só e mais fina, e as cores do editor ficam paradas, com um anel na escolhida. O círculo "Outra cor" mostra o espectro completo.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: o foco e as cores do editor foram medidos no Edge 157, no Firefox 150 e no WebKit 26.4, nos dois temas. A barra do editor foi conferida nas 4 telas. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores. Os commits saíram fora da janela de horário, com a autorização do dono.

### Modificado

- **O círculo "Outra cor" mostra o espectro contínuo (D-0194):** antes, ele mostrava as 6 cores da paleta girando, as mesmas que estão ao lado dele. Agora mostra todas as cores, em um círculo de cores contínuo, por um token novo, o `--gradient-spectrum`.

- **As cores do editor ficam paradas, com um anel na escolhida (D-0193):** o dono achou exagerado o crescimento da D-0183. Agora nenhuma cor muda de tamanho: a escolhida ganha um anel claro, afastado da cor, e a cor sob o mouse, um anel fino e apagado. O espaço entre as cores passa de 4 px a 8 px, para o anel não encostar na vizinha. O foco do teclado continua com o contorno laranja do app. Medido no Edge 157, no Firefox 150 e no WebKit 26.4, nas 4 telas, sem transbordar.

- **O foco do teclado tem uma linha só, de 2 px (D-0192):** os campos mostravam duas linhas laranja no foco. Uma era a borda de foco do próprio campo; a outra, o contorno geral que a 29.11.4 acrescentou. Agora fica só o contorno, de 2 px em vez de 3 px, afastado 2 px, em todo o app. A linha do hover dos botões de captura some enquanto eles têm o foco. O nome da imagem ganha cantos arredondados, e a miniatura em foco fica por cima do nome, que cobria a parte de baixo do contorno. Medido no Edge 157, no Firefox 150 e no WebKit 26.4, nos dois temas.

- **O verde padrão passa a ser o green 600 do Tailwind (D-0191):** o `#16884a` da 29.11.6 ficou escuro demais para o dono. O `#16a34a` é mais vivo e vale em todo lugar, com o texto e o ícone brancos. O ✓ tem 3,30:1 e passa na regra dos ícones. O texto de "Concluído" e de "Copiado" fica abaixo dos 4,5:1 por escolha do dono, registrada na decisão.

## [29.11.7] - 2026-11-16

Ao abrir o site, a página de entrada não mostra nada: o link de reserva só aparece se o redirecionamento não acontecer em 5 segundos.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: o `index.html` foi testado no Edge 157, no Firefox 150 e no WebKit 26.4, com o redirecionamento normal e bloqueado. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores.

### Corrigido

- **O link de reserva do `index.html` não pisca mais ao abrir o site:** desde a 29.11.4 (F-0201), o link "Abrir o Capture Engine" aparecia por um instante durante o redirecionamento normal. Agora ele começa escondido e só aparece se a página continuar aberta por 5 segundos, quando o navegador bloqueou o redirecionamento. Só com CSS, sem animação. Medido no Edge 157, no Firefox 150 e no WebKit 26.4: escondido no redirecionamento normal; com ele bloqueado, escondido em 1 s e visível aos 6 s.

## [29.11.6] - 2026-11-16

O app tem um verde só, com texto e ícone brancos, e "Aplicar alterações" mostra o ✓.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: o contraste do verde novo foi medido no Edge 157, nos dois temas: 4,51:1 em "Concluído", "Aplicar alterações" e o exportar do admin. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores.

### Modificado

- **Um verde padrão, com branco, e o ✓ em "Aplicar alterações" (D-0190):** o dono achou feio o ícone verde-escuro da 29.11.5. Ele escolheu o `#16884a`, um pouco mais escuro que o verde antigo. Com o branco, ele dá 4,51:1, o mínimo da WCAG para texto. Ele vale para "Concluído", "Copiado", "Aplicar alterações", o exportar do admin, o ponto "Gravado" e o interruptor ligado. "Aplicar alterações" troca o disquete pelo ✓, que combina com o nome. A amostra "Verde" da paleta de anotação continua `#22c55e`. Substitui a D-0189.

## [29.11.5] - 2026-11-16

Abrir o app em outra aba não apaga mais a sessão aberta há dias, e remover, restaurar ou aplicar alterações não perde o trabalho quando a gravação falha. O zoom fica parado sob o mouse, o traço termina onde se soltou, e o texto sobre o verde fica legível.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://` no Chromium. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a segunda auditoria do Fable 5.2, de 15 de novembro de 2026, com os prompts 10.2.0, achou de F-0206 a F-0220. Cada achado foi conferido no código antes do plano, e cada correção começou reproduzindo o defeito. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores. A F-0216 foi rebaixada de Médio para Baixo: a pasta de testes guarda de propósito uma cópia antiga dos diagramas, e só a frase enganava.

### Modificado

- **Os ícones ficam como estão (D-0188):** a auditoria achou 10 desenhos diferentes da lista do `icones.md` (F-0212). O dono os aprovou como desenhos próprios do projeto, e a decisão os lista para a próxima auditoria não os trocar.

### Corrigido

- **A limpeza não apaga a sessão aberta em outra aba (F-0206):** uma aba aberta por dias perdia as capturas quando o app abria em outra. A segunda aba apagava a sessão da primeira, que continuava a mostrar as miniaturas até recarregar. Agora cada aba segura uma trava do navegador com o nome da sua sessão, e a limpeza pula as sessões travadas. Medido no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4: com a primeira aba aberta, a sessão fica; fechada, sai como antes. Uma sessão que a aba deixou ao começar outra também sai. A trava funciona por `http` e por `file://`.
- **Remover e restaurar não perdem o item quando a gravação falha (F-0207):** remover apagava a imagem de Imagens e depois a gravava nos "Removidos", em duas operações. Se a segunda falhava, por falta de espaço ou porque a aba fechou no meio, o item sumia. Agora os dois passos são uma transação só, e o item fica onde estava. Vale para imagens e documentos, ao remover e ao restaurar. Medido no Edge 157, com a falha simulada: antes, os 4 casos perdiam o item; agora, nenhum perde.
- **"Aplicar alterações" avisa quando a imagem não é gerada (F-0208):** quando o navegador não conseguia gerar a imagem, o editor fechava como se tivesse gravado, e o desenho se perdia. Isso pode acontecer no Safari com uma foto muito grande. Agora o editor fica aberto com o desenho, e um balão diz "Não foi possível aplicar. Tente de novo." Medido no Edge 157, com a falha simulada; sem a falha, "Aplicar alterações" grava como antes.
- **O zoom ancora no mouse, e a foto não sai da tela (F-0209):** o ponto sob o mouse escorregava até 28,6 px a cada passo. Isso acontecia depois de mover o mouse no meio do zoom. Reduzir podia levar a foto para fora da tela. A conta do deslocamento passa a multiplicar o deslocamento anterior pela razão do zoom. Uma foto menor que o visualizador fica no centro, e uma maior não deixa espaço vazio além da borda, também ao arrastar. Medido no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4: 0,0 px de desvio, e a foto inteira na tela a 20%.
- **O traço livre termina onde o ponteiro soltou (F-0210):** a suavização segue o ponteiro com atraso, e o último ponto real não entrava no traço. Em uma reta de 200 px, o traço parava de 12,3 a 36,4 px antes do fim, conforme a velocidade. Agora o ponto onde o ponteiro soltou fecha o traço, no "Livre" e no marca-texto. Medido no Edge 157: 0,0 px nos 3 casos. A suavização no meio do traço não muda.
- **O texto e o ícone sobre o verde ficam escuros (F-0211, D-0189):** o branco sobre o verde de "Concluído" e de "Aplicar alterações" dava 2,28:1. Agora o verde é o mesmo, e o texto e o ícone são verde-escuros, com 6,54:1 nos dois temas. Vale também para "Copiado" e o disquete ativo do admin, que dá 4,52:1 no hover. A borda do campo HEX do editor dava 1,64:1 e passa a 6,89:1. Medido no Edge 157, com um PDF guardado de verdade.
- **Apagar a última sessão limpa a marcação (F-0213):** com um item marcado, apagar a única sessão deixava a marcação na memória. A caixa de marcar aparecia nas capturas seguintes, sem nada marcado. Medido no Edge 157: a caixa aparecia antes e agora fica escondida.
- **As 5 camadas locais estão marcadas como locais (F-0215):** o `design-tokens.md` marcava só 2; as 3 do visualizador diziam "dentro do modal". A entrada da 29.11.4 dizia "4 camadas locais"; são 5.
- **O teste do Export User diz o que muda em cada navegador (F-0214, F-0220):** o `AGENTS.md` descrevia só o Chromium. No Firefox, o `fetch` por `file://` funciona, e a cópia Admin sai igual ao arquivo. No WebKit, o motor do Safari, a mensagem do `fetch` é outra. No WebKit do Playwright para Windows, as capturas ficam "Só nesta aba". Medido no Edge 157, no Firefox 150 e no WebKit 26.4, por `file://` e por `http`.

## [29.11.4] - 2026-11-15

Todos os campos de texto mostram o contorno do foco do teclado, e uma página HTML aberta no visualizador perde a permissão de escrever na área de transferência. O `index.html` ganha título e um link para o app, e os documentos para quem mantém o código conferem com ele.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o aviso do CORS do Quine em cada abertura, normal por `file://`. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a auditoria do Fable 5.2, de 15 de novembro de 2026, com os prompts 10.1.0, achou de F-0187 a F-0204. Os achados foram conferidos no código antes do plano, e a F-0205 veio dessa conferência. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo nos 4 navegadores.

Achados que não mudam o código (F-0189, F-0200, F-0202, F-0203 e F-0204):
- F-0189 foi rebaixada: a legenda dos IDs antigos já existe na seção 8 do `AGENTS.md`.
- F-0200 e F-0202 ficam no texto antigo, que não se reescreve (D-0026 do repositório de referência). Os prompts permitem um aparte com travessão por frase. A parte viva foi corrigida na F-0193.
- F-0203: "ferramenta" também nomeia as 7 ferramentas do editor, e o README a usa 21 vezes, e não 32. Só "logs" mudou, na F-0205.
- F-0204: as 4 camadas locais estão no `design-tokens.md` como locais. O Prompt 1 só prevê o `--z-raised`, e a lacuna é dos prompts.

### Segurança

- **O HTML aberto no visualizador não usa mais a permissão da área de transferência (F-0192):** o `iframe` tinha `allow="clipboard-write"`, que nenhuma decisão registrava. Um clique dentro de um documento trocava o que se tinha copiado. Medido no Edge 157 e no Chrome 157: com a permissão, o `navigator.clipboard.writeText` do documento gravava; sem ela, a área de transferência fica como estava. O `execCommand('copy')` ainda funciona depois de um clique, porque os scripts do documento são executados. O dono manteve os scripts, porque sem eles o gerador de senha do `password-reset-ex.html` não aparece; o README diz isso em "Limitações conhecidas". O "Copiar texto" do app, o Ctrl+C e o "Copiar" do gerador ainda funcionam.

### Modificado

- **Duas escolhas do dono ficam registradas (D-0184, D-0185):** "Exportar versão" continua com o disquete, porque o botão guarda um `.html` no computador (F-0197). O fim do diagrama do Quine continua com `capture-engine.html`, sem a cópia e sem a hora, para não mudar a cada versão (F-0196).

### Corrigido

- **Os campos de texto mostram o contorno de foco (F-0191):** com o teclado, o nome da imagem só mudava o fundo, com 1,11:1. Os outros campos ganhavam uma borda de 1 px, com 2,88:1. Agora os 6 tipos de campo têm o contorno de 3 px dos botões, com 4,08:1 no tema claro e 5,22:1 no escuro. São o nome da imagem, o nome do documento, "Quem" e "O que", os campos do Visual Builder e o texto de um documento aberto. Os 3 últimos ficaram fora do relatório, com a mesma causa: um `outline: none`. O nome da imagem ganha `position: relative`, porque a miniatura cobria a linha de cima do contorno. Medido no Edge 157, no Firefox e no WebKit, nos dois temas, em 1536 × 777, 1280 × 633, 390 × 844 e 360 × 800, sem corte. O texto digitado no editor de imagem fica sem contorno, porque o cursor e a caixa da anotação mostram onde se escreve.
- **O `index.html` tem título e um link para o app (F-0201):** quando o navegador bloqueia o redirecionamento, a aba dizia só o endereço, e a página ficava vazia. Agora a aba diz "Capture Engine", e o link "Abrir o Capture Engine" aparece no meio da página, com cerca de 17:1 no tema claro e 14:1 no escuro. Medido no Edge 157, com o `meta refresh` tirado da página; com ele, o app abre como antes.
- **O check 29 lê as constantes do motor (F-0193):** a seção 12 do `design-tokens.md` dizia que o marca-texto começa no passo 1. O código começa no 2 desde a D-0180. O `annFill` também estava errado: ele começa vazio, lê a opção do navegador e pode valer `'blur'`, no Desfocado. O topo dizia que o check compara "cada linha das tabelas", e ele só lia os tokens. Agora o check 29 compara também as 13 constantes e variáveis da seção 12 com o valor inicial no código. Testado em cópias temporárias: um valor errado no documento e outro no código dão FAIL, com o nome e os dois valores. A linha do `index.html` saiu da tabela das cores literais, porque as cores dele agora ficam em linhas de token. Trocados também "âmbito", "fonte única de verdade" e "§" (F-0200, em parte).
- **Cada regra do `AGENTS.md` cita a decisão que a explica (F-0188, F-0195):** 10 regras citavam a D-0176, que só trata do arquivo único, do Quine e da sanitização. Os motivos estavam no `AGENTS.md` antigo e na V23. Agora as regras de código e de tema citam a D-0186, as da interface citam a D-0187, e a do nome "User" cita a D-0107. A regra "Use só Pointer Events" não batia com o código, que tem 19 escutas `mouse*` e `touch*`. A regra nova pede Pointer Events em um gesto novo e diz os 5 lugares onde as escutas antigas ficam; as 19 cabem neles.
- **O `AGENTS.md` diz o que o `validate.sh` precisa instalado (F-0187):** ele só dizia "use o Git Bash ou o WSL". Sem o Playwright, o check 30 saía como SKIP, e o resumo ainda dava 0 FAIL. Agora a "Validação" lista o Python e os pacotes, os navegadores, o `ffmpeg`, o Node.js e o clone. Ela diz também que um SKIP não é um PASS. A lista confere com os `command -v` do script e com os `import` das ferramentas do repositório de referência.
- **O check 15 conta os resultados em vez de um número fixo (F-0194):** ele comparava o "35" do `AGENTS.md` com o `CHECKS_NUMERADOS=35`, outro número escrito à mão. Um check novo com os dois números esquecidos passava sem aviso. Agora o script soma PASS, FAIL e SKIP no fim, com um contador de SKIP novo, e compara com o `AGENTS.md`. Os 35 são resultados, em 30 blocos numerados, e o `AGENTS.md` diz isso. Testado em uma cópia temporária: com 34 no `AGENTS.md`, sai o aviso com os dois números. Rebaixado de Médio para Baixo, porque o número estava certo.
- **O `AGENTS.md` e o `validate.sh` dizem "repositório de referência" (F-0199):** os dois diziam "prompts" 10 e 9 vezes. A palavra não é o nome do repositório, mas mostrava que existe um repositório de prompts por trás do projeto. O rótulo do check 28 passa a "stylelint (modelo de referencia)". O changelog fica como está, a pedido do dono.
- **A D-0178 na seção dos IDs e a caixa do aviso fechada (F-0190, F-0198):** quem procurava a D-0178 só a achava citada na D-0179. A seção 8 do `AGENTS.md` diz agora que ela descrevia os ícones animados e foi desfeita antes da 29.11.0, conferido nas tags. A linha "Versão do schema" vinha logo depois da caixa `[!NOTE]`, sem linha em branco, e o GitHub a punha dentro da caixa.
- **O diagrama de componentes usa o ícone de exportar em PDF (F-0205):** o bloco "PDF" usava o desenho da miniatura de um PDF em Imagens, que o `icones.md` reserva para ela. Agora usa o `file`, o mesmo do botão .pdf. O `diagramas.py` ganhou esse desenho na versão 10.1.1 do repositório de referência. Na tabela de quem usa, "logs" passa a "registros" (F-0203, em parte).

## [29.11.3] - 2026-11-15

As cores da barra do editor voltam a crescer, a pedido do dono. A D-0112 e o CSS dos botões ficam de acordo com o aviso da 29.11.2.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o par do CORS do Quine, normal por `file://`. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a F-0185 e a F-0186 vieram da revisão do que ficou aberto na 29.11.2, e as duas foram corrigidas. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4.

### Modificado

- **As cores da barra do editor voltam a crescer (D-0183):** a cor sob o mouse cresce 20%, e a escolhida fica 15% maior, como na 29.11.1. Sem isso, a cor escolhida ficava difícil de ver. Os outros ícones e botões continuam parados. Medido no Edge, no Firefox e no WebKit; o GIF do editor foi gerado de novo. Pedido do dono, depois de testar a 29.11.2.

### Corrigido

- **A D-0112 diz como é o aviso hoje (F-0185):** ela ainda dizia que os dois botões "pulsam" quando se tenta fechar com desenho por salvar. Desde a 29.11.2, eles ficam parados, e o aviso é o balão. Uma nota no fim registra isso, e o texto da decisão fica.
- **Quatro regras do CSS perdem uma transição que não fazia nada (F-0186):** os botões de envio, de contorno, de ação e do ZIP animavam o `transform`, que nenhum estado deles muda desde a F-0164. Nada muda na tela: capturas antes e depois, nos dois temas, iguais.

## [29.11.2] - 2026-11-15

Nada mais cresce nem gira na tela: os botões do aviso, as setas das barras e as cores do editor ficam parados. Os textos de exemplo dos campos ficam legíveis, o editor de texto ganha o balão do aviso, e o projeto deixa de citar o nome do repositório de referência.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `http`, e abertas por `file://` em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o par do CORS do Quine, normal por `file://`. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a auditoria de 15 de novembro de 2026, com os prompts 9.0.1, achou de F-0170 a F-0182. A F-0183 e a F-0184 vieram da revisão e da correção, decididas pelo dono. Todos foram corrigidos, menos a F-0182, rebaixada. Na lista de documentos, o selo do tipo tem 40 × 18 px, e o campo do nome, 21 px de altura. Os dois passam pela exceção de espaçamento da WCAG 2.5.8. O círculo de 24 px de cada um não toca outro alvo, medido no Edge 157 nos dois temas. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4.

### Modificado

- **O fluxo do Quine, na Arquitetura do README, deixa mais espaço vazio embaixo:** o texto seguinte parecia colado no diagrama. Segue a decisão D-0047 do repositório de referência. Pedido do dono.
- **As árvores do README não rolam mais para o lado:** cada linha tem até 80 caracteres, como pede a decisão D-0048 do repositório de referência. O PDF e o ZIP perderam o "(sem bibliotecas)", que repetia o "JavaScript puro". Pedido do dono.
- **Sai do README a árvore "Como os componentes se ligam":** a lista do que o `init()` e o `boot()` chamam é detalhe do código, e a Arquitetura já tem a árvore do arquivo e os diagramas. Pedido do dono.
- **O projeto não cita mais o nome do repositório de referência (D-0181):** ele é privado, e o nome mostrava que existe. O `AGENTS.md` diz "repositório de referência", e o `validate.sh` procura o clone na pasta `referencia`, ao lado do projeto. Quem tem o clone com outro nome cria essa pasta ou usa o `REF_REPO`. O histórico do git foi reescrito para tirar o nome dos commits antigos, com as datas e os autores de cada commit iguais.

### Corrigido

- **A "Privacidade" do README diz que o código da última sessão fica gravado em qualquer aparelho (F-0170):** dizia "no telefone". O app grava a chave `ce-last-session` também no computador, e só o telefone e o tablet a usam. Medido no Edge 157, sem tela de toque. Nada muda no app.
- **Os textos de exemplo dos campos ficam legíveis nos dois temas (F-0171):** quatro deles tinham de 2,09:1 a 4,15:1. São o "Automático" do Visual Builder, o "#RRGGBB" da "Outra cor", e o "Imagem 1" e o "Documento" que aparecem ao apagar um nome. Agora têm de 4,88:1 a 6,89:1, com o cinza do texto secundário; no editor, com o do visualizador. Medido no Edge 157; fora dos campos vazios, a tela não muda.
- **No aviso de alterações por salvar, os botões ficam parados (F-0181):** "Descartar alterações" e "Aplicar alterações" cresciam 8% duas vezes, contra a regra dos botões parados (D-0179). O editor de imagem avisa com o balão e com o resto apagado. O editor de texto, que só tinha o crescimento, passa a mostrar o mesmo balão acima dos dois botões, até o próximo clique. A D-0112 descreve o aviso antigo e fica como está. Testado no Edge, no Firefox e no WebKit. Decisão do dono.
- **As setas do Histórico e dos "Removidos" trocam de lado sem girar (F-0183):** cada seta girava durante 240 ms ao abrir e ao fechar. Agora aponta para o outro lado na hora, na mesma direção de antes. Medido no Edge, no Firefox e no WebKit, aos 0, 120 e 300 ms do clique: antes, três valores; agora, um só. Achado na revisão da auditoria e decidido pelo dono.
- **As cores da barra do editor não crescem mais (F-0184):** a cor sob o mouse crescia 20%, e a escolhida ficava 15% maior. Agora todas têm 20 px, e a escolhida é marcada só pelo contorno branco. Medido no Edge, no Firefox e no WebKit. O GIF do editor foi gerado de novo. Achado na correção da F-0183 e decidido pelo dono.
- **A árvore da Arquitetura não repete os cortes do layout (F-0172):** faltava o corte de 48rem. A escala das telas grandes começa em 102,5rem, e não em 100rem. Agora aponta para o `design-tokens.md`, que tem a lista.
- **A árvore do arquivo único tem a função de cada parte depois de uma seta, em português (F-0173):** o `<style>` e o `<body>` explicavam entre parênteses e com termos como "Sidebar", "drop", "thumbnails" e "inputs". O detalhe é o mesmo, e cada linha tem até 80 caracteres.
- **O `AGENTS.md` diz que o check 30 também precisa do repositório de referência (F-0174):** citava só os checks 32 a 34. Os testes de fluxo estão nesse repositório desde a 29.11.0.
- **Os comentários do `validate.sh` dizem o que os checks 30 e 34 testam (F-0175):** o cabeçalho dizia que o script não abre o navegador. Desde a 29.11.0, o check 30 testa a anotação, o PDF e o ZIP nos navegadores. O comentário do check 25 citava a seção 12 do README, e o tamanho está na 13.
- **Sem o repositório de referência, o `validate.sh` diz "não executado" (F-0176):** os 4 itens que dependem dele diziam só "sem o clone". É o texto que os prompts fixam. O resumo continua sem FAIL.
- **A D-0179 diz que os prompts adotaram a mesma regra (F-0177):** ela ainda dizia que o projeto diverge dos prompts nos ícones parados. Desde a 9.0.0, os prompts pedem o mesmo. Uma nota no fim registra isso, e o texto da decisão fica.
- **As decisões de outro repositório são citadas como "do repositório de referência" (F-0178):** "a D-0047 dos prompts 9.0.1" podia ser confundida com uma decisão deste projeto. Três citações mudaram: a D-0179 e duas linhas desta versão.
- **O armazenamento e os testes do `AGENTS.md` seguem a escrita atual (F-0179):** a seção 4 e a lista de testes da seção 5 ainda tinham formas como "perdem-se" e "Âmbito". Tinham também palavras em inglês como "store" e "purge". A parte da gravação e da limpeza contava o caminho pelas funções e virou regras e fatos. A regra de atualizar o comentário `// CaptureEngineDB versão 3` saiu: esse comentário não existe, e a versão é o `DB_VERSION`. As tabelas dos campos, as chaves e os scripts de recuperação ficam.
- **O `index.html`, a entrada do site, tem a CSP (F-0180):** era o único HTML do projeto sem ela. Agora só carrega o próprio script, o próprio estilo e o ícone embutido. Testado no Edge, no Chrome, no Firefox e no WebKit, nos dois temas: o fundo, o tema escuro, o ícone e o redirecionamento continuam iguais, sem erro de CSP.
- **A D-0182 registra o `index.html`, o `LICENSE` e o `.gitignore` na raiz (F-0180):** a D-0177 lista o que fica na raiz e não os citava.

## [29.11.1] - 2026-11-15

As imagens, o GIF e os diagramas do README seguem os prompts 9.0.0. O aviso de alterações do editor fica até o próximo clique, o marca-texto começa um passo acima, e nada mais pisca: nem o título e o texto sobre a cor principal ao carregar, nem as ferramentas ao cancelar.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `file://`, e abertas em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o par do CORS do Quine, normal por `file://`. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a F-0165 apareceu nos testes depois da 29.11.0, e da F-0166 à F-0169 vieram do dono; as cinco foram corrigidas. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4.

### Modificado

- **As imagens, o GIF e os diagramas do README seguem os prompts 9.0.0:** o fundo é o da página do GitHub, sem a caixa em volta. A borda da captura ficou mais leve, e o texto das anotações fica sempre à esquerda.
  - O GIF do editor ganha a versão escura, com a cena de exemplo escura; a clara piscava em uma página escura.
  - Nos diagramas, o título tem o tamanho do texto do README, 16 px, e as linhas são mais leves. O fluxo do Quine tem mais espaço entre as duas filas.
  - Nos componentes, a seta até o IndexedDB perdeu o texto "gravam no IndexedDB", e os blocos perderam os pontos laranja: a seta já diz onde gravam.
- **O marca-texto começa em 18 px, um passo acima (D-0180):** antes começava em 12 px, e o dono clicava no + toda vez que escolhia a ferramenta. Pedido do dono.
- **O aviso "Aplique ou descarte as alterações" fica até o próximo clique:** antes, o editor voltava ao normal sozinho depois de 5 segundos. Agora fica esmaecido até a pessoa clicar. "Descartar alterações" e "Aplicar alterações" fazem a ação deles, e um clique em outro lugar do editor volta à edição. Testado no Edge, no Firefox e no WebKit. Pedido do dono.
- **As árvores do README voltam ao formato que o dono preferia:** em "Estrutura de arquivos", a nota de cada arquivo vem depois de uma seta (←), e não de um #. Em "Arquitetura", volta a árvore detalhada do arquivo único, com cada parte do script e a sua função.
- **Volta a árvore "Como os componentes se ligam", com o que o `init()` e o `boot()` chamam:** montada do código atual, ela traz o `initMenus()`, que faltava na antiga. A tabela do IndexedDB fica só no `AGENTS.md`, e o README aponta para ela.

### Corrigido

- **O título não pisca ao carregar (F-0169):** o "Capture Engine" do topo nascia vazio e só aparecia quando o script chegava. Agora o título está no HTML, e a exportação grava nele e no título da aba o título da cópia, com o escape do HTML.
  - Testado no Edge, nos dois temas: sem nenhum script, a página mostra o mesmo texto da página pronta. Uma cópia com o título `Loja A<b> & C 2` abre com ele no topo e na aba.
- **As ferramentas do editor não piscam por cima do visualizador ao cancelar (F-0168):** por 150 ms, a barra do editor ficava sobre o "Editar" e o "Download". As duas barras dividem o mesmo lugar e trocam pela visibilidade, e os botões do editor faziam a transição de tudo, também da visibilidade herdada. Agora só as cores fazem a transição.
  - Medido no Edge e no WebKit, logo depois do clique e um quadro depois: antes, 15 botões do editor seguiam visíveis; agora, nenhum.
- **O texto sobre a cor principal não pisca em branco ao carregar (F-0167):** o "Auto" do PDF e os outros botões cheios mostravam o texto branco e logo depois o preto. O CSS começava com branco, e o navegador pinta a página antes de chegar ao script, no fim do arquivo. Agora o CSS já começa com a cor que o script calcula, e a exportação grava no CSS da cópia a cor principal e a do texto escolhidas.
  - Testado no Edge: sem nenhum script, o texto já sai na cor calculada. Cópias exportadas em azul e em amarelo levam no CSS o branco e o preto, iguais aos calculados.
- **O `LICENSE` tem a mesma linha de copyright do aviso do topo do HTML (F-0166):** saiu o endereço do site, que só ele tinha. O check 35 do `validate.sh` passa a conferir também o `LICENSE`. O arquivo não mudava desde a V22.
- **No Safari, o desenho não sai mais do lugar de vez em quando (F-0165, reabre a F-0155):** o WebKit encolhia a área da imagem. Ela voltava ao tamanho no mesmo quadro. O canvas, medido nesse meio, ia para `left: 0`, e o `ResizeObserver` não via mudança. Agora cada encaixe se repete no quadro seguinte.
  - Medido com o Playwright no WebKit, em 390 × 844, com o arquivo em que a falha aparecia. Antes, 5 de 6 execuções saíam erradas; depois, 8 de 8 certas.
  - No arquivo atual: 5 execuções certas no WebKit, e o Edge e o Firefox sem falha.

## [29.11.0] - 2026-11-15

No Safari, o desenho cai onde o dedo passa. Os ícones seguem a lista dos prompts. O rodapé e o foco do teclado têm o contraste da WCAG 2.2 AA, e o README e o `AGENTS.md` seguem os prompts 8.0.1.

Teste do Export User (`AGENTS.md`, seção 5): as cópias Admin e User foram exportadas pelo agente no Edge 157, por `file://`, e abertas em um perfil limpo. A User abriu sem erro no console, mostrou uma imagem colada e guardou a sessão ao recarregar, sem o botão de administração nem o Visual Builder. A Admin teve só o par do CORS do Quine, normal por `file://`. Por `http`, a Admin saiu igual ao arquivo, byte a byte.

Cobertura: a auditoria de 15 de novembro de 2026, com os prompts 8.0.1, achou de F-0155 a F-0161. Todos foram corrigidos, menos a animação dos ícones da F-0160, que o dono recusou (D-0179). F-0162 a F-0164 vieram do dono durante a correção. O `validate.sh` deu 0 FAIL, com os 28 testes de fluxo no Edge 157, no Chrome 157, no Firefox 150 e no WebKit 26.4.

### Adicionado

- **O `validate.sh` testa os fluxos críticos no Edge, no Chrome, no Firefox e no WebKit (F-0157):** a captura, a anotação, o PDF e o ZIP. Os testes ficam no repositório dos prompts, em `fluxos/capture-engine.py`, e o check 30 os chama pelo clone; o `--rapido` os pula. Nenhum arquivo de teste entra neste repositório. (D-0177)
  - Cobertura: 28 testes, todos certos. Sem a correção F-0155, falham 3 dos 4 casos de anotação no WebKit.
  - O WebKit do Playwright no Windows não grava um Blob no IndexedDB, nem fora do app. Nele, o teste da captura confere o aviso "Só nesta aba".
- **O `validate.sh` tem os checks mínimos dos prompts 8.0.1 (F-0156):** são 5 checks novos.
  - O índice e as seções fixas do README, a escrita pelo `verificar-escrita.py` e o `.gitattributes` igual ao modelo.
  - O `--verificar` dos 4 geradores do README e o fecho igual ao aviso do HTML.
  - São 35 checks; o `--rapido` pula a imagem, o GIF e os fluxos.
  - O check da escrita deixa de fora o que fica como está: as decisões até a D-0173, as entradas antigas do changelog e a linha dos cartões do topo. Ele achou a D-0174 com mais de 100 palavras, que foi encurtada.
  - Testado ao contrário, em uma cópia: com um item a menos no índice, um "num", o `.gitattributes` mudado e outro ano no fecho, os 4 checks falham.

### Modificado

- **Os ícones só mudam de cor ao passar o mouse (F-0160):** a animação dos prompts 8.0.1 foi feita e testada pelo dono. Ele a recusou, e ela saiu antes da versão. (D-0179)

- **O README segue as 18 seções dos prompts 8.0.1 (F-0156, F-0158):** tem cerca de 5 200 palavras, e 2 400 à vista. Antes, eram 17 seções e 12 285 palavras. Nenhuma seção passa de 400 palavras à vista; o detalhe fica recolhido.
  - Entram "Privacidade", com o que vai para a rede e o que fica gravado, e o fecho com o aviso de direitos autorais.
  - Os 3 diagramas em Mermaid passam a SVG, gerados pelo `diagramas.py`, nos temas claro e escuro. O de componentes mostra também a Reordenação, os Removidos, os menus e o Visualizador de texto, que gravam no IndexedDB e faltavam (F-0158).
  - As duas imagens anotadas ganham a versão escura, e a de visão geral mostra a primeira tela em uso. O GIF foi refeito.
  - A escrita segue a 8.0.1: aspas retas, "em um", "executar" e "guardar", sem emoji e sem frases com mais de 30 palavras.
  - Saem do README a tabela do IndexedDB, a nota da CSP, o XSS e o EMA, que já estão no `AGENTS.md`, e as versões testadas, que ficam nesta linha. Testado à mão: Chrome 148 e Edge 148 no Windows 11, Firefox 151.0.4, e Safari no iPhone 14 Pro com o iOS 26.5, no site. O teclado foi medido com o Playwright no Edge 156, no Firefox 150 e no WebKit 26.4.
- **O `AGENTS.md` segue as 8 seções fixas dos prompts 8.0.1 (F-0156):** passa de 208 KB a 109 KB. As decisões passam de tabela a lista, com o texto antigo igual.
  - Saem a referência das funções, os fluxos e as variáveis globais, que o código mostra, e os exemplos passo a passo, que viram a lista "O que muda junto".
  - As regras ganham o ID da decisão. As "Regras absolutas" viram a D-0176, e quem lê o README fica na D-0175.
  - O schema do IndexedDB, as chaves do armazenamento local, com a `text-bg` que faltava, e a recuperação de dados ficam em "Armazenamento do navegador". O teste no navegador fica em "Fechar uma versão".
- **O `design-tokens.md` segue a escrita dos prompts 8.0.1 (F-0156):** aspas retas, "sim" e "não" no lugar dos emojis e os avisos na caixa do GitHub. Os nomes e os valores dos tokens não mudam.
- **Os ícones seguem o `icones.md` dos prompts (F-0159):** "Exportar" passa a `upload`, "Remover" a `trash-2`, "Desfazer" e "Refazer" a `undo-2` e `redo-2`, e o zoom do visualizador a `zoom-out` e `zoom-in`.
  - "Renomear" passa a `text-cursor-input`, a cópia "Administrador" a `shield-check`, o "Editar" do menu a `pencil`, e o layout do PDF a `rectangle-horizontal` e `rectangle-vertical`.
  - As setas do Histórico e dos "Removidos" passam a `chevron-down`, girado pelo estado.
  - "Com fundo" e "Fundo transparente" passam a usar o mesmo T da ferramenta Texto, em um quadrado do mesmo tamanho, a pedido do dono.
  - "Eliminar sessão" fica com o `x`, e o .pdf com o `file`, como o `icones.md` passou a dizer. Os SVGs vêm do `lucide-static` 0.468.0.
- **O bloco do tema escuro só redefine tokens (F-0160):** as 7 regras de componente do `html.dark` viram 5 tokens, documentados no `design-tokens.md`. Nada muda na tela: capturas antes e depois, nos dois temas, com o hover e o modo ZIP, deram 0 pixels diferentes.
- **A interface usa a pilha de fontes do sistema, a mesma do GitHub (F-0160):** no Mac e no iPhone, o texto sai na fonte do sistema, e não mais na Arial. No Windows nada muda: capturas antes e depois, no Edge, nos dois temas, deram 0 pixels diferentes. O texto desenhado nas anotações continua com a fonte de antes.

### Corrigido

- **Os botões não encolhem mais ao serem clicados (F-0164):** três tipos de botão diminuíam de 2% a 8% durante o clique. Eram os botões de ação, os de envio, como "Editar" e "Download", e os cartões de exportação. Agora todos os botões ficam parados, como os outros. Pedido do dono durante a correção.
- **O "Voltar a 100%" do zoom tem uma área de clique maior (F-0163):** passa de cerca de 44 × 16 px a 56 × 28 px. Fica com a altura dos botões + e −, e com um fundo suave ao passar o mouse. Ele também recebe o foco do teclado e responde ao Enter. Pedido do dono durante a correção.
- **A seta dos "Removidos" acende ao passar o mouse na barra, como a do Histórico (F-0162):** a cor estava escrita no próprio SVG, e nenhuma regra de hover a mudava. Agora fica no CSS: cinza em repouso, a cor do texto com o mouse ou com o foco do teclado. Achado pelo dono durante a correção.
- **O rodapé e o contorno do foco têm o contraste da WCAG 2.2 AA (F-0161):** o rodapé tinha 1,99:1 no tema claro. Agora tem 4,88:1. No escuro, passa de 2,55:1 a 6,66:1. Ele era a cor do texto secundário com 50% de opacidade, e 40% no telefone. O contorno do foco tinha 2,88:1 sobre o fundo claro, e agora tem 3,67:1, com a cor principal escurecida. (D-0174)
- **No Safari, o desenho cai onde o dedo ou o mouse passa (F-0155, reabre a F-0152):** o WebKit alarga a área da imagem depois do carregamento. A imagem muda de lugar sem mudar de tamanho. O canvas acompanhava só o tamanho da imagem e ficava no lugar antigo. A anotação era gravada fora do lugar, sem aviso. Agora o canvas acompanha também a área em volta. Medido com o Playwright, antes e depois:
  - WebKit, iPhone 13, imagem de 1080 × 1920: o traço de x = 324 a 756 era gravado de 680 a 1058; agora vai de 320 a 710;
  - WebKit em 1280 × 633: com uma imagem vertical, o traço não caía na imagem, e com uma horizontal saía 218 px à direita; agora os dois saem no lugar;
  - o Edge saía certo e continua igual. Com zoom, com o Girar 90° e em 360 × 800, o canvas fica sobre a imagem, com até 0,5 px de diferença.

## [29.10.0] - 2026-11-13

Minor: a espessura do traço e o tamanho do texto crescem com a imagem; no iPhone, o desenho não sai mais achatado; o título do visualizador não treme; e o ícone mostra o Desfocado.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 22h17. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: uma foto colada entra na grade, a área de desenho cobre a imagem, e uma seta é desenhada e salva no editor. Depois de escrever no campo «Quem» e recarregar, a sessão aparece no Histórico. Só a cópia Admin tem o Admin Gate. Na cópia User, nenhum erro no console; na Admin, só o aviso do `fetch` do Quine por `file://`, que já aparecia na 29.9.1 (§1.2). Não foram testados nesta versão: uma segunda aba, uma nova exportação a partir da cópia Admin e um iPhone de verdade.

### Modificado

- **A espessura do traço e o tamanho do texto crescem com a imagem (D-0173):** até 1080 px no lado menor, os passos ficam iguais. Numa foto de 3024 × 4032, o passo do meio passa de 4 px para 11 px, e o texto começa em 64, e não em 24. Assim, o mesmo passo parece igual na tela em qualquer imagem. As anotações já salvas ficam com a espessura delas. Testado no Edge do Playwright. Pedido de quem mantém o projeto.

### Corrigido

- **O ícone do Retângulo e do Círculo mostra o Desfocado (F-0154):** com a opção "Desfocado", o ícone da ferramenta continuava com o contorno, como se "Contorno" estivesse escolhido. Agora ele mostra os dois quadradinhos da opção, como já mostrava a forma cheia com "Preenchido" (D-0108). Testado no Edge do Playwright, nas três opções das duas ferramentas. Achado por quem mantém o projeto, com foto.
- **No iPhone, o desenho não sai mais achatado numa imagem vertical (F-0152):** no WebKit, a área de desenho ficava mais larga que a imagem (374 px sobre 184 px, num iPhone 13). O traço esticava na tela e saía achatado ao salvar; ao reabrir o editor, voltava a parecer certo. Agora a área de desenho cobre só a imagem: um quadrado desenhado sai com proporção 0,99, e não 0,70. Testado no WebKit e no Edge do Playwright, e não num iPhone de verdade. Achado por quem mantém o projeto.
- **O título do visualizador não treme mais ao trocar de imagem (F-0153):** o tamanho era apagado na troca e voltava depois de a imagem carregar, e a linha centrada do título se movia duas vezes. Agora o nome e o tamanho mudam juntos, uma vez. Testado no Edge e no WebKit do Playwright. Achado por quem mantém o projeto.

## [29.9.1] - 2026-11-11

Patch: o arrasto em diagonal também rola a lista.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 21h10. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Depois de escrever no campo «Quem» e recarregar, a sessão aparece no Histórico. Só a cópia Admin tem o Admin Gate. Não foram testados nesta versão: uma segunda aba e uma nova exportação a partir da cópia Admin. O arrasto em diagonal foi testado por quem mantém o projeto.

### Corrigido

- **O arrasto em diagonal também rola a lista (F-0151):** a lista só rolava com o ponteiro na faixa dela. Puxar a imagem para cima ou para baixo e para o lado, sobre «Documentos» ou «Removidos», não rolava. Agora rola com o ponteiro acima ou abaixo da lista, em qualquer lugar da tela. Testado no Chromium e no WebKit do Playwright. Achado por quem mantém o projeto, com fotos.

## [29.9.0] - 2026-11-11

Minor: remover ou restaurar no visualizador mostra a imagem seguinte; no iPhone, o editor reaberto não quebra a imagem; e o arrasto rola a lista.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 20h57. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Depois de escrever no campo «Quem» e recarregar, a sessão aparece no Histórico. Só a cópia Admin tem o Admin Gate. Não foram testados nesta versão: uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa. Os toques foram simulados, e não houve teste num iPhone de verdade.

### Modificado

- **Remover ou restaurar uma imagem no visualizador mostra a seguinte (D-0172):** o Del e o «Remover» do clique direito deixam o visualizador aberto, na próxima imagem, ou na anterior quando era a última. Nos «Removidos», o botão «Restaurar» e o do menu fazem o mesmo. Sem imagem na lista, o visualizador fecha. Antes, cada remoção ou restauração voltava à tela inicial. Testado no Chromium e no WebKit do Playwright. Pedido de quem mantém o projeto.

### Corrigido

- **No iPhone, a imagem não fica mais quebrada ao reabrir o editor depois de aplicar alterações (D-0170):** o Safari perde o acesso a uma foto lida do banco quando o app grava essa imagem de novo. O editor reaberto mostrava «Pré-visualização» e um «?». Agora o app copia as fotos da sessão para a memória ao abri-la. A mesma causa fazia o ZIP dar «Erro» depois de renomear uma imagem, e a imagem removida aparecer quebrada (F-0149). Testado no WebKit e no Chromium do Playwright, com toque simulado, e não num iPhone de verdade. Achado por quem mantém o projeto, com foto.
- **Arrastar uma imagem até a borda da lista a faz rolar (D-0171):** antes, a lista ficava parada, e era preciso soltar a imagem, rolar e pegar de novo. Agora a lista rola enquanto a imagem está perto da borda, e no telefone a página rola. No telefone, o arrasto depois do toque longo também não é mais cancelado no primeiro movimento do dedo (F-0150). Testado no Chromium e no WebKit do Playwright, com o toque simulado. Pedido de quem mantém o projeto, com foto.
- **O README não diz mais que o schema do IndexedDB está na versão 2 (F-0142):** o código usa a versão 3 desde a 29.0.0. O README deixa de citar o número e aponta para o `AGENTS.md` §6, o dono. A nota de migração do `AGENTS.md` §6 também falava da versão 2. Achado na análise da documentação de 2026-11-10.
- **«Uso como prova» não diz mais que o original de uma imagem editada não volta (F-0143):** o README dizia que nenhuma via exportava o original. Desde a D-0140, desfazer tudo e aplicar devolve a foto capturada. Testado no Edge 157 e no Chromium do Playwright, por `file://`: um PNG anotado com uma seta, salvo, reaberto e desfeito sai no ZIP igual ao capturado, pelo SHA-256. Achado por uma análise externa da documentação, em 2026-11-11.
- **O tamanho do arquivo nas perguntas frequentes (F-0144):** o README dizia «cerca de 520 KB», e a 29.8.2 tem 530 364 bytes. Passa a «pouco mais de 500 KB», que continua certo até o limite de 600 KB do check 25 (D-0157). O `AGENTS.md` §10 e o comentário do check no `validate.sh` citavam o mesmo número. Achado na análise da documentação de 2026-11-10.
- **As versões de navegador em «Resolução de problemas» e em «Requisitos» (F-0145):** «Chrome 90+, Edge 90+, ou Firefox 151.0.4» parecia uma versão mínima, quando o 151.0.4 é só a versão testada. Os dois trechos passam a pedir uma versão recente e a apontar para as versões testadas. Achado na análise da documentação de 2026-11-10.
- **Quatro trechos do README que se liam errado (F-0146):** o aviso do topo agora diz que 48 horas é o prazo padrão, que o administrador muda. Em «Limitações», o PDF com senha «interrompe» o export, em vez de «para», que se lia como preposição. «O botão PDF está desativado» ganha a saída de arrastar o PDF para Imagens. O passo 2 de «Distribuir uma atualização» diz qual caminho seguir: refazer a configuração no Visual Builder. Achados na análise da documentação e em análises externas, em 2026-11-10 e 2026-11-11.
- **O README descreve o que a ferramenta faz hoje, sem histórico (F-0147):** saem «Em versões anteriores, abrir uma segunda aba mostrava…» e «Desde a 28.7.1…». A nota dos ZIPs antigos fica em duas frases, com o que fazer. O histórico continua nas entradas datadas deste changelog. Achado por uma análise externa da documentação, em 2026-11-11.
- **Vocabulário do README e do `AGENTS.md` na tabela de palavras (F-0148):** «purge» passa a «limpeza automática», a palavra da tela. «A app» passa a «a ferramenta» ou «o app»; «transferido», a «baixado»; «re-exportar», a «reexportar»; «utilização», a «uso»; e «porquê», no fim da frase, a «por quê». Dois títulos perdem o possessivo («As minhas capturas…», «Os meus dados…»). Os nomes do código, como `purgeExpired`, ficam. Achado na análise da documentação de 2026-11-10.

## [29.8.2] - 2026-11-10

Patch: no telefone, dois toques editam, a imagem não fica mais quebrada no iPhone, e selecionar uma anotação não a apaga.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 21h34. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, um retângulo desfocado é desenhado, o seletor de cor abre, e o menu do visualizador tem os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa. Os toques foram simulados, e não houve teste num iPhone de verdade.

### Corrigido

- **No telefone, dois toques editam o nome da imagem e o texto anotado (D-0167):** o telefone nem sempre envia o clique duplo, e dois toques não faziam nada. Com o Texto, o primeiro toque também abria um texto novo antes do segundo. Testado no Chromium e no WebKit, com toque simulado: 6 verificações. Pedido de quem mantém o projeto.
- **No iPhone, a imagem do visualizador e do editor não fica mais quebrada (D-0168):** o app revogava o endereço da imagem logo depois de carregar. O Safari do iPhone pode carregá-la de novo, e a imagem aparecia com «Pré-visualização» e um «?». Agora a imagem guarda o endereço enquanto está na tela, e as miniaturas também. Achado por quem mantém o projeto, com fotos.
- **No telefone, selecionar uma anotação não a apaga mais (D-0169):** o clique gerado pelo toque podia cair no ✕, que aparecia sob o dedo. Agora o ✕ só apaga com um toque que começa nele.

## [29.8.1] - 2026-11-10

Patch: no telefone, o toque longo seleciona a anotação, e o texto da interface não se seleciona mais.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 21h02. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, um retângulo desfocado é desenhado, o seletor de cor abre, e o menu do visualizador tem os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa. O toque longo foi testado com toque simulado, não num telefone de verdade.

### Corrigido

- **No telefone, o toque longo seleciona a anotação (D-0166):** meio segundo parado sobre uma anotação a seleciona e já a arrasta, como o botão direito no computador. Antes, o toque longo selecionava o texto da interface inteira, como um Ctrl+A. Agora o texto da interface não se seleciona, e os campos continuam a aceitar seleção. Testado no Chromium e no WebKit, com toque simulado: 8 verificações em cada um. Pedido de quem mantém o projeto.

## [29.8.0] - 2026-11-10

Minor: o Ctrl+A no editor, o botão direito no texto em edição, o conta-gotas desligado ao abrir e o balão do aviso de anotações por salvar.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 09h54. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, um retângulo desfocado é desenhado, o seletor de cor abre, e o menu do visualizador tem os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Adicionado

- **Ctrl+A seleciona todas as anotações, e o Delete apaga todas (D-0162):** no editor, cada anotação ganha a caixa de seleção, e um Ctrl+Z as devolve. Antes, o Ctrl+A selecionava o texto da interface inteira, e a seleção não saía. Testado no Edge 157, no Chrome 156 e no WebKit: 9 verificações em cada um. Pedido de quem mantém o projeto.
- **O botão direito move o texto que está sendo digitado (D-0163):** apertar o botão direito sobre o bloco confirma o texto e já o arrasta, como numa anotação pronta. Testado no Edge 157 e no Chrome 156: 6 verificações. Pedido de quem mantém o projeto.

### Modificado

- **O conta-gotas começa desligado (D-0164):** ao abrir «Outra cor», um clique liga o conta-gotas, e ele fica ligado até pegar uma cor. Antes, ele já abria ligado. Testado no Edge 157 e no Chrome 156: 7 verificações. Pedido de quem mantém o projeto.
- **O aviso de anotações por salvar diz o que fazer (D-0165):** ao fechar o editor com alterações, um balão acima dos dois botões diz «Aplique ou descarte as alterações». Testado no Edge 157, nos dois temas, no computador e no telefone: 12 verificações. Pedido de quem mantém o projeto.

## [29.7.0] - 2026-11-10

Minor: o Desfocado no Retângulo e no Círculo, e o clique duplo no nome da imagem; e os pendentes do `AGENTS.md` fechados.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 09h25. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, um retângulo desfocado é desenhado, o seletor de cor abre, e o menu do visualizador tem os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Adicionado

- **Desfocado, a terceira opção do Retângulo e do Círculo (D-0160):** a forma desfoca o que está embaixo, para esconder um dado antes de exportar. O desfoque é forte e igual em todos os navegadores, também no Safari. A anotação continua editável até aplicar, e a foto salva leva só a versão desfocada. Testado no Edge 157, no Chrome 156 e no WebKit: 8 verificações em cada um. Pedido de quem mantém o projeto (P-0005).
- **Clique duplo no nome da imagem para renomear (D-0161):** no visualizador, o clique duplo no título edita o nome, como o F2. Apagar o nome devolve o nome que a imagem tinha ao entrar, como «imagem-2», no título e no cartão. Antes, um nome apagado mantinha o nome modificado. Pedido de quem mantém o projeto.

### Modificado

- **A faixa de tamanho do `validate.sh` vai até 600 KB (D-0157):** a 29.6.0 chegou a 519 661 bytes, perto do limite de 520 KB. O Desfocado (P-0005) não caberia. O limite continua a avisar de um salto inesperado. O README diz que o arquivo tem cerca de 520 KB. Pedido de quem mantém o projeto, com a orientação de não criar nada desnecessário e de enxugar o código em auditorias.
- **Frases de até 30 palavras nos documentos (D-0158):** o `AGENTS.md`, o README, o `design-tokens.md` e as entradas desde a 29.4.2 não têm mais frase longa. As entradas antigas do `CHANGELOG.md` ficam como registro datado. Fecha o F-0074, o F-0132 e o F-0135, este com o espaço antes do «%» em duas linhas do `design-tokens.md`.
- **Curvas e fonte do modal de texto em tokens (D-0159):** três tokens novos de curva e o `--font-mono` tiram o `cubic-bezier` e o `Consolas` escritos à mão. As curvas calculadas são as mesmas, e o texto do modal não muda nenhum pixel. O texto da anotação fica com fontes genéricas, iguais às do canvas. Fecha o F-0120.

### Corrigido

- **O seletor de cor usa tokens para o preto e o branco (D-0156):** o quadrado de tons tinha `#000` e `#fff` escritos no código. Eles estavam fora da tabela de cores literais do `design-tokens.md`. Agora usa `--color-black`, token novo, e `--color-white`. O comando de conferência da tabela volta a devolver vazio.
- **No Recortar, o Ctrl+Z não deixa mais a foto escura e sem as linhas (F-0141):** abrir a ferramenta gravava um degrau invisível. Desfazê-lo tirava a caixa de recorte, e a foto ficava toda escura. Agora o degrau é gravado no primeiro arrasto da caixa, e desfazer volta à foto inteira, com as linhas. Achado por quem mantém o projeto.
- **Ao reabrir uma foto anotada, cada Ctrl+Z e Ctrl+Y muda a tela (F-0140):** sem giro nem recorte, o fundo da pilha era igual ao degrau sem anotações. O último Ctrl+Z e o primeiro Ctrl+Y não faziam nada. Agora esse degrau é o próprio fundo. Medido no Edge 157 com 2 setas: os Ctrl+Y refazem 1 666 e 1 706 pixels, sem passo vazio.

## [29.6.0] - 2026-11-10

Minor: o seletor de cor com quadrado de tons e barra de cores, na bandeja «Outra cor» do editor.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 08h46. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, o círculo da bandeja «Outra cor» abre o seletor, e um clique na barra de cores muda o código HEX. O clique direito no visualizador abre o menu com os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Adicionado

- **Seletor de cor com quadrado de tons e barra de cores (D-0156):** na bandeja «Outra cor», o círculo ao lado do código HEX abre o seletor. Ele fica acima do conta-gotas. Arrastar mostra a cor no círculo da bandeja, no campo HEX e no círculo da barra de ferramentas; soltar aplica a cor, com um desfazer só. As setas do teclado movem os marcadores, e com Shift andam 10 %. Testado no Edge 157 e no Chrome 156, no computador e no telefone (390 px, com toque simulado): 20 verificações. Pedido de quem mantém o projeto (P-0007).

### Corrigido

- **Os botões da bandeja de cor não trocam mais a ferramenta (D-0156):** desde a 29.4.0, um clique no conta-gotas trocava a ferramenta por uma inexistente. A anotação selecionada também perdia a seleção.
- **O código HEX cabe no campo no telefone (D-0156):** no telefone, os campos usam letra de 16 px, e o «#» ficava cortado. O campo tem 80 px lá.

## [29.5.0] - 2026-11-10

Minor: o visualizador de imagem ganha um menu próprio no clique direito e no toque longo.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 08h22. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Nas duas, o clique direito no visualizador abre o menu novo, com os seis itens. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Adicionado

- **Menu do clique direito no visualizador de imagem (D-0155):** Editar, Copiar imagem (Ctrl+C), Duplicar, Renomear (F2), Download e Remover (Del), no estilo escuro do menu do editor. Os atalhos valem sem abrir o menu. Renomear edita o nome no título, e Remover fecha o visualizador. Nos «Removidos», o menu tem Restaurar e Download. No telefone, um toque longo na imagem abre o menu, também no iPhone. Antes abria o menu do navegador, cujas opções falhavam, porque o endereço `blob:` da imagem é revogado depois de carregar. Testado no Edge 157 e no Chrome 156, no computador (1536 × 864) e no telefone (390 px, com toque simulado): 24 verificações. Pedido de quem mantém o projeto (P-0006).

### Corrigido

- **Com um menu aberto, o Esc e as setas ficam no menu (D-0155):** antes, o Esc também fechava o visualizador, ou saía do editor no menu de uma anotação. As setas trocavam a imagem por trás. Um clique fora do menu fecha só o menu.

## [29.4.2] - 2026-11-10

Patch: o Edge e o Chrome voltam a mostrar «Instalar app» na barra de endereço.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 07h44. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. As duas levam o `#app-manifest` e o script da D-0154. Servida por http em localhost, a cópia User não tem erro de instalação no Edge 157 nem no Chrome 156. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa. A instalação a partir do GitHub Pages foi confirmada depois da publicação, por quem mantém o projeto, no Edge e no Chrome.

### Corrigido

- **O Edge e o Chrome voltam a mostrar «Instalar app» na barra de endereço (D-0154):** o manifesto não tinha `start_url`, e os dois navegadores recusavam o app. O erro era `start-url-not-valid`, e só o menu ⋯ instalava. Agora um script no `<head>` dá ao manifesto o endereço da página como `start_url`, `id` e `scope`, em `http:` e `https:`. Medido no Edge 157 e no Chrome 156, em localhost: o erro some, também numa cópia serializada do DOM aberta em outra pasta. Por `file://`, nada muda. Pedido de quem mantém o projeto (P-0004).

## [29.4.1] - 2026-11-09

Patch: os botões dos editores chamam-se «Descartar alterações» e «Aplicar alterações»; e os documentos ficam coerentes com o app.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 10h09. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate, e a cópia User tem os nomes novos dos botões. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Modificado

- **Os botões dos editores chamam-se «Descartar alterações» e «Aplicar alterações» (D-0153):** o ✕ vermelho e o disquete verde, no editor de imagem e no de texto, mostram esses nomes no tooltip, no lugar de «Cancelar» e «Confirmar». O README, o `AGENTS.md` e o `design-tokens.md` usam os nomes novos. Pedido de quem mantém o projeto.
- **O README descreve o aviso de anotações por salvar como ele é desde a 29.3.2:** a foto e as anotações escurecem, e o título e o zoom ficam apagados, além dos outros botões da barra.
- **O `AGENTS.md` não cita mais a versão 30:** o trabalho local com o pdf.js foi cancelado pelo dono em 2026-11-09, e os números D-0146 a D-0149, usados nele, não existem neste repositório.

## [29.4.0] - 2026-11-09

Minor: outra cor no editor, com o círculo arco-íris, o conta-gotas e o código HEX; e o ícone do PDF com a página branca e «PDF» pequeno.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 09h32. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Na cópia User, o círculo de outra cor abre a bandeja pelo clique, pelo arrastar para cima (mouse e toque), pela seta para cima e pela passagem do mouse a partir de uma ferramenta. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

### Adicionado

- **Outra cor no editor, com conta-gotas e código HEX (D-0152):** depois das 8 cores, um círculo com as cores do arco-íris abre uma bandeja com o conta-gotas, já ligado, e o campo HEX. A lupa mostra a cor e o código sob o ponteiro, e um clique ou um toque na foto pega a cor, sem desenhar. A cor escolhida fica no círculo, como as outras, e vale para a ferramenta ou para a anotação selecionada. Como nas ferramentas, apertar o círculo e arrastar para cima abre a bandeja, também no toque, e com outra bandeja aberta basta passar o mouse por ele. Testado no Chrome nos temas claro e escuro, no computador (1536 × 777) e no telefone (390 px, com toque): o retângulo e a seta saem na cor pega e na cor digitada, e o Esc e o Enter fecham só a bandeja. Pedido de quem mantém o projeto.

### Modificado

- **O ícone do PDF tem a página branca e «PDF» pequeno (D-0151):** no cartão de um PDF em Imagens e nos «Removidos», o desenho de antes ganha a página em `#f0f0f0`, o branco das cores do editor, e «PDF» em vermelho no meio dela. Pedido de quem mantém o projeto.

## [29.3.2] - 2026-11-09

Patch: desfazer até a foto inicial e confirmar devolve o arquivo capturado; o aviso de anotações por salvar escurece também a foto; o ✕ de uma anotação fica centrado no canto da seleção; e o README corrige o que a auditoria de 2026-11-09 achou.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 09h02. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. As duas: sem erros no console, uma foto entra na grade, e uma seta é desenhada e salva no editor. Só a cópia Admin tem o Admin Gate. Não foram testados nesta versão: a sessão no Histórico depois de recarregar, uma segunda aba, uma nova exportação a partir da cópia Admin e o clique feito por uma pessoa.

Auditoria de 2026-11-09 (Prompt 3), sobre a 29.3.1: nenhum achado `Crítico` nem `Alto`; 2 `Médio` (F-0128 e F-0129) e 10 `Baixo` (F-0130 a F-0139). Cobriu os fluxos no Chrome 156, por `file://`, em telas de 1536 × 777, 1280 × 633 e 1919 × 1000. Não cobriu o Edge, o Firefox, o Safari nem um telefone real; nem o purge de 48 horas, a quota cheia, duas abas na mesma sessão ou o leitor de tela. O F-0138 virou a decisão D-0150, e o F-0132, o F-0135 e o F-0140 (achado novo) estão em «Pendentes», no `AGENTS.md`.

- **Rebaixado, não reproduzido (F-0136):** as duas formas de Portugal do changelog, «ficheiro» e «secção», estão dentro de citações literais de textos antigos, que ficam como estão. Conferido em 2026-11-09, lendo as duas linhas.

### Corrigido

- **Desfazer até a foto inicial e confirmar devolve o arquivo capturado (F-0128):** antes, o Confirmar gravava um PNG novo, desenhado no canvas, e o ZIP perdia o arquivo original. Medido no Chrome, por `file://`, com uma foto JPEG anotada, reaberta e desfeita até o início: o ZIP levava `imagem-1.png`, de 12.957 bytes, e agora leva `imagem-1.jpg`, de 9.293 bytes, igual byte a byte ao original. Vale também para uma foto girada 90° e para um PNG anotado. O Refazer continua disponível ao reabrir. Uma foto confirmada assim antes desta versão volta ao original quando é reaberta e confirmada de novo no início.
- **O ✕ de uma anotação selecionada fica centrado no canto da seleção:** a posição era calculada para um botão de 24 px, mas desde a D-0137 ele tem 18 px, e ficava 3 px acima e 3 px à esquerda do canto. Agora o cálculo usa o tamanho real do botão. Medido no Chrome nos temas claro e escuro: as linhas da seleção cruzam a menos de 1 px do centro do ✕. Pedido de quem mantém o projeto.
- **O README não diz mais que não há como voltar à foto depois de Cantos livres ou Endireitar (F-0129):** a frase contradizia a nota do Desfazer, duas linhas abaixo. Testado no Chrome: uma foto JPEG endireitada, confirmada e reaberta volta, com o Ctrl+Z, à largura original de 900 px, e o Confirmar devolve ao ZIP o arquivo capturado, igual byte a byte.

### Modificado

- **O aviso de anotações por salvar escurece também a foto:** ao tentar fechar o editor sem salvar, além dos outros botões da barra, a foto com as anotações escurece, e o título, o zoom e o ✕ da anotação apagam, durante os mesmos 5 s. Assim o «Cancelar» e o «Confirmar» ficam em destaque. A foto escurece por um filtro (`--filter-dimmed`, token novo), porque uma opacidade deixaria ver o app por trás. Testado no Chrome nos temas claro e escuro: o filtro e as opacidades entram com o aviso e saem depois de 5 s. Pedido de quem mantém o projeto.
- **A cor escura do recorte em `rgb()` com alfa em porcentagem (F-0137):** a borda tracejada e o contorno das marcas do Recortar usavam `rgba(0, 0, 0, 0.6)`, e agora usam `rgb(0 0 0 / 60%)`, o formato do resto do canvas. Capturas do Recortar antes e depois, nos temas claro e escuro, no Chrome: zero pixels diferentes.
- **README, achados de escrita da auditoria de 2026-11-09 (F-0130, F-0131, F-0132, F-0133, F-0134, F-0135, F-0139):**
  - o ZIP leva as imagens não editadas no formato em que foram capturadas, e não «em PNG»;
  - os caracteres que o Windows não aceita saem dos nomes de imagem e também dos de documento;
  - as opções de uma ferramenta viraram uma lista, com um gesto por linha;
  - «cartão» e «arrastar e soltar» em todo o README, no lugar de «card» e «drag & drop»;
  - a porcentagem com espaço antes do símbolo («92 %»);
  - a frase sobre XSS diz o que foi testado, e a do Admin Gate diz como ele abre, sem «invisível e inatingível»;
  - as frases com mais de 30 palavras foram divididas. O script ainda conta 3, por juntar o título em negrito de um item à frase seguinte.

## [29.3.1] - 2026-11-09

Patch: a foto do editor de imagem ganha embaixo um espaço como o de cima, e não salta mais ao clicar em «Editar». As duas correções vieram de um trabalho local com o pdf.js, cancelado depois, e não dependem dele.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, como na 29.3.0, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 03h23. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor e o título aplicados, a imagem colada entra na grade, a sessão volta no Histórico depois de recarregar, o banco abre na versão 3, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 29.3.1, e ela exporta uma nova cópia User, igual byte a byte à primeira. O clique no botão de exportar feito por uma pessoa não foi testado nesta versão.

### Corrigido

- **A foto do editor não encosta mais nos pontos das bandejas:** embaixo da foto ficou um espaço como o de cima, entre o título e a foto: 29 px numa tela de 1919 × 1000, e 25 px numa de 1536 × 777 ou de 1280 × 633. Pedido de quem mantém o projeto.
- **A foto não salta ao abrir o «Editar»:** a barra do visualizador e a do editor passam a ocupar o mesmo lugar embaixo da foto, com a altura da maior, e a escondida não recebe clique nem Tab. A foto fica com o mesmo tamanho e no mesmo lugar ao clicar em «Editar», também no telefone, onde antes subia 38 px. Medido no Chrome em 1919, 1536, 1280 e 375 px.

## [29.3.0] - 2026-11-09

Minor: o menu de um PDF passa a ser o mesmo em Documentos e em Imagens, com «Renomear» e «Diminuir o tamanho» também no cartão de Imagens; os níveis do «Diminuir o tamanho» se chamam «Redução leve», «Redução equilibrada» e «Redução máxima»; e a lixeira das miniaturas fica vermelha cheia.

Teste do Export User (`AGENTS.md` §11, Parte B): as cópias Admin e User foram exportadas pelo agente, como na 29.2.0, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 01h40. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor, o título e o rodapé aplicados, a imagem colada entra na grade, a sessão volta no Histórico depois de recarregar, o banco abre na versão 3, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 29.3.0, e ela exporta uma nova cópia User, igual byte a byte à primeira. O clique no botão de exportar feito por uma pessoa não foi testado nesta versão.

### Modificado

- **A lixeira das miniaturas é vermelha cheia (D-0144):** antes, era um quadrado escuro que só ficava vermelho ao apontar. Agora é vermelha cheia sempre que aparece, com o mouse em cima ou com o foco.
- **Os níveis do «Diminuir o tamanho» têm nomes novos:** «Redução leve», «Redução equilibrada» e «Redução máxima», no lugar de Leve, Equilibrado e Máximo, para dizer que é o arquivo que diminui.
- **O menu de um PDF é o mesmo nas duas colunas (D-0145):** o cartão de um PDF em Imagens ganhou «Renomear» e «Diminuir o tamanho», e o menu ficou igual ao de um PDF em Documentos. A cópia menor fica na mesma coluna do original. Testado no Chrome nos temas claro e escuro: os dois menus têm os mesmos itens na mesma ordem, e o «Diminuir o tamanho» de um PDF em Imagens pôs a cópia em Imagens, logo depois dele.

## [29.2.0] - 2026-11-09

Minor: o menu do clique direito numa anotação do editor, a bandeja das ferramentas abrindo ao arrastar para cima (e uma aberta servindo para as outras), e o texto com fundo por padrão, com a opção «Fundo transparente». Corrige o Ctrl+Z, que agora volta à foto como foi capturada, também depois de confirmar um recorte, os Cantos livres ou o Endireitar; o Endireitar passa a girar arrastando em qualquer lugar da foto; o ✕ da anotação volta a ser vermelho cheio; e a caixa de marcar ganha uma área de clique maior.

Teste do Export User (`AGENTS.md` §11, Parte B): desta vez, as cópias Admin e User foram exportadas pelo agente, a pedido de quem mantém o projeto, chamando a exportação do Visual Builder no Edge 157, por `file://`, às 00h09. Abertas por `file://` no mesmo Edge com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor, o título e o rodapé aplicados, a imagem colada (um evento de colar com a imagem, como o do Ctrl+V) entra na grade, a sessão volta no Histórico depois de recarregar, o banco abre na versão 3, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 29.2.0, e ela exporta uma nova cópia User, igual byte a byte à primeira. O clique no botão de exportar feito por uma pessoa não foi testado nesta versão.

### Adicionado

- **O menu do clique direito numa anotação (D-0143):** no editor, um clique com o botão direito numa anotação abre um menu escuro com «Trazer para frente», «Enviar para trás», «Duplicar» e «Apagar». Arrastar com o botão direito continua movendo a anotação. Testado no Chrome nos temas claro e escuro e em 375 × 812: cada item faz o que diz, e o arraste não abre o menu.
- **A bandeja das ferramentas abre arrastando para cima (D-0142):** apertar uma ferramenta e arrastar para cima abre a bandeja dela, e soltar sobre uma opção a escolhe; arrastar para baixo fecha a bandeja. Com uma bandeja aberta, passar por outra ferramenta abre a bandeja dela, como numa barra de menus. Escolher uma opção da bandeja de outra ferramenta escolhe também a ferramenta. O dono testou também abrir ao passar o mouse, que ficou de fora: não existe no toque e abre sem querer. Testado no Chrome com o mouse, nos temas claro e escuro e em 375 × 812; o arrastar no toque, num telefone de verdade, não foi testado. O GIF do editor foi gravado de novo, com o T do texto com fundo.

### Modificado

- **O texto com fundo é o padrão (D-0141):** o texto novo do editor sai sobre um retângulo na cor escolhida, e a bandeja do Texto ganhou «Fundo transparente», ao lado de «Com fundo». A escolha fica no navegador. Textos já feitos não mudam. Testado no Chrome nos temas claro e escuro e em 360 × 740: o padrão sai com fundo, o transparente sai sem, a escolha volta depois de recarregar, e a bandeja cabe na tela.

### Corrigido

- **O Ctrl+Z volta à foto como foi capturada (D-0140):** depois de confirmar um recorte, os Cantos livres ou o Endireitar e reabrir o editor, o Ctrl+Z não voltava a foto. Agora ele tira primeiro as anotações e depois volta à foto inicial, sem recorte, giro, perspectiva ou endireitamento; o Ctrl+Y refaz, e o Confirmar nesse ponto guarda a foto inicial. Junto, um Ctrl+Z apertado enquanto o editor ainda abria era desfeito pela abertura; agora vale o último. Testado no Chrome com um recorte, com os Cantos livres e com uma anotação sobre um recorte; sair sem confirmar deixa a foto como estava.
- **O Endireitar gira arrastando em qualquer lugar da foto:** antes, só a bolinha de cima girava, e era preciso acertá-la. Agora qualquer ponto da foto serve, e o cursor vira a mão de arrastar. Testado no Chrome: arrastando do lado direito da foto, a foto torta de 6° ficou reta.
- **O ✕ da anotação volta a ser vermelho cheio:** o ✕ «Apagar» da anotação selecionada era um quadrado escuro que só ficava vermelho ao apontar. Agora é o ✕ de antes, vermelho cheio e menor (18 px), com uma área de clique 10 px maior de cada lado. No ícone «Trazer para frente», o quadrado do meio ficou cheio. Testado no Chrome nos temas claro e escuro e em 375 × 812: um clique 13 px fora do ✕ ainda apaga.
- **A caixa de marcar tem uma área de clique maior:** a caixa continua do mesmo tamanho na tela, e um clique até 10 px fora dela também marca. Testado no Chrome nos temas claro e escuro e em 375 × 812: zero pixels diferentes na tela com itens marcados, e cliques 9 px fora da caixa marcaram a imagem e o documento.

## [29.1.0] - 2026-11-08

Minor: o PDF sem o pdf.js (abrir no leitor do navegador, contar as páginas, juntar, diminuir o tamanho, o PDF em Imagens e as páginas dele no .pdf), colar uma imagem por cima da foto e as camadas no editor, o Recortar com Cantos livres e Endireitar, e os Cantos livres começando no papel achado. A caixa de marcar passa a aparecer só depois de «Marcar», e o menu dos marcados é o mesmo em qualquer item.

Teste do Export User (`AGENTS.md` §11, Parte B): os arquivos exportados por quem mantém o projeto às 22h13, já na 29.1.0, abertos por `file://` no Edge 157 com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor, o título e o rodapé aplicados, a imagem colada (um evento de colar com a imagem, como o do Ctrl+V) entra na grade, a sessão volta no Histórico depois de recarregar, o banco abre na versão 3, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 29.1.0, e ela exporta uma nova cópia User, igual byte a byte à exportada por quem mantém o projeto.

### Adicionado

- **O PDF abre no visualizador (D-0130):** antes, um PDF em Documentos mostrava só «Faça download para visualizar». Agora «Abrir», o clique e o Enter mostram o PDF dentro da moldura do visualizador, com o leitor do próprio navegador: as páginas, o zoom e o texto selecionável. O menu do clique direito ganhou «Abrir» no PDF. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812: sem erros no console, e o endereço do PDF é liberado ao fechar. No iPhone, o Safari pode mostrar só a primeira página; isso não foi testado, e está no README, em «Limitações conhecidas».
- **Juntar em um PDF:** com dois ou mais PDFs marcados, o menu do clique direito mostra «Juntar em um PDF». O app cria «juntado.pdf» em Documentos, com as páginas na ordem da lista, e os originais ficam. As páginas são copiadas como estão, com o texto e as fontes, sem recomprimir. Os marcadores e os campos de formulário dos originais não vêm junto. Um PDF protegido por senha não pode ser juntado: o app avisa e não cria nada. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812. Oito PDFs de seis origens diferentes, juntos, deram 100 páginas, que abrem iguais às originais no Chrome e no Edge. O Acrobat não está instalado neste computador, e a junção não foi aberta nele.
- **Diminuir o tamanho do PDF (D-0131):** o menu do PDF ganhou «Diminuir o tamanho ›», com um submenu de três níveis: Leve, Equilibrado e Máximo. Cada um mostra à direita o tamanho real da cópia. As fotos JPEG do PDF são gravadas de novo com menos qualidade, e o texto não muda. A cópia vai para Documentos logo abaixo do original, como «contrato-1.pdf», e o original fica. Num PDF sem fotos JPEG, os três níveis ficam desligados. Medido no Chrome: um contrato digitalizado de 1,9 MB deu 536,9 KB, 365,8 KB e 333,7 KB, em menos de 1 s; um manual da Adobe de 1,58 MB deu 1,49 MB, 1,40 MB e 1,27 MB. O submenu abre com o mouse em cima, com o toque e com a seta para a direita, e no telefone abre embaixo do item.

- **O PDF em Imagens (D-0132):** arrastar um PDF de Documentos para Imagens o move para lá, no lugar onde a pessoa solta, e arrastar de volta o devolve. O cartão mostra o ícone do PDF e «PDF · 3 páginas», o título do bloco fica «Imagens e PDF», e a contagem fica «3 imgs · 1 PDF · 1 doc · 1,9 MB». Clicar abre o PDF no leitor do navegador. O menu do cartão tem Abrir, Duplicar, Download e Remover, e as setas do visualizador de imagem pulam o PDF. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812, com o mouse: arrastar nos dois sentidos, duplicar, abrir, remover e restaurar, e reabrir a sessão depois de recarregar. O arrastar pelo toque longo, num telefone de verdade, não foi testado.
- **O .pdf leva tudo o que está em Imagens (D1):** as páginas de um PDF que está em Imagens entram no .pdf no lugar do cartão, na ordem da grade, com o texto e as fontes delas. As fotos continuam a seguir o «Layout PDF»; as páginas do PDF guardam o tamanho delas. No .zip, «Imagens em PDF» faz um PDF só com as fotos e as páginas, e «Imagens separadas» põe o PDF à parte, com o nome dele. Um PDF protegido por senha em Imagens para o .pdf com um aviso. Sem PDF em Imagens, o .pdf sai igual ao de antes.
- **Colar por cima da imagem (D-0133):** com o editor de imagem aberto, o Ctrl+V cola a imagem copiada por cima da foto, como uma anotação. Ela entra no meio, marcada, e se move, muda de tamanho pelos cantos sem perder a proporção, sai com o Delete e volta com o Desfazer. O Girar 90° a gira junto com a foto. Ao confirmar, ela fica gravada na foto, e ao reabrir o editor continua um objeto que se move. Fora do editor, o Ctrl+V continua a capturar uma imagem nova. Testado no Chrome em 1536 × 777: colar, mover, redimensionar (a proporção ficou 4:3), apagar, desfazer, confirmar, reabrir e girar.
- **Camadas (D-0134):** o Selecionar ganhou o ponto e uma bandeja com «Trazer para frente» (Ctrl+]) e «Enviar para trás» (Ctrl+[). Ctrl+Shift+] e Ctrl+Shift+[ levam ao topo e ao fundo. Vale para qualquer anotação, e cada mudança tem Desfazer. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812: a barra do editor continua numa linha no telefone, e a bandeja fica dentro da tela. No telefone, os botões das ferramentas passaram de 32 para 31 px.
- **Recortar: Cantos livres e Endireitar (D-0138):** o Recortar ganhou o ponto e uma bandeja com Retângulo (o de hoje), Cantos livres e Endireitar. Em Cantos livres, a pessoa arrasta as quatro bolinhas até as pontas do papel, e o Confirmar desfaz a perspectiva: um papel fotografado de lado vira um retângulo reto. Em Endireitar, a alça redonda de cima gira a foto sobre uma grade, o ângulo aparece enquanto arrasta, e o Confirmar gira e corta os cantos vazios. Os dois gravam na foto, com as anotações. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812: o papel de 1600 × 1100 virou 1042 × 695, e a foto torta de 6° ficou reta, com 1377 × 861. Numa foto de 12 MP, o Confirmar dos Cantos livres levou 0,4 s. O Recortar retângulo continua igual.
- **Os Cantos livres começam no papel (D-0139):** ao escolher Cantos livres, o app procura o papel na foto, e as quatro bolinhas já começam nas pontas dele. A pessoa ainda pode arrastá-las. Sem um papel mais claro que o fundo, elas começam nas pontas da foto, como antes. Medido antes de entrar: 2,3 KB a mais no arquivo e 12 ms numa foto de 12 MP com a CPU 4× mais lenta. No app, no Chrome, o papel foi achado numa foto de mesa de madeira e num papel branco sobre mesa branca (10 tons de diferença), nos temas claro e escuro e em 375 × 812. Não foi testado com fotos de verdade.

### Modificado

- **A caixa de marcar só aparece depois de «Marcar» (D-0135):** antes, ela aparecia com o mouse em cima de cada item, e sempre no telefone, e atrapalhava. Agora fica escondida até a pessoa escolher «Marcar» no menu do clique direito; aí aparece em todos os itens, para marcar os outros. O Esc, um clique fora ou desmarcar o último a escondem de novo, e o Esc passou a funcionar também com o foco numa caixa. Testado no Chrome em 1536 × 777, nos temas claro e escuro, e em 375 × 812. Num telefone de verdade, não foi testado se o toque longo abre o menu do clique direito.
- **O menu dos marcados é o mesmo em qualquer item (D-0136):** com uma imagem e um PDF marcados, o clique direito na imagem mostrava «Download .pdf», e no documento não. Agora os dois mostram o mesmo: «Juntar em um PDF» quando todos são PDFs, «Download .pdf» só quando nenhum está em Documentos, «Download .zip» e «Remover».
- **O ✕ apaga a anotação do editor (D-0137):** a anotação selecionada tinha a lixeira no canto, como se fosse para os «Removidos». Agora tem o ✕ «Apagar», no mesmo quadrado escuro, vermelho ao apontar. A anotação apagada volta com o Desfazer.

### Corrigido

- **O título do visualizador mostra o tamanho da foto depois de confirmar:** antes, a linha do tamanho ficava com o valor de quando a foto foi aberta, até fechar e abrir de novo.
- **O número de páginas do PDF vem da árvore de páginas:** um leitor de PDF em JavaScript, sem o pdf.js, lê a tabela de objetos do arquivo, também a comprimida, e conta as páginas. Antes, o número vinha do primeiro `/Count` visível no texto do arquivo. Esse jeito dava 0 quando a árvore de páginas estava comprimida, 15 num PDF de 5 páginas com o `/Count` escrito como referência («15 0 R»), e o número antigo depois de uma atualização incremental. Testado no Chrome com oito PDFs: os do Chrome, do ReportLab, do Microsoft Print to PDF e da Adobe PDF Library, um com objetos comprimidos, um com atualização incremental e um com o `startxref` errado. Todos deram o número certo.

## [29.0.0] - 2026-11-08

Major: o banco do navegador passa à versão 3 (D-0127), e uma cópia anterior à 29 não abre mais as sessões no mesmo navegador. Inclui a lixeira, «Eliminar sessão», a informação no título, a vírgula nos tamanhos, o Texto «Com fundo», o − e o + depois das ferramentas, um visualizador para tudo, o editor de texto, a lista dos arquivos compactados, marcar item a item, o tipo em cor e o menu do clique direito.

Teste do Export User (`AGENTS.md` §11, Parte B): os arquivos exportados por quem mantém o projeto às 18h03, já na 29.0.0, abertos por `file://` no Edge 157 com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor, o título e o rodapé aplicados, a imagem colada (um evento de colar com a imagem, como o do Ctrl+V) entra na grade, a sessão volta no Histórico depois de recarregar, o banco abre na versão 3, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 29.0.0, e ela exporta uma nova cópia User.

### Modificado

- **A lixeira no lugar do ✕ ao remover (D-0117):** o ✕ removia um item e também fechava e cancelava. Agora remover tem a lixeira dos «Removidos», que diz para onde o item vai: cinza nas linhas de documento, vermelha ao apontar; e, sobre uma foto, num quadrado escuro que fica vermelho ao apontar. A anotação selecionada no editor ganha a mesma lixeira. Os botões passaram a 24 px (F-0122), e o restaurar da miniatura usa a seta circular do botão «Restaurar» (F-0121).
- **F-0117: «Eliminar sessão» (D-0118):** o ✕ «Excluir» do Histórico passa a «Eliminar sessão», cinza e vermelho ao apontar, com 24 px (32 px no telefone). Continua o ✕, e não a lixeira, porque a sessão não vai para os «Removidos»; e continua a eliminar na hora, sem janela (D7).
- **A informação na linha do título (D-0119):** no visualizador, o título passa a ser o nome com a extensão, «imagem-1.png», e logo depois vem «1600×900 · 6,3 KB», menor e cinza. A linha que ficava entre a imagem e a barra saiu, e assim nada fica entre as bandejas do editor e a barra. No modal de texto, o tamanho vai para o título, e a linha embaixo dos botões, que repetia o nome, saiu. A legenda da miniatura mostra a extensão; ao editar, só o nome muda.
- **Tamanhos com vírgula (D-0120):** «6.3 KB» passa a «6,3 KB», com um espaço que não quebra entre o número e a unidade. Vale na barra de estado, nas linhas de documento, no visualizador e no modal de texto.
- **Texto «Com fundo» (D-0121):** a bandeja do Texto ganha «Com fundo», depois do Negrito e do Itálico. O texto fica sobre um retângulo na cor escolhida, com a letra escura ou branca, a que der mais contraste.
- **O − e o + depois das ferramentas (D-0122):** no computador, a espessura fica logo depois do Selecionar, antes do 90° e do Recortar. No telefone, a linha das ferramentas não tem lugar, e ela fica depois das cores, como antes (medido em 375 px).
- **Um visualizador para tudo (D-0123):** os documentos de texto abrem na moldura escura do visualizador de imagem, com os mesmos botões. O Markdown aparece formatado, o CSV numa tabela, e uma página HTML roda isolada, sem acesso aos dados do app nem à internet (testado no Chrome 156: o armazenamento dá `SecurityError`, e uma imagem externa é bloqueada).
- **F-0116: «Copiado» (D-0124):** o «Copiar texto» mostra «Copiado» com o círculo e o ✓, em verde, ou «Erro» com o círculo e o ✕, em vermelho, como o .pdf e o .zip, e volta em 1,5 s.
- **A faixa de tamanho do `validate.sh` vai até 520 KB:** a versão 29 cresce com os documentos; o arquivo passou de 400 KB nesta entrega (401 799 bytes). O check 25 continua a avisar de um salto inesperado.
- **Editar um documento de texto (D-0125):** «Editar» mostra o texto puro, também do Markdown, do CSV e do HTML, e o rodapé troca para Cancelar e Confirmar, como no editor de imagem. Com mudanças por salvar, o Esc, o ✕ e o clique fora fazem os dois pulsarem.
- **A lista de um arquivo compactado (D-0126):** um .zip, .tar, .tar.gz ou .rar abre no visualizador com os nomes, os tamanhos e as datas, sem extrair nada. O .7z mostra «Lista não disponível». Testado no Chrome 156 com .zip, .tar e .tar.gz gerados pelo Python, e com um .rar 5 montado à mão; um .rar de verdade, feito pelo WinRAR, não foi testado. A lista aparece em árvore, como na tela aprovada: as pastas com o ícone amarelo e a contagem de arquivos, os arquivos recuados embaixo delas, o tamanho e a data à direita, e linhas finas entre os itens.
- **O banco na versão 3 (D-0127):** a 29 abre a base de dados do navegador na versão 3, sem mudar nada do que estava guardado. **Impacto:** uma cópia anterior à 29, aberta depois no mesmo navegador, não abre mais as sessões: mostra «Armazenamento indisponível», e as capturas ficam só na aba. Medido no Chrome 156 com a cópia exportada da 28.7.3: ela não lê nem apaga nada, e a 29 reaberta mostra a sessão e a imagem como estavam. Com uma aba antiga aberta, a 29 pede para fechá-la e termina a atualização em seguida. Os scripts de recuperação do AGENTS §14 passam a abrir a base sem número de versão.
- **Marcar item a item (D-0128):** cada imagem e cada documento tem uma caixa de marcar, que aparece com o mouse em cima; o item marcado fica com a borda laranja. Esc, ou um clique ou toque fora dos itens, desmarca tudo. O arrastar continua só a mudar a ordem. Nas linhas de documento, o tipo aparece numa etiqueta colorida, e um PDF mostra quantas páginas tem.
- **O menu do clique direito (D-0129):** abrir, editar, copiar a imagem, duplicar, renomear, baixar e remover, com os atalhos Enter, Ctrl+C, F2 e Del. Com vários marcados: Download .pdf, Download .zip e Remover, com o nome «4-IMAGENS-…». Na área vazia: Adicionar imagem, ou Adicionar documento e Nova nota de texto.

## [28.7.3] - 2026-11-08

Patch: o «Erro» do .pdf e do .zip fica aceso, o ícone do iPhone sem borda branca, o Download do visualizador com a extensão certa, a imagem reconhecida pelo conteúdo, e as correções da auditoria de 2026-11-08.

Teste do Export User (`AGENTS.md` §11, Parte B): os arquivos exportados por quem mantém o projeto às 09h46, já na 28.7.3, abertos por `file://` no Edge 157 com um perfil limpo, pelo Playwright. A cópia User: sem erros no console, sem os botões de administrador nem o Visual Builder, a cor, o título e o rodapé aplicados, a imagem colada com Ctrl+V entra na grade, a sessão volta no Histórico depois de recarregar, e uma segunda aba funciona. A cópia Admin: só o par de CORS esperado por `file://`, o Visual Builder mostra 28.7.3, e ela exporta uma nova cópia User.

Auditoria de 2026-11-08 (Prompt 3): achados F-0110 a F-0127. Ficaram fora o motor de anotação linha a linha, o Visual Builder, o telefone de verdade e o leitor de tela. O F-0120 foi para os pendentes do AGENTS, e o F-0113 virou a D-0116.

### Modificado

- **O «Erro» do .pdf e do .zip fica aceso (D-0114):** antes, o botão ficava vermelho com «Erro» e voltava sozinho em 2,5 s. Quem olhava para outro lado não via a falha. Agora o vermelho fica aceso, como o verde «Concluído», até o próximo clique, tecla, colar ou soltar na página. O «Erro» ganha um círculo com ✕, como o círculo com ✓ do «Concluído». A mensagem completa continua no console.
- **Ícone e nome na Tela de Início do iPhone (D-0115):** o ícone aparecia com uma borda branca, porque tinha cantos transparentes que o iPhone preenche de branco. Agora é um quadrado preto, e o iPhone arredonda os cantos. Ao adicionar, o nome sugerido era «Capture»; agora é «Capture Engine». Quem já adicionou o ícone precisa removê-lo e adicionar de novo para ver a mudança.
- **A página não amplia com dois dedos, de propósito (D-0116):** a auditoria de 2026-11-08 apontou o bloqueio da ampliação (F-0113). O dono o manteve: a pinça amplia só a foto do visualizador, e não a interface. O motivo e o custo estão no AGENTS §13, e o README §13 o explica a quem usa. Nada muda no app.

### Corrigido

- **F-0110: o «Download» do visualizador grava a extensão certa.** Antes, um GIF ou um WebP baixado pelo visualizador saía com `.png`, embora o conteúdo continuasse GIF ou WebP; o .zip já usava a extensão certa. Agora os dois usam a mesma tabela de tipos. Testado no Chrome 156 com PNG, JPEG, GIF e WebP: o visualizador e o .zip dão os mesmos quatro nomes.
- **Imagem reconhecida pelo conteúdo:** uma foto com uma extensão que o navegador não conhece, como `.huge`, ia para Documentos com «pré-visualização não disponível». Agora, quando o navegador não diz o tipo, o app lê os primeiros bytes e reconhece PNG, JPEG, GIF, WebP, BMP e AVIF. A imagem entra em Imagens, e o Download e o .zip gravam a extensão certa. Testado no Chrome 156 com quatro imagens sem extensão conhecida e um arquivo de texto, que continua em Documentos.
- **F-0111: o contador de Imagens e de Documentos usa a cor de texto calculada.** O número ficava sempre branco sobre a cor principal; com o laranja padrão, o contraste era de cerca de 3,2:1, em letra de 11 px. Agora segue a mesma cor de texto dos botões .pdf e .zip: escura no laranja (cerca de 5,5:1) e branca numa cor escura, como o azul `#2563eb` (medido no Chrome 156). O contador dos «Removidos» continua branco sobre o vermelho. Junto, saiu uma segunda regra `@keyframes pulse` que nunca valia (F-0118); a captura da barra lateral antes e depois deu zero pixels diferentes.
- **F-0112: os ✕ do visualizador, do modal de texto e do Histórico no telefone têm nome.** Um leitor de tela dizia só «botão». Agora os três dizem «Fechar», como os do Visual Builder e da exportação (conferido no Chrome 156 pela árvore de acessibilidade). Junto, duas mensagens do console passaram para o inglês, como os comentários do código; uma delas é a de «falha ao persistir a ordem», que agora diz «Reorder: saving the order failed» (F-0125).
- **F-0114: o README descreve a barra do editor no telefone como ela é.** O texto dizia que as ferramentas ocupavam duas linhas até cerca de 420 px; desde a D-0109 elas ficam numa linha até 480 px. Medido no Chrome 156: uma linha em 480, 393 e 360 px, com botões de 36, 36 e 34 px.
- **F-0115: os desenhos do `design-tokens.md` mostram a tela de hoje.** A barra do topo ganhou «Atualizar» e «Histórico»; a barra lateral tem as quatro seções; o título do visualizador e do modal de texto é só o nome; a linha «1920×1080 · 245.0 KB» fica entre a imagem e os botões; o modal de texto mostra a linha do nome e do tamanho. Junto, as linhas de `--shadow-dragging` e de `--color-viewer-control-border` citam a bandeja do editor (F-0119), e as de `--radius-md` e `--radius-lg` dizem onde cada raio está (F-0123).
- **F-0126: o AGENTS §3 diz o que acontece com um nome sem número.** A regra só mostrava o incremento a partir de «imagem-1». Agora diz que «nota.txt» repetido vira «nota-1.txt» e depois «nota-2.txt», como o código já fazia. Junto, a descrição do botão verde do editor, no AGENTS §7, usa o nome da interface, «Confirmar» (F-0124).
- **F-0127: a tabela das superfícies.** O `design-tokens.md` §3 ganhou «Superfícies»: o fundo, a borda, o raio e a sombra de cada painel, janela, bandeja, aviso e balão do app, nas duas famílias, a clara e a escura do visualizador. Um elemento novo usa uma delas; uma superfície nova pede a decisão do dono. Sem a tabela, um plano chegou a pedir um menu «igual aos painéis e às bandejas», que divergem nos quatro valores. Os valores foram medidos no Chrome 156 na auditoria de 2026-11-08.

## [28.7.2] - 2026-11-07

Patch: no telefone, a ferramenta volta à última sessão, e o ✕ do visualizador fica sempre à vista, com o aviso quando há desenho por salvar.

Teste do Export User (`AGENTS.md` §11, Parte B): o arquivo exportado por quem mantém o projeto, já na 28.7.2, aberto por `file://` no Edge. Sem erros no console, sem os botões de administrador, a imagem entra na grade, a sessão volta no Histórico depois de recarregar, e uma segunda aba funciona.

### Modificado

- **O ✕ do visualizador sempre à vista (D-0112):** antes, o ✕ sumia enquanto havia desenho por salvar. Agora fica à vista em qualquer tela, também no telefone. Com desenho por salvar, o clique ou o toque nele faz o Cancelar e o Salvar pulsarem, sem fechar a foto, como o Esc e o clique fora dela.

### Corrigido

- **F-0109: no telefone, a ferramenta volta à última sessão (D-0113).** O iPhone fecha o Safari ou recarrega uma aba deixada em segundo plano, e a ferramenta abria uma sessão nova, vazia; a anterior ficava no Histórico. Agora, numa tela de toque, abrir o site volta à última sessão, a qualquer hora, como os apps de um telefone, e o botão «Atualizar» começa outra. No computador, cada abertura continua a começar uma sessão nova. Conferido pelo dono no iPhone, em 2026-11-07: a sessão volta depois de fechar o Safari, e o ✕ fica à vista no editor.

## [28.7.1] - 2026-11-07

Patch: o visualizador e o editor no toque do iPhone, as ferramentas do editor numa linha no telefone, os cartões do README com o fundo da página e o resultado do teste do Safari no iPhone.

Teste do Export User (`AGENTS.md` §11, Parte B): o arquivo exportado por quem mantém o projeto, já na 28.7.1, aberto por `file://` no Edge. Sem erros no console, sem os botões de administrador, a imagem entra na grade, a sessão volta no Histórico depois de recarregar, e uma segunda aba funciona.

### Modificado

- **Cartões do topo do README:** sem borda, com o fundo na cor da página do GitHub (branco no claro, `#0d1117` no escuro), e o conteúdo no meio do cartão. Os dois ficam num parágrafo só, separados por `<br>`, e o espaço acima, entre e abaixo deles passa a ser o mesmo, cerca de 52 px. Gerados com o `cartoes.py` do método 6.0.0. **Motivo:** o cartão escolhe o tema pelo sistema, e não pelo GitHub. Com o GitHub claro e o sistema escuro, o cartão sem fundo ficava ilegível.
- **Editor no telefone (D-0109):** as 7 ferramentas, o 90° e o Recortar ficam numa linha só, e a foto ganha a altura de uma linha. Em telas de até 480 px, as margens dos lados e os vãos diminuem; abaixo de 393 px, os botões encolhem até 30 px. Medido no WebKit em 393, 375 e 360 px; no Edge, no Firefox e no WebKit do computador, o editor não muda.
- **Safari no iPhone** em «Requisitos»: testado à mão no iOS 26.5, num iPhone 14 Pro, no site publicado da 28.7.0. A captura, o PDF, o ZIP, a gravação e as cópias do Export Admin e do Export User funcionam. A cópia do Export Admin saiu igual ao arquivo publicado, byte a byte. O visualizador e o editor falhavam no toque (F-0107 e F-0108, corrigidos nesta versão). A matriz de compatibilidade, o Disaster Recovery e as limitações dizem o resultado. Fecha a **F-0073**. O Safari do Mac continua sem teste.

### Corrigido

- **F-0107: a pinça no visualizador do iPhone.** Dois dedos ampliam e reduzem a imagem, de 20 % a 1000 %, a partir do ponto entre eles, e a página fica parada. Antes, o Safari do iPhone, que ignora o `user-scalable=no`, ampliava a página inteira, e o ✕ saía da tela. No editor, os dois dedos só impedem a página de ampliar.
- **F-0108: o ✕ e o «Editar» fora da tela do iPhone.** O visualizador, o modal de texto e o Visual Builder passam a medir a altura em `dvh`, a área visível. No Safari do iPhone, o `vh` conta a tela sem as barras do navegador: o visualizador ficava 140 px mais alto que a área visível, com o ✕ acima dela e o «Editar» abaixo. Medido no WebKit com a tela do iPhone 14 Pro; no Edge, no Firefox e no WebKit do computador, os tamanhos não mudam.
- Os dois conferidos pelo dono no iPhone 14 Pro, no site publicado, em 2026-11-07: a pinça amplia só a foto, o ✕ e o «Editar» ficam à vista, e o desenho com o dedo funciona. Com eles, a coluna «Captura e Export» do Safari passa a ✅.

### Pendentes

- **F-0109,** a sessão nova quando o iPhone recarrega a aba: em «Pendentes», no `AGENTS.md`.

## [28.7.0] - 2026-11-06

Minor: as opções de cada ferramenta numa bandeja, o marca-texto, as formas preenchidas, o Shift e o Ctrl nas ferramentas, «Quem» e «O que» com o modo «Maiúsculas», e os cartões no topo do README. Entram também as correções de uma auditoria completa da versão. Quem já distribui a ferramenta não precisa refazer nada: o token novo começa no comportamento de antes. Com os rótulos vazios, os campos passam a mostrar «Quem» e «O que»; para manter «User» e «Equipamento», escreva-os no Visual Builder, aba «Histórico».

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.7.0.

### Adicionado

- **Marca-texto (D-0095).** Uma faixa larga, de pontas retas, na cor escolhida. «Translúcido», o padrão, deixa ler o que está por baixo; «Sólido» cobre, para esconder uma informação.
- **Opções das ferramentas (D-0102).** As ferramentas que desenham têm um ponto discreto acima do botão, que fica na cor principal com as opções abertas. Um clique na ferramenta já escolhida (no telefone, um toque), um duplo clique ou o botão apertado por 1 s abrem as opções numa bandeja logo acima. As opções ficam lado a lado, sempre na mesma ordem, cada uma com o seu nome. Fica aberta enquanto se escolhe e fecha com um clique fora, com o Esc, com um novo clique na ferramenta ou ao trocar de ferramenta. Pelo teclado, a seta para cima a abre. Substituem os modos da barra do texto e do marca-texto, com o botão ←: a barra não muda mais de forma. Toda bandeja termina com o − e o + soltos e o tamanho atual depois deles; o desenho livre e a seta têm só o tamanho.
- **Retângulo e círculo preenchidos (D-0102).** «Contorno», o padrão, ou «Preenchido», uma forma cheia na cor, que cobre o que está embaixo.
- **Shift nas ferramentas (D-0093).** Ao desenhar e ao redimensionar, o Retângulo desenha um quadrado, o Círculo um círculo perfeito, e a Seta e o Desenho livre andam em passos de 45°.
- **Modo «Maiúsculas» da identificação (D-0096).** Token `TOKEN_ID_UPPERCASE`, com o interruptor no Visual Builder. Ligado, o valor dos campos vira maiúsculas ao digitar; desligado, fica como foi digitado. O placeholder mostra o rótulo como foi escrito.
- **Botão direito e do meio do mouse (D-0100, D-0103).** Sobre uma anotação, em qualquer ferramenta menos o Recortar, os dois a selecionam, com as alças e o ✕, e já a arrastam; a barra passa ao Selecionar. Um clique fora, ou apagar a anotação, volta à ferramenta de antes. Num lugar sem anotação, o botão do meio continua a mover a imagem ampliada.
- **Espessura e cor por ferramenta (D-0104).** Cada ferramenta guarda a sua espessura; o desenho livre, o retângulo, o círculo e a seta começam com 4 px. O marca-texto começa no amarelo e guarda a sua cor.
- **Texto de 12 a 400 (D-0105).** O − e o + do texto vão de 12 a 400 em 20 passos, antes de 14 a 48; o arrasto das alças, de 8 a 400. O tamanho de um texto arrastado aparece na bandeja do Texto e vale para o próximo.
- **Ctrl (Cmd no Mac) como o Selecionar (D-0101).** Enquanto está apertado, qualquer ferramenta seleciona, move e redimensiona, e o botão Selecionar fica aceso no lugar dela; ao soltar, a ferramenta de antes volta. O cursor de cada alça aponta para o lado que ela puxa.
- **Cartões «Download» e «Abrir o site»** no topo do README, gerados pelo `cartoes.py` do repositório do método.

### Modificado

- **O ícone da ferramenta mostra a escolha (D-0108).** O retângulo e o círculo mostram a forma cheia com «Preenchido», e o marca-texto, a ponta cheia com «Sólido». O T do Texto fica mais grosso com «Negrito» e inclinado com «Itálico», também o de um texto selecionado; aceso, fica escuro como as outras ferramentas, e não mais branco. O desenho livre e a seta mostram a espessura. «Translúcido» tem o ícone de xadrez.
- **«Quem» e «O que» na identificação (D-0107).** Os dois campos da barra lateral passam a mostrar «Quem» e «O que», no lugar de «User» e «Equipamento». Motivo: dizem o que escrever em cada campo. O Visual Builder continua a trocar os dois rótulos, e um arquivo exportado com rótulos próprios não muda. A opção «User» do botão de exportar continua com o mesmo nome.
- **A seta tem uma alça em cada ponta (F-0067, F-0079).** Cada alça move só a sua ponta, e a seta nunca troca de direção. O ✕ fica ao lado do meio da seta, longe das alças.
- **«Diminuir» e «Aumentar» (D-0094)** no lugar de «Espessura menor» e «Espessura maior», em todas as ferramentas.
- **Botões do visualizador (D-0098).** «Download» e «Restaurar» seguem a regra das ferramentas do editor, e «Editar», «Download» e «Restaurar» medem 120 × 36 px.
- **GIF do editor (D-0099).** Uma cena neutra, sem datas. Começa no visualizador: clica em «Editar», escolhe a Seta e a desenha de dentro da janela até a DLL, e termina com as ferramentas abertas.
- **Visual Builder:** fecha só pelo ✕, também com o teclado; o Esc não o fecha (D-0097).
- **Menos movimento:** quando o sistema pede menos movimento, os botões do editor mudam de estado sem transição.
- **`validate.sh`:** a faixa de tamanho do arquivo vai a 400 KB, antes 390 KB, e o z-index 1030 do botão de colar sai da lista esperada.
- **Código:** cerca de 10 KB a menos, sem mudar o comportamento. O −, o + e o tamanho das bandejas são montados ao abrir a aplicação; saem variáveis que só eram escritas e código repetido; «Contorno/Preenchido» e «Translúcido/Sólido» passam por uma tabela só (`ANN_OPT2`); e os comentários ficam mais curtos.

### Removido

- **O botão flutuante de colar, no telefone (F-0068, F-0075).** O sistema recusava a área de transferência ou pedia um segundo toque, e o botão cobria o «.zip». O telefone usa «Adicionar imagem» e «Adicionar documento».
- **Código sem uso (F-0081):** 10 regras de CSS, 13 tokens, 2 funções e o campo `exported` das sessões. As telas principais deram 0 pixels diferentes antes e depois.

### Corrigido

- **Uma captura que o navegador não grava fica na aba (F-0063, F-0098).** Antes, sumia sem aviso. Agora aparece, com a faixa «Capturas só nesta aba» e «Só nesta aba» na barra de estado; com a quota cheia, a faixa é a de armazenamento cheio. Vale também quando o armazenamento está indisponível desde a abertura e quando a sessão não grava (F-0098).
- **O Tab não desloca mais as barras recolhidas (F-0064)** e passa só pelas setas que as abrem.
- **O Tab fica no modal aberto (F-0065),** e o foco volta à origem ao fechar. O Esc fecha a exportação da ferramenta (F-0078).
- **O teclado alcança o fluxo principal (F-0066):** miniaturas, documentos, sessões, abas, cartões de exportação e cada chip. O ✕ e o restaurar aparecem também com o foco.
- **Os exports dizem o perfil no nome (F-0069):** `CAPTURE-ENGINE-ADMIN-…` e `CAPTURE-ENGINE-USER-…`.
- **A regra do «Download» que nunca valia (F-0080).**
- **No editor, as setas ← → não trocam mais de imagem (F-0083).** Dentro da bandeja de opções, elas fechavam o editor e iam para a imagem seguinte.
- **O Esc no meio de um arrasto (F-0084)** deixava o gesto preso, e o Ctrl+Z da imagem seguinte podia trazer uma anotação da anterior.
- **A barra do editor cabe numa tela de 360 px (F-0085).** As ferramentas quebram em duas linhas, e uma bandeja que passaria da borda entra na tela.
- **Mudar a cor de um marca-texto selecionado (F-0086)** não troca mais a cor das outras ferramentas.
- **O clique na imagem que fecha uma bandeja (F-0087)** já começa o desenho, sem um segundo clique. Um clique sem arrasto com o Retângulo ou o Círculo não deixa mais um ponto; com a Seta, desenha uma seta inteira, com a ponta no lugar do clique, e não só a ponta.
- **O Esc com anotações por salvar (F-0088)** mostra o aviso, como um clique fora, em vez de descartar as anotações. Substitui a D8.
- **Uma seta curta se move pelo meio (F-0089).** As alças das pontas ocupam no máximo um terço da seta cada uma.
- **As ferramentas dizem o estado ao leitor de tela (F-0090).** Todas têm `aria-pressed`; as que têm opções, `aria-controls` e `aria-expanded`, no lugar do `aria-haspopup`, que anunciava um menu.
- **Trocar de ferramenta tira a seleção (F-0091).** Antes, o − e o + e as cores da ferramenta nova mudavam a anotação selecionada. Uma ferramenta do mesmo tipo (retângulo, círculo ou marca-texto) mantém a seleção, e as opções dela mudam a anotação; o Texto sempre a tira.
- **Um clique com um tremor de até 6 px conta como clique (F-0092),** também no toque: não deixa um retângulo minúsculo nem uma seta que é só a ponta.
- **A bandeja acompanha a tela (F-0093)** quando a janela muda de tamanho ou o telefone gira.
- **No WebKit, o clique numa opção com o foco do teclado na bandeja (F-0094)** aplica a opção, em vez de fechar a bandeja.
- **A seta curta fica dentro da imagem e se vê como seta (F-0095):** mede pelo menos 30 px na tela, também numa imagem muito grande.
- **O Enter na ferramenta, depois de um aperto de 1 s que terminou fora dela (F-0096),** abre a bandeja na primeira vez.
- **O − ou o + no fim da escala (F-0097)** não cria um passo de desfazer vazio nem marca alteração por salvar.
- **O leitor de tela anuncia o chip certo (F-0099)** num Admin exportado com tamanho máximo ou limpeza fora do padrão.
- **O Ctrl não fica preso (F-0100)** depois de fechar o editor com ele apertado.
- **A bandeja do Texto funciona durante a digitação (F-0101).** Ela fica aberta enquanto o campo está aberto, e o B, o I, o − e o + valem para o texto, sem tirar o foco do campo.
- **O Ctrl+B e o Ctrl+I ajustam a largura do campo de texto (F-0102),** e o fim do texto não some mais.
- **Sem armazenamento, o ✕ tira a captura da grade (F-0103),** e o PDF e o ZIP saem com as capturas que estão na tela.
- **Um clique no T com o campo de texto aberto (F-0104)** abre a bandeja sem gravar o texto, e o B, o I, o − e o + valem para ele.
- **Girar e desfazer numa imagem ainda não salva no editor (F-0105)** devolve a imagem na posição de antes. Antes, ela ficava girada no visualizador e deitada no editor.
- **A seta curta numa imagem estreita (F-0106)** vai para o lado com mais espaço e mede pelo menos 30 px na tela.
- **Documentação:** a captura que não grava no README (F-0071) e a resposta sobre servidores (F-0072). A seção «Acessibilidade» foi medida de novo no Edge 156, no Firefox 150 e no WebKit 26.4. Entram ainda a legenda dos IDs `A-` e `O-` (F-0070) e a lista do Histórico, que só monta ao abrir a barra (F-0076).

### Decisões e pendentes

- **F-0077,** o Esc no Visual Builder: aceito por escolha, na D-0097.
- **F-0082,** o botão direito fora do Selecionar: corrigido no meio da versão e depois substituído pela D-0103, em que a anotação fica selecionada.
- **F-0073,** o Safari no iPhone, e **F-0074,** as frases longas do `AGENTS.md`: em «Pendentes».
- **D-0106,** o − e o + do marca-texto para a opacidade: proposta e descartada no mesmo dia; o ID fica reservado.

### Auditoria

- A 28.6.5 e o trabalho desta versão passaram por uma auditoria completa, de bugs, de código e de documentação, no Edge, no Firefox e no WebKit. Os achados corrigidos estão em «Corrigido», com o ID F-.
- Não foram examinados: o Safari real, no iPhone e no Mac; o toque real; os leitores de tela; o purge de 48 horas; a edição em várias abas; a reordenação por arrastar; as sessões grandes; a quota cheia real.

## [28.6.5] - 2026-11-02

Patch: os achados da auditoria de regressão da 28.6.4. O arquivo para baixar só muda no número da versão.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.6.5.

### Corrigido

- **«Girar 90°» também no girar do texto (A-01).** O README §6.3 ainda dizia «A Rotação 90° da imagem gira também os textos». A troca de nomes da 28.6.4 não pegou esta frase, que usava outra palavra.
- **Nome atual do modo ZIP (A-02).** O `AGENTS.md` §7 citava «Imagens Separadas»; o botão chama-se «Imagens separadas».
- **A contagem de complexidade não lê mais as palavras dos comentários (A-03).** O check 10 do `validate.sh` contava `if`, `else`, `for` e as outras também no inglês dos comentários. Avisava `annDoUndo` e `annDoRedo`, que não tinham mudado. Agora conta cada palavra só na forma que ela tem no código, como `if (`. Medido em 207 funções com código igual na 28.6.3 e na 28.6.4: 6 mudavam de número só pelos comentários, e nenhuma muda agora. Os avisos da 28.6.4 caem de 11 para 9. Os comentários continuam sem ser removidos (D67, D72). A decisão é a D-0092.
- **Ícone na página de redirecionamento do GitHub Pages (O-02).** O `index.html` não declarava ícone, e o navegador pedia às vezes um `favicon.ico` que não existe, com um erro 404 no console. Ganha o mesmo ícone do aplicativo, embutido no arquivo.

### Cobertura da auditoria de regressão de 2026-11-02

- A 28.6.4 publicada contra a 28.6.3, nas duas versões com os mesmos arquivos e gestos: o roteiro de 102 passos e 11 cenários novos (teclado, colar, texto, recorte, volta ao original, alças, botão .pdf, ZIP, reordenação, tokens raros e o Quine em duas gerações). Nenhuma diferença além das feitas de propósito.
- 48 telas por versão, em 4 tamanhos e 2 temas. Com só os textos novos aplicados à 28.6.3, as 48 ficam iguais às da 28.6.4, pixel a pixel.
- Ficam como estão: o Export Admin de segunda geração guarda na tag `<html>` a cor do arquivo de origem até o script rodar (O-01), e as observações já registradas na 28.6.4.

## [28.6.4] - 2026-11-02

Patch: os pendentes da auditoria de 2026-11-01, as funções do script divididas e o GIF do editor no README.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.6.4.

### Corrigido

- **Aviso de armazenamento cheio também no erro síncrono (D70).** O navegador pode recusar a gravação já no pedido, antes do evento de erro. Nesse caso o aviso não aparecia; agora aparece. Testado no Edge: um erro de quota mostra o aviso, e um `DataCloneError` não mostra.

### Modificado

- **Textos da interface num estilo só (F-0053).** «Rodar 90°» passa a «Girar 90°». Os títulos e os botões têm uma só maiúscula: «Reduzir zoom», «Aumentar zoom», «Exportar versão», «Adicionar imagem», «Copiar texto», «Configurar distribuição». «Reset» passa a «Voltar a 100 %», e «Colar do Clipboard» a «Colar da área de transferência». O bloco «Documentos & Logs» passa a «Documentos». A imagem de visão geral do README é gerada de novo.
- **Ferramentas com os nomes da interface (F-0052, D70).** O README lista as 7 ferramentas do editor como a interface as chama. O check 19 do `validate.sh` lê os nomes dos botões no HTML, em vez de uma lista própria.
- **Estilos dos avisos de armazenamento por tokens (F-0060).** Os dois avisos usam as classes `.ce-banner` e `.ce-banner-close` e os tokens `--color-banner-critical` e `--color-banner-close`. Nada muda na tela: 0 pixels diferentes em 6 capturas.
- **Comentários do código em inglês (F-0029, F-0055).** Cerca de 170 comentários do HTML. Sem os comentários, o código é idêntico, e os 11 marcadores do Quine ficam intactos.
- **Funções do script divididas.** As 13 funções com complexidade acima de 15, medida com o lizard, foram divididas em funções menores. A maior tinha 45; agora nenhuma passa de 15. Um roteiro de 102 passos no Edge deu o mesmo resultado da 28.6.3 depois de cada divisão, com os PDFs iguais byte a byte.

### Adicionado

- **GIF do editor no README §6.3 (P-0001).** Uma seta desenhada até um botão de uma captura, e o Confirmar. É gravado com o verbo `arrastar`, novo no `gif.py` do repositório dos prompts. A D-0091 diz quando gravá-lo de novo.

## [28.6.3] - 2026-11-02

Patch: os botões «Remover» e «Restaurar» deixam de crescer ao passar o mouse.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.6.3.

### Modificado

- **«Remover» e «Restaurar» com tamanho fixo.** O ✕ das miniaturas e o ↶ dos «Removidos» cresciam 15 % ao passar o mouse, de 18 px para 20,7 px. Agora ficam sempre com 18 px; o cursor de mão e o tooltip continuam. Vale também para o ✕ que apaga uma anotação no editor, que usa o mesmo estilo. Medido no Edge, nos dois temas: 18 px antes e durante o hover, e os três botões funcionam.

## [28.6.2] - 2026-11-02

Patch: o zoom do navegador aumenta a interface a cada passo, também entre 100 % e 110 %.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.6.2.

### Corrigido

- **O zoom do navegador aumenta a interface a cada passo.** Numa tela de 1920 px, a interface tinha escala 1,125 a 100 % e 1,10 a 110 %: o aumento das telas grandes desligava quando o zoom tirava largura. Agora o aumento é uma rampa de 16 degraus de 40 px, de 1 até 1600 px a 1,25 a partir de 2240 px. A 100 %, nada muda nas telas de 1920 e 2560 px. Medido no Edge, de 80 % a 200 %, nas telas de 1536, 1920 e 2560 px: a escala cresce a cada passo. Calculado nos passos de zoom do Edge, de 25 % a 300 %, em telas de 1280 a 3840 px: nenhum passo diminui, contra 163 antes. O traço do editor e o tooltip ficam no lugar a 90 %, 100 %, 110 % e 125 %.

## [28.6.1] - 2026-11-01

Patch: as correções da auditoria de 2026-11-01, todas na documentação. O arquivo só muda no número da versão.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo já na 28.6.1.

### Corrigido

- **Teste do Export User sem erro tolerado no artefato User (F-0045).** O `AGENTS.md` mandava tolerar o par CORS e «Quine fallback» também no Export User. Medido no Edge: o Export User abre sem erro nenhum, porque não tem o bloco `ADMIN_JS`. Agora esse par reprova o teste, porque indica que o bloco não saiu.
- **`design-tokens.md` com o visual da 28.4.0 (F-0042).** As §3, §8 e §11 ainda descreviam botões com borda, chips com borda e títulos de 11 px. Medido no Edge: títulos de 12 px, botões sem borda e chip escolhido preenchido. A §10 ganha o corte de 800 px da zona vazia.
- **Exemplo da regex do Quine (F-0043).** O exemplo usava o padrão que corrompe a segunda exportação com apóstrofos (D40). Passa ao padrão do `exportFile`, testado com apóstrofo, barra invertida e os dois juntos.
- **Firefox (F-0044).** O `AGENTS.md` dizia que o Firefox não fora testado; o README registra o teste manual no Firefox 151.0.4. O `AGENTS.md` passa a apontar para a matriz do README.
- **Mapa de complexidade (F-0046).** A tabela do `AGENTS.md` §10 era da 28.0.0 e já não batia com o `validate.sh`. Sai a cópia; o mapa é a saída `[WARN]` do script.
- **Script de recuperação (F-0047).** O script do `AGENTS.md` §14 punha `.png` em todo arquivo, e um documento saía como `relatorio.pdf.png`. Agora cada arquivo sai com a sua extensão. Testado em Node com PNG, JPEG, GIF, WEBP e documentos.
- **Referências internas (F-0048).** Duas referências do `AGENTS.md` apontavam para seções erradas.
- **Imagem do modo administrador com a versão atual.** A 28.6.0 trocou o número da versão, que aparece no Visual Builder, sem gerar a imagem de novo; o `--verificar` acusou 396 pixels diferentes. A imagem é gerada de novo, e o passo entra em «Fechar uma versão».

### Modificado

- **Escrita da documentação (F-0049, F-0050, F-0051, F-0052, F-0054 a F-0059, F-0061, F-0062).** Frases com até 30 palavras, formas da tabela de palavras, anglicismos em português neutro, «Removidos» em vez de «lixeira» e «Motivo» como rótulo. Saem as versões antigas do README e os emoji dos avisos. As células longas viram notas abaixo das tabelas. Os títulos ficam só com a primeira maiúscula. O README ganha o botão «Atualizar» e o tamanho do arquivo medido.
- **Decisões D-0089 e D-0090.** A dica menor das zonas vazias até 800 px fica registrada como escolha, e as frases longas das entradas publicadas do changelog ficam.

### Cobertura da auditoria de 2026-11-01

- Lidos inteiros o README, o `AGENTS.md` e o `design-tokens.md`; o changelog nas versões 28.x e o resto por busca.
- Testados no Edge, por `file://`: captura, PDF, ZIP, anotação, modo administrador, os dois exports e as telas de 1536 × 777 e 1280 × 633.
- **F-0041 rebaixado.** A auditoria apontou o modo compacto a 1280 × 633 como desnecessário, medindo só o excesso da barra inteira. Medido de novo dentro de cada seção, com o modo ZIP aberto: o tamanho normal aperta as seções em 4 a 5 px a 620–640 px de altura. O compacto é necessário ali. Sobra uma faixa de 680 a 700 px em que ele liga sem precisar, que fica como está.
- Em «Pendentes»: F-0052 (linha das ferramentas do README), F-0053 (textos da interface), F-0055 (comentários do código) e F-0060 (estilos dos avisos no JavaScript).
- Não cobertos: o tema escuro nas telas de notebook, o mobile por toque, o Firefox e o Safari.

## [28.6.0] - 2026-11-01

Minor: com anotações por salvar, o resto da barra do editor apaga por 5 s, e só o Cancelar e o Confirmar respondem.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, com o arquivo do commit `a087b6b`. Este commit só troca o número da versão.

### Modificado

- **Aviso de anotações por salvar mais claro.** Ao fechar o editor, trocar de imagem ou clicar fora sem salvar, o Cancelar e o Confirmar ainda crescem duas vezes, como antes. Agora, durante 5 s, os outros botões da barra ficam com 30 % de opacidade e não respondem. Motivo: com pressa, a animação sozinha passava despercebida. Um clique na imagem, no Cancelar ou no Confirmar desfaz o estado antes.

## [28.5.3] - 2026-11-01

Patch: a zona vazia chama menos atenção nos notebooks com o Windows a 125 % e a 150 %.

Teste do Export User (`AGENTS.md` §11, Parte B): feito por quem mantém o projeto, por `file://`, sem erros no console. O nome antigo era «prova de vida» (D-0088).

### Modificado

- **Zona vazia mais discreta em telas de notebook.** Até 800 px de altura, que é o caso do Windows a 125 % e a 150 % numa tela de 1920 × 1080, o ícone passa de 48 px a 40 px e o texto de 14 px a 13 px. A 100 %, nada muda. Medido no Edge 156 nas três telas.

## [28.5.2] - 2026-11-01

Patch: a barra lateral deixa de ficar apertada nos notebooks com o Windows a 125 % e a 150 %.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Corrigido

- **Barra lateral apertada com o Windows a 125 % e a 150 %.** Numa tela de 1920 × 1080, o Windows a 125 % deixa ao navegador cerca de 1536 × 777 px, e a 150 % cerca de 1280 × 633. Abaixo de 800 px de altura, a barra entrava num modo compacto, com 8 px entre as seções, 4 px dentro delas e textos de 11 px, mesmo quando cabia no tamanho normal. Agora o modo compacto só liga até 700 px de altura, e fica menos apertado: cerca de 14 px entre as seções, 6 px dentro delas e textos de 12 px. Medido no Edge 156, de 600 a 937 px de altura: a barra cabe sem rolar, e a página também.

## [28.5.1] - 2026-11-01

Patch: os botões desativados mostram a seta normal, em vez do cursor de bloqueio.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Modificado

- **Seta normal nos botões desativados.** Com a sessão vazia, o «.pdf» e o «.zip» mostravam o cursor de bloqueio, um círculo vermelho que parecia um erro. Agora mostram a seta normal, como no Fluent UI e no Material Design; o cinza já diz que o botão não está disponível. Vale para todos os botões desativados. Medido no Edge 156: seta com o botão desativado, mão com o botão ativo.

## [28.5.0] - 2026-11-01

Minor: um tooltip só em toda a aplicação, ícones no Layout PDF, botões «.pdf» e «.zip» com ícones novos e a zona vazia um pouco acima do meio. Corrige o «Auto» que piscava ao carregar e o tooltip do botão do tema.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Modificado

- **Botões «.pdf» e «.zip».** Os botões de exportar passam a «.pdf» e «.zip». A folha do PDF perde o «+», e o .zip troca a seta para cima, que dava a entender «enviar», por uma folha com zíper, como os arquivos ZIP no Windows.
- **O chevron dos botões fica (D-0087).** A pendente P-0002 fecha. O visto foi testado no lugar do chevron e recusado: diz «feito» antes de exportar e tira força ao aviso de «Concluído».
- **Zona vazia um pouco acima do meio.** O ícone e o «Ctrl+V ou arrastar» sobem do centro (50 %) para 45 % da altura, onde o olho sente o centro.
- **Ícones no Layout PDF.** «Horizontal» e «Vertical» passam a ícones de página, deitada e em pé, com o nome no tooltip. O «Auto» continua escrito. A barra fica menos carregada.
- **Um tooltip só em toda a aplicação.** O tooltip do editor passa a valer para todos os botões: aparece acima do elemento e fica enquanto o mouse ou o foco do teclado estiverem nele. O primeiro espera 500 ms com o mouse parado (o Windows usa 400 ms, e o tooltip do navegador cerca de um segundo), para cruzar a barra não acender um balão em cada botão. O texto do balão tem peso normal. O chevron da barra «Removidos» ganha o tooltip «Mostrar removidos» ou «Ocultar removidos». O `title` passa a `data-tip` assim que o mouse chega, e os botões «.pdf» e «.zip» deixam de ter `title`: o tooltip do navegador («Exportar: …») já não aparece durante a espera. Com um tooltip visível há menos de 500 ms, o seguinte aparece na hora; pelo teclado, também. Antes, os botões fora do editor usavam o tooltip do navegador, que espera cerca de um segundo e muda de sistema para sistema. O tooltip só aparece onde não há um nome visível: ícones e símbolos como ✕, B, I e 90°. Onde há uma palavra («Auto», «PDF», «Layout PDF») ou numa miniatura inteira, não aparece, e o texto fica só para o leitor de tela. O balão é escuro no tema claro, claro no tema escuro e branco por cima do visualizador.

### Corrigido

- **O «Auto» piscava de branco para escuro ao carregar.** A cor do texto sobre o laranja só era calculada depois de abrir o banco de dados, e até lá valia o branco. Agora as cores são aplicadas antes da primeira pintura. Medido no Edge 156: na primeira pintura, o texto já está escuro.
- **O botão do tema dizia sempre «Modo noturno».** No tema escuro, passa a dizer «Modo claro».

## [28.4.0] - 2026-11-01

Minor: a barra lateral e as zonas vazias ganham um visual novo, os textos pequenos passam a 12 px, e a interface cresce nas telas grandes.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Modificado

- **Ícones nos títulos das seções.** «Identificação», «Layout PDF», «Captura» e «Exportar» ganham um ícone cinza de 14 px, com o mesmo traço dos ícones dos blocos «Imagens» e «Documentos».
- **Chip escolhido preenchido com a cor principal.** O chip escolhido (por exemplo, «Auto») passa de borda cinza a fundo laranja. O texto usa a cor calculada para o laranja, como nos botões PDF e ZIP. Medido: 5,5:1, contra 3,19:1 com texto branco. Vale também para os chips do Visual Builder.
- **Botões «Adicionar» e do modo ZIP sem contorno.** No tema claro, têm uma sombra suave. No escuro, onde a sombra não aparece (o painel e o fundo têm 1,12:1), têm um fundo 6 % mais claro. No hover, aparece uma borda fina na cor principal. Os botões do modo ZIP passam a «Imagens em PDF» e «Imagens Separadas», como no README.
- **Ícone das zonas vazias visível.** O ícone passa de 38 px na cor das bordas (1,17:1, quase invisível) a 48 px em cinza claro, com traço fino. O texto continua cinza (5,41:1 no claro, 5,92:1 no escuro).
- **Chevron nos botões PDF e ZIP.** Aparece à direita só quando o botão está ativo. A escolha fica pendente (P-0002), porque o «›» costuma querer dizer «abre outra tela», e os botões baixam o arquivo na hora.
- **Textos de 12 px.** Os títulos das seções, os chips e os títulos dos blocos passam de 11 px a 12 px.
- **Interface maior nas telas grandes.** Antes, os textos e a barra lateral tinham o mesmo tamanho do notebook à tela de 2560 px, onde a barra ocupava 8,6 % da largura. Agora a interface inteira cresce 12,5 % a partir de 1800 px e 25 % a partir de 2400 px. As janelas continuam a caber na tela. Medido no Edge 156, a 1366, 1920 e 2560 px: o editor desenha a 1 px do cursor; o balão das ferramentas, o ✕ da seleção, o campo de texto, o arrastar das miniaturas e o arrastar da imagem ficam no lugar.

## [28.3.0] - 2026-11-01

Minor: o editor ganha zoom e uma alça para girar o texto, e o modo texto tem uma barra mais curta. Corrige o texto que não girava com a imagem e o traço livre que não redimensionava.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Adicionado

- **Alça para girar o texto.** Um texto selecionado tem, acima da caixa, um botão redondo com duas setas curvas, como no Paint. Gira em qualquer ângulo, e prende em 0°, 90°, 180° e 270° quando passa a menos de 5°. Com Shift, anda de 15° em 15°. A caixa de seleção, as alças e o ✕ giram com o texto, como no Paint, em vez de uma caixa reta que cresce à volta dele. O texto girado pode ser redimensionado, movido e reeditado, com o campo de texto também girado. Medido no Edge 156: arrastar até 88° prende a 90°; a 32°, o centro do texto fica no mesmo ponto; o Ctrl+Z desfaz.
- **Modo texto com uma barra mais curta.** Com a ferramenta Texto, ou ao reeditar um texto com duplo clique, as outras ferramentas saem da barra e aparece um ← para voltar à ferramenta anterior. O ← deixa o texto escrito na imagem; a imagem só muda com o botão verde de salvar, e o vermelho descarta.
- **Zoom no modo editar.** A roda do mouse, o trackpad e os botões + e − funcionam também no editor, com a mesma aceleração do visualizador, para anotar um detalhe pequeno. Como arrastar desenha, para mover a imagem ampliada use a barra de espaço + arrastar, ou o botão do meio do mouse, como no Photoshop e no Figma. O campo de texto aberto e o botão ✕ da seleção acompanham o zoom, e as alças mantêm o tamanho na tela. O duplo clique continua a editar um texto. A anotação é salva na resolução original. Antes, a imagem ampliada no visualizador entrava no editor com o zoom preso: a barra «− 150 % +» ficava visível e não fazia nada. Medido no Edge 156: um retângulo feito a 205 % cai debaixo do cursor. Espaço + arrastar e o botão do meio movem a imagem sem desenhar, e o campo de texto fica no mesmo ponto da imagem de 100 % a 155 %.

### Corrigido

- **O traço livre não aumentava nem diminuía pelas alças.** Puxar um canto dava um erro no console a cada movimento, e o traço não mudava. O erro vinha de junho de 2026, quando o desfazer foi refeito: a cópia guardada antes de redimensionar passou a ser um objeto, e o traço livre ainda a lia como lista. As outras formas não usam essa cópia. Medido no Edge 156: o canto puxado aumenta e diminui o traço, sem erros, e o Ctrl+Z desfaz cada passo.
- **O texto não girava com a imagem.** A Rotação 90° girava a imagem e os traços, mas o texto ficava na horizontal e mudava de lugar. Agora o texto gira junto, e quatro rotações voltam ao ponto de partida. Medido no Edge 156: a 90°, 180° e 270° o texto acompanha a imagem; a imagem salva tem o texto girado.

## [28.2.0] - 2026-11-01

Minor: o zoom acelera com cliques seguidos, como no Android e no iOS, e cliques rápidos no + e no − já não fazem o zoom sumir.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Modificado

- **Zoom que acelera, como no Android e no iOS.** Um clique isolado da roda continua a andar 1 %. Cliques seguidos (menos de 180 ms entre eles) aceleram, 1 % a mais por clique, até 10 %, e uma pausa volta a 1 %, para o ajuste fino. Segurar o + ou o − acelera da mesma forma. No trackpad, o zoom segue a velocidade do gesto. Medido no Edge 156: 3 cliques separados dão 103 %; 15 seguidos dão 205 %; segurar o + dá 135 % em 1 s e 290 % em 2 s.

### Corrigido

- **Cliques rápidos no + e no − faziam o zoom sumir.** Dois cliques seguidos num botão contavam também como duplo clique na imagem, que leva a 200 % ou volta a 100 %. Ao chegar a 100 %, a barra do zoom sumia debaixo do cursor, e o clique seguinte caía na imagem. Agora o duplo clique na barra não conta, e a barra fica enquanto o mouse estiver nela. Medido no Edge 156: 3 cliques rápidos no + levam de 105 % a 111 %; 3 cliques no − levam de 103 % a 100 %, com a barra visível; a barra some ao tirar o mouse.

## [28.1.0] - 2026-10-31

Minor: cinco melhorias pedidas no uso diário. Uma imagem que o navegador não abre vai para «Documentos», o verde do PDF e do ZIP fica até a próxima ação, o zoom anda 1 %, as alças têm o mesmo tamanho na tela, e os tooltips do editor aparecem na hora.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Modificado

- **O verde do PDF e do ZIP fica até a próxima ação.** Antes, o «Concluído» sumia em 2,5 s, e quem voltava de outra janela já não sabia se tinha exportado. Agora fica até um clique, uma tecla, colar ou arrastar na página. Medido no Edge 156: continua verde ao fim de 6 s, depois de trocar de aba e depois do Alt; some no clique seguinte.
- **Zoom de 1 % por passo.** A roda do mouse andava 20 % por clique, e os botões + e − 50 %. Agora os dois andam 1 %, e segurar o botão repete o passo, 25 vezes por segundo. O duplo clique continua a levar a 200 %. Medido no Edge 156: 3 cliques na roda dão 103 %, e segurar o + durante 1,4 s soma 25 %.
- **Alças com o mesmo tamanho na tela.** As marcas do recorte e as alças das anotações tinham o tamanho em pixels da imagem: numa foto de 3000 px, a marca do recorte ficava com 3,9 px na tela, e a área de clique com 5,3 px de raio. Agora têm sempre 20 px (recorte) e 12 px (anotações), com uma área de clique de 44 × 44 px, e o cursor muda sobre as alças do recorte. O recorte ganha também uma alça no meio de cada lado, que muda só esse lado. As marcas, que eram só brancas e desapareciam numa imagem branca, ganham um contorno escuro, e a linha tracejada alterna traços pretos e brancos. Medido no Edge 156, numa imagem de 3000 px e noutra de 400 px.
- **Tooltips do editor na hora.** Os botões do editor usavam o `title` do navegador, que esperava cerca de um segundo e sumia sozinho. Agora o nome aparece logo por cima do botão e fica enquanto o mouse ou o foco do teclado estiverem nele. Cada botão só com ícone ganha um `aria-label` com o mesmo texto. Medido no Edge 156: visível aos 50 ms e ainda aos 6 s; some ao sair do botão e ao fechar o editor.

### Corrigido

- **PDF disponível logo depois do ZIP.** Com o verde do ZIP à espera da próxima ação, o botão PDF ficava desativado até lá. Volta a ficar disponível no fim do ZIP; só o verde espera. Detectado pelo teste de regressão antes da versão.
- **Imagem que o navegador não abre vai para «Documentos».** Uma foto HEIC entrava em «Imagens», ficava quebrada, e o PDF dava erro. Agora todo arquivo passa por um teste: se o navegador não desenha a imagem, ela vai para «Documentos», sem alterações, e um aviso diz porquê. Uma sessão antiga com uma imagem assim passa-a para «Documentos» antes do PDF ou do ZIP. Medido no Edge 156: o HEIC novo e o de uma sessão da 28.0.1 vão para «Documentos», com a extensão `.heic`, sem erros.

## [28.0.1] - 2026-10-31

Patch: corrige a descrição de uma linha do Visual Builder e o fim do README. O arquivo do botão «Download» passa a trazer a correção do Visual Builder.

Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

### Corrigido

- **Fim do README no padrão (F-0040).** A seção «Licença e autor» tinha um resumo da licença por palavras próprias, uma segunda cópia do `LICENSE`, e uma nota sobre o rodapé. O resumo sai, e a nota passa para a §7.2, junto de «Texto do rodapé».
- **Descrição de «Cor do texto sobre destaque», no Visual Builder (F-0039).** Dizia «Automático via YIQ ou override manual». «YIQ» é um termo técnico que quem configura não conhece, e «override» está na lista de anglicismos. Passa a «Automática, pelo contraste com a cor principal, ou escolhida à mão».

## [28.0.0] - 2026-10-31

Primeira versão em SemVer (D-0078). Põe o projeto no padrão dos prompts 4.11.0, a partir da auditoria de 2026-10-31. O que se vê só muda no aviso de armazenamento, no foco do teclado, nas camadas e nas durações.

As duas declarações de estado foram medidas de novo antes de mudar a data. O README conta 2 `role` e 2 `aria-label`, e a tabela de complexidade do `AGENTS.md` §10 bate com o `validate.sh`.

### Adicionado

- **stylelint do modelo no `validate.sh` (F-0013).** O `.stylelintrc.json` da raiz é cópia exata do modelo do repositório dos prompts, e o check 28 roda-o pelo `npx`, nas versões fixas. Uma cor literal numa regra dá FAIL (testado numa cópia com `color: red`). Sem `npx`, o check dá `[SKIP]`, e o projeto continua sem dependências.
- **Imagem anotada da primeira tela.** O README abre «O que é» com a primeira tela, em 1280 × 720, e 6 anotações: Identificação, Exportar, Imagens, Documentos, Histórico e Removidos. Feita pelo `anotacoes/gerar.py` do repositório dos prompts, com a lista numerada por baixo; o `--verificar` confere que mostra a tela atual.
- **Imagem anotada do modo de administrador.** A §7.1 do README mostra só o Visual Builder, recortado na borda, aberto na aba Histórico, com 3 anotações: as abas, o interruptor e o rótulo de um campo. Os dois botões de administração ficam no passo 2 da §7.1, em texto. Um preparo do repositório dos prompts (`capture-engine-admin-mode.py`) abre o modo escondido antes da captura.
- **Endereço da versão publicada e botão «Download» no topo do README.** Uma linha leva ao endereço do GitHub Pages, e um botão baixa o `capture-engine.html` da release mais recente. O «Fechar uma versão» do `AGENTS.md` ganha o passo da release com o arquivo anexado.

### Modificado

- **Campos da aba Histórico numa linha cada.** O Visual Builder tinha uma linha para mostrar o Campo 1 e outra para o rótulo dele, e o mesmo no Campo 2. Agora cada campo tem uma linha só, com o rótulo e o interruptor à direita, como na aba Interface. Os campos chamam-se «Primeiro campo» e «Segundo campo», e a descrição mostra exemplos de rótulo.
- **Fim de linha LF em qualquer computador (F-0010).** O `.gitattributes` do modelo entra na raiz. Antes, um clone no Windows saía com CRLF, e um bash que não aceita CRLF parava no `validate.sh`. Nenhum arquivo muda de conteúdo.
- **Pastas de ferramentas de IA fora do git (F-0011).** O `.gitignore` lista `.claude/`, `.cursor/` e `.gemini/`. A configuração local de cada ferramenta continua a funcionar no computador de quem a usa.
- **`AGENTS.md` e `CHANGELOG.md` em maiúsculas (F-0009).** São arquivos de convenção, que as ferramentas procuram por esse nome. Os links, o `validate.sh` e o texto atual acompanham; as entradas antigas deste changelog ficam como estão.
- **A versão sai dos títulos (F-0012).** O changelog é o dono da versão. O README ganha a linha «Versão» em «Requisitos», e o `validate.sh` compara-a com o changelog e com o HTML. Os títulos e os rodapés do README, do `AGENTS.md` e do `design-tokens.md` deixam de repetir a versão.
- **Topo do changelog e critério de versão (F-0019, F-0003).** O changelog abre com as duas frases fixas e segue o Keep a Changelog. As versões passam a SemVer a partir de 28.0.0, com o critério no `AGENTS.md` §12 (D-0078). As entradas `[V7]` a `[V27]` ficam como estão.
- **Topo do `AGENTS.md` e Seção 0 com título (F-0007, F-0019, F-0030).** O `AGENTS.md` abre com o título e a frase fixos. O índice apontava para uma «Seção 0» sem título; o texto dela ganha o título «0. Modelo mental». A contagem de linhas do HTML passa de «6000+» a «mais de 5000», o valor medido (5518).
- **Decisões, pendentes e legenda dos IDs antigos (F-0001, F-0002).** A decisão do Desfazer e Refazer passa a D-0077: o ID D9 já era do commit `9c19594`. Três decisões que só estavam neste changelog entram no `AGENTS.md` (D-0079 a D-0081), com as quatro desta auditoria (D-0082 a D-0085). O `AGENTS.md` §13 ganha «Pendentes» e a legenda dos formatos antigos. As duas citações «desde a D9» passam a nomear o commit.
- **Idioma em três zonas e «User» de propósito (F-0004).** O `AGENTS.md` §2.1 separa documentação, interface e código, e declara o público da interface. «User» fica de propósito: é o rótulo padrão do primeiro campo, configurável no Visual Builder. A linha antiga do glossário punha «User» na coluna «Evitar».
- **O agente testa no navegador o que muda (F-0018).** O `AGENTS.md` §10 proibia o agente de abrir o navegador, e o padrão valida um projeto de um arquivo só abrindo-o. Agora o agente testa o que a mudança toca (D-0084). A prova de vida do Export User continua manual, antes de cada versão.
- **Comentários do `validate.sh` em inglês (F-0029, em parte).** O código fica em inglês, e os comentários do `validate.sh` estavam em português, com formas de Portugal («ficheiro», «por defeito»). As mensagens que o script mostra continuam em português. Os comentários do HTML ficam em «Pendentes» (D-0085).
- **Cores em `rgb()` moderno e hex curto (F-0013).** As 50 cores `rgba()` passam a `rgb(r g b / a%)`, os 11 hex longos passam à forma curta e os 2 hex de 8 dígitos passam a `rgb()`. Provado com capturas: 0 pixels diferentes em 96 casos (4 larguras, 2 temas, 12 estados).
- **Nomes dos tokens do Tailwind v4 e do shadcn/ui (F-0014).** 33 nomes trocados no CSS, no JavaScript do Visual Builder e nos documentos: `--text` (uma cor) passa a `--color-foreground`, `--accent` a `--color-primary`, e os raios aos degraus do Tailwind (`--radius-sm` 6px passa a `--radius-md` 0.375rem). Motivo: no Tailwind, `--text-*` é um tamanho, e o mesmo nome não pode valer coisas diferentes. Provado com capturas: 0 pixels diferentes em 96 casos; o Visual Builder continua a mudar a cor principal.
- **Tamanhos de fonte, espaços e cortes do layout em `rem` (F-0014, F-0005).** Os 59 tamanhos de fonte passam a tokens `--text-*`, os 139 espaços a `calc(var(--spacing) * n)` e os cortes do layout a `rem`, na notação de intervalo (D-0082). Motivo: o texto passa a acompanhar o tamanho de letra escolhido no navegador. Com a letra padrão, 0 pixels diferentes em 96 casos e nas larguras e alturas exatas dos cortes. O `AGENTS.md` §2.2 deixa de mandar usar `px`.
- **Classe `dark` no `<html>` (F-0005).** O tema escuro passa da `<body>` para o `<html>`, como no Tailwind, também no `index.html`. O `BOOT_HTML` tira a classe do `<html>` antes de copiar: medido, um Export Admin por `file://` com o tema escuro ligado sai com `<html lang="pt">` e abre no tema do sistema. Provado com capturas: 0 pixels diferentes em 96 casos.
- **CSS na escrita do `stylelint-config-standard` (F-0013).** Os valores literais de cor, raio, sombra e camada passam a tokens com o mesmo valor (`--color-white`, `--radius-circle`, `--shadow-card`, `--z-modal`…). As regras de maior especificidade passam para depois das de menor, sem mudar a cascata. Os nomes das animações passam a kebab-case (`fade-in`). Sai o `::-moz-selection` (o Firefox usa `::selection`), e o prefixo `-webkit-backdrop-filter` fica, declarado (D-0086). Provado com capturas: 0 pixels diferentes em 96 casos.
- **Camadas do Bootstrap e durações do Carbon (F-0014).** Muda o que se vê. As camadas passam à escala do Bootstrap: os modais a 1055, os avisos a 1090, a barra lateral do mobile a 1045. O botão de colar do mobile passa a `--z-fixed` (1030) e fica por baixo dos modais e da barra lateral; antes ficava por cima. As durações passam ao valor do IBM Carbon mais perto (0.2s → 240ms, 0.12s → 110ms), e as curvas `ease-in`, `ease-out` e `ease-in-out` às do Tailwind. As capturas estáticas só mudam na região do botão de colar.
- **Contorno do foco com 3 px, por token (F-0028).** Muda o que se vê. O foco do teclado passa de 2 px para 3 px, afastado 2 px, com `--focus-width`, `--focus-offset` e `--color-ring`. Motivo: o padrão é 3 px, com folga sobre o mínimo de 2 px da WCAG 2.4.13. Medido por Tab em três controles; as outras 96 capturas não mudam.
- **As últimas cores escritas à mão passam a tokens (F-0014).** O stylelint aceita uma função como valor, e por isso 30 cores escritas como `rgb(...)` numa regra passavam sem aviso. Eram os fundos dos modais, o visualizador de imagem e a seleção do texto da anotação. Passam a 20 tokens com o mesmo valor (`--color-modal-backdrop`, `--color-viewer-surface`…). Provado com capturas: 0 pixels diferentes em 96 casos.
- **`design-tokens.md` verificado valor a valor (F-0006, F-0019).** As tabelas passam a ter uma linha por token, com o valor exato do código nos dois temas. O check 29 do `validate.sh` compara-as com o código, também os padrões dos `TOKEN_*`. Antes, mudar `--radius-lg` numa cópia dava 0 FAIL; agora dá FAIL. O documento abre com o título e a frase fixos. O README §6.4 aponta para a §6 em vez de repetir os padrões, e a §6 deixa de pôr o purge na aba «Captura». As duas cores do espaço reservado do arrasto ganham token no `:root`.
- **README no padrão: topo e seções nos 4 blocos (F-0015, F-0016, F-0017).** O título perde a versão; entram 4 badges e a frase de abertura nova, sem citação nem `---`. As 17 seções são numeradas e estão todas no índice, de «O que é» a «Licença e autor», com «Stack», «Uso como prova» e «Contribuição». A §7.2 passa a listar as quatro abas do Visual Builder, com a limpeza automática em «Manutenção». Os avisos passam a alertas do GitHub, o Mermaid ganha `<br>` e acentos, e o README usa os nomes da interface («Removidos», «Administrador»). Os termos internos (`initSessionSync`, «Estado Pristine», IIFE, FOUC) saem do README.
- **Palavras da tabela, sem anglicismos nem promoção (F-0022, F-0023, F-0024).** No README, no `AGENTS.md` e no `design-tokens.md`, as formas de Portugal passam às da tabela («compartilhar», «registrar», «precisa»). Os anglicismos da lista passam ao português («navegador», «área de transferência», «miniatura»). «100% offline» e «aplicação completa» dão lugar ao fato («sem internet», «a aplicação inteira num único arquivo»). Nas entradas antigas deste changelog, só as palavras mudam; as frases e as citações «…» ficam (D-0083).
- **Frases de até 30 palavras (F-0025, F-0008).** 61 frases longas foram divididas no README, no `AGENTS.md` e no `design-tokens.md`, sem mudar o sentido. A linha das ferramentas de anotação passa a «O editor tem 7 ferramentas…», sem o termo «afordâncias». O check 19 do `validate.sh` lê a linha nova (testado numa cópia: uma ferramenta a menos dá FAIL). As referências do `AGENTS.md` às seções do README seguem a numeração nova. As frases antigas deste changelog ficam (D-0083).

### Corrigido

- **O aviso de armazenamento diz «navegador» (F-0026).** O aviso «Armazenamento indisponível» dizia «Verifique se o browser está em modo privado». A interface é em português neutro, e a palavra é «navegador».

### Cobertura da auditoria de 2026-10-31

- Lidos inteiros o README, o `validate.sh`, o `LICENSE` e o `index.html`; o `AGENTS.md`, o changelog e o `design-tokens.md` em parte, e o resto por busca.
- Testados no Edge 156, por `file://`: captura, ZIP, PDF, anotação, persistência, modo de administrador, os dois exports, a reexportação e o purge.
- Não cobertos: o motor de anotação linha a linha, a reordenação, o mobile por toque, o Firefox, o Safari e o aviso de quota.
- Antes de cada commit de CSS: 96 capturas (4 larguras, 2 temas, 12 estados) comparadas com a linha de base.

### Cobertura da reauditoria de 2026-10-31

- Os 32 achados da auditoria conferidos no código: 31 corrigidos, e o F-0029 em «Pendentes».
- Os mesmos fluxos testados de novo no Edge 156, com o mesmo resultado do fim da execução.
- Achados novos: F-0034 a F-0038, corrigidos nesta versão. O F-0033 (botão «Download» sem release) fecha-se com a release `v28.0.0`.
- Não cobertos: o tema escuro da aba Histórico, o mobile por toque, o Firefox e o Safari.
- Prova de vida do Export User (`AGENTS.md` §11, Parte B): feita por quem mantém o projeto, por `file://`, sem erros no console.

## [V27] — 2026-08-18

Versão aberta para receber trabalho novo. A V26 fechou com **50 entradas numeradas** (D21–D70) originadas de **cinco auditorias independentes** de zero confiança. ⚠️ **«50 correções» seria impreciso, e a sexta auditoria apanhou-o:** a maioria corrige defeitos, mas algumas são declarações documentais (D33, D38, D39), registros de validação (D63, D64) ou triagens que decidem **não** corrigir (D70). A seção dessa versão ocupa 36% do changelog inteiro, e foi essa a razão principal para abrir esta.

### Modificado

**Version bump V26 → V27 (D71).** Sem alteração de comportamento: só os identificadores de versão. Seguido o `§12` do `agents.md`, incluindo o passo 0 obrigatório — localizar **todas** as 26 ocorrências de `V26` e classificar cada uma antes de substituir qualquer.

- **11 substituídas:** as 3 referências de produto no `capture-engine.html` (comentário do Visual Builder, badge, mensagem de boot), títulos e rodapés dos 3 documentos, e as 2 declarações de estado descritas abaixo.
- **15 mantidas:** todas as referências históricas — «Até à V26 esta secção afirmava…», «Da V11 à V26 as 11 regexes…», «Medido na V26: 316.308 bytes», o cabeçalho `## [V26]` e o corpo dessa versão. Substituí-las apagaria o registro de quando cada coisa aconteceu.

**As duas declarações de estado foram remedidas, não datadas às cegas.** O precedente está registrado na própria V26: o cabeçalho de acessibilidade passou a «Estado avaliado na V25 (não reavaliado desde então)» porque «mudá-lo para V26 no bump alegaria uma reavaliação que não houve». Para não repetir isso por omissão, verifiquei as duas antes de lhes tocar:

- **`README` — contagem ARIA.** Medido: exatamente **2** `setAttribute('role', …)` e **2** `setAttribute('aria-label', …)`, e **zero** outros atributos ARIA em todo o arquivo. A afirmação mantém-se verdadeira, e passa a dizer «remedido na V27».
- **`agents.md §10` — tabela de complexidade.** Comparadas as 13 funções nomeadas da tabela com o que o `validate.sh` reporta agora: **zero divergências**. Passa a «remedidos na V27».

A verificação do `§12` — `grep -rn "V26"` após o bump — deve devolver apenas referências históricas. O check 8 do `validate.sh` confirma automaticamente que as 3 referências de produto do HTML concordam entre si.

---

## [V26] — 2026-08-16

Versão de correção, originada de quatro auditorias independentes sobre a V25. O achado central: o **Export User nunca produziu um arquivo funcional** — defeito presente desde pelo menos a V11 e nunca detectado, porque a validação estática cobre o arquivo de administrador e não o produto do export.

### Validação da release

**Prova de vida dos dois exports — executada sobre o estado final (D63, completada na D64).** O `agents.md §12` torna-a obrigatória antes de fechar uma release. Na publicação da V26 foi conscientemente saltada, e a pendência ficou aberta enquanto entraram mais correções, várias delas em código. Corrida agora sobre o estado do commit `b720aec`, com o artefato gerado pelo **botão Export da própria aplicação** — nunca com o `capture-engine.html` de desenvolvimento, como o procedimento exige.

| Passo | Resultado |
|---|---|
| Export User pelo botão | `CAPTURE-ENGINE-06h21m-18-ago-2026.html`, 298.376 bytes |
| Zero erros no console | ✅ — assinatura do defeito D25 (`Cannot read properties of null`) **ausente** |
| A aplicação responde | ✅ imagem colada aparece na grade |
| A sessão persiste | ✅ a sessão fica no histórico e reabre íntegra — **o campo não sobrevive à recarga, e não devia**: a aplicação arranca sempre limpa, por desenho |
| Configurações aplicadas | ✅ rodapé `© 2026 • CAPTURE ENGINE • DIOGO CARVALHO`, acento `#e86b2e`, título |
| Sem admin nem Visual Builder | ✅ `btn-admin-config`, `vb-overlay` e `export-overlay` todos ausentes |
| Multi-aba | ✅ 2.ª aba carrega e responde; a 1.ª continua a aceitar imagens depois disso; ambas compartilham a mesma base |

Os passos de **interação** são os que o procedimento marca como não dispensáveis: no defeito D25 a interface renderizava por completo, porque isso é HTML estático, e só a interação revelava que nada estava ligado. O rodapé é o sinal mais informativo dos três de configuração — é escrito pelo `applyTokens`, a função que a D25 teve de corrigir com guardas por grupo em vez de `return` antecipado, precisamente por escrever coisas de administração e de usuário de forma entrelaçada. Estar correto no artefato User mostra que essa correção continua de pé.

**Duas correções ao próprio teste, na primeira passagem:** o passo das configurações devolveu `null` para o rodapé por o seletor estar errado — não estava a verificar coisa nenhuma —, e a linha «a 1.ª aba continua viva» era uma afirmação fixa, não uma medição. Ambos refeitos: o rodapé passou a ser comparado com o valor esperado do token, e a 1.ª aba prova estar viva por continuar a aceitar imagens **depois** de a 2.ª abrir.

**Export Admin e cadeia de re-export (D64).** A linha «Export Admin → a cópia mantém o painel de administração e a capacidade de re-exportar» do mesmo checklist **não tinha sido executada** quando a D63 foi registrada; a lacuna foi apanhada pelo proprietário ao rever o registro. É a verificação mais relevante depois de alterações ao `capture-engine.html` — a **D40** existiu precisamente porque a segunda geração de export morria, e a D52 e a D54 desta ronda tocaram no arquivo.

| | bytes | md5 |
|---|---|---|
| `capture-engine.html` (fonte) | 316.308 | `eab02cb0` |
| Export Admin (G1) | 316.308 | `eab02cb0` |
| Re-export a partir de G1 (G2) | 316.308 | `eab02cb0` |
| Re-export a partir de G2 (G3) | 316.308 | `eab02cb0` |
| Export User feito a partir de G1 | 298.376 | `394c5e28` |

**Servido por `http(s)`, o Export Admin é byte-idêntico à fonte e mantém-se idêntico ao longo de três gerações encadeadas.** ⚠️ **A condição não é decorativa e faltava aqui — ver D66:** em `file://`, que o `README §10` declara ser o modo de uso pretendido, o `fetch` é bloqueado por CORS, o Quine exporta o `BOOT_HTML`, e o artefato sai com `316.354` bytes / `f94ac992` — HTML equivalente, re-serializado pelo navegador. Também aí é ponto fixo (G1 = G2 = G3, todas vivas), mas **noutro ponto**. A tabela acima é a do protocolo `http(s)`. Cada geração foi aberta em navegador e exercitada com interação real, não apenas inspecionada: G1, G2 e G3 aceitam imagens, mantêm o painel de administração e a `window.exportFile`, e preservam rodapé e acento. O último passo cobre o caminho que um administrador percorre em produção: gerar o artefato de usuário a partir de uma cópia já exportada — vivo, e sem `btn-admin-config`, `vb-overlay` ou `export-overlay`.

Zero erros de console em qualquer das cinco aberturas.

### Corrigido

**Teste manual do proprietário fecha a lista de cobertura da sétima auditoria (D76):** a auditoria de execução terminou o relatório a declarar honestamente o que **não** tinha conseguido testar. O proprietário verificou esses itens à mão, na aplicação, e **passaram todos**:

| Item que a auditoria declarou por testar | Verificado manualmente |
|---|---|
| Captura por **arrastar e largar** | ✅ |
| Captura por **`Ctrl+V`** | ✅ |
| **Rotação** de imagem | ✅ |
| **Desenho** de anotações | ✅ |
| **Desfazer / Refazer** | ✅ |
| **Fechar, reabrir e refazer** | ✅ |

A auditoria usou os `input[type=file]` para injetar imagens, que compartilham as funções a jusante mas **não exercitam as camadas de extração** da área de transferência nem do arrastar-largar — foi por isso que as declarou fora de cobertura. Ficam agora cobertas por verificação humana.

**Por que isto é registrado.** Aconteceu hoje o oposto: a sétima auditoria classificou como `Alto` um comportamento que era a decisão **D8** do proprietário, porque a instrução que recebeu a proibia de ler documentação e ela não tinha como saber. Uma lacuna de cobertura que ninguém registra como fechada volta a aparecer como achado. Este registro existe para que a próxima ronda não repita o percurso — e para que fique claro que estes seis itens foram exercitados por uma pessoa, não por um harness.

**Continua por testar**, e sem verificação de ninguém até hoje: alças de redimensionamento e arrasto de anotações já inseridas, gestos de toque, e reordenação de miniaturas.

**Dois `Baixo` da sétima auditoria, triados sem alterar código (D75):**

- **Cor e espessura transitam entre imagens sem reposição — não é defeito.** A auditoria anotou «esperado `#ef4444` vermelho por defeito», mas esse «esperado» não sai do produto nem da documentação: **nenhum documento promete que a cor volta ao padrão**. Manter a ferramenta escolhida entre documentos é o comportamento normal de qualquer editor, e serve melhor quem anota dezenas de imagens em série. Fechado como comportamento correto.
- **`Desfazer` fica inerte depois de reabrir uma imagem — real, mas não corrigido.** Reproduzido: após reabrir, o botão apresenta-se `disabled=false`, opacidade `1` e cursor de mão, e dois cliques não mudam nem o canvas nem o IndexedDB. A causa está no `annActivate()`, que faz `annUndoStack = []` mas restaura o `annRedoStack` da persistência.

  O comportamento em si é defensável — as anotações foram confirmadas ao guardar, e continua a ser possível selecionar e apagar. O problema é o botão não distinguir «não há nada para desfazer» de «não funciona». **Ao investigar a correção, ela caiu:** a barra de anotação tem três estados visuais (normal, `:hover`, `.active`) e **nenhum `disabled`** — desativar os botões deixá-los-ia idênticos, trocando uma falha silenciosa por outra. Corrigir a sério exigiria desenhar um quarto estado, que é decisão de design, não correção.

  **Decisão do proprietário: fica como está**, registrada como D9 na `§13` do `agents.md` para que a próxima auditoria não a reabra como achado novo.

**Nota sobre o achado `Alto` da mesma auditoria que não era defeito:** ela classificou «`Escape` descarta anotações» como `Alto`. É a **decisão D8**, tomada nesta mesma versão. Reabriu-a porque a instrução que lhe dei a proibia de ler documentação — quis evitar que enchesse o relatório com achados documentais e, ao fazê-lo, tirei-lhe o contexto para distinguir decisão de defeito. **Para a próxima auditoria de execução:** «não *reportes* achados documentais, mas *lê* a `§13` antes de classificar comportamento».

**O PDF gerado dentro do ZIP ignorava o layout A4 escolhido (D74):** achado da sétima auditoria — a primeira que **executou** o produto em vez de o ler. É o primeiro defeito de comportamento encontrado em várias rondas, e estava num caminho que nenhuma auditoria documental podia ver.

**Causa.** O layout vivia num global, `let pdfFmt = 'auto'`, escrito **apenas** pelo handler do botão PDF e lido pelo `generatePDF`. O `generateZIP(true)` chama `generatePDF(true)` e **nunca escrevia o global** — usava o que lá estivesse. O resultado dependia da ordem das ações do usuário:

| Com «Vertical» selecionado | Páginas obtidas | |
|---|---|---|
| ZIP **sem** ter pressionado o botão PDF antes | `HORIZONTAL, VERTICAL` | ignorou a escolha, saiu em `auto` |
| ZIP **depois** de pressionar o botão PDF | `VERTICAL, VERTICAL` | correto, mas por acidente |
| PDF direto | `VERTICAL, VERTICAL` | sempre correto |

Reproduzido pelos botões reais da interface, com o `Imagens.pdf` extraído do ZIP e os `/MediaBox` lidos página a página.

**Correção.** O global desapareceu. O layout passa a ser lido no momento em que o PDF é gerado, por uma função única `lerLayoutPDF()` que ambos os caminhos usam. Deixa de haver estado a atravessar dois fluxos que deviam ser independentes.

**Validação — os três layouts pelos dois caminhos**, com uma imagem paisagem e uma retrato:

```
Vertical    esperado V,V  |  PDF direto V,V  |  PDF no ZIP V,V   OK
Horizontal  esperado H,H  |  PDF direto H,H  |  PDF no ZIP H,H   OK
Auto        esperado H,V  |  PDF direto H,V  |  PDF no ZIP H,V   OK
```

O modo `auto` continua a decidir por imagem — paisagem em horizontal, retrato em vertical —, que é o comportamento que a interface promete.

**`agents.md §12` não mencionava tags, e a V26 saiu sem uma (D73):** o repositório etiqueta cada versão desde a v1 — tags leves, `vNN` em minúsculas, apontando para o commit em que o HTML passa a declarar a versão. A **v25 foi a última criada**, e ficou assim durante **118 commits**.

O protocolo de version bump tem 5.318 caracteres, passo 0 obrigatório com `grep` preventivo, lista exata de substituições por arquivo, verificação posterior, commit atómico e o aviso da prova de vida. **Não tinha uma única menção a `git tag`.** Seguimo-lo à letra na V26 e na V27, e a lacuna passou nas duas.

**Nenhuma das seis auditorias o apanhou** — e não por descuido delas: todas auditaram o projeto contra os seus próprios documentos declarados, e o que não está escrito não é procurado. Foi preciso o proprietário abrir a página de tags do GitHub e ver que a última era a `v25`.

Criadas e enviadas `v26` (em `30e342e`, o bump V25→V26) e `v27` (em `4a4809b`), seguindo a convenção existente — verifiquei que as v18–v25 são leves, não anotadas, e criei leves. O passo fica agora escrito no `§12`, com a verificação no remoto. **É o melhor exemplo desta versão de que a lacuna perigosa não é o passo mal executado, é o passo que não está escrito.**

**Quatro achados da sexta auditoria, todos sobre o texto desta própria ronda (D72):** nenhum toca no produto. A auditoria reproduziu ao byte tudo o que era mensurável — os dois pontos fixos do Quine, o Export User, as contagens do bump — e o que sobrou foram imprecisões na forma como descrevi o que fiz.

- **O furo que declarei na D67 era mais estreito do que o real (B-1).** Escrevi «uma definição escrita dentro de um **comentário** satisfaz o check». Medido: uma definição dentro de uma **string literal** também satisfaz. O âmbito correto é **qualquer ocorrência textual em contexto não executado**. A decisão de não remendar mantém-se — escrever outro scanner sobre um arquivo com literais de regex e apóstrofos repetiria o defeito —, mas **uma limitação declarada só protege quem a lê se estiver bem medida**, e esta estava sub-declarada.
- **A `§2.1` dizia que o `index.html` tem 14 linhas (B-2).** Tem 15.
- **«50 correções» era impreciso (B-3).** Corrigido acima, na abertura desta versão.
- **O cabeçalho da D69 dizia «três imprecisões» sobre quatro bullets (M-1).** Verificado antes de aceitar: a quinta auditoria arquivou o **M6 como um só achado** («Resíduos da D60 **e** duas numerações»), por isso três achados em quatro pontos estava certo — o que faltava era dizê-lo. A classificação da sexta auditoria é ambiguidade real, mas não o erro de contagem que descreve. Estrutura tornada explícita em vez de o número trocado.

**Triagem dos cinco `Baixo` da quinta auditoria — três corrigidos, dois declarados (D70):**

**Corrigidos.**

- **A verificação da `§2.1` era unidirecional (B2).** O comando `comm -23` apanhava cor no código por declarar, mas nunca entradas que ficassem para trás quando o código mudasse — a tabela podia apodrecer sem ninguém dar por isso. Passa a correr nas **duas direções**, e ambas devem devolver vazio.

  A entrada obsoleta que a auditoria encontrou tem uma origem que vale a pena registrar: **veio da minha própria nota a explicar o comando**, onde citei uma cor do modo escuro como exemplo. O comando lê a seção inteira, portanto o exemplo passou a contar como exceção declarada. **E reincidi ao corrigir:** a primeira versão do aviso «não escrever cores literais fora da tabela» citava o hex, voltando a poluir o comando que o aviso protege. A nota passa a descrever a cor em vez de a escrever.
- **O `index.html` estava fora de qualquer verificação (B5).** É o outro arquivo distribuído e tem duas cores próprias. Agora entra no âmbito do comando, e as duas ficam declaradas com a razão: o stub pinta o fundo **antes de a aplicação existir**, para não haver flash branco a caminho do modo escuro, e por isso não pode usar tokens.
- **Dois checks não constavam da lista (B3).** Além dos 27 numerados existem duas verificações que só emitem `[WARN]`: a heurística de complexidade e o check de contagem de checks — este último criado pela D24 justamente para apanhar dessincronização entre o script e a documentação, e que não estava documentado em lado nenhum.

**Declarados, não corrigidos.**

- **O guard de prosa do check 19 depende de uma frase editorial (B1).** Medido: das duas linhas de prosa que seguem a enumeração, só a que diz «A distinção é técnica» contém um termo da lista (`Rotação`), e é exatamente essa que o guard vigia — **hoje não há furo**. Fundir a outra não abre nada. Não foi remendado porque seria a **sexta** iteração no mesmo check, contando as duas correções que o meu próprio remendo anterior precisou. A correção certa é estrutural — derivar os termos do HTML em vez de os manter numa lista à parte — e fica registrada no `agents.md` para quem lá voltar.
- **O banner de quota não aparece no ramo de throw síncrono do `put` (B6).** A própria auditoria rebaixou este achado em vez de contradizer a D54: erros de quota chegam **sempre** pela transação, que é o caminho assíncrono, e esse funciona. O ramo síncrono transporta `DataCloneError` e `InvalidStateError`, para os quais um banner de «armazenamento cheio» seria a mensagem errada. Acrescentar código para um caminho que não transporta o erro que o banner descreve não se justifica.

**`agents.md` — três achados, corrigidos em quatro pontos (D69):** M5, M6 e B8 da quinta auditoria. São quatro bullets para três achados porque o **M6 foi arquivado como um só** — «Resíduos da D60 **e** duas numerações de checks em conflito» — e aqui vai separado nas suas duas partes, ambas etiquetadas `(M6)`.

- **A semântica do `BOOT_HTML` estava invertida (M5).** Dois avisos técnicos da `§1.2` diziam que, sem ele ou com um servidor dinâmico, «o Quine exportaria **o DOM mutado pelo runtime** (com contadores atualizados, legendas editadas)». Nenhum dos cenários produz isso. O DOM é lido **uma única vez**, no arranque — `documentElement.outerHTML` ocorre exatamente uma vez no arquivo — e é precisamente isso que o `BOOT_HTML` é. Com um servidor dinâmico exportar-se-ia o que o servidor devolveu; sem `BOOT_HTML` e com o `fetch` a falhar, o `PRISTINE_HTML` ficaria `null` e o export **abortaria** pelo guard `if (!PRISTINE_HTML) … return`. A formulação apresentava o `BOOT_HTML` como defesa contra a mutação do DOM quando ele **é** a serialização do DOM: o que o protege é o *momento* em que é tirado.
- **Resíduo da D60 (M6).** A `§12` ainda dizia «presença das **7 ferramentas** de anotação»; o array testado tem 8 entradas, o script imprime `(8/8)`, e a `§10` do mesmo documento já dizia 8. A D60 atualizou a `§10` e a âncora do `validate.sh` e não chegou à `§12` — **sexta ocorrência** de corrigir onde se procurou.
- **Duas numerações em conflito para os mesmos checks (M6).** A mesma nota citava «checks #11 e #12», que são os números dos comentários internos do `validate.sh`, enquanto a `§10` numera as mesmas verificações como 18 e 19 na lista de 27. Quem procurasse «o check 12» encontrava coisas diferentes conforme o documento. Fica declarado que existem duas numerações e que se deve dizer de qual se fala.
- **A tabela da CSP escrita na D50 repetia o erro que a D62 corrigiu (B8).** A linha do `default-src` dizia «Nenhum recurso de outra origem carrega», o que sugere uma regra única que cobre tudo. Não cobre: `script-src`, `style-src`, `img-src` e `connect-src` **substituem-no** para os respectivos tipos. É exatamente a confusão que a D62 tinha corrigido no README — e que ficou por corrigir na tabela que eu próprio escrevera duas entradas antes.

**Três afirmações falsas escritas pela própria ronda anterior (D68):** a quinta auditoria reproduziu as três. Nenhuma alterava código — todas eram justificações no changelog, escritas com a palavra «Contado» ou «Reproduzido», que é precisamente o que convida um leitor a confiar sem verificar.

- **«campo User sobrevive à recarga» (M3).** Falso, e o checklist da `§11 Parte B` está correto onde o resumo não estava: o passo 5 pede «confirmar que **a sessão está no histórico**». Medido: antes da recarga o campo tem `PERITO-M3` e há 1 miniatura; depois, campo vazio e 0 miniaturas; o IndexedDB mantém a sessão intacta e reabri-la pelo histórico devolve o campo e a miniatura. **A aplicação arranca sempre limpa, por desenho** (`agents.md`: «Abrir o arquivo → interface limpa, campos vazios»). O resumo trocou o critério por um mais forte e falso — quem reproduzisse a prova de vida a partir dele concluiria que houve regressão.
- **«a barra de anotação tem 17 botões» (M4).** Medido no DOM vivo: **24**, 22 visíveis. A minha enumeração omitiu os **8 swatches de cor**, que são `<button>` de pleno direito, e incluiu o `ann-toggle`, que não pertence à barra e está oculto durante a anotação. A aritmética fecha: `17 − 1 + 8 = 24`. **O texto que ficou no README está correto** — «8 afordâncias de desenho» —; o erro vivia só na justificação, e é a mesma classe de defeito que a entrada estava a corrigir.
- **«`imgToJPEG` só existe dentro de `generatePDF`» (B4).** São funções **irmãs de topo**, linhas 5456 e 5457. A medição estava certa e a conclusão também — o token nunca toca no armazenamento —, mas a frase descreve um aninhamento que não existe. Passa a «só é **chamada** por `generatePDF`», que é o fato verificado.

O padrão comum às três é escrever a conclusão com a autoridade da medição sem que a frase diga exatamente o que foi medido. As três teriam sobrevivido a qualquer releitura; só caíram porque alguém as foi reproduzir.

**`validate.sh` — três defeitos nos checks que a ronda anterior endureceu (D67):** a D58 e a D59 melhoraram checks reais, mas cada uma deixou um defeito próprio, e a quinta auditoria reproduziu os três.

- **Falsos positivos sobre prosa (M1).** O padrão da D58 herdou do antigo as substrings nuas `cdn.` e `googleapis`. Um comentário a dizer «não usar `cdn.` de terceiros» dava `[FAIL]`. **Medido antes de remover:** as 7 formas da matriz continuam todas apanhadas sem elas — incluindo `href='//cdn.foo/x.css'`, que casa pela forma protocol-relative — e os 3 casos de prosa passam a `[PASS]`. As substrings não detetavam nada que a estrutura não detetasse já.
- **O escape do ponto era um no-op (M2).** A D59 escreveu `sed 's/\./\./g'`, que substitui ponto por ponto. O `window.exportFile` entrava na regex com o ponto por escapar, onde casava qualquer caractere. Reproduzido: `windowZexportFile` satisfazia o check. Passou a ser feito em Python com `re.escape` — e agora `windowZexportFile` dá `[FAIL]`.
- **A contagem exibida era de linhas, não de ocorrências (B7).** `grep -cE` conta linhas; com o JS em linhas longas o número era sempre `1`, sugerindo uma unicidade que não estava a ser verificada. Reproduzido: duas definições de `escapeHTML` na mesma linha exibiam `(1)`; agora exibem `(2)`.

**Um furo que ficou por fechar, de propósito.** A auditoria mostrou que uma definição escrita **dentro de um comentário** satisfaz os checks 2 a 5. Tentei fechá-lo removendo comentários antes de casar, e o removedor falhou — pela mesma razão que já mordeu a D54: este arquivo tem literais de regex com aspas lá dentro e comentários com apóstrofos, e ambos partem qualquer scanner ingênuo. **Escrever mais um scanner frágil para fechar o furo seria repetir o defeito que passamos a vida a corrigir.** O limite fica declarado na `§10` do `agents.md`: estes checks provam que a sintaxe de definição não desapareceu, não que a função corre — isso é a prova de vida da `§11 Parte B` e o check 27.

**A prova de vida das D63/D64 não declarava o protocolo em que correu (D66):** os números registrados — `316.308` bytes, md5 `eab02cb0`, idênticos em três gerações — foram medidos com a aplicação servida por `http://127.0.0.1`. O `README §10` declara que a ferramenta «foi desenhada para uso local (protocolo `file://`)» e o `§4` manda «fazer duplo clique em `capture-engine.html`». **Medi os dois:**

| Protocolo | Export Admin | md5 | G1 = G2 = G3 |
|---|---|---|---|
| `http(s)` | 316.308 bytes | `eab02cb0` | sim, e igual à fonte |
| `file://` | 316.354 bytes | `f94ac992` | sim, mas noutro ponto fixo |

A causa está no `BOOT_HTML`, que é `'<!DOCTYPE html>' + document.documentElement.outerHTML` **capturado no arranque**. Em `file://` o `fetch(location.href)` é recusado por CORS, o `capturePristine()` cai no fallback, e o que se exporta é a serialização do DOM feita pelo navegador: `<circle …/>` passa a `<circle …></circle>`, atributos multi-linha colapsam, 5509 linhas passam a 5442. **Não há deriva** — a segunda serialização de um DOM já serializado é idêntica à primeira, e confirmei G1 = G2 = G3 com as três gerações vivas, painel de administração presente, rodapé e acento corretos.

Corrigido também o passo 3 do checklist da `§11 Parte B`, que exigia «zero erros no console» **sem exceção**. Em `file://` aparece sempre `Fetch API cannot load file:///…` seguido de `[CE] Quine fallback: BOOT_HTML`. O critério era impossível de cumprir no modo de uso declarado, o que convida a ignorá-lo — exatamente o oposto do que uma prova de vida obrigatória precisa. Passa a tolerar **esse par e mais nenhum**.

**`README §5.7` — a garantia do GIF que sobreviveu à D53 (D65):** a D53 corrigiu a mesma garantia na tabela de **Limitações** e deixou-a intacta na lista de funcionalidades do `§5.7`, três seções acima. A linha dizia «GIF animados no formato original, com animação intacta», sem qualquer ressalva — e contradizia a linha imediatamente anterior, que já declara «Imagens **anotadas, rodadas ou recortadas** como PNG novo».

O que torna esta ocorrência instrutiva é a entrada da própria D53, que escreveu «**Quarta ocorrência do mesmo padrão desta versão: corrigir onde se procurou**» — e voltou a fazê-lo na mesma frase em que o declarava. É a **quinta**. A varredura de irmãos foi feita sobre a tabela de Limitações e não sobre o documento.

Verificado que o comportamento em si está correto: a extensão no ZIP deriva de `img.blob.type`, portanto um GIF anotado sai nomeado `.png` e não como um `.gif` estático mal rotulado. O defeito era exclusivamente da garantia escrita.

**`README` — a mecânica da CSP estava descrita ao contrário (D62):** a linha atribuía o bloqueio de scripts externos ao `default-src`. O resultado afirmado está certo, mas pela razão oposta: quando o `script-src` está declarado, substitui o `default-src` para scripts, e como não nomeia nenhuma origem de URL — nem sequer a própria — recusa tudo o que não seja inline. É **mais** restritivo do que o `default-src` sozinho daria. A D50 documentou a mecânica correta no `agents.md`; esta entrada alinha o README, que até aqui divergia dele.

**`README` — o custo do `origBlob` faltava onde mais importa (D61):** a seção que ensina a gerir quota afirma «não existe forma de reduzir o espaço que cada captura ocupa», o que é verdade para a captura. Omitia que confirmar a primeira anotação, rotação ou recorte acrescenta um **segundo** blob ao mesmo registro — o original preservado para poder desfazer — aproximadamente duplicando o custo. É informação relevante precisamente na seção sobre quota.

**`README` — «8 botões no editor» (D60):** a taxonomia introduzida pela D31 (7 ferramentas + 1 ação) está correta e é a informação útil; a formulação é que era falsa. **Contado no DOM vivo, com o modo de anotação aberto:** a barra tem **24 botões**, 22 deles visíveis — os 7 `data-tool`, os **8 swatches de cor**, mais rodar, desfazer, refazer, espessura (dois), negrito e itálico (só visíveis com a ferramenta de texto ativa), guardar e cancelar. O `ann-toggle` **não pertence à barra**. Passa a «8 afordâncias de desenho», com uma linha a declarar os restantes controles. A âncora do check 19 no `validate.sh` foi atualizada em conjunto, por depender desta frase. **Reverificados os três ramos do check:** remover a ação dá FAIL na Rotação, remover uma ferramenta dá FAIL no Crop, e apagar a linha dá FAIL de lista ausente.

**`validate.sh` — «função presente» significava «o nome aparece algures» (D59):** os checks 2 a 5 contavam ocorrências do nome e davam PASS com qualquer uma — uma menção em comentário ou numa chamada bastava. **Reproduzido:** renomeando a definição de `escapeHTML` e deixando as 11 menções intactas, o check antigo dava `[PASS] (5)` e o novo dá `[FAIL] Funcao NAO DEFINIDA`. Passa a casar a sintaxe de definição, quer declaração quer atribuição — que é como a `window.exportFile` está escrita. Corrigidos também os rótulos no `agents.md`: «Garante a proteção XSS» era uma promessa que uma contagem de linhas não pode sustentar, e passa a declarar o que o check realmente prova.

**`validate.sh` — o check de zero-dependência prometia mais do que cobria (D58):** o padrão antigo não detetava atributos com aspas simples, `url()` em CSS, `@import`, `fetch()` para URL externo, nem URLs protocol-relative. **Medido:** de sete formas de injetar um recurso externo, o padrão antigo apanhava **uma**; o novo apanha as sete. O padrão passa a visar **construtos de carregamento** e não a string `http` — necessário porque o arquivo contém legitimamente http(s) no comentário de licença e no `xmlns` do SVG inline, e nenhum dos dois é carregado. Continua a dar 0 no arquivo limpo. A CSP continua a ser a defesa real; o que estava errado era a promessa do rótulo.

**`agents.md` — referência cruzada para informação inexistente (D57):** a descrição do check 25 dizia que o tamanho é validado «na faixa documentada no README §10 (~280–340 KB)». O README §10 dá apenas a ordem de grandeza («ronda os ≈ 300 KB») e não declara faixa nenhuma — os limites `280000-340000` existem só no `validate.sh`. Passa a declarar os números e a dizer onde vivem, para que alterar o limiar não mande ninguém procurar um segundo lugar que não existe.

**Changelog — a D32 contradizia a D34 dentro da mesma versão (D56):** a D32 declarava que o banner de armazenamento indisponível «continua **sem botão de fechar**»; a D34, mais abaixo na mesma seção, acrescentou-lhe o mesmo ✕. Lê-se bem como narrativa de duas iterações, mas quem consultar só a D32 fica com informação errada sobre o estado atual. A entrada passa a declarar-se superada e a apontar para a D34.

**`agents.md §14` — o procedimento de recurso perdia o original (D55):** os dois scripts de extração de emergência baixavam `item.blob` e nunca mencionavam `origBlob`. O `AVISO CRÍTICO` da D44 é exato ao falar da **interface**, mas o `§14` é o procedimento oficial *fora* da interface, escrito para «extrair os dados puros» quando o HTML estiver inoperável. Quem o executasse obtinha o PNG anotado. Ambos os scripts passam a extrair os dois blobs, com o original sufixado `-ORIGINAL`. Sintaxe dos snippets verificada com `node --check`.

**Reordenação — a tela podia mentir sobre o que ficou gravado (D54):** o `initReorder` persiste a nova ordem com um `await idbPut` por registro, sem `try/catch`. A escrita não é atómica: se falhar a meio, o array em memória já está renumerado enquanto o IndexedDB ficou misto.

**Uma correção à classificação da auditoria:** ela descreveu o achado como «sem haver `catch` a sinalizá-la». A sinalização existe — o `idbTx` chama `showQuotaBanner()` e rejeita, uma camada abaixo de todos os chamadores. O usuário **é** avisado. O defeito residual é outro e mais subtil: a rejeição ficava sem tratamento e a vista continuava a mostrar uma ordem que não sobreviveria à recarga.

Acrescentado `try/catch` que registra o erro e recarrega a sessão, repondo a vista a partir do que ficou mesmo gravado. **Reproduzido em navegador real:** com o `put` do IndexedDB a lançar `QuotaExceededError`, o `catch` dispara, a base fica intacta em `[0,1,2]` e a tela volta a coincidir com ela. No caminho feliz o arrasto persiste e sobrevive à recarga, sem ordens duplicadas.

**Uma armadilha descoberta ao fazer isto, agora documentada no `§10`:** o medidor de complexidade do `validate.sh` não ignora comentários e trata o apóstrofo como abertura de string. O comentário que escrevi tinha três apóstrofos e a contagem **desceu** de 47 para 38 — acrescentar código e ver o CC baixar é o sintoma. Reescrito sem apóstrofos, aparecem os valores reais: `initReorder` 47→48 e `onUp` 15→16, ambos atualizados na tabela.

**`README` — a garantia do GIF sobreviveu à D44 (D53):** a D44 enumerou três lugares onde o ZIP prometia o original e corrigiu os três. Esta linha, na tabela de **Limitações**, garantia «O export ZIP inclui o arquivo GIF original com a animação intacta». Falso depois de anotar: o `ann-save` regenera a imagem em PNG a partir do canvas. Verificado que a extensão no ZIP vem de `img.blob.type`, portanto o arquivo sai corretamente nomeado `.png` — o defeito é só a garantia, não um arquivo mal rotulado. A linha passa a separar os dois estados: sem edição e depois de editar. Quarta ocorrência do mesmo padrão desta versão: corrigir onde se procurou.

**Visual Builder — a copy contradizia a D31 no lugar onde ela mais importa (D52):** o campo «Dimensão máxima» descrevia-se como «Redimensionar imagens maiores que o limite». A D31 corrigiu três documentos e deixou intacto o texto que o administrador lê **enquanto configura**. Reproduzido: o `TOKEN_MAX_IMG_DIMENSION` só é lido dentro de `imgToJPEG`, e `imgToJPEG` só é **chamada** por `generatePDF` — o token nunca toca no armazenamento. Era exatamente o cenário que a D31 descreveu: «um administrador que o configurasse para reduzir consumo de disco não obtinha redução nenhuma». Passa a «Reduz as imagens acima do limite ao gerar o PDF; não afeta o que fica guardado». Verificado em navegador real.

**`agents.md` — a CSP existia no produto e não existia na doc de leitura obrigatória (D50):** o `capture-engine.html` traz uma metatag `Content-Security-Policy` desde antes desta versão. O `README` descreve-a em três lugares; o `agents.md` — o documento que um agente lê **antes de editar** — não a mencionava nenhuma vez. Quem acrescentasse um recurso externo veria o navegador recusá-lo sem encontrar na doc a razão.

Acrescentada à `§1.4` a metatag verbatim, uma tabela por diretiva, e o aviso que motiva a entrada: **`connect-src 'self'` é o que mantém o Quine vivo.** O `capturePristine()` faz `fetch(location.href)`; apertar essa diretiva para `'none'` não produz erro visível — o `fetch` falha, a função cai no fallback `BOOT_HTML`, e o export continua a produzir um arquivo estruturalmente válido, mas desatualizado. O `validate.sh` não apanha essa falha, precisamente por o artefato continuar válido. **Sem alteração de código nem de pixel.**

**`design-tokens.md §2.1` cobria 5 das 9 categorias de cor literal (D51):** a seção criada na D33 existe para cortar o ciclo de auditorias que reportam cores literais como violação do contrato. Não cumpria a função: o código tem 9 categorias e a tabela declarava 5. Medido — as ausentes eram o chrome do modal de imagem (`#e0e0e0`, `#2a2a2a`, `#3f3f3f`, `#363636`, `#555555`, `#121212`), o `#16a34a` do hover do `#btn-admin-save`, o `#e86b2e` do valor padrão do `TOKEN_MAIN_COLOR`, os stops do gradiente do logo SVG, o `#000000` das metatags de tema, e o cálculo YIQ de contraste.

Duas causas, ambas corrigidas na estrutura e não no leitor:

- A linha dos swatches dizia «`#ef4444` `#f97316` `#22c55e` `#eab308` **e restantes swatches**». O apanha-tudo tornava a tabela impossível de verificar mecanicamente — passou a enumerar os 8, com a instrução explícita de nunca voltar a escrever «e restantes».
- Não existia forma de comparar a tabela com o código. Acrescentado um comando `comm` que devolve exatamente as cores presentes no HTML e ausentes da seção; **devolve vazio no estado atual**. Fica documentada também a armadilha que apanhei ao escrevê-lo: filtrar as declarações de custom property precisa acontecer **por linha, antes** de extrair as cores — filtrar depois não faz nada, porque já não há contexto de linha.

Corrigida ainda a entrada da D33 acima, que afirmava «todas as cores». **Sem alteração de código nem de pixel.**

**`validate.sh` — o check de ferramentas passou a poder reprovar (D41):** a D29 declarou este check corrigido, mas a correção era ineficaz e as três auditorias apanharam-no. Dois defeitos: procurava cada termo no **README inteiro** com `grep -qi`, e a palavra «texto» ocorre 27 vezes noutros contextos — logo o termo mais importante nunca podia falhar; e a contagem exibida vinha de `ADMIN_TOOLS_ESPERADAS=8`, uma constante à parte que podia dessincronizar-se da lista.

A procura passou a ser feita **na linha que enumera as afordâncias** («botões no editor»), e a contagem deriva do próprio array (`${#ANN_TOOLS[@]}`). Demonstrado: removendo `texto (negrito B / itálico I)` da lista, o check agora dá `[FAIL] Ferramenta ausente da lista no README.md: 'texto'` — antes dava `[PASS] (8/8)`. Acrescentado também um FAIL para o caso de a própria linha desaparecer do README.

**Documentação — três divergências que a D30 não apanhou (D42):**

- **`agents.md §4` e `§7`, `createSession()`** — ambas diziam «Apenas em `init()` e `ensureSession()`». O `init()` **não** o chama: a única chamada está em `ensureSession()`. A afirmação contradizia a própria `§4`, que descreve o arranque como estado pristine **sem sessão criada**.
- **`agents.md §14`** — o cabeçalho do diagnóstico de quota ainda dizia «capturas desaparecem ao reabrir **sem aviso na UI**». A D30 corrigiu a afirmação equivalente na `§6` e não viu esta. A interface avisa desde a correção D9 (commit `9c19594`), com o banner vermelho.
- **`agents.md §6`** — dizia que itens na lixeira «**não têm** campo `order`». Têm: `delImg`/`delDoc` fazem `splice` e acrescentam `removedAt`, sem apagar o `order`. O que é verdade é que a lixeira **ordena por `removedAt`** e ignora aquele valor.

**`README §5.5` — botão de apagar definitivo que nunca existiu (D43):** a tabela da Lixeira documentava «Apagar definitivamente · Dentro do modal do item → botão de apagar permanente». Verificado no navegador: o modal de um item na lixeira tem exatamente três botões — `Fechar`, `Restaurar` e `Download`. Não há apagar permanente em lado nenhum da interface. Linha removida e substituída por uma nota a declarar as duas únicas vias de saída da lixeira: restauração ou expiração da sessão.

**Documentação — o ZIP não leva o original de imagens editadas (D44):** o `README`, na seção de uso probatório, garantia «Exportação ZIP com os arquivos originais sem reprocessamento adicional». É verdade para imagens não editadas — verificado, os bytes do ZIP são idênticos aos do arquivo capturado. É **falso** assim que a imagem é anotada, rodada ou recortada: o `ann-save` regenera o PNG a partir do canvas, e o `generateZIP` lê `img.blob`, nunca `origBlob`.

**O que a investigação corrigiu numa auditoria anterior:** um dos relatórios classificou isto como `Crítico`, descrevendo-o como perda silenciosa de evidência — o original desapareceria. **Não desaparece.** Medido: numa imagem com anotação, o registro guarda `origBlob` com **exatamente** os bytes do original, ao lado do `blob` editado. O motor de anotação preserva-o corretamente para permitir reedição e desfazer. O achado é, portanto, `Médio` e de **contrato documental**, não de perda de dados.

**Decisão do proprietário: corrigir a documentação, não o código.** Exportar o original em vez do editado seria errado — perderia as anotações, que são o trabalho de perícia. Incluir ambos no ZIP foi considerado e recusado. O comportamento atual mantém-se: o ZIP leva o que se vê.

Ajustadas as três afirmações afetadas — a lista do `§5.7`, a garantia da seção probatória, e a descrição do `generateZIP` no `agents.md §7`, que agora registra explicitamente que a função nunca lê `origBlob`. Acrescentado um `AVISO CRÍTICO` na seção probatória com a consequência prática: **o original de uma imagem editada não é recuperável por nenhuma via da interface**, por isso quem precise de integridade pixel-a-pixel precisa exportar o ZIP **antes** de editar.

**`agents.md §1.2` exibia o padrão de regex que a D40 eliminou (D48):** a nota «Proteção de colisão do regex» dava como exemplo `/const TOKEN_MAIN_COLOR\s*=\s*'[^']*'/` — exatamente o padrão que mata o artefato na segunda geração de export, e que o aviso crítico da `§1.3`, **27 linhas abaixo**, declara «sempre errado aqui». O documento contradizia-se dentro da mesma seção de leitura obrigatória, e o lado errado era o que um agente lê primeiro.

A D40 corrigiu o código e acrescentou o aviso na `§1.3`, mas não olhou para o exemplo da `§1.2`. Mesma classe da D30 e da D42: corrigir onde se procurou, não onde não se procurou. Verificado por comparação mecânica — o exemplo da doc e a regex do `exportFile` são agora byte a byte idênticos, e não resta nenhum outro exemplo com o padrão antigo na documentação.

**`README §8` — «preserva o PNG original intacto» era ambíguo (D49):** a quarta auditoria classificou esta frase como `Alto`, por contradizer a D44. **Testado e rebaixado para `Baixo`.**

A frase vive na linha sobre **transparência**, contrastando PDF (que achata com fundo branco) com ZIP. Medido com um PNG de 20.000 pixéis transparentes: sem anotar, o ZIP devolve o arquivo **byte a byte idêntico**; depois de anotar, o `origBlob` continua preservado e igual ao original, e **a transparência sobrevive ao re-encode** (19.754 pixéis com alfa 0). O que a frase afirma no seu contexto — ZIP não achata a transparência — é verdade, e continua verdade em imagens editadas.

O resíduo legítimo era a palavra «intacto», ambígua quanto a bytes. Reescrita para declarar as duas coisas separadamente: a transparência preserva-se sempre; a igualdade byte a byte só em imagens não editadas. Fica registrado que a classificação `Alto` foi testada antes de ser aceite — a auditoria leu a frase fora do contexto em que ela vive.

**`validate.sh` — elimina a fragilidade que a D46 deixou (D47):** a D46 resolveu o furo cortando a linha em `A distinção é técnica`. Funcionava, mas acoplava o check a uma frase editorial: se alguém reescrevesse essa frase, o corte deixava de acontecer e o check **regressava em silêncio** ao comportamento defeituoso da D41 — voltaria a deixar passar a remoção de `Rotação`. Mesmo padrão que já mordeu três vezes: procurar num âmbito que contém texto irrelevante.

**Corrigida a estrutura, não o parser.** A linha do `README §5.3` foi dividida: a enumeração fica sozinha, e a explicação passou para a linha seguinte, indentada como sub-item. O check deixou de precisar de recortar seja o que for — lê a linha e ela contém apenas a lista.

Para a fragilidade não voltar por outra via, o check passou também a **verificar a estrutura**: se a prosa reaparecer na linha da enumeração, falha com `Linha das ferramentas tem prosa misturada (mover a explicacao para a linha seguinte)`. A degradação silenciosa converteu-se em falha alta com instrução.

Verificado com cinco mutações: intacto (PASS), sem `texto` (FAIL), sem `Rotação 90°` (FAIL), sem `Crop` (FAIL), e prosa refundida na mesma linha (FAIL, com a mensagem estrutural).

**`validate.sh` — o check de ferramentas ainda tinha um furo (D46):** a D41 restringiu a busca à linha que enumera as afordâncias, resolvendo o caso de `texto`. Mas a linha continua, depois da enumeração, com prosa explicativa que **repete termos**: «…a distinção é técnica: as 7 ferramentas são valores de `annTool`… **a rotação** executa e termina». Resultado: remover `— e **1 ação**, Rotação 90°.` da enumeração continuava a dar `[PASS] (8/8)`.

Foi o mesmo defeito da D29 reintroduzido à escala da linha — procurar num âmbito que contém texto irrelevante que casa. Encontrado pela quarta auditoria, que testou exatamente essa mutação.

**Correção:** a linha passa a ser cortada em `A distinção é técnica`, restringindo a busca à enumeração propriamente dita. Verificado com quatro mutações — intacto (PASS), sem `texto` (FAIL), sem `Rotação 90°` (FAIL), sem `Crop` (FAIL) —, cada uma a acusar o termo correto.

**Ordem dos itens deixava de ser determinística após apagar (D45):** os quatro lugares que atribuem `order` — `captureImg`, `captureDoc`, `restoreImg`, `restoreDoc` — usavam `arr.length`. Mas `delImg`/`delDoc` fazem `splice` do array **sem renumerar os restantes**, por isso o `length` volta a coincidir com um `order` que ainda existe.

Com A(0), B(1), C(2), apagar o B deixa `length = 2` — e tanto restaurar o B como **capturar uma imagem nova** atribui `order = 2`, colidindo com o C. O `loadSession` ordena por `a.order - b.order`, e o empate resolve-se de forma diferente da ordem que estava na tela: **a ordem mudava sozinha ao reabrir a sessão**, e o PDF/ZIP exportado seguia a que estivesse em memória.

**Reproduzido em navegador real** antes da correção: grade em `imagem-1, imagem-3, imagem-2`; após recarregar, `imagem-1, imagem-2, imagem-3`. No IndexedDB, `imagem-2(order=2)` e `imagem-3(order=2)`.

O gatilho mais provável não é apagar+restaurar — é **apagar e colar outra imagem**, que é rotina. E os documentos tinham exatamente o mesmo defeito.

**Correção:** helper `nextOrder(arr)` que devolve `max(order) + 1`, usado nos quatro lugares. Escolhido em vez de renumerar no delete por duas razões: renumerar exigiria N escritas separadas, **não atómicas** (`idbPut` não agrupa), e uma falha a meio — o modo de falha mais documentado desta app é esgotamento de quota — deixaria exatamente as ordens duplicadas que se pretendia corrigir; e o custo de apagar um item passaria a ser proporcional ao tamanho da sessão. O `max+1` escreve **um** registro e nunca colide.

As ordens ficam esparsas (`0, 3, 2, 4` no teste), o que é inofensivo: o `sort` não se importa com lacunas, e o motor de reordenação já renumera densamente (`obj.order = i`) a cada arrasto, por isso qualquer lacuna desaparece no primeiro reordenamento.

**Verificado:** com o cenário completo — apagar do meio, restaurar, e capturar uma quarta imagem — zero ordens duplicadas, e a ordem passou a ser idêntica antes e depois de reabrir a sessão.

**Quine — o re-export produzia um arquivo morto quando um token continha apóstrofo (D40):** as 11 regexes de substituição de tokens de texto no `exportFile` usavam `'[^']*'`, padrão que **para no primeiro apóstrofo mesmo quando escapado**. O `sanitizeForQuine` escapa corretamente (`'` → `\'`), por isso a **primeira** geração saía válida; mas ao re-exportar a partir dela, a regex encontrava o `\'` dentro da string e cortava a declaração a meio.

**Reproduzido de ponta a ponta em navegador real**, com o `exportFile` da própria aplicação. Com o rodapé `Perícia d'Almeida - {YEAR}`:

| | Antes da D40 | Depois |
|---|---|---|
| Geração 1 | viva, rodapé correto | viva |
| Geração 2 | **morta** — `SyntaxError`, zero funções globais | viva |
| Geração 3 | — | viva |

A declaração corrompida era `const TOKEN_FOOTER_TEXT = 'Perícia d\'Almeida - {YEAR}'Almeida - {YEAR}';`. Por ser erro de sintaxe no parse, o bloco `<script>` inteiro não compilava: nem as funções declaradas antes do ponto de falha existiam — pior que a D25. O sintoma visível era o rodapé mostrar o valor **padrão** em vez do configurado, sinal de que o `applyTokens` nunca correra.

**Correção:** as 11 regexes passaram a `'(?:[^'\\]|\\.)*'`, que consome pares escapados como unidade. Verificado com apóstrofo isolado, barra invertida, ambos combinados, barra no fim da string e `{YEAR}` — todos sobrevivem a duas gerações com o valor exato preservado.

**Idade:** o padrão `'[^']*'` existe desde que há substituição de tokens. A cadeia de re-export nunca foi testada com um valor que contivesse apóstrofo — e o `agents.md §1.3` afirmava explicitamente que este caso funcionava, dando `O'Brien Tools` como exemplo. Funcionava uma geração. A nota foi corrigida com o aviso de que `'[^']*'` é sempre errado neste contexto, precisamente por passar em qualquer teste que exporte só uma vez.

**Export User produzia um arquivo que não inicializava (D25):** o artefato gerado pelo Export User — a cópia distribuída aos usuários finais — nunca chegou a funcionar. `exportFile(isUser=true)` remove os blocos `ADMIN_BUTTONS`, `ADMIN_EDIT`, `ADMIN_JS` e o do modal de export, mas o JavaScript que referencia esses elementos permanecia sem guarda em quatro pontos do arranque. O primeiro, `$('export-overlay').addEventListener(...)`, está em nível de módulo: `getElementById` devolvia `null`, o `TypeError` abortava o IIFE inteiro e `init()` nunca era chamado.

**Sintoma para o usuário final:** a interface renderizava por completo — logo, painéis, botões, e a barra de estado a dizer «Pronto» —, mas nada respondia. Sem base de dados, sem captura, sem export, sem erro visível. Pior do que uma página em branco, porque não sinalizava a avaria.

**Idade do defeito:** testando o artefato podado em cada versão histórica, aborta em **V11, V14, V15, V17, V18, V20, V21, V22, V23, V24 e V25**. Nunca funcionou. Na V11 abortava noutro ponto (`$('vb-overlay')`), por isso a classe de defeito é anterior.

**Correção:** guardas de nulo nos quatro pontos, com estratégias diferentes conforme o contexto. `initVbSync()` e `initAdminGate()` recebem *early return* — são inteiramente admin, e sem os elementos não há nada a instalar. `applyTokens()` **não** pode ter early return: as escritas em `cfg-*` estão intercaladas com trabalho de que o usuário final depende (`sysColors`, `updateThemeColor()`, placeholders dos campos de sessão, rodapé), e sair cedo deixaria a app sem tema nem rótulos — por isso os três grupos de campos foram guardados individualmente com `_vbPresente`. Os handlers de `#export-overlay` e `#vb-overlay` recebem guarda local.

**Por que passou 15 versões despercebido:** o `validate.sh` valida o arquivo de administrador, nunca o produto do export; e a sintaxe do artefato podado é válida, por isso até um check de sintaxe passaria — o defeito só aparece ao resolver IDs contra o DOM já podado. O checklist manual (`agents.md §11 Parte B`) manda verificar «Export User → o arquivo abre sem erros no console», mas exige gerar o artefato e abri-lo, passo que não era executado.

**Guard contra regressão:** novo check #27 no `validate.sh`. Aplica os mesmos 4 regex e avalia o JS num shim de DOM. É **comparativo** — só falha se o User abortar e o Admin não —, o que elimina falsos positivos de IDs criados em runtime e denuncia um shim defeituoso em vez de o deixar passar. Teria apanhado isto na V11.

**ZIP — colisão de nomes por maiúsculas/minúsculas (D26):** `dedupeZipName` usava um `Set` com comparação sensível a maiúsculas. Imagens e documentos são deduplicados a montante em **namespaces separados** (`images` contra `docs`), mas compartilham **um único namespace** dentro do ZIP — logo uma imagem com legenda `Relatorio` e um documento chamado `relatorio.png` entravam ambos, como entradas distintas. Ao extrair no Windows ou no macOS, que são case-insensitive, um sobrescreve o outro ou a extração falha. Numa ferramenta cujo caso de uso declarado inclui recolha de provas, isso é perda silenciosa de evidência no momento da entrega. A deduplicação passou a usar chave em minúsculas, preservando a caixa original no nome exportado. Fecha a invariante que o `agents.md §3` já exigia para toda a deduplicação — e que era cumprida em todos os outros pontos (`captureImg`, `captureDoc`, `setLabel`, `setDocName`, `restoreImg`, `restoreDoc`) menos neste.

**ZIP — nomes de documento com caracteres inválidos no Windows (D27):** `safeDocName` neutralizava travessia de path mas não removia `< > : " | ? *`, que o Windows não aceita em nome de arquivo. Documentos capturados do sistema já trazem nomes válidos, por isso o vetor era o **renomear dentro da aplicação**: escrever `relatorio:final.txt` gerava uma entrada de ZIP que o Explorer não extrai. As legendas de imagem nunca sofreram disto, porque `cleanLabel` opera por lista branca — era uma assimetria entre os dois caminhos de nomeação, e o `README §5.7` já justificava a remoção para as imagens com um argumento que se aplicava igualmente aos documentos. Acrescentada a remoção desses caracteres, dos caracteres de controle, e de pontos ou espaços finais (que o Windows trunca silenciosamente). Espaços internos e hífens são preservados — não regridem a D21 nem os sufixos de deduplicação.

**Quine — token com `<script>` corrompia o arquivo exportado (D28):** `sanitizeForQuine()` escapava `\`, `'`, `\r`, `\n` e os 8 marcadores de bloco, mas não tratava sequências `<script` nem `</script`. Como os valores de token são injetados como strings JS **dentro** do `<script>` inline do artefato, um rodapé ou título que contivesse essas sequências — plausível ao colar de um trecho de código — terminava o elemento script e produzia um export estruturalmente corrompido, sem qualquer aviso. Violação silenciosa do Contrato 2 («o arquivo consegue copiar-se a si próprio»).

Neutralizado com `\x3C` no lugar do `<`, nas duas formas (abertura e fecho). Escapar apenas o `</script` não bastava: pelo spec do HTML, um `<script` no corpo do script leva o parser ao estado *double-escaped*, no qual o `</script>` verdadeiro deixa de fechar o elemento. Em runtime o valor volta a ser o texto original, por isso o rodapé continua a mostrar exatamente o que foi escrito. O `README §10` afirmava proteção geral dos marcadores; era verdade para os 8 marcadores, incompleta como garantia.

**`validate.sh` — check de ferramentas não testava o que a doc afirmava (D29):** o `agents.md §10` descrevia o check como «confirma que as 7 ferramentas estão documentadas», mas a lista testada era `Rotação, Crop, selecionar, traço livre, retângulo, círculo, seta` — sete itens que **não** são os sete do enum `annTool` (`select|rect|circle|arrow|free|text|crop`): incluía `Rotação`, que é botão de ação e não valor de ferramenta, e **omitia `texto`**. A ferramenta de texto — a mais complexa do motor, alvo de toda a V24, com multilinha e WYSIWYG — podia desaparecer do README sem que a validação acusasse, e o script reportava `(7/7)` a dar por coberto algo que não estava. Lista corrigida para as 8 afordâncias reais da interface, agora com `texto` incluída, e a contagem exibida passou a ser derivada da lista em vez de estar hardcoded — não volta a divergir ao acrescentar ou remover uma entrada.

**Documentação — cinco afirmações do `agents.md` que o código contradizia (D30):** as duas auditorias convergiram no mesmo padrão: o defeito dominante deste repositório não é código errado, é documentação que afirma comportamento inexistente. Como o projeto instrui agentes a tratar o `agents.md` como fonte de verdade («Leia a Seção 0 e a Seção 1 antes de qualquer outra coisa»), cada afirmação falsa é uma instrução de manutenção defeituosa — capaz de levar um agente a «corrigir» código correto para o alinhar com doc errada. Todas as cinco foram verificadas contra o código antes de reescritas; cada correção registra o que se afirmava antes, para que a deriva fique rastreável.

- **§6, esgotamento de quota:** dizia que «a aplicação falha silenciosamente na interface». O banner existe desde a correção D9 (commit `9c19594`), é injetado em runtime por `showQuotaBanner()` a partir de `idbTx`/`idbDelBatch`, e a `§2.2` do próprio documento já o listava no z-index `99999`. Contradizia o `README §8` e a si mesma.
- **§7, `capturePristine()`:** dizia «Apenas em `exportFile()`». É chamada uma vez em `boot()`; o `exportFile` apenas lê `PRISTINE_HTML`. O diagrama do `README §13` sempre esteve correto.
- **§6, campo `exported`:** dizia que «passa a `true` quando `exportFile()` é chamado». A string ocorre **uma única vez** no arquivo, em `createSession()`, com valor `false`. Nunca houve lado de gravação.
- **§7, `pointercancel`:** dizia «repõe o item na posição original sem persistir alterações». Está registrado com o mesmo handler do `pointerup`. Só é verdade para gestos que nunca ativaram o arrasto; num arrasto ativo, persiste a nova ordem com `idbPut`. Documentados agora os dois ramos.
- **§3.1, numeração `#000N`:** dizia «ordem de criação absoluta — não a posição atual na lista». É exatamente a posição entre as sessões existentes (`findIndex + 1`), sem contador persistido — apagar uma sessão antiga renumera as seguintes.

**Documentação — `TOKEN_MAX_IMG_DIMENSION`, taxonomia de ferramentas e decisões D7/D8 (D31):**

- **`TOKEN_MAX_IMG_DIMENSION`** — o `design-tokens.md` afirmava que a imagem era «redimensionada antes de ser armazenada» e o `README §9` recomendava o token como forma de prevenir perda de dados por quota. Ambas falsas: `captureImg()` grava o blob original, e o token é lido num único ponto, `imgToJPEG()`, chamada só por `generatePDF()`. Um administrador que o configurasse para reduzir consumo de disco não obtinha redução nenhuma e continuava exposto à perda que o conselho pretendia evitar. **Corrigida a documentação, não o código:** redimensionar na captura destruiria o original de forma irreversível, e numa ferramenta de recolha de provas isso é perda de evidência. Decisão do proprietário. As três menções (tabela de tokens do `README §6.4`, resolução de problemas do `§9`, e `design-tokens.md`) passaram a declarar que o token afeta apenas o PDF.
- **Taxonomia das ferramentas de anotação** — o `README §5.3` dizia «8 ferramentas» e incluía a Rotação 90°; o enum `annTool` tem 7 valores e não inclui rotação. Reescrito como «8 botões: 7 ferramentas + 1 ação», com a distinção técnica explicada — ferramenta fica ativa até se escolher outra, ação executa e termina. Resolve a divergência entre `README`, `agents.md §9` e o check do `validate.sh`.
- **Acessibilidade** — o cabeçalho «Estado atual (V25)» passou a «Estado avaliado na V25 (não reavaliado desde então)». Mudá-lo para V26 no bump alegaria uma reavaliação que não houve.
- **Decisões D7 e D8** registradas no `agents.md §13`: apagar sessão sem confirmação, e Escape a descartar anotações. Ambas foram levantadas como achados nas auditorias e **confirmadas como intencionais pelo proprietário**. Ficam documentadas com justificação para não voltarem a ser reportadas como defeito — e com a nota de que não devem ser alteradas sem aprovação.

**Banner de armazenamento indisponível alinhado ao de quota (D32):** existem **dois** banners críticos — `showQuotaBanner()` (quota esgotada) e `showStorageBanner()` (IndexedDB inacessível, ex.: janela privada). A D23 corrigiu apenas o primeiro e não reparou que tinha um gémeo, por isso este manteve o emoji ⚠️, o travessão e `font-weight:600` em toda a linha. Agora seguem a mesma estrutura — diagnóstico em `<strong>`, hífen simples, consequência, remédio — e o mesmo vocabulário («gravadas», o verbo que a interface usa no estado «Gravado»):

| | Texto |
|---|---|
| Quota | **Armazenamento cheio** - as capturas deixaram de ser gravadas. Exporte agora (PDF ou ZIP) e apague sessões antigas no histórico. |
| Indisponível | **Armazenamento indisponível** - as capturas não serão gravadas. Verifique se o navegador está em modo privado ou com restrições de armazenamento. |

A diferença de tempo verbal é deliberada e informativa: «deixaram de ser gravadas» descreve gravação que existia e parou; «não serão gravadas» descreve gravação que nunca chega a acontecer. Montagem passou a `createElement`/`createTextNode`, sem `innerHTML`. O banner de armazenamento indisponível ficou, **nesta iteração**, sem botão de fechar, ao contrário do de quota — a condição é permanente para a sessão e não há ação que a resolva sem reabrir o navegador noutro modo. ⚠️ **Estado superado dentro da própria V26:** a D34, mais abaixo nesta seção, acrescentou-lhe o mesmo ✕. Quem consultar só esta entrada fica com informação errada sobre o estado atual. (D56)

**Documentação — cores literais declaradas como exceções (D33):** nova seção `design-tokens.md §2.1` a listar as cores escritas como literais no HTML, com a justificação de cada uma. ⚠️ **Esta entrada dizia «todas as cores» e era falsa** — a seção cobria 5 categorias e o código tinha 9. Corrigido na D51, com a lacuna medida e um comando de verificação para impedir que se repita. **Sem alteração de código nem de pixel.** O motivo é cortar um ciclo: as duas auditorias desta versão reportaram estas ocorrências como violação do contrato de Design Tokens, e qualquer auditoria futura repetiria — um `grep` por `background:#` não distingue intenção de esquecimento.

A investigação mostrou que a maioria **não é violação nenhuma**. A paleta de anotação não é cor de interface, é **dado**: o valor é gravado dentro do objeto de anotação no IndexedDB e reutilizado para redesenhar a forma, por isso uma `var()` ficaria persistida como texto no banco. As cores do `SysLogger` vivem em strings de `console.log('%c…')`, e o console do DevTools não resolve custom properties. Restavam os banners (`#b91c1c`, sem token próprio) e o `#ann-cancel` — este último notável por o botão adjacente `#ann-save` usar `var(--color-green)`, o que expõe a inconsistência de escrita, ainda que o resultado renderizado seja idêntico ao do token. **Ambos mantidos por decisão do proprietário**, agora com o porquê registrado.

A tabela fecha com a regra para quem editar depois: cor literal nova fora da lista é violação; se for necessária, acrescenta-se a linha com justificação.

**Banner de armazenamento indisponível ganhou botão de fechar (D34):** o banner é `position:fixed` em `top:0` e cobre **43,6px** — o suficiente para esconder por completo o logo, o alternador de tema e o botão de histórico, medido no navegador. O de quota tem ✕ e permite recuperar esse acesso; este não tinha, por isso a barra de topo ficava obstruída **durante toda a sessão, sem saída**.

A justificação anterior — «a condição é permanente, não há ação que a resolva» — explica por que não há remédio a sugerir, mas não justifica tornar a obstrução irremovível. São coisas distintas: o aviso continua impossível de **ignorar** (aparece a cada abertura, em vermelho, no topo), e deixa de ser impossível de **remover** depois de lido. Acrescentado o mesmo ✕ do banner de quota — 24×24, confirmado idêntico por medição —, e o banner passa de 43,6 para 48px pela mesma razão que o outro.

**Acessibilidade — os dois primeiros atributos ARIA do produto (D35):** o levantamento mostrou que o `capture-engine.html` tinha **zero** `role`, `aria-label`, `aria-live` ou `aria-hidden`. A lacuna não era pontual nos banners — era total. Acrescentados `role="alert"` aos dois banners críticos e `aria-label="Fechar aviso"` aos respectivos botões ✕ (que continham apenas o glifo, sem nome acessível).

O critério para parar aqui e não ir mais longe: os banners são as **únicas** mensagens que aparecem sem ação do usuário e que sinalizam risco de perda de dados. Sem `role="alert"`, um leitor de tela não os anuncia — o usuário não sabe que as capturas deixaram de ser gravadas. É o ponto de maior retorno por atributo em todo o produto. Qualquer coisa além disso seria uma passagem completa de acessibilidade, que é trabalho de outra dimensão.

O `README` foi atualizado para declarar **exatamente** o que existe — uma tabela com os dois `role` e os dois `aria-label`, e a frase «nenhum outro elemento da interface tem marcação ARIA. Isto não é um esforço de acessibilidade — é a cobertura mínima do único ponto onde a ausência dela custa dados ao usuário». A honestidade da declaração de acessibilidade é um ponto forte do projeto e não podia ser diluída por uma melhoria parcial.

**Documentação — apagar sessão é irreversível e não estava avisado ao usuário (D36):** a decisão D7 (sem diálogo de confirmação, coerente com as zero chamadas a `confirm()` em todo o produto) ficou registrada no `agents.md §13`, que é documentação **interna para quem desenvolve**. O `README` — o documento que o usuário final lê — não continha aviso nenhum. A seção da Lixeira descrevia a rede de segurança para itens sem esclarecer que ela **não cobre sessões**: apagar uma sessão remove-a com todo o conteúdo, incluindo o que estava na lixeira dela, sem confirmação e sem forma de desfazer. Acrescentado o aviso no formato `AVISO CRÍTICO` do projeto, com a recomendação de exportar antes. Nenhuma alteração de comportamento — a D7 mantém-se.

**Documentação — pontos de maior risco de regressão listados (D37):** as 14 funções acima do limiar de complexidade que o próprio projeto definiu (`initReorder` 47, `annSetTool` 34, `initVbSync` 29, `annShowTextInput` 29, `initClipboard` 28, `applyTokens` 26…) só eram visíveis a quem corresse o `validate.sh`. Passaram a estar tabeladas no `agents.md §10`, extraídas da saída real do script e não escritas de memória.

Não é uma lista de defeitos — o próprio script classifica estes avisos como não-bloqueantes, e continuam a sê-lo. É o mapa de onde uma edição tem maior probabilidade de partir algo, e a sua utilidade ficou demonstrada nesta versão: as divergências entre código e documentação encontradas nas auditorias concentraram-se **nestas mesmas funções**. Um agente que edite `initReorder` sem saber que é o ponto mais denso do arquivo corre risco desproporcionado.

Acompanha a nota de que a heurística conta pontos de decisão e não complexidade percebida — ordena risco relativo, não emite veredicto de qualidade — e a instrução de regenerar a tabela após alterações significativas.

**Documentação — limites do motor ZIP declarados (D38):** `buildZIP` escreve o formato ZIP clássico, sem ZIP64: a contagem de entradas no EOCD usa `u16(files.length)` e os tamanhos e deslocamentos usam `u32`. Os limites reais são portanto **65.535 arquivos** e **~4 GB** por arquivo e no total. As funções `u16`/`u32` aplicam máscaras (`v & 0xFF`, `(v >> 8) & 0xFF`…), por isso um valor acima do limite **trunca em silêncio**: o ZIP seria gerado e baixado, mas corrompido, sem erro na interface nem no console.

A probabilidade é baixa — a memória do navegador esgota-se ao montar o pacote muito antes de se atingirem esses números. Fica declarado na seção de Limitações precisamente por a falha ser silenciosa, que é o critério que a seção existe para cobrir. Nenhuma alteração de código: implementar ZIP64 não se justifica para um limite que a plataforma torna inalcançável.

**Checklist — prova de vida obrigatória do Export User (D39):** o `agents.md §11 Parte B` já mandava abrir a cópia exportada, mas todos os seus itens verificavam o que devia estar **ausente** — botões de admin, Visual Builder, logs no console. **Um artefato morto satisfaz os três trivialmente.** Foi exatamente assim que a D25 sobreviveu 15 versões: o checklist era cumprido por um arquivo que não funcionava.

Substituído por um procedimento de 7 passos que não pode ser satisfeito por um arquivo inerte, com dois passos de **presença** que são o núcleo: colar uma imagem e confirmar que aparece na grade, e escrever no campo User, recarregar, e confirmar que a sessão está no histórico. Acompanha a explicação de por que a inspeção visual não basta — no defeito D25 a interface renderizava por completo, incluindo a barra de estado a dizer «Pronto», porque isso é HTML estático; só a interação revela que nada está ligado.

Acrescentado também um aviso no `§12` (Protocolo de Version Bump), que é onde se olha ao fechar uma release: nenhuma versão está pronta sem esta prova. E a nota de que o novo check #27 do `validate.sh` apanha esta classe de defeito automaticamente, mas cobre apenas código síncrono de nível de módulo — `init()` é `async` e não corre nesse ambiente, por isso **não substitui** o teste manual.

**`validate.sh` — contador de checks desfasado (D24):** o script tem um mecanismo de autoconsistência (`CHECKS_NUMERADOS`) que compara o número de checks implementados com o número declarado no `agents.md §10` e emite `[WARN]` se divergirem. Ao introduzir o check #26 na D21, o `agents.md` foi atualizado para 26 mas o contador ficou em 25, por isso o repositório em estado limpo passou a emitir `[WARN] Contagem de checks em agents.md desfasada (doc=26, real=25)`. Contador alinhado. **Como passou despercebido:** as verificações da própria D21 filtraram os `[WARN]` para reduzir ruído — o aviso caiu exatamente no filtro que o deveria ter mostrado.

---

## [V25] - 2026-06-06

- Mobile: desenho por toque via Pointer Events + touch-action:none no canvas de anotação
- Mobile: scroll lock em todos os modais fullscreen (imagem, documento, Visual Builder, sidebar)
- Mobile: botões de apagar e restaurar sempre visíveis em dispositivos touch (@media hover:none)
- Mobile: toolbar de anotação em 3 linhas responsivas
- Código: comentários de seção HTML padronizados para maiúsculo
- Visual: logo Símbolo SVG theme-aware (sem caixa, currentColor) + PWA completo (favicon SVG, apple-touch-icon, manifest com ícones base64) + cor de destaque #e86b2e (laranja)

Anotação iterativa: motor de interação enriquecido com suporte completo a seleção, edição, redimensionamento, movimento e um novo modelo de histórico (undo/redo).

### Adicionado

**Motor de Seleção e Edição (Anotação)** — agora é possível selecionar, mover, redimensionar e apagar anotações previamente desenhadas. A ferramenta "Selecionar" (ativa por padrão ao abrir anotações existentes) permite clicar numa forma para exibir uma caixa de seleção sólida e fina com quatro alças de redimensionamento e um botão de exclusão (✕). Suporta redimensionamento bidirecional contínuo (incluindo redimensionamento visual contínuo de texto). O ✕ e a tecla `Delete` apagam o item atual.

**Edição de Propriedades Pós-Desenho** — com uma anotação selecionada, os botões da barra de ferramentas alteram diretamente o objeto em vez de apenas mudar o próximo traço. Os botões −/+ ajustam a espessura ou tamanho de fonte, e a paleta altera a cor atual. Os níveis de espessura foram expandidos para seis opções: `[1, 2, 4, 6, 8, 12]`.

**Polimentos de UX (Anotação)** — o botão direito do mouse permite agarrar e mover anotações em qualquer ferramenta (sem desenhar, suprimindo o menu nativo). O ícone "T" fica na cor de destaque (accent) quando a ferramenta de texto está ativa OU quando uma anotação de texto encontra-se selecionada (`.ann-txt-selected`). A seleção anterior limpa automaticamente ao confirmar ou trocar para texto.

**Rotação de imagem 90°** — Novo botão "90°" na toolbar do editor. Rotação não-destrutiva em incrementos de 90°: `origBlob` permanece intacto e na orientação original; o campo `rotation` (0|90|180|270) registra o desvio no IndexedDB. As coordenadas das anotações existentes são recalculadas matematicamente para acompanhar a rotação.

**Recorte de imagem (Crop)** — Nova ferramenta de crop no editor com máscara escurecida (60%) e 4 alças em "L" nos cantos. Não-destrutivo: o recorte é guardado como `cropBox` no IndexedDB sem alterar `origBlob`. Ao reabrir a ferramenta, o canvas expande para a imagem original com a caixa a marcar o recorte anterior, permitindo reajustar ou recuperar áreas cortadas. As coordenadas das anotações são ajustadas em tempo real.

### Modificado

**Refinamento de Ícones PWA e Favicon — impacto: coerência visual e fundo isolado**
- O SVG do `<link rel="icon">` teve a sua caixa de fundo removida e *viewBox* aumentada, adaptando agora a cor do ícone (`#000000` ou `#ffffff`) aos temas claro e escuro do sistema operativo.
- O fundo embutido dos ícones PWA no `manifest.json` e do `apple-touch-icon` foi convertido do antigo cinzento (`#1a1a1a`) para preto puro (`#000000`), preservando rigorosamente a transparência original nos cantos exteriores e a suavização nas arestas da forma.
- Valor de `theme_color` e `background_color` globais (HTML e manifest) fixados em preto puro (`#000000`) para imersão nativa em PWA.

**Aba Visual (Anotação)** — Adicionada uma barra vertical (`|`) na barra de ferramentas do modo edição, separando os botões de ferramentas de desenho dos botões de acções estruturais (Rodar 90° e Recortar).

**Desfazer e Refazer (Modelo Snapshots de Estado)** — o sistema de undo/redo foi integralmente reescrito. Substitui a antiga pilha única baseada em eventos (que causava bugs de ordem ao intercalar ações) por um modelo de snapshots completos com dupla pilha (`annUndoStack` / `annRedoStack`, teto de 50). Toda mutação altera a fonte única (`annHistory`). Ações contínuas de mover/redimensionar só persistem se houve mudança efetiva (flags `annDragDirty` / `annResizeDirty`). Ao reentrar numa imagem salva, o histórico é "semeado" iterativamente, permitindo desfazer todas as ações até revelar a imagem original sem anotações.

**Logótipo e Favicon (V25, sessão 2026-06-10)** — O SVG do logo foi substituído pela variante Símbolo: sem caixa de fundo, quatro cantos em L preenchidos (`fill`) em vez de traços (`stroke`), com `fill="currentColor"` nos 3 cantos neutros e `fill="url(#ce_accent)"` no canto inferior direito (gradiente verde→amarelo). O CSS de `#tb-brand-icon` deixou de ter `background`, `border-radius` e `overflow`. Adicionadas duas regras de theming: `color: #ffffff` em dark mode (padrão) e `color: #1a1a1a` em `body:not(.dark)`, para que o logo use `currentColor` e adapte-se automaticamente ao tema activo. O favicon no `<head>` foi atualizado para o novo SVG. Adicionados `<link rel="apple-touch-icon">`, `<link rel="manifest">` com ícones e manifest embebidos como data URI (zero arquivos externos), `<meta name="theme-color">` e `<meta name="msapplication-TileColor">`.

**Cor de destaque `--accent`** — valor final ajustado para `#e86b2e` (laranja suavizado -10% em relação ao `#e65616` inicial), aplicado em `--accent` e `TOKEN_MAIN_COLOR`. `--accent-hover` atualizado de `#0284c7` para `#d4450f`. Cor hardcoded em `#ann-text-input::selection` (2 ocorrências) atualizada para `rgba(232, 107, 46, 0.32)` em consistência.

### Corrigido

**Export — prefixo `SESSAO-SEM-TITULO` removido do nome do arquivo (D22):** sessões sem título produziam arquivos como `SESSAO-SEM-TITULO-13h29m-16-ago-2026.zip`. Eram 17 caracteres de prefixo constante antes da única parte que distinguia um export do outro — justamente a que o Explorer trunca primeiro em colunas estreitas. O nome também divergia da própria interface, que já identifica sessões sem título como `#0001` no histórico. **Correção:** `buildFilename()` deixou de ter o fallback; o prefixo passou a ser opcional e o hífen aba acompanha-o, produzindo `13h29m-16-ago-2026.zip`. O timestamp já identifica o export unicamente. Sessões **com** título mantêm o formato anterior sem qualquer alteração (`JOAO-PC001-13h29m-16-ago-2026.zip`), e o export do Quine — que passa o título da app via `baseName` — continua a gerar `CAPTURE-ENGINE-14h22m-11-jun-2026.html`. O segundo ramo de fallback (para nomes esvaziados pela sanitização, ex.: título só com pontuação) foi eliminado por ter deixado de ter função: cai agora no mesmo caminho de prefixo vazio.

**Banner de quota — texto e botão de fechar (D23):** o aviso de armazenamento esgotado dizia «novas capturas não estão sendo salvas», gerúndio PT-BR que divergia do vocabulário da própria interface — o estado de gravação chama-se «Gravado» e o `README` descrevia o mesmo evento com a construção PT-PT «não estão a ser guardadas». Três formas para o mesmo conceito. Texto reescrito para português neutro e alinhado ao verbo que a interface já usa: **«Armazenamento cheio - as capturas deixaram de ser gravadas. Exporte agora (PDF ou ZIP) e apague sessões antigas no histórico.»** Sem emoji: o sistema de iconografia do projeto é SVG inline, e o ⚠️ era a única peça fora dele, com renderização dependente do sistema operacional. A aba é hífen simples, não travessão. Encurtou de ~150 para ~124 caracteres, o que reduz a quebra de linha em telas estreitas. O diagnóstico passou a `<strong>` e o restante a peso normal (o banner inteiro era `font-weight:600`, por isso nada se destacava); a montagem usa `createElement`/`createTextNode`, sem `innerHTML`. Paráfrase do `README §8` alinhada ao novo texto.

O botão ✕ era um retângulo deitado de ~28×22px: não tinha dimensões definidas, e o tamanho resultava do glifo mais `padding: 4px 10px` — assimétrico por construção. Agravado por `<button>` não herdar `font-size` do pai, usando a métrica padrão do navegador. Corrigido com `width`/`height` de 24px, `padding:0`, `font-size` explícito e centragem por `inline-flex`, dando um quadrado perfeito com o mesmo raio de canto. O banner cresce ~4px em altura.

Sobreposição do banner sobre a barra de topo **mantida por decisão do proprietário** — é um aviso que não deve poder ser ignorado. As cores (`#b91c1c` / branco) também foram mantidas por decisão, apesar de continuarem hardcoded fora do `design-tokens.md`.

**ZIP — nomes com acentos saíam ilegíveis (D21):** um documento chamado `Diagnóstico Antônio.txt` aparecia dentro do ZIP como `Diagn+¦stico Ant+¦nio.txt` no Explorer do Windows e no WinRAR. **Causa:** o `buildZIP` já codificava os nomes em UTF-8 (`ENC.encode()`), mas gravava o *general purpose bit flag* dos dois cabeçalhos a zero. Pela especificação ZIP (APPNOTE.TXT §4.4.4), é o **bit 11 (`0x0800`)** que declara o nome como UTF-8; sem ele o descompressor é obrigado a interpretar os bytes como CP437/ANSI, e cada caractere acentuado — gravado em dois bytes — é desenhado como dois caracteres separados. **Correção:** o bit 11 passou a ser escrito no *local file header* e no *central directory*. Nenhum outro byte mudou: método continua STORE, CRC, tamanhos, offsets e EOCD intactos. **Impacto:** só os nomes eram afetados — o conteúdo dos arquivos sempre esteve íntegro e os ZIPs antigos continuam a abrir. Reexportar produz os nomes corretos.

Aproveitando a mesma correção, a limpeza de nomes de imagem (`cleanLabel`) deixou de remover os acentos. Antes fazia `normalize('NFD')` seguido da remoção dos diacríticos e de uma lista branca ASCII (`[^a-zA-Z0-9\-_ ]`), por isso `Diagnóstico` virava `Diagnostico` — foi por isso que a falha só se manifestava nos documentos, cujo nome não passava por essa limpeza. Agora usa `normalize('NFC')` e uma lista branca ciente de Unicode (`[^\p{L}\p{N}\-_ ]/gu`), preservando acentos e alfabetos não-latinos. A forma da regra não mudou — continua a ser lista branca —, portanto `\ / : * ? " < > |`, pontos e caracteres de controle continuam a ser removidos, e a proteção contra path traversal mantém-se (`../../etc/passwd` → `etcpasswd`).

No mesmo passo, a legenda de imagem deixou de converter espaços em hífens: `.replace(/\s+/g, '-')` passou a `.replace(/\s+/g, ' ')`. O nome do documento nunca converteu espaços, por isso o mesmo texto digitado produzia dois nomes diferentes conforme o tipo de item (`Diagnóstico-Antônio.png` contra `Diagnóstico Antônio.txt`) — divergência anterior a esta correção e não documentada em lado nenhum. Escolhido preservar o espaço nos dois, por menor surpresa: o nome do arquivo lê-se agora exatamente como o texto que se escreveu. A colapsagem de espaços repetidos e o `trim()` mantêm-se — só mudou o caractere de saída, não a normalização. Imagens e documentos passam a nomear de forma consistente.

`validate.sh` estendido a 26 checks: o novo check #26 confirma o bit 11 nos dois cabeçalhos, para que a correção não seja desfeita silenciosamente numa edição futura.

**Anotação — fundo deslocado em crop+rotação (D19):** o handler de rotação passou a transformar também a caixa de corte (antes só rotacionava as coordenadas das anotações), mantendo `o.cropBox` no espaço da base já rotacionada — a invariante que `annLoadCleanBg` assume. Estratégia não-destrutiva (Estratégia 1): `origBlob` fica intacto e o re-corte a partir do original continua possível depois de rotacionar. Cobre os dois referenciais: Caso A (em modo crop, `BH = altura da base exibida`) e Caso B (crop salvo fora do modo crop, `BH` derivado de `origBlob` — `origHeight` se a rotação for 0/180, senão `origWidth`). O snapshot de undo (`annCloneState`) passou a capturar o crop persistido (`pcrop`) e `annDoUndo`/`annDoRedo` restauram-no, mantendo `o.cropBox` coerente com `annCurrentRotation` ao desfazer/refazer a rotação. Resolve o fundo recortado da região errada ao reabrir e o caminho de corrupção de `o.blob` no re-save desse estado. Inclui ainda a correção de uma dessincronização que esta própria mudança expôs: a entrada no modo crop (`annSetTool`) passou a reconstruir a base com `annCurrentRotation` (rotação viva) em vez de `o.rotation` (guardada) — divergiam ao rotacionar várias vezes sem salvar e depois entrar no crop, deslocando o fundo. Dedupe da D18 intacta.

**Anotação/Docs — melhorias (D18):** dedupe de snapshots idênticos no undo (elimina passo de Desfazer sem efeito visível); limitação de undo/redo sobre crop/rotação pós-save documentada no README §5.3.

**Quine/Export — correções (D17):** fallback BOOT_HTML deixa de fixar dark mode; export preserva TOKEN_MAX_IMG_DIMENSION/TOKEN_AUTO_PURGE_HOURS personalizados (radios desmarcados quando o valor não é um preset).

**Documentação — correções de auditoria (D16):** tamanho do arquivo, 9 níveis de z-index documentados, rdp reatribuído a V25, durações de animação, enum `crop`; `validate.sh` estendido a 25 checks (z-index, animações, tamanho).


**Resquícios de accent azul + tile PWA (D13)** — `.drop-zone.drag-over` (5%) e `.btn-zip-cta:hover` (6%) ainda usavam `rgba(14, 165, 233, …)`, azul remanescente da migração de accent; trocados por `color-mix(in srgb, var(--accent) …%, transparent)`, que acompanha o accent automaticamente. `msapplication-TileColor` alinhado de `#1a1a1a` para `#000000` (objetivo "PWA preto", em consistência com `theme-color` e o manifest). Docs `design-tokens.md` e `agents.md` alinhados à cor accent atual (laranja). Sem alteração de lógica de app.

**Refazer (Redo) sobrevive a salvar+reabrir (D12)** — o `annRedoStack` passou a ser persistido no IndexedDB (`o.annRedoStack`), restaurado por `annActivate` e gravado por `ann-save`. Antes, a pilha de refazer ficava apenas em memória e era zerada ao reabrir, por isso o redo nunca funcionava depois de salvar. Corrigido também o caso em que desfazer o **único** desenho da imagem disparava o "reset total" do `ann-save` e apagava o redo recém-gravado — agora o reset só ocorre se `annRedoStack` também estiver vazio. Sem bump de schema IndexedDB (campo a nível de registro). **Limitação conhecida:** redo que atravessa rotação/crop é aproximado, pela mesma razão que a semeadura do undo achata `rot`/`crop`.

**Integração do Crop e Rotação no Desfazer (Undo/Redo)** — As ferramentas de corte e rotação passaram a integrar corretamente o sistema de snapshots. O motor agora deteta mudanças estruturais ao navegar no histórico (via Ctrl+Z ou botões) e recarrega instantaneamente a versão limpa (`origBlob`) com os parâmetros correspondentes de rotação e corte. Resolvido o bug onde reverter até a base ao abrir a sessão mantinha um recorte fantasma ativo.

**Prevenção da Tela Branca ("White Flash") no Carregamento** — O arquivo `index.html` (responsável pelo redirecionamento automático) foi reestruturado com CSS e script embutidos. O tema escuro (`dark mode`) é detectado de forma síncrona (verificando o `localStorage` e as preferências do sistema) antes de a página renderizar, eliminando completamente o piscar branco antes da abertura do motor.

**Performance mobile — deleção de arquivos:** eliminado freeze ao apagar múltiplos itens. `renderTrash()`, `updateCounters()` e `updateBtns()` consolidados num único ciclo com debounce de 50ms via `scheduleUIUpdate`; `triggerSave()` chamado uma única vez no fim desse ciclo. Transações IndexedDB em `deleteSessionId` e `purgeExpired` consolidadas por store em batch via `idbDelBatch` (uma transação em vez de N individuais).

**Reordenação no Mobile** — Restaurado o scroll vertical nativo em dispositivos de toque nas listas de imagens e documentos através de `touch-action: pan-y`. Um temporizador de toque longo (`LONG_PRESS_DELAY = 500ms`) foi introduzido para distinguir a rolagem da página do gesto intencional de arrastar e reordenar. Ao expirar o tempo, o scroll nativo é dinamicamente desabilitado no item (`touch-action: none`) para permitir a reordenação precisa, sendo restaurado ao final do gesto.

---

## [V24] — 2026-06-01

Ferramenta de Texto da anotação: suporte a **texto multilinha** e **redimensionamento ao vivo** do tamanho da fonte, com o texto a ficar achatado na imagem exatamente como aparece no editor (WYSIWYG — What You See Is What You Get).

### Adicionado

**Texto multilinha na anotação** — o editor de texto (`#ann-text-input`, dentro de `#ann-text-overlay`) passou de `<input type="text">` para `<textarea wrap="off">`. Agora é possível escrever **várias linhas** e o editor cresce em altura e largura à medida que se escreve (nova função `annAutosizeText()`: como `wrap="off"` não quebra linhas sozinho, mede a linha mais longa com `measureText` na fonte escalada e ajusta `width`/`height`). O render no canvas (`annDrawShape`, ramo `h.type === 'text'`) deixou de usar um único `fillText` (que ignora `\n`) e desenha **linha a linha** (`String(h.txt).split('\n')`). Foi introduzida a constante única `ANN_TEXT_LINE_RATIO = 1.3`, usada **tanto** no `line-height` do `<textarea>` **como** no canvas, garantindo que o que se vê a escrever é igual ao que fica gravado. Alinhamento vertical determinístico: a 1.ª linha é desenhada em `y1 + halfLeading`, com `halfLeading = (lineH − fontSize) / 2` e `lineH = fontSize × ANN_TEXT_LINE_RATIO`. A reedição por duplo-clique passou a testar o clique contra a **caixa completa** do texto (largura da linha mais comprida × número de linhas, com o mesmo `lineH`), permitindo reabrir o texto clicando em qualquer linha.

**Cursor da ferramenta Texto** — ao selecionar a ferramenta Texto, o cursor sobre o canvas de anotação passa de cruz (`crosshair`) para cursor de texto (`text` / I-beam), dando feedback imediato do modo ativo; volta a `crosshair` nas restantes ferramentas (definido em `annSetTool`).

### Modificado

**Enter deixou de confirmar o texto — passou a inserir nova linha** — na ferramenta Texto, removido o ramo `if (e.key === 'Enter') { e.preventDefault(); commit() }` do `onkeydown`. A confirmação acontece agora ao **clicar fora** do editor (`onblur`), ao clicar noutro ponto do canvas, ou no botão **Confirmar** (`#ann-save`). `Ctrl+B` / `Ctrl+I` e `Escape` (cancelar) mantêm-se inalterados.

### Corrigido

**Botões de tamanho −/+ fechavam o editor de texto e não redimensionavam ao vivo** — com texto em edição, clicar em `#ann-thickness-down` / `#ann-thickness-up` tirava o foco ao editor (disparando o commit) e mudava o tamanho apenas uma vez, sem refletir na caixa aberta. Corrigido aplicando o mesmo padrão já usado pelas swatches e pelos botões B/I: `mousedown` com `e.preventDefault()` quando o overlay de texto está visível (impede o blur/commit) e, no `onclick` (só no ramo `annTool === 'text'` e com o editor visível), atualização **ao vivo** do `font-size` e `line-height` do editor + reposicionamento, via `annTextLiveResize()` → `annAutosizeText()`, sem fechar. Fora do modo texto, os botões continuam a controlar a espessura do traço, sem qualquer alteração.

**Texto novo aparecia abaixo do cursor** — o ponto clicado corresponde ao **centro vertical** do cursor I-beam (`cursor: text`), mas a 1.ª linha ancorava pelo topo nesse ponto, fazendo o texto aparecer abaixo de onde se mirava. Corrigido em `annShowTextInput`: para texto novo (sem `prefill`), a âncora sobe meia linha — `canvasY -= ANN_TEXT_SIZES[annTextSizeIdx] × ANN_TEXT_LINE_RATIO / 2` (coords do canvas) — ficando a 1.ª linha **centrada** no ponto clicado, tanto no editor como no canvas (o `y1` gravado já leva o ajuste, por isso o WYSIWYG mantém-se). A reedição por duplo-clique (com `prefill`) preserva a âncora gravada, sem deslocamento.

**Ctrl+Z desfazia a anotação enquanto se escrevia texto** — o listener global de `keydown` tratava `Ctrl+Z`/`Ctrl+Y` como undo/redo da anotação mesmo com o foco no editor de texto, impedindo o desfazer nativo da digitação. Adicionado um guard: se `document.activeElement` for `INPUT`/`TEXTAREA`/`isContentEditable`, o bloco de undo/redo da anotação é ignorado (sem `preventDefault`), deixando o campo desfazer/refazer as letras nativamente. Fora de um campo de texto, o comportamento é igual ao anterior.

**Documentação** — `agents.md` §7 (`annShowTextInput` agora descreve o `<textarea>` multilinha e Enter=nova linha; `annDrawShape` o render linha a linha; nova função `annAutosizeText`), §9 (nova constante `ANN_TEXT_LINE_RATIO`) e §11 (checklist de `annDrawShape` estendida ao render multilinha); `readme.md` §5.3 (seção da ferramenta Texto: multilinha, Enter=nova linha, confirmar a clicar fora/Confirmar, resize ao vivo dos −/+).

**Documentação — auditoria universal (correções).** Após uma auditoria à documentação: documentados os motores **PDF** e **ZIP** em `agents.md` §7 (até aqui sem referência de funções); acrescentados os campos `origBlob`/`annHistory` ao esquema do `images` (`agents.md` §6 e `readme.md` §13); corrigida a descrição da anotação na `readme.md` §5.3 (de "permanente" para **não-destrutiva e reeditável**, com o original preservado); reposto o cabeçalho em falta `## 7. Segurança e privacidade` na `readme.md`; corrigida a posição do script anti-FOUC no diagrama da `readme.md` §13 (de `<head>` para logo após `<body>`); `design-tokens.md` atualizado (constante `ANN_TEXT_LINE_RATIO`, entrada `text` multilinha, afirmações subjectivas); siglas **EMA** e **FLIP** expandidas; tamanho do arquivo (~190KB → ~198KB) corrigido.

## [V23] — 2026-05-31

Versão maior: correção de dois bugs de interação reportados pelo usuário (visíveis durante o uso, não no código estático) e substituição do mecanismo de reordenação.

### Modificado

**Documentação — auditoria universal (9 correções)**

- `agents.md` §11: removido item de checklist "Botão Nova Sessão" — botão eliminado na V17, item era falso negativo garantido em qualquer execução
- `agents.md` §2.5: documentada API completa do `SysLogger` (`info`/`warn` só com debug ativo; `error` sempre ativo)
- `agents.md` §7: adicionadas assinaturas e descrições de `idbPut`, `idbGet`, `idbAll`, `idbDel`, `idbIdx` — funções de IDB usadas em todo o motor mas ausentes da referência
- `agents.md` §7: documentadas `applyTokens()`, `initVbSync()` e `buildFilename()` — funções críticas presentes no diagrama de boot mas sem entrada na tabela de referência
- `agents.md` §6: campo `exported` da tabela `sessions` passou de "para referência futura" para descrição factual (quando é definido, que lógica o usa, que é informativo/reservado)
- `design-tokens.md`: `--drop-ph-bg` e `--drop-ph-border` corrigidos — descreviam-se como "ajustáveis sem Export" mas requerem edição direta do código-fonte; inacessíveis a admins via Visual Builder
- `readme.md` §2: perfil Desenvolvedor/Agente IA expandido com referência explícita e descritiva a `agents.md`

**Setas de navegação no visualizador de imagens** — adicionados botões ← → flutuantes no modal de imagem. Aparecem automaticamente quando há ≥2 imagens na sessão; ficam ocultos no modo de anotação (restaurados ao sair) e na lixeira com apenas 1 item. Estilo glassmorphism consistente com o zoom UI. Equivalentes às teclas ArrowLeft/ArrowRight já existentes (que foram mantidas).

**Corrigido: cliques rápidos nas setas de navegação ativavam o zoom** — o `#ann-viewport` tem um listener de `dblclick` que faz zoom ao clicar duas vezes na imagem. Cliques rápidos nos botões ← → propagavam até ao viewport e eram interpretados como duplo-clique. Corrigido adicionando um guard no handler de `dblclick` que ignora eventos originados nos botões de navegação (`e.target.closest('#img-nav-prev,#img-nav-next')`).

**`TOKEN_FOOTER_TEXT` — valor padrão atualizado para incluir o autor** — o texto do rodapé pré-preenchido no Visual Builder passou de `© {YEAR} • CAPTURE ENGINE` para `© {YEAR} • CAPTURE ENGINE • DIOGO CARVALHO`. Atualizado em `capture-engine.html`, `readme.md` e `design-tokens.md`.

**Botão "Anotar" renomeado para "Editar"** — o botão do modal de imagem (id `ann-toggle`) que abre o modo de anotação passou a chamar-se "Editar". Apenas o rótulo visível mudou; a função (`annActivate()`) e o comportamento são os mesmos. Atualizada a referência em `agents.md` §7.

**Ícone do botão "Editar" melhorado** — o lápis do botão `#ann-toggle` foi substituído por um traçado mais comprido, com a borracha arredondada no topo e a ponta menos afiada (estilo contorno, sem o triângulo cheio anterior). Apenas o SVG mudou; o comportamento é o mesmo. Verificado no navegador.

**Bloqueio de multi-aba removido** — abrir o Capture Engine numa segunda aba do mesmo navegador já não mostra a tela de erro vermelho que substituía a interface. O manipulador `onblocked` do IndexedDB passou a apenas registrar um aviso discreto no console. Várias abas compartilham a mesma base de dados local; a única ressalva é não editar a mesma sessão em duas abas ao mesmo tempo (a última gravação prevalece). Documentação atualizada em `readme.md` §7, §8 e §10 e `agents.md` §6 e §11. *(Nota: testado o arranque da app em viewport mobile durante esta sessão — sem erros de JS, sem camadas a cobrir a tela; os handlers respondem.)*

### Corrigido (interação — após teste manual)

**Não era possível reordenar imagens no mobile (toque)** — a reescrita da reordenação na V23 (Pointer Events) exige `touch-action: none` nos itens para o navegador não interpretar o gesto como scroll. Porém, a media query mobile (`max-width:900px`) forçava `touch-action: manipulation` em `.t-item` e `.t-wrap`, anulando isso — e só nas imagens (os documentos `.d-item` não eram afetados, por isso já reordenavam no toque). Corrigido: `.t-item` e `.t-wrap` passam a `touch-action: none` também em mobile. Verificado no navegador que o valor calculado é agora `none` em viewport de 375px. O toque simples para abrir continua a funcionar (`touch-action: none` não impede o clique).

**Rodapé do Visual Builder não atualizava na app** — o campo "Texto do Rodapé" (`cfg-footer-text`) não tinha listener de `input` no `initVbSync`, ao contrário dos campos de cor, título e rótulos. O valor só era aplicado na exportação, nunca no preview ao vivo. Corrigido: adicionado o listener que atualiza `#footer-credits` ao editar (espelhando a substituição de `{YEAR}` do `applyTokens`). Verificado no navegador: editar o campo altera o rodapé imediatamente.

### Documentação (2.ª auditoria de 2026-05-31 — correções críticas, verificadas no código)

Quatro divergências identificadas numa segunda auditoria externa e confirmadas por leitura directa do `capture-engine.html`. Sem alterações de comportamento da app — apenas documentação e o script de validação.

- **`sysColors` — estrutura completada (`agents.md` §9).** A tabela documentava `{main, fg}`; o código (`capture-engine.html`) declara `{main, fg, tStart, tAccent, tEnd}` — os 3 campos de cor de título (`tStart`/`tAccent`/`tEnd`) estavam ausentes. Um agente a mexer no motor de título/cores tinha uma visão incompleta do estado global. Corrigido com a estrutura real e a sua origem (tokens) e consumidores (`applyTokens`/`initVbSync`/Quine).
- **`deactivateAdmin()` recategorizada (`agents.md` §7).** Estava listada na tabela "Funções de Anotação", mas pertence ao **Admin Gate** (oculta os botões ⚙️/💾; exposta como `window._deactivateAdmin`; chamada por `closeSettingsModal`). Movida para uma nova subsecção "Funções do Admin Gate".
- **Contradição sobre o Firefox reconciliada (`readme.md` §10 ↔ §11/§9).** A FAQ afirmava "experiência idêntica ao Chrome/Edge", contradizendo §11 ("não testado formalmente") e o modelo de recuperação da §9. A FAQ passou a indicar que captura/anotação/exportação funcionam, mas que a compartilha e recuperação de dados `file://` só foi verificada em Chromium — e a recomendar Chrome/Edge para requisitos de recuperação.
- **`validate.sh` — número de versão deixou de ser hardcoded.** A verificação #8 tinha `V23` literal e quebraria (ou daria falso-positivo) no próximo version bump; além disso o protocolo de bump (`agents.md` §12) não a mencionava. Reescrita para **auto-detectar** a versão a partir do boot message (`Capture Engine Vxx Ready`) e confirmar que essa versão é consistente nas 3 referências de produto (comentário VB, badge, console). Resultado: o script nunca mais precisa de edição manual no bump e passa a **apanhar** referências de versão por substituir. Nota adicionada ao `agents.md` §12.

### Documentação (auditoria de 2026-05-31 — correções de alta prioridade)

Três inconsistências de nível alto identificadas em auditoria externa e corrigidas no `design-tokens.md`. Sem alterações de comportamento — apenas a documentação passou a descrever o que o código faz.

- **`TOKEN_TITLE_END` — versão de introdução corrigida.** A nota dizia "ativo desde V22"; o token foi adicionado nesta versão (V23), conforme o próprio changelog registra em "Nova Funcionalidade". Corrigido para "adicionado na V23".
- **`TOKEN_JPEG_QUALITY` — comportamento fora do intervalo especificado.** A nota avisava que edição directa no código "não tem guard" mas não dizia o que acontecia. Documentado o comportamento real: valores fora de `[0, 1]` fazem o navegador usar qualidade padrão da implementação (~0.92); valores dentro de `[0, 1]` mas fora de `[0.70, 0.95]` são aceites sem erro (produzem os artefactos ou desperdício de espaço já documentados).
- **`TOKEN_ACCENT_FG_OVERRIDE` — algoritmo de contraste automático especificado.** A nota dizia apenas "calcula baseando-se na luminância relativa" sem detalhar o algoritmo. Documentado o algoritmo real presente no código: **YIQ** com ponderação `R×299 + G×587 + B×114` e limiar 128 (≥128 → texto escuro `#1a1917`; <128 → texto branco `#ffffff`). Adicionados três exemplos de cores de baixo contraste onde o resultado automático pode não atingir WCAG AA.

### Documentação (auditoria de 2026-05-31)

Reconciliação da documentação com o código real, após auditoria. Sem alterações de comportamento — apenas a documentação passou a descrever o que o código faz hoje.

- **Comportamento de GIF animados por tipo de export documentado** (confirmado por teste do proprietário). `readme.md` §5.6, §5.7 e §8 atualizados: export **ZIP** preserva o arquivo GIF original com animação intacta; export **PDF** inclui apenas a primeira frame (a animação perde-se). A limitação anterior dizia apenas "tratado como imagem estática", sem distinguir os dois modos de export.
- **Protocolo de version bump reescrito com placeholders genéricos** (`agents.md` §12). A versão anterior usava `V23` e `V24` como exemplos concretos dentro das próprias instruções, o que tornava o protocolo auto-obsoleto a cada bump. Substituído por `VERSAO_ANTERIOR` / `VERSAO_NOVA`, tornando o protocolo permanentemente correto independentemente da versão atual.
- **Migração de schema IndexedDB documentada com código executável** (`agents.md` §6). A nota existente avisava que a migração era necessária mas não instruía como fazê-la. Adicionados dois blocos de código: Caso A (adicionar nova store — seguro, sem migração de dados) e Caso B (alterar campos de store existente — requer iteração e reescrita), com regras críticas sobre o uso de `e.target.transaction` e atomicidade do `onupgradeneeded`.

- **Anotação (desenho livre) alinhada com o código V23.** O `readme.md` (§5.3), o `agents.md` (§7) e o `design-tokens.md` ainda descreviam o pipeline antigo (EMA + suavização Laplaciana + simplificação RDP + fecho automático a 12px). O código V23 mantém **apenas** a suavização EMA em tempo real; a Laplaciana e o auto-fecho foram removidos e o RDP deixou de ser chamado. A documentação foi corrigida nos três arquivos. Removida a referência à função `laplacian()`, que já não existe no arquivo.
- **Tabela de tokens do `readme.md` (§6.4) completada.** Faltavam três tokens que existem no código: `TOKEN_TITLE_START_COLOR`, `TOKEN_TITLE_ACCENT_COLOR` e `TOKEN_TITLE_END_COLOR`. Corrigido também o valor por padrão de `TOKEN_TITLE_START` para `'Capture '` (com o espaço final).
- **Texto duplicado removido.** No `readme.md` (§9) havia dois bullets repetidos após o aviso de recuperação; no `changelog.md` o parágrafo de introdução da V23 estava duplicado. Ambos limpos.
- **Cobertura de navegador esclarecida na recuperação de dados.** O `readme.md` (§9) e o `agents.md` (§14) passaram a indicar que o modelo de compartilha por perfil foi confirmado em Chromium/Windows; Firefox e Safari não foram testados formalmente.
- **Aviso de quota tornado claro.** O `readme.md` (§8) explica agora que o esgotamento de espaço falha sem aviso visível na tela (só no console), e recomenda exportar com frequência em sessões grandes. Acrescentada nota sobre ausência de limite fixo de itens.
- **Anotação no código.** Adicionado comentário junto a `rdp()` no `capture-engine.html` a indicar que está definida mas inativa desde a V23.
- **Instruções de execução do `validate.sh`.** O `agents.md` (§10) passou a explicar como correr o script (ambiente Bash; em Windows via Git Bash/WSL) e a alternativa manual.
- **Nota de prevenção de deriva.** Adicionado item à checklist do `agents.md` (§11) para manter os três documentos sincronizados sempre que se altera um motor.
- **Checklist de validação reorganizada.** A Seção 11 do `agents.md` passou a ter duas partes claras: **A — verificações sem navegador** (mecânicas via `validate.sh` + leitura de código) e **B — Checklist de Teste Manual no Navegador**, agora única e completa (sessão, anotação, reordenação, visual/tema, export, multi-aba). Os testes de export, reordenação e comportamento da anotação, que antes estavam dispersos por vários documentos, ficaram reunidos num só lugar.
- **Linguagem.** Pequenos ajustes para linguagem mais clara e factual (ex.: "pasta inteligente", "sem perda de qualidade").
- **Toda a documentação convertida para PT neutro.** Os quatro `.md` e a string de erro de multi-aba na interface foram uniformizados: `ficheiro→arquivo`, `ecrã→tela`, `seção` (de `secção`), `utilizador→usuário`, `rato→mouse`, `registo→registro`, `anónimo→anônimo`, `deteção→detecção`, `contacto→contato`, `telemóvel→celular`, `aceder→acessar`, `comutar→alternar`, `gerido→gerenciado`, `noutras→em outras`, `premir→pressionar`, `predefinido→padrão` (com correção de concordância, ex.: "da tela"→"da tela"). Termos já neutros (`equipamento`, `máquina`, `botão`, `também`, `guardar`, `gravar`) foram mantidos. A tabela-glossário do `agents.md` (§2.1) preservou os exemplos PT-PT de propósito — são o "antes" que ilustra o que evitar.
- **Índice do `agents.md` completado.** Acrescentadas as Seções 13 (Decisões de Design) e 14 (Disaster Recovery), que existiam mas não constavam do índice.

### Corrigido (desenho à mão livre — fidelidade do traço)

> **Estado final (resumo):** RDP definido no código mas **não chamado** no fluxo de desenho. O traço livre é salvo com exactamente os mesmos pontos do preview (`annPath`), sem simplificação. A suavização activa é apenas o filtro EMA (α=0.35) em tempo real. Esta seção registra o percurso de decisões que levou a este estado.

**O traço salvo deixou de ser arredondado ao soltar — impacto: o resultado é igual ao que se vê a desenhar**
- Causa: ao soltar o mouse, o traço passava por uma suavização Laplaciana (2 iterações) antes de ser salvo, o que "alisava" e arredondava a forma em relação ao preview ao vivo.
- Correção: removida a suavização Laplaciana no `mouseup`. O traço é salvo com os mesmos pontos do desenho, renderizado pela mesma curva (`annCR`) usada no preview. Mantida apenas a simplificação RDP (agora com epsilon 1.0, mais suave), que reduz pontos redundantes sem alterar a forma — a pedido do usuário (manter arquivos leves sem perda visual).
- **Correção adicional (auto-fechar):** o traço ainda se alterava ao soltar quando a ponta ficava perto do início — o código marcava `closed = true` e a curva salva **fechava-se sozinha** (ligava ponta ao início), algo que não acontecia durante o desenho. A pedido do usuário, o auto-fechar foi **removido por completo**: o traço salvo fica sempre aberto, idêntico ao desenhado. Removido também o círculo-indicador de "fechar" do preview, que deixou de fazer sentido.
- **Correção final (quinas pontudas):** mesmo sem Laplaciana e sem auto-fechar, as quinas das curvas ficavam **suaves durante o desenho mas pontudas ao soltar**. Causa: a simplificação RDP removia os pontos intermédios das curvas; com menos pontos, a curva `annCR` fazia ângulos em vez de curvas. Como o traço já é filtrado em tempo real (só registra pontos a >5px de distância), o RDP poupava pouco e partia as curvas. **RDP removido do fluxo de desenho** (a função fica definida mas deixa de ser chamada): o traço é salvo com **exatamente os mesmos pontos** do preview (`annPath`), garantindo fidelidade total — o que se desenha é o que fica, quinas suaves incluídas.

### Corrigido

**Desenho à mão livre a piscar — impacto: traço estável durante o desenho**
- Causa: o manipulador de `mousemove` limpava e repintava o canvas inteiro (`annRedraw`) a cada evento de mouse, o que produzia cintilação entre o `clearRect` e o repintar, sobretudo com histórico grande ou muitos eventos por segundo.
- Correção: a acumulação de pontos do traço continua a acontecer a cada evento (precisão mantida), mas o **repintar do canvas passou a ser agendado via `requestAnimationFrame`**, coalescendo vários eventos num único repintar sincronizado com a tela. Adicionada também a limpeza do frame pendente (`cancelAnimationFrame`) no `mouseup` para o redraw final não ser sobreposto por um frame obsoleto. A matemática de suavização (EMA + Laplaciana + RDP) não foi alterada.

**Imagens a piscar e a saltar de posição ao arrastar — impacto: reordenação estável, com mouse e toque**
- Causa: a reordenação usava HTML5 drag-and-drop. Durante o `dragover`, mover o elemento arrastado no DOM (`insertBefore`/`appendChild`) alterava o que estava sob o cursor, o que voltava a disparar `dragover`/`dragleave` e reposicionava de novo — um ciclo de reposicionamento que continuava mesmo com o mouse imóvel.
- Correção: a reordenação foi **reescrita com Pointer Events**. O `initReorder` deixou de depender do mecanismo nativo de drag; passou a seguir o ponteiro diretamente, com um limiar de ~6px antes de iniciar o arrasto (um clique simples continua a abrir o item). Removidos os atributos `draggable` e os handlers `dragstart`/`dragend` dos thumbs e documentos. Adicionado `touch-action: none` aos itens para o arrasto funcionar também em telas de toque. A persistência da nova ordem no IndexedDB mantém-se igual.

**Correção de seguimento (mesmo ciclo):** após o primeiro teste, faltavam duas coisas no arrasto novo: (1) o `<img>` dentro de cada miniatura continuava a ser arrastável nativamente pelo navegador, o que gerava uma *cópia fantasma* da imagem e impedia a reordenação — bloqueado agora via CSS (`-webkit-user-drag: none`, `pointer-events: none` na imagem) e em JS (`draggable=false` + cancelamento de `dragstart` nos itens); (2) a reordenação saltava de posição sem transição.

**Reordenação reescrita com a técnica FLIP (arrasto livre como num telefone):** numa segunda iteração, o arrasto passou a comportar-se como nas apps de iPhone/Android. O item arrastado sai do fluxo e **segue o cursor/dedo livremente** (via `transform`), flutuando por cima dos restantes (`z-index`, sombra, contorno). Os outros itens **deslizam suavemente** para abrir/fechar espaço, usando FLIP (First-Last-Invert-Play) com uma transição CSS (`transform 0.22s`). Ao largar, o item **anima até o lugar final** (snap suave) e só então a ordem é confirmada no DOM e gravada no IndexedDB. Mantida a supressão do clique-fantasma pós-arrasto e o limiar de ~6px que distingue clique de arrasto.

**Refinamento do arrasto (3.ª iteração, modelo placeholder):** a pedido, o arrasto passou a usar um **espaço reservado (placeholder)** em vez de reordenar os itens em tempo real. Comportamento final: ao segurar, o item **encolhe para 75%** (`transform: scale(0.75)`) e flutua em `position: fixed` a seguir o cursor (offset de pega corrigido para a escala); no destino aparece um **placeholder de área cinza muito suave** (tom derivado de `--text` via `color-mix`, ajustável pelas variáveis `--drop-ph-bg`/`--drop-ph-border`); os outros itens deslizam à volta do placeholder (FLIP a cada deslocação); e **só ao soltar** é que o item real assume a posição do placeholder e volta ao tamanho normal. Adicionada limpeza de transforms residuais dos irmãos no fim do gesto.

**Correção de flicker em fronteiras (4.ª iteração):** o placeholder oscilava (A→B→A) quando o cursor pairava junto à fronteira entre células, sobretudo perto da borda e na última linha. Três causas tratadas: (1) o cálculo do alvo passou a **excluir o próprio placeholder** (antes contava como célula e fazia o alvo alternar); (2) adicionada **histerese** — uma zona morta de ~18% à volta do centro de cada item, para o alvo só mudar quando o cursor passa o centro com margem, em vez de a cada micro-tremor; (3) reforçado o guard que ignora relocações que correspondem ao lugar atual do placeholder, evitando animações FLIP desnecessárias.

**Correção da causa-raiz do flicker (5.ª iteração):** mesmo com histerese, o placeholder ainda saltava para a posição errada (ex.: arrastar da posição 1 para a 5 punha o espaço vazio na 8). Causa real identificada: o cálculo do alvo media `getBoundingClientRect` dos itens **enquanto estes deslizavam** (animação FLIP em curso), apanhando posições intermédias e decidindo o alvo errado, o que disparava novo FLIP — um ciclo. Correção: o `targetBefore` passou a usar a **geometria de repouso** (`offsetLeft`/`offsetTop`/`offsetWidth`/`offsetHeight`), que é independente dos `transform` da animação, mais o scroll do contentor. O alvo deixa de depender de posições transitórias, eliminando o salto.

### Notas

- Esta versão precisa de **teste manual no navegador** (desenhar à mão livre; arrastar imagens/documentos para reordenar; confirmar que um clique simples ainda abre o item; testar em mouse e, se possível, em toque). A verificação estática (`validate.sh`) confirma apenas a integridade estrutural — passou 15/15.
- O drop de **arquivos** vindos do sistema operativo para as zonas de imagens/documentos não foi alterado (continua a usar o mecanismo nativo, que é o adequado para esse caso).



Resultado de uma auditoria externa de documentação, com as decisões de intenção confirmadas pelo proprietário (Diogo Carvalho).

### Adicionado

**Licença MIT — impacto: a ferramenta pode ir para o GitHub e ser usada livremente por qualquer pessoa**
- Novo arquivo `LICENSE` (MIT, Copyright (c) 2026 Diogo Carvalho).
- Cabeçalho de copyright adicionado no topo do `capture-engine.html` (dentro de `<html>`, por isso é preservado pelo Quine em todos os exports). Garante que o aviso viaja mesmo quando só o `.html` é distribuído.
- Seção "Licença" adicionada ao `readme.md`, em linguagem simples.

**`validate.sh` — impacto: um agente de IA pode verificar a integridade sem abrir o navegador e sem alucinar**
- Script de verificação estática (apenas grep + contagens + sintaxe via `node` se disponível): contagem de markers (=11), presença das funções Quine, spans de título, ausência de `eval/Function/document.write`, regra zero-dependência, cabeçalho de licença, ausência de código removido, sintaxe JS. Resultado determinístico (sempre igual para o mesmo arquivo). Documentado em `agents.md` (Seções 10 e 11).

### Removido

**`TOKEN_SUBTITLE` — impacto: menos código morto**
- Token "reservado" sem qualquer UI nem efeito. Removido da declaração, da `exportFile` (variável `sub` e respectiva substituição Quine) e da tabela em `design-tokens.md`.

**Modo PDF `'exact'` — impacto: remoção de ramo inalcançável**
- O modo `'exact'` (página = tamanho da imagem) não tinha nenhuma forma de ser ativado pela interface (os botões só produzem `auto`/`a4v`/`a4h`) e não estava associado ao controle de qualidade do VB (esse é o `TOKEN_JPEG_QUALITY`). Ramo removido de `generatePDF`, e da documentação (`readme.md` §5.6, `agents.md` §8 e tabela de `pdfFmt`).

### Corrigido

**Documentação de recuperação de desastres — impacto: deixa de prometer algo que falha em vários cenários**
- A promessa "mesmo nome + mesma pasta → dados voltam" foi reescrita com as condições reais (confirmadas por teste): só funciona no **mesmo navegador e mesmo perfil**, com o arquivo **extraído para uma pasta** (não aberto de dentro de um ZIP), e **não** funciona em janela anônima/privada. Atualizado em `readme.md` §9 e `agents.md` §14. *(Corrigido novamente na seção "modelo de armazenamento" mais abaixo: a bateria de testes provou que nome e pasta são irrelevantes — só o perfil de navegador importa.)*

**Contradição da contagem de markers — impacto: instrução de integridade coerente**
- `agents.md` §5: o comentário do bloco `grep` dizia "Deve retornar 10"; corrigido para **11**, em linha com a Seção 11 e com o resultado real do `grep`. (A correção anunciada na V22.1 tinha ficado incompleta neste ponto.)

**Tamanho do arquivo no FAQ — impacto: número realista**
- `readme.md` §10: "140KB" corrigido para ~187KB (versão admin) com nota de que o Export User fica menor.

### Documentação — modelo de armazenamento (confirmado por testes)

Bateria de 13 testes executada pelo usuário em Windows 11 25H2 com Edge 148 e Chrome 148. Resultado: **o acesso aos dados é determinado pelo perfil de navegador local**, não pelo nome/pasta/versão do arquivo (todos usam a mesma base `CaptureEngineDB`). Confirmado também que os dados são **locais à máquina** — não são sincronizados pela conta Google (mesmo perfil em outro PC = histórico vazio). A documentação de recuperação (README §9 e agents.md §14) foi reescrita para refletir o comportamento real e testado, substituindo a suposição anterior de que os dados eram "indexados pelo caminho do arquivo". Adicionada nota sobre isolamento natural por VDI e a possível exceção de ambientes com roaming de perfil. Protocolo e resultados documentados internamente (não incluídos no pacote distribuído).

### Documentação

- **Linguagem promocional neutralizada** (decisão do proprietário): "Auditoria FAANG/Militar", "Auditoria Zero Trust", "premium", "blindadas", referência a "padrões de grandes empresas (Google, Stripe, Notion, Apple, Microsoft)" e título "Gold Padrão" da Seção 2.3 do `agents.md` substituídos por descrições factuais.
- **Modelo de ameaça XSS** explicitado em `agents.md` §1.3 (conteúdo de terceiros colado a partir de tickets de cliente).
- **Aviso de dados efémeros** em linguagem simples adicionado ao topo do `readme.md`.
- `readme.md` §12: estrutura de arquivos atualizada com `LICENSE` e `validate.sh`.

### Decisões mantidas (confirmadas pelo proprietário, sem alteração de comportamento)

- **Purge automático às 48h + sem backup automático** → comportamento **intencional** por privacidade. Para salvar, o usuário exporta PDF/ZIP. Apenas clarificado na documentação, não alterado.
- **Título com 3 partes e cores independentes** → **funcionalidade desejada** (ex.: "C" verde, "B" amarelo, "F" azul). Mantida; removida da lista de "complexidade desnecessária" da auditoria.



### Correções (auditoria de consistência documentação↔código)

**BUG #4 — delDoc selector sem especificidade de classe**
- `window.delDoc`: selector DOM corrigido de `[data-id="..."]` para `.d-item[data-id="..."]`
- Consistente com `delImg` que já usava `.t-item[data-id=...]`

**BUG #5 — Memory leak no modal de imagem (img.onerror ausente)**
- `openImgModal`: adicionado `img.onerror = function() { URL.revokeObjectURL(url); }`
- Object URL agora é libertado tanto em sucesso (`onload`) como em falha (`onerror`)

**INC #2 — Variável morta `_vbOverlayMdOnBackdrop` removida**
- Resíduo da versão anterior em que o VB fechava ao clicar fora
- Comportamento atual (fechar só pelo ✕) é intencional — ver Seção 13 do agents.md (Decisão D2)

**INC #3 — ZIP path traversal: sanitização de backslash Windows**
- `generateZIP`: adicionado `.replace(/\.\.\\/g, '')` para cobrir paths `..\` (Windows-style)
- Contexto de uso: ambiente bancário/corporativo multi-OS

**INC #5 — Blob validation ao carregar sessão (Safari/WebView)**
- `loadSession`: imagens e documentos são agora filtrados por `blob instanceof Blob && blob.size > 0`
- Protege contra Safari em modo privado e WebViews corporativos que deserializam Blobs como `{}`
- Sem esta proteção, `URL.createObjectURL({})` causava crash silencioso

### Nova Funcionalidade

**TOKEN_TITLE_END — Terceiro campo de título**
- HTML: `#tb-brand-name` refatorado de 1 span para 3 spans independentes (`#ui-title-start`, `#ui-title-accent`, `#ui-title-end`)
- Visual Builder (Tab Interface): novo campo "Texto Final" (`cfg-title-end`) com nota "espaços manuais"
- `initVbSync`: função `syncTitleSpans()` centraliza atualização live dos 3 campos
- `applyTokens`: inicializa e renderiza os 3 spans
- `exportFile` (Quine): substitui `TOKEN_TITLE_END` via regex (par com START e ACCENT)
- CSS: `#ui-title-accent` herda `opacity:0.5`, `#ui-title-end` herda `font-weight:600` e `opacity:1`
- Permite títulos como `CPC` (letras alternadas) ou `Minha Empresa` com espaços manuais

### Decisões Documentadas (sem código alterado)

- **D1**: PDF desativado com imagens+docs — intencional (PDF é exclusivo de imagens)
- **D2**: VB não fecha ao clicar fora — intencional (proteção contra fecho acidental)
- **D3**: setInterval 5s mantido — cobre 16 eventos isDirty no VB sem triggerSave imediato
- **D4**: Placeholder "Imagem N" não atualiza após reorder — decorativo, não numeração oficial
- **D5**: triggerSave sem await em closeSettingsModal — risco aceite, coberto pelo interval

### Documentação

- `agents.md`: nova Seção 13 "Decisões de Design Documentadas" (D1-D6)
- `agents.md`: Seção 5 — nota sobre VB modal intencional
- `agents.md`: Seção 7 — lógica de `updateBtns()` documentada
- `agents.md`: Seção 9 — `_vbOverlayMdOnBackdrop` removida; nota sobre blob validation
- `agents.md`: Seção 11 — checklist atualizada com verificações TOKEN_TITLE_END
- `agents.md`: Seção 1.2 — TOKEN_TITLE_END documentado com exemplo de uso

## [V22] — 2026-05-30
### Adicionado

**Swatches de cor individuais para os 3 campos de título — impacto: permite criar títulos multicolor (ex: `C P C`) com cada parte numa cor independente**

Os campos "Texto Inicial", "Texto em Destaque" e "Texto Final" no Visual Builder têm agora cada um o seu próprio swatch de cor (circle seletor). Duplo clique ou clique direito no swatch repõe a cor para automático (herda cor do contexto). Três novos tokens adicionados ao sistema:

- `TOKEN_TITLE_START_COLOR` — cor do Texto Inicial (vazio = herda `--text`)
- `TOKEN_TITLE_ACCENT_COLOR` — cor do Texto em Destaque (vazio = herda opacidade da accent)
- `TOKEN_TITLE_END_COLOR` — cor do Texto Final (vazio = herda `--text`)

Todos os 3 tokens são exportados pelo Quine em Export Admin e Export User. As CSS vars `--title-start-color`, `--title-accent-color`, `--title-end-color` são aplicadas dinamicamente. Quando vazias, a propriedade é removida do `documentElement` para herança natural.


### Corrigido

**Bug de deduplicação em `setLabel` — impacto: renomear imagem já não permite colisão com nomes na lixeira**

A função `setLabel` (renomear imagem ativa) verificava duplicados apenas contra `images[]`, ignorando `removed[]`. Era possível renomear uma imagem ativa para o mesmo nome de uma imagem na lixeira, violando a invariante de unicidade documentada no checklist ("deduplicação verifica contra listas ativas e lixeira"). A condição `while` foi corrigida para verificar ambas as listas, em paridade com `captureImg` e `restoreImg`.

### Documentação — Auditoria de Resiliência V22

Quatro divergências documentação/código identificadas e corrigidas:

- **`agents.md` — `genId` (Seção 3):** Formato documentado corrigido de `{prefix}_{entropia}` (2 partes, exemplo `img_1a2b3c4d5`) para o formato real de **3 partes**: `{prefix}_{Date.now()}_{5_chars_base36}` (ex: `img_1748611200000_a3f7k`). Adicionada explicação do papel de cada componente (timestamp para ordenação cronológica, base-36 para entropia contra colisões no mesmo milissegundo).
- **`agents.md` — Contagem de marcadores (Seção 5):** Adicionada nota explicativa que distingue **8 strings únicas de marcadores** (cobertura de `sanitizeForQuine`) de **10 ocorrências no HTML** (resultado do `grep -c` no checklist). Elimina a ambiguidade entre os dois números que apareciam sem contexto.
- **`agents.md` — Protocolo de Version Bump (Seção 12):** Corrigido de "2 locais dentro do `capture-engine.html`" para **3 locais**: comentário do Visual Builder, badge visual, e `SysLogger.info('Capture Engine Vxx Ready')`. Atualizada contagem de "5 locais vitais" para "5 arquivos (6 substituições no total)".
- **`agents.md` — Checklist (Seção 11):** Item de deduplicação agora é consistente com o comportamento real do código após a correção de `setLabel`.

### Auditoria de consistência — correções adicionais

**Bug `setDocName` — deduplicação incompleta (simétrico ao bug de `setLabel`)**

A função `setDocName` (renomear documento ativo) verificava duplicados apenas contra `docs[]`, ignorando `removedDocs[]`. O mesmo padrão de bug que existia em `setLabel` — prometido corrigido em V22 mas ainda presente nesta versão. Corrigido: condição `while` agora verifica `docs[]` e `removedDocs[]` em paridade com `captureDoc` e `restoreDoc`.

**Bug `annDrawShape` — side effects no branch `arrow`**

`annDrawShape` é uma função de desenho pura chamada por `annRedraw` (incluindo em undo/redo). O branch `type === 'arrow'` continha `annIsDirty = true` e manipulação de DOM (`btn-admin-save`, `btn-ann-close`) — side effects que não pertencem a uma função de draw. Consequência: abrir o modal de uma imagem com setas anotadas marcava imediatamente `annIsDirty = true` e exibia o botão de Export sem o usuário ter editado nada. Corrigido: side effects removidos do branch arrow; o estado dirty é gerenciado exclusivamente pelos event handlers de campo (mouseup, commit text).

**`agents.md` — Contagem de markers: 10 → 11**

O `grep -c` real retorna 11 (não 10). Os 3 locais em `agents.md` que diziam 10 foram corrigidos para 11, e a nota explicativa expandida para detalhar as 4 categorias de linhas: 8 estruturais, 1 em `boot()`, 1 em `sanitizeForQuine`, 1 em `exportFile`.

**`agents.md` — Seção 9: 9 variáveis de estado adicionadas à tabela**

Variáveis ausentes da tabela de referência rápida adicionadas: `PRISTINE_HTML` (fonte primária do Quine), 4 flags de gesture de modal (`_imgOverlayMdOnBackdrop`, `_textOverlayMdOnBackdrop`, `_vbOverlayMdOnBackdrop`, `_expOverlayMdOnBackdrop`), `textModalItemId`, `textModalIsTrash`, `ANN_SIZES`, `ANN_TEXT_SIZES`.

**`design-tokens.md` — `TOKEN_NOME` clarificado**

`TOKEN_NOME` na seção de sintaxe era ambíguo (parecia um token real). Clarificado como placeholder de sintaxe.

---

## [V21] — 2026-05-30

### Corrigido

**Bug crítico do Quine Engine — impacto: configurações do administrador agora são corretamente aplicadas em todos os exports**

O regex de substituição de tokens de string no `exportFile()` usava o padrão `/const TOKEN_NOME='[^']*'/` (sem espaços em redor do `=`), enquanto as declarações reais no código têm o formato `const TOKEN_NOME = 'valor'` (com espaços). Consequência: todas as substituições de string — cor principal, título, texto do rodapé, rótulos de campos — falhavam silenciosamente. O arquivo exportado ignorava as configurações do Visual Builder e mantinha sempre os valores padrão. Corrigido com regex flexível `\s*=\s*` que aceita espaços opcionais; a saída escreve sempre com espaços para consistência de leitura.

Tokens afetados: `TOKEN_MAIN_COLOR`, `TOKEN_ACCENT_FG_OVERRIDE`, `TOKEN_TITLE_START`, `TOKEN_TITLE_ACCENT`, `TOKEN_SUBTITLE`, `TOKEN_USER_LABEL`, `TOKEN_EQUIP_LABEL`, `TOKEN_FOOTER_TEXT`.

Tokens não afetados (usavam regex `=[^;]+` sem aspas, já funcionavam): `TOKEN_SHOW_SESSION_USER`, `TOKEN_SHOW_SESSION_PC`, `TOKEN_JPEG_QUALITY`, `TOKEN_MAX_IMG_DIMENSION`, `TOKEN_AUTO_PURGE_HOURS`, `TOKEN_DEBUG_MODE`.

### Documentação — Auditoria de Resiliência Operacional

Auditoria completa de consistência entre documentação e código. Todas as divergências identificadas foram corrigidas:

- **`agents.md`:** Contagem de markers corrigida de 8 para 10 (com nota sobre o segundo par `ADMIN_JS` em `boot()`); localização de `BOOT_HTML` corrigida para "dentro do bloco ADMIN_JS"; 15+ variáveis de estado global adicionadas à Seção 9 (`lastSaveAt`, `pdfFmt`, `zipModeActive`, `modalIsTrash`, `modalItemId`, variáveis de zoom/pan, variáveis de anotação em progresso); `idbTx` adicionada à tabela de funções críticas; schema de `localStorage` documentado (chave `theme`, histórico de `ec_pending_session`); modo PDF `exact` documentado na Seção 8.
- **`readme.md`:** Diagrama `boot()` corrigido — hierarquia invertida (`init → boot`, não `boot → init`) e lista de funções expandida de 7 para 18 chamadas reais; termos `Estado Pristine` e `initSessionSync` adicionados ao glossário; seção de Diagnóstico de Export adicionada para administradores; suporte Safari documentado (parcial, mitigado pelo fallback `BOOT_HTML`).
- **`design-tokens.md`:** Instrução de formato de tokens atualizada para refletir que espaços à volta do `=` são suportados e recomendados; referência a "V17" em `TOKEN_TITLE_END` corrigida para "a partir da V17".
- **`changelog.md`:** Nomenclatura "Zero Trust Audit" substituída por "Auditoria de Resiliência Operacional" em todas as ocorrências da V20.
- **`agents.md` — Checklist (Seção 11):** Corrigida referência residual a "8 markers" (deve ser 10); adicionada nova seção **Documentação** com dois itens preventivos: verificação do diagrama `boot()` sempre que uma função de inicialização for adicionada ou removida, e verificação da tabela de variáveis globais sempre que uma nova variável de estado for introduzida.

---

## [V20] — 2026-05-30

### Adicionado

**Melhorias na Lixeira (Trashbar) — impacto: gestão e recuperação rápida de arquivos apagados**
- **Botão de Restauração:** Adicionado um botão dedicado de restauração nos itens da lixeira, permitindo recuperar imagens ou documentos com apenas um clique.
- **Pré-visualização (Hover):** Arquivos na lixeira passam a exibir um ícone de inspecção ("olho") quando o cursor é posicionado sobre eles, melhorando a interatividade visual.

**Alerta visual ao fechar sem salvar — impacto: alerta de modificações pendentes**
- Introduzida uma animação de aviso fluida (*pulse* com escala a 1.08x) nos botões de "Confirmar" e "Cancelar", que é acionada caso o usuário tente fechar o modal com modificações pendentes por gravar.

### Modificado

**Estado Real de Modificação (annIsDirty) — impacto: bloqueios inteligentes apenas quando estritamente necessário**
- Introduzida uma flag de ciclo de vida em tempo real (`annIsDirty`) para detetar alterações efetivas feitas com o cursor. Isto substitui as pesadas comparações de base de dados, eliminando os falsos positivos que bloqueavam indevidamente o fecho imediato das imagens.

**Lógica de fecho dinâmico do modal de edição — impacto: proteção contra perda de dados**
- O botão de "Fechar" (`X`) no canto superior direito do modal desaparece dinamicamente assim que uma edição é iniciada. O botão permanece visível apenas se não houver modificações pendentes, canalizando o usuário para cliques seguros e prevenindo encerramentos acidentais.

**Padronização e UI dos botões de ação — impacto: aspecto visual mais uniforme e limpo**
- Removido o efeito de sombra (`box-shadow`) nos botões de ação, padronizando o design para um aspecto mais limpo, harmonioso e com maior destaque dentro da UI.
- Adicionado destaque visual refinado aos ícones de texto dentro do modo de anotação.
- Removido o comportamento de seleção acidental de texto (*highlight*) no ícone de "Excluir Sessões", tornando o clique na UI mais consistente.

**Limpeza automática (Purge) — impacto: base de dados resiliente em falhas isoladas**
- A funcionalidade de limpeza de sessões antigas (`purgeExpired`) foi reestruturada: a deleção individual de cada sessão isola-se em blocos `try/catch`, por isso uma eventual corrupção num arquivo não interrompe a eliminação do restante lixo acumulado.
- As transações IndexedDB (`idbTx`) foram reforçadas para intercetar falhas nativas (`tx.onerror`) diretamente na raiz, prevenindo erros silenciosos.

### Corrigido

**Expansão da Lixeira (Trashbar) — impacto: UI responsiva e sem interrupções visuais**
- Aperfeiçoada a lógica de expansão do painel da lixeira: a animação de abertura é agora ininterrupta, crescendo na proporção exata do conteúdo e eliminando o *flicker* da barra de *scroll* que surgia por breves milissegundos.

**Gestão de Memória e Downloads (Object URLs) — impacto: downloads confiáveis e eficiência de RAM**
- Resolvido um bug crítico nos botões de download (`img-modal-dl` e `text-modal-dl`) herdado da V19. A URL do arquivo era revogada instantaneamente (`URL.revokeObjectURL`), cortando a ligação antes de o navegador iniciar o download. Foi aplicado um desfasamento seguro de 1000ms.
- Eliminado um *memory leak* na rotina de conversão de imagens (`imgToJPEG`). Anteriormente, se o carregamento falhasse (`img.onerror`), a memória do *blob* nunca era liberta. A revogação ocorre agora de forma imediata na captura do erro.

### Auditoria de Resiliência Operacional

**Recuperação de Desastres e Expectativas — impacto: eliminação de risco de perda de dados e falsas expectativas**
- **Same-Origin Policy Documentada:** Adicionado alerta crítico para administradores garantirem a consistência do nome e pasta do arquivo nas atualizações enviadas aos usuários, prevenindo o reinício silencioso da base de dados e aparente perda de histórico.
- **Desambiguação do Export:** Definida explicitamente a regra de que os botões de Exportar NUNCA guardam os dados da sessão corrente (apenas a configuração).
- **Mecanismos de Esgotamento de Quota:** Documentado o comportamento passivo da aplicação ao esgotar o armazenamento do disco, de forma a acalmar os usuários num eventual desastre (as sessões anteriores ficam salvaguardas e ilesas).
- **Disaster Recovery e DevTools:** Adicionado aos manuais operacionais novos passos para recuperar dados bloqueados ou dados corrompidos usando apenas os recursos nativos e as premissas estritas do IndexedDB, e documentada a lógica oculta de contorno a bloqueios CORS do WebKit/Chromium em ambientes `file://` que justificam o `BOOT_HTML`.

**Finalização da Auditoria de Resiliência Operacional — impacto: correção final de inconsistências técnicas**
- **Quine Engine Token Regex:** O motor Quine foi ajustado (`\s*=\s*`) para suportar e escrever tokens com espaços ao redor do `=`, garantindo legibilidade do código-fonte sem quebrar o regex em exports futuros.
- **Boot Flow Corrigido:** O diagrama de arquitetura no `readme.md` foi corrigido para refletir a ordem real de execução: `init()` chama `boot()`, e não o inverso.
- **Suporte Safari:** Documentado o suporte parcial e as mitigações do Quine Engine para o navegador Safari.
- **Modo PDF Exato:** Documentado formalmente o modo `exact` (geração de PDF à escala original) nos manuais `agents.md` e `readme.md`.
- **Contagem de Markers:** A documentação de validação (grep) foi atualizada de 8 para 10 markers, refletindo a duplicação natural do bloco `ADMIN_JS_START/END` no motor.
- **Glossário e Estado Global:** Documentados conceitos ausentes como `Estado Pristine` e variáveis de estado recém-descobertas no código base.

---

## [V19] — 2026-05-26

### Modificado

**Desenho livre — suavização equilibrada para mouses de baixa qualidade — impacto: traços suaves sem perder cantos definidos**

- EMA `alpha` ajustado de `0.55` para `0.35` — meio termo entre responsividade e suavização; permite desenhar formas com cantos (quadrados, retângulos) sem que as esquinas sejam demasiado arredondadas.
- Adicionada passagem de suavização **Laplaciana** (2 iterações) antes do RDP no `mouseup`, eliminando jitter residual sem deformar cantos.
- Epsilon do RDP ajustado de `1.5` para `1.8`.
- Raio de **fecho automático** do traço reduzido de 24px para **12px** — evita fechos acidentais ao passar perto do ponto inicial.

### Removido

**`CaptureEngineApp-Atalho.md` — removido do pacote — impacto: distribuição simplificada, sem método não confiável**

O guia de atalho Windows (`CaptureEngineApp-Atalho.md`) foi removido do pacote após confirmação de falhas em ambiente corporativo. O método `--app` do Edge é bloqueado por políticas GPO em organizações com hardening de navegador, tornando o guia inútil e potencialmente confuso. O Capture Engine abre diretamente com duplo clique no `capture-engine.html` em qualquer sistema operativo — esse continua a ser o método oficial e único suportado.

### Adicionado

#### Ferramenta de Texto — Reformulação Completa
- **Fix: Salto de posição eliminado** — O texto agora é renderizado exatamente onde o cursor clicar. A causa era um erro de `textBaseline`: o canvas usava `alphabetic` (baseline na base dos caracteres) enquanto o campo HTML era posicionado a partir do topo. Corrigido com `textBaseline = 'top'` no canvas e `top = screenY` no campo.
- **Negrito (Ctrl+B)** — Toggle de negrito durante a digitação ou ao clicar no botão B na toolbar. Ativo por padrão.
- **Itálico (Ctrl+I)** — Toggle de itálico durante a digitação ou ao clicar no botão I na toolbar.
- **Tamanho de fonte variável** — Os botões −/+ de espessura, quando a ferramenta Texto está ativa, controlam o tamanho da fonte em 5 níveis: 14 · 18 · 24 · 36 · 48px (padrão: 24px).
- **Double-click para reeditar** — Clicar duas vezes em cima de um texto já colocado (antes de confirmar) reabre o campo de edição com o conteúdo original, mantendo cor, bold e itálico.
- **Cor ao reeditar** — Ao reeditar texto existente via double-click, clicar numa swatch atualiza a cor do texto em tempo real.

#### Ícone da Ferramenta Texto
- Substituído o ícone T "vazado" (com caule duplo e linha de base) por um T tipográfico com serifs em cima e baixo — mais harmonioso com os restantes ícones da toolbar.

### Melhorias Técnicas
- `annHistory` agora armazena `{bold, italic, fontSize}` por entrada de texto, permitindo fidelidade total na re-renderização.
- `annShowTextInput` refatorizado: aceita `prefillText` opcional para suportar edição de texto existente.
- Botões B/I aparecem automaticamente ao selecionar a ferramenta Texto e ocultam ao mudar para outra ferramenta.
- `annEditingTextIdx` rastreia se o usuário edita uma entrada existente ou cria uma nova.

### Corrigido (pós-release)

#### Ferramenta Texto — Correções de Comportamento
- **Fix: Salto invertido (texto subia)** — O `<input>` mesmo com `padding:0` adicionava *internal leading* que deslocava o texto visível abaixo do topo do elemento. Corrigido forçando `line-height` e `height` do campo ao valor de `scaledFontSize` — o texto fica encostado ao topo, alinhado com o `textBaseline='top'` do canvas.
- **Fix: Double-click criava novo texto em vez de editar** — O `mousedown` disparava antes do `dblclick` na sequência de eventos do navegador (`mousedown → mouseup → click → mousedown → mouseup → click → dblclick`), chamando `annShowTextInput` com `annEditingTextIdx=-1` e destruindo a intenção de edição. Solução: single-click aguarda **220ms** via `setTimeout` antes de abrir campo novo; o `dblclick` cancela o timer e toma conta da edição.
- **Fix: Cor não mudava durante edição de texto** — Clicar numa swatch disparava `blur` no campo (perda de foco), fazendo `commit()` antes de a cor ser aplicada. Corrigido com `mousedown.preventDefault()` nas swatches, botões B e I **apenas quando o campo está ativo** — o campo mantém foco, `inp.style.color` atualiza em tempo real, e `inp.focus()` garante continuidade de digitação.
- **Fix: Perda de texto ao pressionar Escape durante edição** — O `dblclick` fazia `annHistory.splice(_i, 1)` imediatamente ao abrir o campo. Se o usuário pressionasse Escape, o texto era apagado permanentemente. Corrigido: sem splice; `annRedraw()` passa a saltar o índice `annEditingTextIdx` (texto fica em "ghost" durante edição); Escape faz `annRedraw()` que o restaura.
- **Fix: Timer fantasma em `annDeactivate`** — `annTextClickTimer` era declarado dentro de `initAnnotation()`, tornando-o inacessível a `annDeactivate`. Ao fechar o modal durante os 220ms, o timer disparava `annShowTextInput` num overlay invisível. Corrigido: timer hoistado para escopo de módulo; `annDeactivate` limpa-o explicitamente.

#### Visual Builder — Admin Gate
- **Fix: Ícones admin não desapareciam ao fechar o VB** — `deactivateAdmin()` estava encapsulada no closure de `initAdminGate`, inacessível a `closeSettingsModal`. Corrigido expondo-a como `window._deactivateAdmin`; `closeSettingsModal` chama-a ao fechar — ícones desaparecem imediatamente ao clicar no X.

#### Ferramenta Desenho Livre — Suavização (valores pré-V19, antes dos ajustes acima)
- **Fix: Linha tremia ao desenhar** — O `annPath` acumulava todos os pontos em bruto do mouse (threshold 3px), e o Catmull-Rom interpolava fiel e fielmente cada micro-tremor. Três camadas de correção:
  1. **EMA (Exponential Moving Average, α=0.55)** — cada ponto é misturado com o anterior (`0.55 × novo + 0.45 × último`) antes de entrar no path, eliminando tremor de alta frequência em tempo real.
  2. **Threshold 3px → 5px** — pontos mais próximos que 5px do anterior são descartados.
  3. **RDP no commit (ε=1.5px)** — ao soltar o mouse, o path é simplificado com Ramer-Douglas-Peucker antes de ser salvo em `annHistory`, removendo pontos colineares redundantes sem alterar a geometria visível.

> **Nota:** Estes valores de EMA (α=0.55) e RDP (ε=1.5px) foram os valores iniciais. Foram posteriormente ajustados para α=0.35 e ε=1.8px na seção "Modificado" acima.

---

## [V18] — 2026-05-25

### Modificado

**Sessão criada apenas na primeira interação real — impacto: abrir e fechar o programa sem usar não gera sessão no histórico**

Anteriormente, `init()` chamava `createSession()` de forma incondicional ao abrir o arquivo — uma sessão era escrita no IndexedDB mesmo que o usuário abrisse e fechasse o programa sem qualquer interação. Ao longo do tempo, isto acumulava sessões vazias no histórico. Agora `init()` não cria sessão. A criação acontece de forma lazy via `ensureSession()`, que é chamada automaticamente no primeiro evento real: digitar nos campos de sessão, colar uma imagem, arrastar um documento. Sessão sem interação = sessão inexistente.

Alterações técnicas:
- `init()`: removida chamada `await createSession()`
- `saveSession()`: retorna imediatamente se `sessId === null` (guard contra o intervalo de 5s sem sessão ativa)
- `ensureSession()` já existia e já era chamada por `captureImg`, `captureDoc` e `initSessionSync` — nenhuma alteração necessária nessas funções

**Remoção do launcher VBS — substituído por guia de atalho manual**

Os arquivos `CaptureEngineApp.vbs` e `CaptureEngineApp.vbs.md` foram removidos do pacote V18 por alerta de segurança (scripts VBS são bloqueados por políticas de segurança em ambientes corporativos e detectados como potencial ameaça por alguns antivírus). Substituídos pelo arquivo `CaptureEngineApp-Atalho.md` — guia passo a passo para criar um atalho Windows manualmente usando o parâmetro `--app` do Edge, sem nenhum script.

**Ícone de desenho livre — lápis em vez de caneta/pena**

O ícone do botão de desenho livre (modo Anotar) e do botão "Anotar" no modal de imagem foram substituídos por um lápis padrão (path `M17 3a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L17 3z`), mais reconhecível e intuitivo para a ação de desenho manual.

**Desenho livre suavizado com Bezier quadrático + point thinning**

O traço de desenho livre era renderizado com `lineTo` puro, produzindo linhas quebradas e tremidas especialmente em movimentos rápidos. Implementada suavização via curvas Bezier quadráticas: cada segmento usa o ponto médio entre dois pontos consecutivos como endpoint da curva, com o ponto original como ponto de controle. Adicionado point thinning (pontos com distância < 3px são descartados) para reduzir ruído sem perder fidelidade. A mesma lógica aplica-se à re-renderização do histórico (`annDrawShape`).

### Corrigido

**Português neutro — correções de regionalismo PT-PT na interface**

- `title="Guardar"` (botão de confirmar anotação) → `title="Confirmar"` — mais preciso semanticamente e neutro
- `"Fecha-as e recarrega esta página"` (erro de IDB com múltiplas abas) → `"Feche-as e recarregue esta página"` — forma verbal mais neutra
- `title="Cor (Duplo clique para Automático)"` → `title="Cor (Clique duplo para Automático)"` — ordem natural em português brasileiro

---

## [V17] — 2026-05-25

### Modificado

**Remoção do botão e mecanismo de "Nova Sessão" — impacto: usuário não consegue abrir sessões em janelas separadas fora do launcher VBS**

O botão "Nova Sessão" (ícone de duplos quadrados sobrepostos na barra de topo) foi removido por decisão de produto. O fluxo de abrir uma nova sessão numa janela independente fazia sentido apenas em conjunto com o launcher `CaptureEngineApp.vbs`; fora desse contexto, o usuário podia inadvertidamente abrir múltiplas instâncias do Capture Engine no navegador, cada uma com o seu próprio contexto de sessão, gerando confusão. A remoção garante que o fluxo de trabalho é sempre numa única janela, com navegação entre sessões feita pelo histórico interno.

Remoções associadas:
- HTML: bloco `<button id="btn-new-sess">` da barra de topo
- JS `boot()`: handler `_newSessLock` / `onclick` / `localStorage.setItem('ec_pending_session')` / `window.open()`

**Limpeza de código morto pós-remoção (auditoria V17)**

Após a remoção do botão de nova sessão, foram identificados e eliminados dois blocos de código que se tornaram dead code:

- `init()` — Bloco `ec_pending_session`: lia a chave `ec_pending_session` do localStorage para decidir se devia carregar uma sessão pendente em vez de criar uma nova. Como nada escreve mais nessa chave, o bloco de leitura + remoção + `loadSession` era código morto. Removido.

- `initPickers()` — Setups de `onclick` para `btn-img-pick` e `btn-doc-pick`: tentavam registrar handlers de clique em IDs que nunca existiram no HTML (os botões usam `onclick` inline com `document.getElementById` diretamente). Os guards `if($('btn-img-pick'))` preveniam crashes mas o código era inoperante. Removidos. Os handlers `onchange` dos `<input type="file">`, que são a parte funcional real, foram preservados.

## [V16] — 2026-05-24

### Modificado

**Documentação completamente reescrita — impacto: onboarding sem dependência de conhecimento verbal**

Toda a documentação foi auditada, reorganizada e expandida seguindo práticas comuns de boa documentação técnica (glossário, perfis de usuário, fluxos reais, FAQ). As principais mudanças:

- `readme.md` — Expandido de guia funcional para documentação completa com glossário de termos técnicos, perfis de usuário (usuário final / administrador / desenvolvedor), fluxos reais, limitações conhecidas, FAQ, e schema da base de dados. Qualquer pessoa sem contexto prévio consegue entender o sistema sem perguntar aos criadores.

- `agents.md` — Expandido com schema completo do IndexedDB (campos, tipos, obrigatoriedade, índices), documentação de `ec_pending_session`, `BOOT_HTML`, `_ensurePromise`, `isDirty`, `_vbLabelDirty`, e `sysColors`. Adicionados fluxos de comportamento em diagrama (captura de imagem, Export User, apagar sessão ativa). Adicionada tabela de referência rápida de funções críticas. Adicionada documentação de variáveis de estado global.

- `design-tokens.md` — Adicionada explicação sobre como o motor decide entre modo texto e modo binário no modal de documento. Adicionadas notas detalhadas sobre `TOKEN_TITLE_END` (obsoleto mas preservado), `TOKEN_ACCENT_FG_OVERRIDE` (vazio = automático), e `TOKEN_USER_LABEL`/`TOKEN_EQUIP_LABEL` (vazio = padrão visual).

- `CaptureEngineApp.vbs.md` — Adicionada tabela de dados em disco criados pelo launcher, nota sobre suporte exclusivo Windows, e resolução de problema de Edge instalado em caminho não-padrão.

---

## [V15] — 2026-05-24

### Corrigido

**Race condition na criação de sessões — comportamento: sem impacto visível, mas dado potencialmente corrompido**

Ao colar imagem e texto simultaneamente (dois `Ctrl+V` muito rápidos), a aplicação podia criar duas sessões em paralelo em vez de uma. O usuário não notaria imediatamente — a interface parecia normal — mas a base de dados ficaria com uma sessão "fantasma" sem conteúdo. A causa: ambas as operações assíncronas verificavam `if(sessId)return` ao mesmo tempo, antes de qualquer uma ter terminado de criar a sessão. Adicionado um mutex (`_ensurePromise`) que garante que a segunda operação espera a primeira terminar.

**Quine Engine corrompido por certos textos em tokens — comportamento: export de User produzia arquivo quebrado**

Se o administrador colocasse o texto `EXPORT MODAL` ou `FIM EXPORT MODAL` em qualquer campo do Visual Builder (título, rodapé, etc.), o Quine Engine ao fazer Export de User interpretava esse texto como um marcador de código e removia a seção HTML correspondente do arquivo exportado. O resultado era um arquivo que abria sem o modal de exportação. A função `sanitizeForQuine()` já protegia outros marcadores (`ADMIN_*`) mas não estes dois. Adicionada proteção por zero-width space nos dois marcadores em falta.

**`restoreDoc` verificava apenas metade das listas na deduplicação — comportamento: nomes potencialmente inconsistentes após restauração**

Ao restaurar um documento da lixeira, a aplicação verificava colisões de nomes apenas contra os documentos ativos. A função equivalente para imagens (`restoreImg`) e para captura inicial (`captureDoc`) já verificavam contra ambas as listas (ativos + lixeira). Esta assimetria podia resultar em nomes de arquivos internamente não-únicos em sessões com muitos documentos movidos entre ativo e lixeira. Alinhado o comportamento de `restoreDoc` com o resto do motor.

**`purgeExpired` engolia erros de base de dados em silêncio — comportamento: sessões expiradas não apagadas, sem aviso**

O bloco `try{}catch(e){}` que apaga documentos removidos durante o purge de sessões expiradas capturava erros do IndexedDB mas não os registava em lado nenhum. Se a base de dados estivesse num estado inconsistente, o purge falhava e a pasta de `removed_documents` crescia indefinidamente sem que ninguém soubesse. Adicionado `SysLogger.warn` com a mensagem de erro para diagnóstico.

**Launcher VBS falhava em pastas com nomes acentuados — comportamento: aplicação não abria, sem mensagem de erro clara**

Se o arquivo estivesse numa pasta chamada `Área de Trabalho`, `Documentação`, ou qualquer pasta com caracteres portugueses acentuados, a URI `file:///` gerada pelo launcher ficava malformada. O Edge tentava abrir o URL inválido e ou mostrava página em branco ou página de erro genérica. A função `SecureURLEncode` passou a codificar em `%HH` qualquer caractere com código ASCII > 127.

---

## [V14] — 2026-05-24

### Adicionado

**Estado inicial em branco (Pristine State) — impacto: experiência mais limpa e previsível ao abrir**

Até a V13, ao abrir a aplicação sem histórico existente, uma sessão era criada automaticamente e aparecia imediatamente no histórico (mesmo vazia). O usuário via uma entrada `#0001` no histórico mesmo antes de fazer qualquer coisa. Agora a interface abre completamente em branco. A sessão só aparece no histórico no momento em que o usuário interage pela primeira vez (cola uma imagem, escreve o nome do usuário, etc.). Histórico limpo = mente limpa.

**Bordas permanentes nos botões de captura — impacto: sem layout shift, interface mais estável**

Os botões "Adicionar Imagem" e "Adicionar Documento" passaram a ter uma borda cinzenta sempre visível (mesmo em repouso), que transita para azul no hover. Antes, a borda só aparecia no hover, causando um "salto" de 1px no layout quando o cursor passava por cima. A borda permanente elimina esse salto — o elemento nunca muda de tamanho.

**Bordas permanentes nos botões de export ZIP — impacto: consistência visual no modo ZIP**

Os botões "Imagens em PDF" e "Imagens Separadas" (quando o modo ZIP está ativo) passaram a usar a classe `btn-zip-cta` com borda azul permanente. Antes, a borda desaparecia ao mover o cursor — o que criava inconsistência visual com os outros botões.

**Detecção automática do tema do sistema — impacto: respeita a preferência do OS na primeira abertura**

Se o usuário abre a aplicação pela primeira vez sem ter definido preferência de tema, a app passa a seguir o tema do sistema operativo (dark/light). Depois de o usuário alternar manualmente, essa escolha fica guardada e sobrepõe-se à preferência do OS.

### Modificado

**Ícone do botão "Nova Sessão" substituído — impacto: mais harmonia visual com os outros ícones da barra de topo**

O ícone de "quadrado com +" foi substituído pelo ícone de "duplos quadrados sobrepostos" (o mesmo SVG do botão "Imagens Separadas"). A razão foi puramente visual: o conjunto de ícones da barra de topo ficou mais coeso.

**FAB mobile em estado neutro — impacto: menos distração em mobile**

O botão flutuante de colar em mobile passou de sempre azul/accent para cinzento discreto em repouso. O azul só aparece no momento exato do toque (`:active`). Em mobile, um botão sempre azul chama atenção desnecessariamente — a cor deve sinalizar ação, não presença constante.

**Chips de seleção de modo (Auto/Vertical/Horizontal) — impacto: clareza visual sobre qual modo está ativo**

O chip selecionado passou a ter borda cinzenta permanente (que vai para azul no hover). Os chips não selecionados ficam sem borda em todos os estados. O contraste é claro: borda = ativo, sem borda = inativo.

**Auto-colapso da sidebar de histórico quando vazia — impacto: mais espaço disponível automaticamente**

Quando o histórico está completamente vazio e o usuário clica fora da sidebar, ela fecha sozinha. Antes ficava aberta mesmo sem conteúdo.

**Espaçamento da left sidebar otimizado — impacto: menos espaço morto em monitores grandes**

Os gaps e paddings internos da coluna esquerda foram reduzidos de valores maiores para valores `clamp` mais compactos. Em monitores de alta resolução, a versão anterior desperdiçava demasiado espaço vertical entre os campos.

### Corrigido

**Touch targets em mobile falhavam — comportamento: apenas 25% esquerdo dos cards respondia a toque**

Em telas com `max-width: 900px`, clicar/tocar num miniatura de imagem só funcionava se o toque fosse no quarto esquerdo do card. O resto da área não respondia. A causa era um overlay CSS (`pointer-events: auto`) que intercetava os eventos antes de chegarem ao elemento correto. Corrigido com regras defensivas: `pointer-events: auto` + `touch-action: manipulation` nos elementos corretos, `pointer-events: none` forçado no overlay.

**Sessão reutilizada ao reabrir a app — comportamento: estado "sujo" ao abrir em vez de interface limpa**

Ao reabrir a aplicação, o `init()` verificava se havia uma sessão vazia no IndexedDB e reutilizava-a. O resultado era que dados da sessão anterior (nome do usuário, configurações) podiam persistir indevidamente. Agora `init()` chama sempre `createSession()` de forma incondicional (exceto quando há uma sessão pendente explícita via `localStorage`).

**Auto-save demorava 5 segundos após digitar — comportamento: primeiros caracteres podiam perder-se num crash**

O handler dos campos User e Equipamento marcava `isDirty=true` mas aguardava o intervalo de auto-save (5 segundos) para escrever no IndexedDB. Se a aplicação fechasse ou o navegador crashasse nos primeiros 5 segundos, o texto perdia-se. Agora `triggerSave()` é chamado imediatamente a cada keystroke — a latência de escrita passa de até 5 segundos para imediata.

**Campos de texto não limpavam ao apagar sessão ativa — comportamento: texto fantasma visível após apagar**

Ao apagar a sessão atualmente ativa, os campos User, Equipamento e Nome mantinham os valores na tela. Visualmente parecia que ainda havia dados de sessão, quando na verdade não havia sessão nenhuma. Os três campos passaram a ser zerados explicitamente no reset.

**Nova sessão criada automaticamente após apagar — comportamento: apagar a última sessão criava imediatamente uma nova**

Após apagar a sessão ativa, o motor criava automaticamente uma nova sessão vazia que aparecia imediatamente no histórico. O usuário que apagou a última sessão intencionalmente ficava com `#0001` de volta no histórico sem ter pedido isso. A criação automática foi removida — o interface fica em branco e aguarda interação real.

**Navegação automática ao apagar sessão ativa — comportamento: tela ficava vazio mesmo com sessões adjacentes**

Ao apagar a sessão ativa com histórico existente, a interface ficava em branco em vez de navegar para a sessão adjacente. Reescrita a lógica: antes de apagar, o motor captura qual é a sessão vizinha (`allBefore[idx+1] || allBefore[idx-1]`), e após apagar navega automaticamente para ela. Se não houver vizinha, aplica o estado pristine completo.

**Fechar modal de imagem clicando no fundo não funcionava — comportamento: só o botão × fechava**

Clicar na área escura fora da imagem devia fechar o modal, mas não funcionava. A causa: o `.modal-box` ocupa `96vw × 94vh` com fundo transparente, e o `#ann-viewport` (o canvas de anotação) cobria toda a área de "fundo" e intercetava os cliques. Corrigido adicionando `#ann-viewport` como alvo válido de fecho por backdrop, sem afetar o bloqueio de fecho durante zoom ou anotação ativa.

**Sidebar mostrava texto errado ao limpar rótulos no Visual Builder — comportamento: limpeza não era refletida em tempo real**

Ao apagar o rótulo de "Campo 1" ou "Campo 2" no Visual Builder, o campo correspondente na sidebar não limpava — mantinha "User" ou "Equipamento" como texto fixo. O fallback `|| 'User'` no código da sidebar sobrepunha-se ao valor vazio. Removidos os fallbacks — a sidebar agora espelha exatamente o que está no Visual Builder, incluindo o estado vazio.

### Visual Builder — Melhorias UX

**Terminologia "evergreen" no Visual Builder — impacto: funciona para qualquer contexto de uso, não só suporte técnico**

Os títulos das linhas do VB mudaram de referências hardcoded a "User" e "Equipamento" para "Campo 1", "Campo 2", "Rótulo — Campo 1" e "Rótulo — Campo 2". Uma organização que usa o CE para outro fim (ex: jurídico) não quer ver "Equipamento" hardcoded na interface de configuração.

**Fecho do Visual Builder apenas pelo × — impacto: sem perdas acidentais de configuração**

O Visual Builder deixou de fechar ao clicar no backdrop (área escura fora do modal). Fechar por clique acidental a meio de uma configuração era frustrante — todas as alterações não guardadas perdiam-se. Agora só o botão × fecha.

**Rótulo "Qualidade PDF" clarificada — impacto: sem confusão sobre o que é comprimido**

O rótulo passou de `"Qualidade PDF (JPEG)"` para `"Qualidade do PDF"`. A descrição foi atualizada para explicar que as imagens PNG originais são convertidas para JPEG internamente *apenas durante a geração do PDF* — os arquivos originais na sessão ficam sempre em PNG. Vários usuários confundiam esta compressão com uma degradação permanente dos originais.

---

## [V13] — 2026-05-22

### Adicionado

**Menu dinâmico de opções ZIP — impacto: clareza sobre as duas formas de exportar ZIP**

Ao clicar no botão ZIP quando há imagens na sessão, a interface revela dois botões de escolha: "Imagens em PDF" e "Imagens Separadas". Antes, estas opções eram menos óbvias. Os novos botões usam estilo outline com uppercase, estilo consistente com os chips de seleção de modo.

### Corrigido

**ReferenceError no modal de cópia de texto — comportamento: botão Copiar falhava silenciosamente**

Um erro de referência a variável (`ReferenceError`) no bloco `catch` do modal de cópia de texto fazia com que, se a cópia falhasse, o código de recuperação também falhasse. O usuário via o botão reagir mas nada acontecia e nenhuma mensagem de erro aparecia. Corrigido com referência correta ao elemento de botão.

**Purge baseado na data errada — comportamento: sessões ativas eram apagadas prematuramente**

O purge automático calculava a idade de uma sessão com base em `createdAt` (data de criação), não em `updatedAt` (data de última atividade). Uma sessão criada há 3 dias mas usada ontem seria apagada — o critério correto é a última atividade, não a criação. Corrigido para usar `updatedAt`.

**Colisões de nomes com itens na lixeira — comportamento: deduplicação incompleta permitia nomes duplicados internamente**

A deduplicação de nomes verificava apenas os itens ativos. Um item na lixeira com o mesmo nome de um item sendo capturado não era detectado. Em casos extremos podia causar conflitos no ZIP. Estendida a verificação para incluir sempre `removed_images` e `removed_documents`.

**Nomes com acentos vazios no ZIP — comportamento: arquivos com nomes acentuados apareciam sem nome no ZIP**

Ao criar o ZIP, nomes de arquivos com acentos (`imagem-ã.png`) eram processados sem `normalize('NFD')`, resultando em strings vazias ou corrompidas no ZIP dependendo do sistema operativo. Adicionada normalização NFD antes do empacotamento.

**Tecla Escape fechava o visualizador inteiro durante anotação — comportamento: perda de trabalho de anotação**

Pressionar Escape com o modo de anotação ativo e uma ferramenta de desenho selecionada devia apenas cancelar a ferramenta de desenho — não fechar o modal. Antes fechava tudo. Isolado o handler de Escape para agir apenas no contexto correto.

---

## [V12] — 2026-05-22

### Adicionado

**Motor de zoom com física "zoom-to-pointer" — impacto: experiência de visualização fluida e natural**

O visualizador de imagens foi reescrito do zero. O zoom com scroll/roda do mouse passa a centrar-se exatamente no ponto onde o cursor está — se amplia o canto superior direito, é esse canto que fica no centro. Antes o zoom centrava-se sempre no centro da imagem, forçando o usuário a fazer pan depois de cada zoom. Limites de 20% a 1000%. Barra de controle flutuante com glassmorphism que aparece apenas quando o zoom é diferente de 100%.

**Modal de histórico centralizado em mobile — impacto: uso com o polegar muito mais fácil em smartphones**

Em telas pequenos (`max-width: 900px`), o histórico de sessões passou de drawer lateral para modal centralizado. A largura e altura do modal foram otimizadas para uso com o polegar — targets de toque maiores, posição central mais acessível.

**Body scroll lock no modal de histórico mobile — impacto: sem rolar o fundo acidentalmente**

Ao abrir o histórico em mobile, `document.body.overflow = 'hidden'` previne que o conteúdo principal role enquanto o usuário navega no modal. Ao fechar, o scroll é restaurado.

**Rótulos personalizáveis no Visual Builder — impacto: o CE funciona para qualquer domínio, não apenas suporte técnico**

Adicionados dois novos tokens (`TOKEN_USER_LABEL`, `TOKEN_EQUIP_LABEL`) e dois campos no Visual Builder para renomear os rótulos "User" e "Equipamento". Uma clínica pode querer "Médico" e "Paciente"; um escritório jurídico pode querer "Advogado" e "Processo".

**Nomeação cronológica de sessões (#0001, #0002...) — impacto: histórico ordenado e sem ambiguidade**

Sessões sem nome digitado pelo usuário passaram de `Sessão-1` para `#0001`, `#0002`, etc. O formato com zeros à esquerda garante ordenação alfabética correta em qualquer sistema — `#0009` vem antes de `#0010`, ao contrário de `Sessão-9` vs `Sessão-10`.

### Corrigido

**Colar com Ctrl+V falhava em Edge/WebKit — comportamento: área de transferência ignorado silenciosamente em certos navegadores**

Em algumas versões do Edge e navegadores baseados em WebKit, `DataTransferItemList` não é iterável com `for...of`. O loop de leitura da área de transferência falhava silenciosamente sem colar nada. Substituído por iteração com índice numérico explícito (`for(let i=0; i<items.length; i++)`), que funciona em todos os navegadores.

**Eventos fantasma bloqueavam a interface em mobile — comportamento: clicar na grade de imagens mudava de sessão**

O `#sb-content` (a lista de sessões, invisível quando a sidebar está fechada) tinha `pointer-events: auto` mesmo quando não estava visível. Em mobile, a camada invisível intercetava cliques sobre a grade de imagens e ativava sessões no histórico sem o usuário saber. Corrigido: `pointer-events: auto` apenas quando o modal está aberto (`.mobile-open`).

---

## [V11] — 2026-05-20

### Adicionado

**Sidebar esquerda em altura completa — impacto: sem cortes em janelas pequenas**

A sidebar esquerda passou a ocupar 100% da altura disponível. Em telas verticais curtos (janelas pequenas ou resoluções baixas), a versão anterior cortava o fundo da sidebar.

**Compressão vertical fluida — impacto: interface utilizável em qualquer tamanho de janela**

Usando `flex-shrink: 1` e `clamp` com `vh`, os elementos da sidebar esquerda comprimem-se suavemente quando a janela encolhe, antes de ativar scroll. Evita que os botões PDF/ZIP sejam cortados em janelas baixas.

### Corrigido

**Dados de sessão vazavam entre sessões — comportamento: campos mostravam texto de uma sessão anterior**

Ao navegar para uma sessão diferente, campos não preenchidos nessa sessão mostravam os valores da sessão anterior. A causa: a atribuição usava `|| 'valor_anterior'` em vez de atribuição incondicional. Corrigido com zeragem explícita antes de atribuir novos valores.

**Todas as sessões mostravam a mesma hora — comportamento: histórico inútil para ordenação temporal**

A lista de histórico exibia o horário do último auto-save (o mesmo para todas as sessões). A data mostrada passou a ser `createdAt` (data de criação da sessão), que nunca muda.

---

## [V10] — 2026-05-19

### Adicionado

**Content Security Policy — impacto: proteção adicional contra injeção de scripts**

Adicionada metatag CSP no `<head>` que restringe quais scripts e estilos podem ser carregados. Num arquivo que corre localmente com `file://`, esta é uma camada extra de defesa contra conteúdo injetado.

**Mini-modal de texto para anotações — impacto: adicionar texto nas imagens sem popups do sistema**

A ferramenta de texto no anotador usava `prompt()` — o popup nativo do navegador que congela toda a interface e tem estilo diferente em cada navegador. Substituído por um mini-modal interno (`#ann-text-overlay`) com estilo consistente, foco automático, e suporte a Enter/Escape.

**`TOKEN_DEBUG_MODE` — impacto: logs de debug invisíveis para usuários finais**

Adicionado token que controla se `SysLogger` escreve no console do navegador. Em exports de User, este token é automaticamente definido como `false` — os usuários finais nunca veem logs técnicos no console.

### Corrigido

**Path traversal e colisões no ZIP — comportamento: arquivos podiam sobrescrever-se mutuamente**

Nomes de arquivos com `/`, `\`, ou `../` podiam criar estruturas de pastas não intencionais dentro do ZIP, ou sobrescrever arquivos uns com os outros. Adicionada sanitização de todos estes caracteres e verificação de unicidade cross-lista antes do empacotamento.

**Caracteres `$` corrompiam o HTML exportado pelo Quine — comportamento: arquivo exportado quebrado**

A função `.replace()` do JavaScript trata `$` no segundo argumento como referência especial a grupos de captura do regex. Um token com o valor `$1` ou `$$` corromperia silenciosamente o HTML gerado. Substituídas as strings de substituição simples por funções callback, que não têm este comportamento especial.

**Export do Quine com DOM mutado — comportamento: arquivo exportado diferente do original**

Se o Quine não conseguisse ler o arquivo original via `fetch(location.href)` (ex: quando corre em `file://` sem servidor), usava `document.documentElement.outerHTML` — o DOM atual, com todas as mutações de runtime (legendas editadas, contadores atualizados). O arquivo exportado ficava "sujo" com estado da sessão atual. Corrigido usando a constante estática `BOOT_HTML` como fallback — capturada antes de qualquer mutação.

---

## [V9] — 2026-05-19

### Adicionado

**Rodapé institucional — impacto: identificação da ferramenta em cada janela**

Adicionado rodapé com texto configurável via `TOKEN_FOOTER_TEXT`. O token `{YEAR}` é substituído automaticamente pelo ano atual. Opacidade 50% e `pointer-events: none` — presente mas discreto.

**Estados visuais de sessão na sidebar — impacto: sempre claro qual a sessão ativa**

A sessão ativa na sidebar passou a ter fundo `var(--bg)` (ligeiramente diferente do fundo da sidebar), distinguindo-a claramente das sessões inativas. Hover suave nos itens inativos.

**Persistência da sidebar aberta entre sessões — impacto: navegação mais rápida entre sessões**

Ao clicar numa sessão diferente no histórico, a sidebar permanece aberta. Antes fechava automaticamente a cada navegação, forçando o usuário a reabri-la para cada mudança de sessão.

### Corrigido

**FOUC (Flash of Unstyled Content) em dark mode — comportamento: flash branco ao abrir em modo escuro**

Ao abrir a aplicação em modo escuro, havia um flash branco momentâneo antes de o JavaScript aplicar a classe `.dark`. Corrigido com um script síncrono imediatamente após `<body>` que aplica `.dark` antes de qualquer pintura do DOM.

**Bordas residuais nos campos de User e Equipamento — comportamento: borda visível em repouso que não devia estar**

Os campos User e Equipamento mostravam uma borda visível em repouso e tinham listeners `mouseover/mouseout` que alteravam o estilo. O design correto é sem borda em repouso, com `box-shadow` apenas no foco. Removidos os listeners e as bordas inline.

---

## [V8] — 2026-05-18

### Adicionado

**Cantos perfeitamente retos em imagens — impacto: imagens como evidências, não como decoração**

Miniaturas, wrappers e legendas de imagens passaram a ter `border-radius: 0`. A distinção visual é intencional: elementos de texto (botões, cards, modais) têm cantos arredondados — são interfaces amigáveis. Imagens têm cantos retos — são evidências técnicas, precisas e formais.

**Design borderless em cards de documentos — impacto: interface mais limpa, menos "tabular"**

Os cards de documentos (`.d-item`) passaram a ter `border: 1px solid transparent` em vez de borda visível. Os documentos flutuam sobre o fundo sem criar uma grade rígida de linhas.

**Lixeira unificada (Trash Bar) — impacto: recuperação fácil de items removidos por engano**

A barra inferior de lixeira foi integrada com botões de restauração e download direto, sem precisar de abrir um modal separado para cada item.

### Corrigido

**Nomes duplicados e prefixos `001-` nos ZIPs — comportamento: ZIPs com arquivos incorretamente nomeados ou colisões**

Capturas sequenciais podiam gerar nomes duplicados em certos fluxos. O ZIP exportado incluía prefixos numéricos (`001-imagem-1.png`) desnecessários. Corrigido o algoritmo de deduplicação e removidos os prefixos — os nomes dos arquivos no ZIP são agora as legendas limpas das imagens.

---

## [V7] — 2026-05-17

### Base da Arquitetura Atual

Esta versão estabeleceu as fundações sobre as quais todo o motor assenta:

- **IndexedDB com 5 object stores:** `sessions`, `images`, `documents`, `removed_images`, `removed_documents` — persistência local, assíncrona, sem localStorage para dados grandes
- **Visualizador de texto modal:** Abre documentos de texto inline com área de texto monoespaçada; arquivos binários (PDF, DOCX) mostram mensagem amigável para download
- **Anotador vetorial:** Desenho sobre capturas de tela com círculos, retângulos, setas, texto livre — achatamento lossless direto em PNG (as anotações ficam permanentes na imagem)

---

*Capture Engine · Zero-Dependency Quine System*

