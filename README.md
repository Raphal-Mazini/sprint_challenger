o problema não é apenas “distribuir uma planilha”. Trata-se de construir uma plataforma de gestão de casos e tarefas, capaz de controlar prioridade, continuidade, SLA, capacidade, retornos de áreas, exceções e auditoria. O núcleo da solução deve impedir que o analista conclua o cadastro, abandone a tarefa sucessora e deixe o processo consumir o prazo de 10 dias úteis.


1. Visão do produto
Nome provisório

FlowControl 360 | Gestão Operacional de Casos

Proposta de valor

Uma solução que:

importa as tarefas originadas no Conecta;
consolida as tarefas sob um único processo;
calcula SLA em dias úteis;
prioriza automaticamente o trabalho;
distribui tarefas conforme supervisão, especialização e capacidade;
obriga o tratamento das tarefas críticas antes das menos prioritárias;
conduz o analista até a próxima etapa do mesmo processo;
devolve o analista à tarefa “Aguardando” na data correta;
registra todas as ações, exceções e redistribuições;
prepara a integração de retorno ao Conecta;
produz dados operacionais confiáveis para Power BI.

A reunião registrou aproximadamente 1.054 novas tarefas em um dia, cerca de 11 mil pendências e 51 pessoas em duas esteiras, além de tarefas derivadas que ampliam significativamente a carga real. Isso exige uma estrutura baseada em processo, tarefa e evento, não uma única lista que replique o Excel.

2. Decisão arquitetural principal
Arquitetura recomendada
Plain Text
Conecta / arquivo de origem
↓
Biblioteca de entrada no SharePoint
↓
Power Automate – Importação e validação
↓
Camada operacional
SharePoint Lists no MVP
ou Dataverse na versão corporativa
↓
Power Apps Canvas
↓
Analista | Supervisor | Gestor | Auditor
↓
Power Automate – Transições, alertas e integração
↓
Conecta / Power BI / Teams / E-mail
Minha recomendação técnica
Para o protótipo controlado

Use:

Power Apps Canvas;
Power Automate Cloud;
SharePoint Lists;
SharePoint Document Library;
grupos do Microsoft Entra ID;
Power BI para acompanhamento gerencial.
Para produção de longo prazo

Considerando volume, relacionamentos, auditoria, bloqueio concorrente, segurança e expansão para outras esteiras, recomendo que a solução seja preparada para migrar a camada transacional para Microsoft Dataverse.

O próprio diagnóstico já identificou SharePoint como alternativa de MVP e Dataverse como plataforma preferencial para uma aplicação corporativa, multiesteira e auditável.

Por que não colocar tudo em uma lista do SharePoint

Isso criaria problemas de:

crescimento excessivo da lista;
relacionamentos frágeis;
dificuldade de executar transações;
duplicidade durante fluxos simultâneos;
segurança por item difícil de manter;
fórmulas não delegáveis no Power Apps;
gargalo na distribuição diária;
manutenção complicada das regras.

O risco apontado no material é real: o volume pode superar uma arquitetura simplificada em SharePoint e gerar necessidade de retrabalho.

3. Modelo funcional da solução

A solução deve ter quatro objetos centrais.

3.1 Processo

Representa o caso jurídico completo.

Um processo poderá ter:

uma ou mais tarefas;
diferentes produtos;
solicitações externas;
documentos;
responsáveis;
eventos;
integrações;
um único SLA global.
3.2 Tarefa

Representa uma atividade executável, por exemplo:

Cadastro qualificado;
Cadastro consignado;
Golpes e fraudes;
Elaborar/Subsídio;
Aguardando;
Revisão;
Regularização;
Conclusão.
3.3 Regra

Representa uma configuração operacional que poderá ser alterada sem republicar o aplicativo:

prazo;
prioridade;
elegibilidade;
transição;
checklist;
capacidade;
escalonamento;
bloqueio;
exceção.
3.4 Evento

É a trilha imutável do que aconteceu:

processo importado;
tarefa distribuída;
tarefa iniciada;
tarefa pausada;
tarefa concluída;
tarefa redistribuída;
regra aplicada;
override autorizado;
integração enviada;
erro ocorrido.

O material confirma a relação conceitual de um processo para várias tarefas, com histórico, regras, usuários e integrações vinculados.

4. Estrutura proposta no SharePoint

Não recomendo criar uma lista única. Para o MVP, crie as seguintes listas.

4.1 FC_Processos

Registro principal do caso.

Campos essenciais:

