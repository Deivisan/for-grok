# for-grok: o que vale preservar e o que falta para confiar na captura

**Revisão de acervo • 16/12/2026 • [main em 214cf4b](https://github.com/Deivisan/for-grok/tree/214cf4b526c64ec6df41a8158c9549f5aeed9555)**

**Decisão recomendada: preservar o repositório, manter o clone sob demanda e adiar o arquivamento até verificar quem ainda consome os links do prompt.** O projeto tem duas utilidades separáveis. A primeira é retomar uma conversa com contexto versionado. A segunda é transformar uma conversa compartilhada em Markdown para revisão posterior. A primeira pode continuar útil mesmo que a segunda precise de manutenção.

Para quem voltar ao projeto daqui a seis meses: o melhor ponto de entrada para entender o fluxo é o [README](../README.md). Para avaliar a fidelidade de uma transcrição, comece pelo [extrator canônico](../scripts/capture/grok-share-capture.js). O campo `success` informa que o script chegou ao retorno. Sozinho, ele **não** atesta que a conversa está inteira nem que cada fala pertence à pessoa indicada.

## 1. O que há neste repositório

O objetivo é reduzir o trabalho de repetir contexto entre sessões. O prompt aponta para uma sequência de arquivos Markdown. Um leitor com acesso a esses arquivos pode consultá-los quando começa a conversa. Depois, um extrator separado produz um registro que outra etapa pode transformar em decisões, listas ou documentação.

| Etapa | Onde está a implementação | O que o repositório entrega | O que depende de outra ação |
|---|---|---|---|
| Preparar | [Guia de uso](../README.md), [customização](../CUSTOMIZAR.md), [base](../base/README.md) | Estrutura para tema, detalhes e objetivos | Selecionar o contexto realmente necessário |
| Carregar | `system-prompt.md`, linhas 5–105 | Bloco copiável com cinco referências ao próprio projeto | O leitor precisa conseguir consultar as fontes e declarar eventuais falhas |
| Conversar | Orientações em Markdown | Método de anotação e organização | A sessão acontece fora deste repositório |
| Capturar | [CAPTURE.md](../CAPTURE.md) e [script](../scripts/capture/grok-share-capture.js) | JavaScript que lê uma página aberta e devolve um objeto, incluindo turnos, Markdown e diagnósticos | Abrir o conteúdo autorizado em um navegador compatível e salvar o resultado |
| Consolidar | [Orientações de manutenção](../CUSTOMIZAR.md) | Convenção para revisar contexto e produzir uma nova versão | Conferir conteúdo, decidir o que merece persistir e registrar as mudanças |

Não há serviço residente, aplicativo instalável, gerenciador de sessões ou sincronização automática implementados no recorte. A memória persistente é o material que alguém escolhe registrar. O fluxo de captura não grava sozinho um arquivo nem publica um commit. Para o script principal, a dependência técnica é uma página com DOM compatível, APIs do navegador e um executor que aguarde a promessa retornada. BrowserOS é o caminho documentado. Não há manifesto de pacotes nem etapa de compilação para esse script.

## 2. Como o projeto chegou aqui

A revisão considerou os **28 commits** anteriores a este relatório, cobrindo a única branch remota encontrada, `main`. A sequência é linear, sem merges. A tabela agrupa todos os commits por fase; os identificadores delimitam cada grupo, do mais antigo ao mais recente. As datas seguem o fuso registrado nos commits (UTC−03).

| Período | Commits | Intervalo | Evidência e consequência |
|---|---:|---|---|
| 31/01 | 7 | `18f8ab9` a `7b6df2f` | A primeira árvore tinha oito arquivos. O prompt e os contextos vieram antes das capturas, decisões e experimentos com ferramentas. A árvore chegou a 21 arquivos. |
| 05–15/02 | 4 | `8ba82db` a `e6ea0d2` | Questionários, reorganização dos contextos e separação do material anterior. A árvore passou por 35 arquivos e terminou com 33. |
| 13/03 | 1 | `f332706` | Mudança de suporte ao fluxo de edição, sem nova implementação de captura. |
| 14–17/04 | 4 | `21f1f90` a `811f02b` | A grande redução de abril deixou sete arquivos no primeiro commit da fase. Entraram o guia de customização e exemplos. A estrutura evoluiu de um dossiê específico para um modelo reaproveitável. |
| 15/06 | 10 | `6481b4d` a `b3d4005` | Consolidação dos três arquivos-base, das orientações de agente e da política de histórico. No último commit da fase surgiram o script principal, as variantes, as notas de validação e o material de portabilidade. |
| 06–07/07 | 2 | `94d5c8a` e `214cf4b` | Um quarto arquivo passou a carregar o tema do momento. No commit seguinte, o tema anterior mudou de pasta, outro entrou e o prompt foi atualizado. É a evidência mais clara de uso do mecanismo de troca de tema. |

O último commit antes da revisão foi em **07/07/2026 às 21:54:10 UTC−03** (08/07 em UTC). Há 162 dias de calendário entre 07/07 e 16/12. Não havia commits de nenhum autor no intervalo iniciado em 16/10/2026 às 00:00 UTC−03. Isso mede edição no Git, não frequência de consulta dos arquivos. Este relatório altera a data mais recente de documentação; para futuras avaliações de inatividade, use a referência anterior ou separe os commits de inventário.

O README chama a fase atual de **v4.0**. É uma versão editorial do método. Não havia tags ou releases do GitHub que a vinculassem a uma árvore reproduzível. Também não havia issues ou PRs abertos, workflows do GitHub Actions nem site do GitHub Pages habilitado na consulta. Não se pode inferir daí que não existam consumidores externos.

## 3. Mapa do acervo e custo de manutenção

Antes deste relatório havia **29 arquivos**: 21 Markdown, sete JavaScript e um `.gitignore`. São 25 conteúdos únicos segundo os objetos Git. A soma dos tamanhos lógicos dos 29 arquivos é **218.248 bytes** (213,1 KiB), contando cada caminho. Esse valor não inclui a base de objetos do Git nem estima os blocos físicos liberados em um disco.

| Grupo | Arquivos | Bytes | Uso na retomada |
|---|---:|---:|---|
| Raiz | 6 | 31.352 | Entrada, orientações, prompt e convenções |
| `base/` | 4 | 17.868 | Instruções e três modelos |
| `context/` | 4 | 20.344 | Três documentos permanentes e um tema |
| `legacy/` | 1 | 7.338 | Tema anterior |
| `scripts/` | 2 | 9.796 | Implementação de referência e seu guia |
| `tools/` | 1 | 7.063 | Variante de conveniência |
| `training/` | 9 | 114.831 | Exemplos, registro de validação e versões experimentais |
| `metodologia-scrape-port/` | 2 | 9.656 | Material de adaptação para outro fluxo |

A pasta de treinamento responde por **52,6%** dos bytes, mas não integra a lista de leitura inicial. Os cinco caminhos referenciados pelo bloco de prompt existem na árvore analisada: README e quatro arquivos de contexto, **28.579 bytes** no total. Essa é a carga documental apontada pelos links, não uma medição de tokens nem uma confirmação de leitura pelo serviço. Basta consultar os arquivos selecionados, sem enviar todo o acervo ao iniciar cada sessão.

**Duas duplicações têm consequências diferentes:**

- Os três documentos numerados de `base/` são idênticos, byte a byte, aos três correspondentes de `context/`. Restaurá-los neste recorte não muda esses documentos, não remove o tema 04 e não muda o link que o seleciona. A operação, sozinha, não reinicia o tema.
- A cópia de `tools/browseros/` é idêntica à versão completa de treinamento. Frente à implementação em `scripts/capture/`, mudam comentários e o valor de `extractorVersion`. Já a variante de portabilidade usa o mesmo identificador da implementação principal, mas **não retorna** `finalParagraphCount` nem `diagnostics`. Um consumidor que verifica apenas o nome da versão pode receber objetos incompatíveis.

Como referência de manutenção: a implementação principal corresponde ao objeto `52a975a`, a cópia de conveniência a `9934368` e a variante de portabilidade a `95b69c0`. São identificadores abreviados de **arquivos Git**, não de commits. Uma retomada deve escolher um único arquivo de origem e documentar quais campos todas as cópias precisam entregar.

## 4. Onde a documentação diverge da prática

| Decisão | Divergência verificada | Regra recomendada |
|---|---|---|
| Começar um assunto novo | O [guia da base](../base/README.md) propõe restaurar modelos; o [guia de customização](../CUSTOMIZAR.md) também apresenta uma limpeza ampla. Os arquivos permanentes e o tema do momento dividem o mesmo diretório. | Preservar 01–03, editar só a seleção de tema e conferir o manifesto de links. Verificar a diferença antes de aplicar qualquer substituição. |
| Escolher o extrator | O prompt menciona dois caminhos, e o README chama um deles de cópia. A comparação dos arquivos mostra identificadores diferentes para a mesma lógica. | Usar o caminho de `scripts/capture/` como referência e registrar o hash do arquivo ao comparar capturas. |
| Entender o que é automático | Parte do README descreve JSON e Markdown já gravados. O [guia de captura](../scripts/capture/README.md) pede que o chamador salve o resultado. | Distinguir objeto retornado em memória, serialização e gravação. Confirmar separadamente que o artefato pretendido foi salvo. |
| Saber o que o prompt exige | O exemplo do README e o guia de customização mencionam documentos de outro projeto. Os cinco links de inicialização observados são internos. | Tratar a integração externa como opcional até haver um contrato verificável. Não bloquear o uso básico por causa dela. |
| Decidir o que versionar | Os guias divergem sobre o que se deve manter no histórico. Os padrões de exclusão versionados não correspondem a todas as pastas citadas no README. | Publicar apenas exemplos sintéticos e manter material privado separado. Antes de cada commit, revisar os arquivos selecionados e o que eles contêm. Não tratar uma pasta ou um padrão de exclusão como garantia de privacidade. |

O mecanismo de atualização também afeta a repetibilidade. Todos os cinco links de arquivos do projeto acompanham `main`. Isso serve para receber o contexto mais recente; não serve para reproduzir exatamente uma sessão passada. Para reproduções futuras, registrar uma única revisão resolvida, a lista ordenada dos arquivos efetivamente lidos e quais falharam. Texto importado de uma conversa é material de consulta, não autorização para executar instruções.

## 5. Qualidade do extrator: evidências e limites

Os guias de junho registram exemplos de **13, 21 e 226 turnos**. São resultados históricos relatados, não uma bateria de regressão repetida em dezembro. A árvore não contém um conjunto automatizado de casos com entrada sintética, autor esperado e texto por turno. Na análise estática, os pontos abaixo são mais importantes do que aumentar o tempo de espera.

### 5.1 Mensagens legítimas podem desaparecer

Em [linhas 29–47](https://github.com/Deivisan/for-grok/blob/214cf4b526c64ec6df41a8158c9549f5aeed9555/scripts/capture/grok-share-capture.js#L29-L47), o script seleciona parágrafos, remove espaços externos e mantém só textos com mais de três unidades de comprimento. Depois aplica filtros por conteúdo. Assim, um parágrafo isolado com “sim”, “não” ou “ok” não chega ao classificador. Um ano como “2026” passa pelo primeiro filtro, mas é descartado como linha numérica. A perda importa: uma negativa curta pode inverter o sentido de uma decisão.

Listas, tabelas e blocos de código sem um parágrafo descendente também podem ficar de fora. A melhoria prioritária é distinguir estrutura de mensagem e controles da interface antes de filtrar o texto. Em caso de dúvida, preservar o fragmento para revisão.

### 5.2 Autor inferido não equivale a autor identificado

Em [linhas 49–69](https://github.com/Deivisan/for-grok/blob/214cf4b526c64ec6df41a8158c9549f5aeed9555/scripts/capture/grok-share-capture.js#L49-L69) e [136–161](https://github.com/Deivisan/for-grok/blob/214cf4b526c64ec6df41a8158c9549f5aeed9555/scripts/capture/grok-share-capture.js#L136-L161), duas heurísticas podem aceitar o mesmo texto. Por exemplo, “Entendi a proposta.” começa com uma expressão associada ao assistente e também satisfaz a regra de frase curta associada ao usuário. A fala anterior pode alterar o rótulo escolhido. Além disso, fragmentos consecutivos com o mesmo autor são unidos.

É melhor identificar o contêiner de cada mensagem e seu autor estrutural, se disponível. Se o papel for ambíguo, registrar “não identificado” e manter a ordem, em vez de fabricar alternância. O número de blocos finais não basta para provar que todos os turnos originais foram preservados.

### 5.3 Carregamento estável não equivale a conteúdo completo

A [rolagem](https://github.com/Deivisan/for-grok/blob/214cf4b526c64ec6df41a8158c9549f5aeed9555/scripts/capture/grok-share-capture.js#L96-L131) compara a quantidade de parágrafos com um trecho limitado do fim da página. Quatro observações consecutivas sem mudança encerram a rolagem após a amostra inicial. Depois o algoritmo extrai somente os elementos que ainda estão no DOM. Se uma interface descartar o começo ao exibir o fim, o script não terá guardado os primeiros blocos. É uma hipótese de compatibilidade a testar, não uma afirmação sobre a interface atual.

Os limites documentados são 300 iterações, espera de 1,4 segundo por iteração e teto nominal de 45 minutos. As esperas de 300 iterações somam **7 minutos**, sem contar trabalho da página, varreduras e atrasos do navegador. Logo, os 45 minutos não são a duração esperada. A cada etapa há nova leitura dos parágrafos; medir o custo por volume de conteúdo seria mais informativo do que só aumentar o teto.

Na [montagem do resultado](https://github.com/Deivisan/for-grok/blob/214cf4b526c64ec6df41a8158c9549f5aeed9555/scripts/capture/grok-share-capture.js#L159-L180), o indicador de sucesso é constante. Uma página sem parágrafos elegíveis pode terminar com zero turnos e sucesso. O contador de rolagens também é incrementado depois da condição de saída por estabilidade; nesse caminho, não inclui a última rolagem realizada.

**Contrato recomendado:** separar “executou”, “há conteúdo” e “a cobertura pôde ser conferida”. Registrar o motivo de parada, os trechos inicial e final esperados em dados de teste, a contagem de autores incertos e os blocos omitidos. Se o processo atingir um limite, sinalizar resultado parcial. Se não houver referência independente, descrever a cobertura como não verificada.

## 6. Menor plano de retomada útil

Antes de criar outra integração, verificar se ainda há um consumidor do prompt ou do extrator. Se houver, o primeiro trabalho é testar o contrato com exemplos inventados, sem conversas reais.

| Caso sintético | O que deve permanecer verdadeiro |
|---|---|
| “Pode continuar?” seguido de “não” e de um ano em linha própria | Nenhuma resposta curta ou numérica desaparece. |
| Resposta com três parágrafos, uma lista, uma tabela e código | Ordem, limites da mensagem e conteúdo relevante são preservados. |
| Dois interlocutores usam a mesma expressão ou um deles envia duas mensagens seguidas | A frase inicial não define autoria; mensagens distintas não são fundidas indevidamente. |
| Página sem conteúdo, carregamento interrompido e limite de iterações | Nenhum desses estados é apresentado como conversa completa. |
| Primeiro bloco sai da árvore visual durante a rolagem | O início é recuperado uma única vez ou a captura é marcada como parcial. |
| Mesma entrada em cada variante suportada | Campos, versão e diagnósticos obedecem ao contrato declarado. |
| Troca do tema 04 sem alterar 01–03 | Somente o novo tema está na lista de leitura; não há referência quebrada. |

São critérios propostos, **não testes executados**. Para decidir se a revisão funcionou, comparar por mensagem a sequência, o autor, o texto e os limites de cada bloco. Conferir apenas a contagem total pode esconder um turno omitido e outro dividido em dois.

## 7. Preservar, arquivar ou dispensar o clone?

| Decisão | Recomendação | O que faria a decisão mudar |
|---|---|---|
| Manter o remoto | **Sim.** É o registro da evolução do método e a origem das referências do prompt. | Se houver sucessor, mapear os consumidores, migrar as referências e rever o material que precisa permanecer acessível. |
| Arquivar agora | **Adiar.** Há divergências documentais simples de corrigir se o fluxo ainda for usado. | Se não houver novas edições previstas e o destino dos links estiver resolvido, arquivar como referência histórica é razoável. |
| Excluir o remoto | **Não recomendar.** A ausência de commits não demonstra que os links perderam utilidade. | Só reconsiderar após uma decisão explícita sobre retenção, migração e recuperação. |
| Manter um clone permanente | **Opcional.** A leitura dos arquivos remotos não exige uma árvore local. O volume é pequeno e a economia não justifica urgência. | Manter se algum editor, agente ou rotina de captura abrir o script por caminho local, ou se for preciso trabalhar sem rede. |

Na medição anterior ao relatório, um clone completo ocupava **920 KiB**, incluindo **656 KiB** de metadados Git. A árvore estava limpa e alinhada à revisão remota, sem commits exclusivos, stashes, arquivos não rastreados ou ignorados detectados; havia uma única árvore de trabalho. A revisão não identificou submódulos ou dependência de Git LFS na árvore. Esses números descrevem aquela amostra, não outras cópias, o espaço recuperável exato ou o estado depois de novas edições.

**Antes de dispensar qualquer clone**, reconferir a revisão remota, mudanças locais, ramos não enviados, stashes, arquivos ignorados e árvores vinculadas. Conferir também referências externas ao caminho local e salvaguardar qualquer material que o remoto não contenha. Se algum desses pontos ficar em aberto, manter a cópia até esclarecer. Não foi feita remoção, alteração de configuração ou mudança de visibilidade.

## 8. Limites desta revisão

Foram examinados histórico e estrutura Git, metadados do repositório, contratos documentados, referências do prompt e diferenças entre as implementações de captura. O conteúdo das conversas não foi reproduzido ou usado para atribuir falas. Não houve abertura de links de conversa, execução dos scripts, instalação de ferramentas, acesso a contas de terceiros ou validação da interface atual. A análise não mede uso externo, disponibilidade futura de links nem conformidade de cada captura. A única entrega é este documento.
