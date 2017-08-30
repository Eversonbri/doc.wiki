# Check-list de homologação

Saiba o que os analistas e testadores avaliam na aplicação

{@img b-te1.JPG}


-Limite máximo de campos (novo)

-Tentar salvar sem preencher os campos (novo)

-Tentar salvar com informações inválidas (novo)

-Campos com F2- Tentar salvar com registro recém-adicionado, salvar com registro inválido, salvar depois editar o registro do F2 e validar alteração

-Clicar em fechar ou cancelar com informações já inseridas (novo)

-Salvar apenas com informações obrigatórias (novo)

-Salvar com todas as informações preenchidas (novo)

-Alinhamento dos campos

-Limite máximo de campos na edição do registro (Limite máximo para novo e editar devem ser os mesmos)

-Tentar salvar sem preencher os campos (editar)

-Tentar salvar com informações inválidas (editar)

-Campos com F2 (Editar)- Validar salvar com registro recém adicionado, salvar com registro inválido, salvar depois editar o registro do F2 e validar alteração

-Editar salvando sem efetuar nenhuma alteração

-Editar salvando apenas com informações obrigatórias preenchidas

-Editar salvando com todas as informações preenchidas

-Alterar status individualmente

-Alterar status de vários registros ao mesmo tempo

-Validar se colunas exibidas na grid estão de acordo com o que está configurado

-Validar disposição e alinhamentos dos registros na grid ( alinhamento à esquerda- Valores à direita)

-Validar informações apresentadas na grid (dados)

-Validar ordenação de registros na grid (de acordo com o que for configurado)

-Validar ordenação de colunas na grid ( de acordo com o que for configurado)

-Validar largura das colunas (de acordo com o que for configurado)

-Validar restaurar padrão (grid)

-Validar resultado dos totalizadores

-Validar número de registros apresentados ( de acordo com o que for configurado)

-Validar links disponíveis na tela

-Validar paginação

-Validar atualização da grid

-Validar opções disponíveis para filtros

-Configurar filtros combinados

-Configurar filtros individuais

-Efetuar pesquisa e conferir resultados

-Salvar filtros

-Efetuar pesquisa com filtros já disponíveis

-Atualizar filtro já disponível e pesquisar

-Mensagens de validação para informação errada

-Validar visibilidade de informações, botões e links da tela

-Validar mensagens de erros e avisos

-Validar imprimir lista com os registros dispostos na grid pelo padrão

-Alterar quantidade de registros a serem apresentados e imprimir lista

-Realizar pesquisa e clicar em imprimir lista

-Validar registros apresentados na impressão da listagem

-Validar fechar listagem pelo link

-Validar link imprimir

-Validar a seleção de registros

-Padrão nas mensagens emitidas ao usuário (Ex.: se ao editar é emitida mensagem de sucesso em uma tela, então em todas deve acontecer o mesmo)

-Padrão de exibição de campos (Novo/Editar)

-Datas alinhadas a esquerda

-Números inteiros alinhados a esquerda

-Números decimais alinhados a direita (juntamente seu cabeçalho e totalizador)

	{ text: 'Valor',         dataIndex: 'Valor', flex: 1, type: 'float', renderer: this.rendererFloat, align: 'right' },

-Textos alinhados a esquerda

-Apagar conteúdo do campo de busca

-Máscara para datas (dd/mm/yyyy)

-Máscara para percentual (#,##0.####)

-Máscara para números decimais (depende do caso. Valores financeiros tem dois decimais fixos)

-Integridade nos processos (cancelado não se reabre nem edita; digitado não tem validade no sistema então não existe em relatórios e processos referenciados; apenas digitado se edita)

-Integridade dos cadastros (durante a busca incremental não deve buscar inativo) PONTO CRÍTICO PARA DISCUSSÃO

-Elementos básicos de um processo (listagem, consulta, processar, reabrir, cancelar, editar, criar, visualizar (espelho/relatório))

-Alterar a ordem dos itens do botão Mais opções para: Imprimir espelho, Linha divisória (-) Processar, Reabrir, Cancelar. Essa ordem deve ser a mesma em toda e qualquer tela de consulta de processo do sistema. 

-Quando abrir uma tela focar no primeiro campo habilitado.

-Se o cadastro está inativo não deve buscar na busca incremental. Isso vale para todo e qualquer cadastro.

-Ordem que os dados devem aparecer na busca incremental ( Ordem alfabética, de preferência hoje vem pela pk)