Title: número único do Conecta;
ProcessoKey: texto único normalizado;
DataRecebimento;
DataLimiteSLA;
DiasUteisRestantes;
StatusProcesso;
ClassePrioridade;
ScorePrioridade;
ProdutoPrincipal;
SupervisaoId;
ResponsavelAtualEmail;
PossuiCitacao;
PossuiAudiencia;
EmRisco;
UltimaAtualizacaoConecta;
VersaoRegistro;
Ativo.

Índices: ProcessoKey, StatusProcesso, ResponsavelAtualEmail, SupervisaoId, DataLimiteSLA e ClassePrioridade.

4.2 FC_Tarefas

Unidade operacional executável.

Campos:

TarefaKey;
ProcessoKey;
TarefaOrigemKey;
TipoTarefa;
Produto;
StatusTarefa;
DataDisponibilizacao;
DataInicio;
DataConclusao;
DataRetorno;
PrazoTarefa;
ResponsavelEmail;
SupervisaoId;
Prioridade;
ScorePrioridade;
Obrigatoria;
BloqueiaProxima;
OrdemExecucao;
MotivoConclusao;
MotivoExcecao;
ChaveIdempotencia;
LockUsuario;
LockDataHora;
Origem.

Índices: TarefaKey, ProcessoKey, StatusTarefa, ResponsavelEmail, DataRetorno, SupervisaoId e ScorePrioridade.

4.3 FC_Usuarios
Nome;
E-mail;
Perfil;
Supervisão;
Ativo;
EmFérias;
ProdutosElegíveis;
CapacidadeDiária;
Jornada;
PesoCapacidade;
LimiteEmAndamento;
DataInícioAusência;
DataFimAusência.
4.4 FC_Supervisoes
código;
nome;
supervisor responsável;
gerente;
esteira;
situação;
regra de distribuição.
4.5 FC_RegrasPrioridade
código da regra;
classe;
condição;
peso;
sequência;
produto;
tipo de tarefa;
vigência inicial;
vigência final;
status;
versão;
aprovador.
4.6 FC_Transicoes

Esta lista será o “motor de workflow”.

Exemplo:

Tarefa atual	Resultado	Próxima tarefa	Mesmo responsável	Prazo
Cadastro	Dentro do escopo	Elaborar	Sim	D0
Cadastro	Outro produto identificado	Cadastro complementar	Sim	D0
Cadastro	Fora do escopo	Encerrar processo	Sim	Imediato
Elaborar	Documento necessário	Aguardando	Sim	1, 2 ou 5 dias úteis
Elaborar	Documentação completa	Concluir	Sim	Imediato
Aguardando	Documento recebido	Elaborar/Revisar	Sim	D0

Essa parametrização é fundamental. As regras de priorização ainda estão sendo concluídas com o cliente, portanto não devem ficar codificadas diretamente em diversos botões e fórmulas.

4.7 FC_ChecklistModelos
produto;
tipo de tarefa;
código da pergunta;
rótulo;
tipo de controle;
obrigatório;
opções;
ordem;
regra de exibição;
versão.
4.8 FC_ChecklistRespostas
processo;
tarefa;
pergunta;
resposta;
usuário;
data e hora;
versão do checklist.
4.9 FC_SolicitacoesExternas
processo;
tarefa;
área solicitada;
documento solicitado;
data da solicitação;
prazo em dias úteis;
data prevista;
data recebida;
status;
responsável;
quantidade de cobranças;
última cobrança.
4.10 FC_EventosAuditoria

Lista somente de inclusão:

entidade;
registro;
ação;
valor anterior;
valor novo;
usuário;
data e hora;
origem;
FlowRunId;
motivo;
aprovador.
4.11 FC_Cargas
arquivo;
data da carga;
hash do arquivo;
quantidade recebida;
registros válidos;
registros rejeitados;
registros inseridos;
registros atualizados;
status;
duração;
mensagem de erro.
4.12 FC_Integracoes
chave idempotente;
processo;
tarefa;
operação;
hash do payload;
quantidade de tentativas;
status;
código de retorno;
resposta técnica;
próxima tentativa;
correlação.
4.13 FC_Calendario
data;
dia útil;
feriado;
nome do feriado;
unidade/UF;
índice do dia útil.

Essa lista evita cálculos inconsistentes de fim de semana e feriados. O SLA global registrado é de 10 dias úteis e as solicitações externas podem ter prazos de 1, 2 ou 5 dias úteis.

5. Motor de prioridade

A prioridade não deve depender apenas da data de chegada.

