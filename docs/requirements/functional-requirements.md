# Cashfy ----- Requisitos Funcionais

# Versao: 
0.1.0
# Status: 
Draft
# Projeto: 
Cashfy
# Categoria: 
Sistema de gerenciamento, fechamento e acompanhamento de caixa

# 1- Objetivo
O Cashfy tem como objetivo automatizar o controle de movimentacoes financeiras de estabelecimentos comerciais, permitindo registrar vendas individualmente, monitorar entradas e saidas, acompanhar operacoes em tempo real e realizar o fechamento de caixa.

O sistema devera permitir diferentes modalidades de operacao, contemplando caixas individuais e compartilhados.

# 2- Atores do Sistema

# Administrador:
Responsavel pela configuracao e gerenciamento do estabelecimento, usuarios e caixas.

# Operador:
Responsavel pelo registro de vendas e movimentacoes financeiras.

# Gerente:
Responsavel pelo acompanhamento das operacoes, conferencias e fechamentos, conforme suas permissoes


# 3- Requisitos Funcionais:

# RF001- Gerencialmento de estabelecimentos
O sistema devera permitir cadastrar e gerenciar estabelecimentos comerciais.

# RF002- Gerenciamento de usuarios
O sistema devera permitir cadastrar usuarios e atribuir permissoes de acesso.

# RF003- Gerenciamento de caixa
O sistema devera permitir cadastrar e identificar diferentes caixas pertencentes a um estabelecimento.

# RF004- Abertura de caixa
O sistema devera permitir inciar uma sessao de caixa, registrando, data, horario, operador responsavel e valor inicial disponivel.

# RF005- Operacao individual e compartilhada
O sistema devera permitir operar caixas individualmente ou compartilhar a mesma sessao de caixa entre diferentes operadores autorizados.

# RF006- Registro individual de vendas
O sistema devera permitir registrar cada venda individualmente, armazenando seu valor, data, horario e responsavel pelo registro.

# RF007- Registro de pagamentos
O sistema devera permitir associar uma ou mais formas de pagamento a uma venda, contemplando pagamentos divididos entre diferentes modalidades.

# RF008- Registro de movimentacoes
O sistema devera permitir registrar movimentacoes financeiras, incluindo entradas, retiradas, sangrias e suprimentos.

# RF009- Identificacao temporal
O sistema devera registrar automaticamente a data e o horario de criacao de cada operacao, preservando tambem o horario informado ou atribuido a ocorrencia da operacao.

# RF010- Monitoramento de caixa
O sistema devera apresentar os valores movimentados durante uma sessao de caixa, permitindo consultar totais por periodo e forma de pagamento.

# RF011- Conferencia de caixa
O sistema devera permitir informar os valores efetivamente contados e compara-los aos valores esperados pelo sistema.

# RF012- Fechamento de caixa
O sistema devera permitir encerrar uma sessao de caixa, registrando o horario do fechamento, os valores apurados e eventuais diferencas identificadas.

# RF013- Historico de operacoes
O sistema devera permitir consultar sessoes de caixa encerradas e suas respectivas movimentacoes.

# RF014- Relatorios financeiros
O sistema devera manter registros de alteracoes, cancelamentos e ajustes realizados nas operacoes financeiras, identificando o usuario responsavel.

# RF015- Auditoria de operacoes
O sistema devera manter registros de alteracoes, cancelamentos e ajustes realzados nas operacoes financeiras, identificando o usuario responsavel.



# 4- Requisitos nao funcionais preliminares:

# RNF001- Multiplataforma 
A aplicacao devera ser desenvolvida em Flutter, permitindo sua execucao em plataformas compativeis.

# RNF002- Persistencia
Os dados deverao ser armazenados em banco de dados relacional, utilizando PostgreSQL na arquitetura originalmente proposta (sujeito a alteracoes)

# RNF003- Integridade financeira
Os valores monetarios deverao utilizar representacao decimal exata, evitando imprecisoes de ponto flutuante

# RNF004- Seguranca
O sistema devera implementar autenticacao e controle de permissoe de acesso

# RNF005- Rastreabilidade
As operacoes financeiras deverao manter historico suficiente para identificar sua origem e eventuais alteracoes

# RNF006- Consistencia
O sistema devera impedir operacoes incompativeis com o estado atual da sessao de caixa.

# RNF007- Desempenho 
Consultas e relatorios deverao utilizar mecanismos eficientes de recuperacao e agregacao de dados.