Ordem inicial sugerida
P0: vencido
P1: aguardando com retorno previsto para hoje ou atrasado
P2: citação ou audiência com prazo processual
P3: tarefa sucessora gerada no mesmo dia
P4: item próximo do SLA global
P5: entrada nova D+1
P6: demais itens

Essa classificação está alinhada com os problemas registrados: o “Aguardando” deve ser tratado antes dos casos novos, e a tarefa de Elaborar gerada após o Cadastro deve permanecer com o mesmo responsável e ser tratada no mesmo dia.

Score recomendado
Plain Text
Score =
PesoClasse
+ PesoUrgenciaSLA
+ PesoAging
+ PesoCitacaoAudiencia
+ BonusContinuidade
+ PesoRisco

Exemplo inicial:

vencido: 10.000;
retorno do dia: 8.000;
citação: 6.000;
audiência: 5.500;
sucessora D0: 5.000;
SLA em 1 dia: 4.000;
SLA em 3 dias: 2.500;
entrada D+1: 1.000;
bônus de continuidade: 500.

Esses valores devem ficar na lista FC_RegrasPrioridade, nunca espalhados pelas fórmulas do aplicativo.

6. Motor de distribuição

A distribuição deverá considerar duas dimensões separadas.

Elegibilidade

O usuário somente participa se:

está ativo;
pertence à supervisão;
conhece o produto;
não está de férias;
está dentro da jornada;
não atingiu o limite diário;
não possui impedimento;
tem capacidade disponível.
Capacidade

A distribuição igualitária simples não é suficiente. O material mostra que 1.054 entradas divididas por 51 pessoas produzem aproximadamente 20,7 cadastros por pessoa, mas cada cadastro pode gerar Elaborar, Aguardando ou outra tarefa.

Use:

Plain Text
Carga equivalente =
Σ quantidade de tarefas por tipo × peso médio do tipo

Exemplo:

Cadastro: peso 1,0;
Elaborar: peso 1,3;
Aguardando: peso 0,7;
Fraude: peso 1,6;
Consignado: peso 1,4.

Depois:

Plain Text
Capacidade disponível =
Capacidade diária ajustada - carga equivalente em aberto

O Power Automate poderá executar round-robin ponderado, sempre preservando a continuidade do processo quando a regra exigir.

7. Experiência do usuário no Power Apps

A interface deve parecer uma central de operação, não um formulário do SharePoint.

7.1 Tela inicial do analista
Cabeçalho
saudação e nome;
supervisão;
status da jornada;
última sincronização;
indicador de conectividade;
botão de ajuda.
Faixa de indicadores
tarefa obrigatória agora;
vencidas;
retornos de hoje;
sucessoras D0;
novas tarefas;
capacidade utilizada.
Área principal

Um cartão destacado:

Sua próxima tarefa obrigatória

Com:

processo;
tipo da tarefa;
produto;
justificativa da prioridade;
dias úteis restantes;
tempo em fila;
botão Iniciar tratamento.

A fila completa fica abaixo, mas tarefas inferiores aparecem bloqueadas quando existir obrigação crítica.

7.2 Semáforo de SLA
Azul: prazo confortável;
Amarelo: atenção;
Laranja: crítico;
Vermelho: vencido;
Cinza: suspenso por regra validada.

Nunca use somente cor. Mostre também texto, ícone e dias restantes, garantindo acessibilidade.

7.3 Tela do processo

Estrutura sugerida:

cabeçalho com número único e SLA;
resumo do processo;
linha do tempo;
tarefas abertas;
tarefas concluídas;
produtos identificados;
solicitações externas;
documentos;
histórico;
alertas;
próxima ação recomendada.
7.4 Workspace da tarefa

Layout em três áreas:

Esquerda
contexto do processo;
dados essenciais;
tarefas anteriores;
alertas.
Centro
checklist dinâmico;
campos da atividade;
documentos;
validações.
Direita
SLA;
próxima etapa;
pendências;
botão de conclusão;
histórico resumido.
7.5 Tela do supervisor
backlog por criticidade;
capacidade por analista;
tarefas não iniciadas;
aguardando atrasados;
distribuição simulada;
redistribuição;
ausências;
exceções;
falhas de integração.

A supervisão deve conseguir simular antes de distribuir:

“842 tarefas serão distribuídas entre 43 usuários elegíveis.
 17 permanecerão em exceção por ausência de usuário habilitado.”

7.6 Tela administrativa

Somente para administradores funcionais:

regras de prioridade;
SLAs;
transições;
checklists;
produtos;
calendários;
parâmetros;
usuários;
pesos de capacidade.
8. Fluxos do Power Automate
F01_IMPORTAR_CONECTA

Gatilho: arquivo incluído na biblioteca de entrada.

Etapas:

calcular hash do arquivo;
verificar se já foi processado;
validar nomes e tipos das colunas;
criar registro de carga;
normalizar dados;
gerar chaves;
fazer upsert de processos;
fazer upsert de tarefas;
registrar rejeições;
finalizar carga;
disparar classificação.

Se uma coluna obrigatória mudar, a carga deverá ser rejeitada sem corromper os dados anteriores. Esse cenário já está previsto nos testes do diagnóstico.

F02_CLASSIFICAR_PRIORIZAR
busca regras vigentes;
calcula SLA;
identifica vencimento;
identifica citação e audiência;
verifica retornos;
identifica sucessoras D0;
calcula score;
grava justificativa legível.
F03_DISTRIBUIR
obtém tarefas elegíveis;
agrupa por supervisão;
consulta usuários ativos;
calcula capacidade;
preserva o responsável do processo quando aplicável;
executa round-robin ponderado;
registra cada decisão;
envia resumo ao supervisor.
F04_INICIAR_TAREFA

Flow chamado pelo Power Apps:

confirma se a tarefa ainda está disponível;
verifica se não existe obrigação superior;
cria lock lógico;
grava início;
registra auditoria;
devolve autorização ao aplicativo.
F05_CONCLUIR_TAREFA
recebe as respostas;
valida campos obrigatórios;
grava checklist;
encerra tarefa;
busca transição configurada;
cria a próxima tarefa;
mantém o responsável;
atribui prioridade D0 quando necessário;
registra auditoria;
coloca integração na fila;
retorna o usuário à próxima tarefa obrigatória.

Este é o fluxo mais importante da solução, pois corrige diretamente o abandono da tarefa de Elaborar após a conclusão do Cadastro.

F06_GERENCIAR_AGUARDANDO
calcula retorno em dias úteis;
cria a tarefa futura;
agenda avisos;
reapresenta a tarefa na data correta;
prioriza antes dos casos novos;
escala quando a área não responder.
F07_MONITORAR_SLA

Executado, por exemplo, às 08:00, 11:00, 14:00 e 17:00:

SLA em 5 dias;
SLA em 3 dias;
SLA em 1 dia;
vencidos;
aguardando atrasados;
sucessoras D0 não tratadas;
tarefas paradas.
F08_REDISIBUIR_EXCECAO
ausência;
férias;
desligamento;
indisponibilidade;
conflito;
especialização incorreta.

Toda redistribuição deve exigir motivo e gerar evento de auditoria.

F09_SINCRONIZAR_CONECTA

Quando a API for homologada:

cria chave idempotente;
monta payload;
autentica com Microsoft Entra ID;
envia;
registra retorno;
executa retentativas exponenciais;
direciona erro definitivo para a fila de reprocessamento.

A disponibilidade e o contrato da API ainda precisam ser validados, portanto a importação por arquivo deverá permanecer como contingência.

F10_MONITOR_SAUDE

Monitora:

fluxos com falha;
cargas rejeitadas;
tarefas sem classificação;
tarefas sem responsável;
locks antigos;
divergências entre Processo e Tarefa;
integração parada;
duplicidades potenciais.
9. Segurança e governança
Papéis
Analista;
Supervisor;
Gestor;
Auditor;
Administrador funcional;
Administrador técnico;
Conta de integração.
Controles obrigatórios
grupos do Microsoft Entra ID;
ambientes Development, Test e Production;
Power Platform Solutions;
connection references;
variáveis de ambiente;
pipelines de implantação;
políticas DLP;
conta de serviço governada;
princípio do menor privilégio;
mascaramento de dados em desenvolvimento;
logs sem conteúdo sensível desnecessário;
política de retenção;
versionamento;
matriz de responsabilidade;
aderência à LGPD.

Esses controles já aparecem no documento como pré-condições para um piloto produtivo.

10. Tratamento especial para SharePoint

Se SharePoint for obrigatório na versão inicial, adotaremos estas proteções:

Nenhum filtro crítico não delegável no Power Apps.
Indexar todas as colunas utilizadas em filtros.
Não usar permissões individuais por milhares de itens.
Filtrar por e-mail, supervisão, status e score usando colunas simples.
Evitar Choice e Lookup em excesso.
Usar chaves textuais imutáveis.
Implementar idempotência em todos os fluxos.
Usar paginação e processamento em lotes.
Arquivar eventos e tarefas encerradas por período.
Separar dados operacionais de dados históricos.
Implementar lock lógico para impedir tratamento simultâneo.
Manter um plano formal de migração para Dataverse.
11. Roadmap realista
Fase 0: Descoberta técnica, 1 a 2 semanas
receber amostra anonimizada;
receber dicionário de campos;
confirmar chaves;
mapear produtos;
documentar transições;
receber usuários por supervisão;
validar calendário;
validar API e licenças;
fechar escopo do MVP.
Fase 1: Protótipo navegável, 1 semana
identidade visual;
Minha Fila;
detalhe do processo;
semáforo;
distribuição;
tela do supervisor;
dados simulados.
Fase 2: Fundação de dados, 1 a 2 semanas
listas;
biblioteca;
índices;
usuários;
calendário;
soluções;
variáveis;
ambientes;
segurança.
Fase 3: MVP operacional, 3 a 5 semanas
importação;
classificação;
prioridade;
distribuição;
Minha Fila;
Aguardando;
auditoria;
redistribuição;
painel mínimo.
Fase 4: Workflow ponta a ponta, 2 a 4 semanas
checklist dinâmico;
transições;
sucessoras D0;
bloqueios;
override;
solicitações externas.
Fase 5: Integração Conecta, 2 a 6 semanas

Dependente de:

documentação;
autenticação;
ambiente de teste;
limites;
operações disponíveis;
autorização de escrita.
Fase 6: Analytics e expansão, 2 a 4 semanas
Power BI;
capacity;
produtividade;
aging;
SLA;
expansão para a esteira de Fulvia Viviane;
criação de componentes reutilizáveis.

A estimativa original do diagnóstico segue essa mesma progressão e ressalta dependências de API, licenciamento, qualidade do relatório e validação operacional.

12. MVP que eu aprovaria

O primeiro produto utilizável deverá conter:

importação de arquivo padronizado;
processos e tarefas separados;
cadastro de analistas e supervisões;
fila individual;
tarefa obrigatória;
semáforo de SLA;
distribuição automática;
continuidade do responsável;
Cadastro → Elaborar;
Elaborar → Aguardando;
retorno em dias úteis;
redistribuição supervisionada;
log completo;
indicador de backlog;
indicador de SLA;
monitor de falhas.

Não colocaria no primeiro MVP:

todas as esteiras;
OCR;
inteligência preditiva;
RPA de grande escala;
API bidirecional sem homologação;
regras finais ainda não aprovadas;
permissões excessivamente granulares por item.
13. Critérios de aceite

O piloto somente deverá avançar se demonstrar:

100% dos registros válidos importados sem duplicidade;
nenhuma tarefa distribuída à supervisão errada;
SLA correto em fins de semana e feriados;
retorno de Aguardando na data correta;
sucessora criada e priorizada automaticamente;
bloqueio de tarefa inferior quando houver obrigação;
override somente com justificativa;
redistribuição totalmente auditável;
retentativa segura sem duplicidade;
reconstrução integral de quem fez o quê e quando;
ausência de exposição indevida de dados.

Esses critérios consolidam os cenários de teste e os critérios de aceite presentes no diagnóstico.

14. Pendências que bloqueiam a construção definitiva

Antes de fechar o modelo físico, ainda precisamos receber:

amostra anonimizada da planilha;
nomes exatos das colunas;
descrição de cada coluna;
chave única do processo;
chave única da tarefa;
produtos e esteiras;
transições possíveis;
analistas por supervisão;
especializações;
jornadas, férias e capacidade;
prioridades aprovadas;
calendário aplicável;
prazos por área externa;
documentação da API do Conecta;
licenças disponíveis;
usuários-chave para homologação.

Na conversa, Willian da Silva Pinto se comprometeu a enviar a amostra, o significado das colunas, os usuários por supervisão e as regras já existentes. A priorização refinada ainda depende do alinhamento com o cliente bancário.

Próximo passo prático

A sequência correta agora é:

montar o protótipo UX navegável, mesmo com dados simulados;
estruturar as listas do MVP;
preparar o arquivo-modelo de importação;
construir primeiro o fluxo F01_IMPORTAR_CONECTA;
depois implementar F02_CLASSIFICAR_PRIORIZAR;
implementar F03_DISTRIBUIR;
somente então ligar a Minha Fila e o workflow de conclusão.

Isso entrega rapidamente algo visível para validação, sem comprometer a arquitetura final. A solução ficará robusta porque a interface, as regras e a integração estarão separadas, permitindo trocar SharePoint por Dataverse posteriormente sem redesenhar todo o produto.
