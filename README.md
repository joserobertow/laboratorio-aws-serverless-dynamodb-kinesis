# Laboratório AWS — Arquiteturas Serverless com DynamoDB e Kinesis Streams

Projeto de aprendizado prático sobre **processamento orientado a eventos** na AWS usando **AWS Lambda**, **Amazon Kinesis Data Streams** e **Amazon DynamoDB**. O laboratório foi dividido em duas partes: na primeira, uma função Lambda consome registros de um stream do Kinesis; na segunda, alterações em uma tabela DynamoDB disparam uma função que agrega pontuações por usuário em outra tabela.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, ID de conta, ARN ou dado sensível é publicado aqui.

## Objetivos

- Criar um stream do Kinesis em modo provisionado.
- Criar uma função Lambda a partir de blueprint e conectá-la ao stream.
- Testar a função com evento de exemplo e com dados externos.
- Observar invocações e logs no Amazon CloudWatch.
- Comparar posições iniciais de leitura do stream (`Latest` e `Trim horizon`).
- Criar tabelas DynamoDB e habilitar DynamoDB Streams.
- Criar uma função Lambda para processar eventos de inserção e atualizar outra tabela.
- Validar o fluxo inserindo itens e conferindo o resultado agregado.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **AWS Lambda** | Função serverless executada sob demanda por eventos |
| **Amazon Kinesis Data Streams** | Ingestão de registros em tempo quase real por shards |
| **Trigger/event source mapping** | Conexão do stream/tabela como origem de eventos da Lambda |
| **Amazon CloudWatch** | Métricas de invocação/duração e logs da função |
| **Posição inicial** | Diferença entre ler apenas novos registros ou desde o início do shard |
| **Amazon DynamoDB** | Tabelas NoSQL com chave de partição |
| **DynamoDB Streams** | Captura de alterações (ex.: nova imagem do item inserido) |
| **Processamento orientado a eventos** | Reação automática a dados chegando no stream ou na tabela |

## Cenário

Uma aplicação precisa reagir a eventos sem manter servidores dedicados para polling. Em um fluxo, mensagens chegam continuamente por um stream e devem ser processadas. Em outro, cada novo registro de pontuação de jogo deve atualizar automaticamente o total acumulado por usuário.

## Arquitetura

![Arquitetura do laboratório serverless com DynamoDB e Kinesis](images/arquitetura-serverless-dynamodb-kinesis.svg)

Fluxo resumido:

- **Parte 1 (Kinesis):** um produtor envia registros ao **Kinesis Data Stream** → o mapeamento de evento dispara a **Lambda** → a função decodifica/processa os registros → métricas e logs ficam no **CloudWatch**.
- **Parte 2 (DynamoDB):** um item é inserido na tabela **GameScoreRecords** → o **DynamoDB Stream** gera o evento → a **Lambda** lê a nova imagem → a função atualiza/agrega a pontuação na tabela **GameScoresByUser**.

## Pré-requisitos

- Conta AWS com permissões para Lambda, Kinesis, DynamoDB, CloudWatch e IAM (roles de execução).
- Noções básicas de eventos JSON, funções Lambda e tabelas NoSQL.
- Conhecimento básico de Node.js/Python ajuda, mas não é obrigatório para acompanhar a lógica.

> Em ambiente de laboratório, as roles de execução podem já existir. Em conta própria, crie permissões mínimas para leitura do stream/tabela e escrita de logs.

## Passo a passo (resumo da prática)

### Parte 1 — Kinesis + Lambda

#### 1) Criar o stream do Kinesis

1. No console do **Kinesis**, criar um data stream.
2. Definir nome (ex.: `Lab-Stream`), modo **Provisioned** e **1 shard**.
3. Aguardar o status ativo.

#### 2) Criar a função Lambda consumidora

1. No console do **Lambda**, criar função a partir de blueprint de processamento de registros Kinesis (runtime Python).
2. Selecionar a role de execução com permissão básica de logs.
3. Configurar o trigger para o stream criado:
   - batch size pequeno (ex.: 10)
   - posição inicial conforme o teste (`Latest` ou `Trim horizon`)
4. Revisar o código: ele percorre registros, decodifica o payload e registra no log.

#### 3) Testar com evento simulado

1. Na aba **Test**, usar o template de evento Kinesis.
2. Executar o teste e confirmar sucesso.
3. Verificar saída, duração e logs.

#### 4) Testar com dados externos e observar no CloudWatch

1. Ativar o trigger do Kinesis.
2. Enviar registros ao stream (por exemplo, com um produtor/CLI).
3. Na aba **Monitor**, acompanhar invocações e duração.
4. Abrir os logs no **CloudWatch Logs** e conferir as mensagens processadas.

#### 5) Comparar `Latest` x `Trim horizon`

1. Remover o trigger antigo (a posição inicial não pode ser alterada depois de criado).
2. Criar novo trigger com `Trim horizon`.
3. Aguardar novas invocações e comparar os logs.

Resultado esperado: `Latest` começa pelos registros mais recentes após a ativação; `Trim horizon` relê desde o início do shard disponível, útil quando é necessário processar o histórico retido.

### Parte 2 — DynamoDB Streams + Lambda

#### 6) Criar tabelas no DynamoDB

1. Criar tabela de registros (ex.: `GameScoreRecords`) com chave de partição numérica (`RecordID`).
2. Criar tabela de agregação por usuário (ex.: `GameScoresByUser`) com chave de partição string (`Username`).

#### 7) Habilitar DynamoDB Streams

1. Na tabela de registros, ativar **DynamoDB Streams**.
2. Selecionar o tipo de visualização **New image** (imagem nova).
3. Isso faz com que inserções/alterações gerem eventos consumíveis.

#### 8) Criar a função Lambda agregadora

1. Criar função Lambda (runtime Node.js) com role que permita logs e acesso ao DynamoDB.
2. Implementar a lógica:
   - ler cada registro do evento do stream;
   - obter a nova imagem do item (usuário e pontuação);
   - atualizar a tabela de agregação somando a pontuação ao usuário (`UpdateItem`/ADD).
3. Adicionar trigger do tipo **DynamoDB** apontando para a tabela de registros.

#### 9) Testar e validar

1. Executar um teste com evento de exemplo simulando `INSERT`.
2. Confirmar no CloudWatch que a função processou o registro.
3. Verificar na tabela `GameScoresByUser` que o item do usuário foi criado/atualizado.
4. Inserir novos itens na tabela `GameScoreRecords` pelo console.
5. Confirmar que a tabela agregada é atualizada automaticamente.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Stream Kinesis | Ativo com shard provisionado |
| Lambda (Kinesis) | Invocada por evento de teste e por registros do stream |
| CloudWatch | Métricas e logs com payloads decodificados |
| Posição `Latest` | Processa novos registros a partir da ativação |
| Posição `Trim horizon` | Reprocessa registros desde o início do shard |
| DynamoDB Streams | Habilitado com `New image` |
| Lambda (DynamoDB) | Atualiza pontuação agregada por usuário |
| Tabela agregada | Itens criados/atualizados após inserts na tabela de origem |

## Boas práticas

- Aplicar princípio do menor privilégio nas roles da Lambda (somente logs e recursos necessários).
- Definir batch size e concorrência conforme o volume e o tempo de processamento.
- Tratar idempotência quando houver possibilidade de reprocessamento de registros.
- Monitorar erros, throttling e duração no CloudWatch.
- Escolher a posição inicial do stream com cuidado para evitar reprocessamento indesejado.
- Validar estrutura do evento antes de acessar campos.
- Remover streams, funções e tabelas de teste para evitar custos.

## Limpeza

1. Desativar/remover triggers das funções Lambda.
2. Excluir as funções Lambda de teste.
3. Excluir o stream do Kinesis.
4. Desativar/excluir tabelas DynamoDB criadas no laboratório.
5. Remover log groups e recursos auxiliares que não forem mais necessários.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-serverless-dynamodb-kinesis.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referência conceitual consultada: documentação oficial da AWS Lambda, Amazon Kinesis Data Streams e Amazon DynamoDB (AWS), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 21 de outubro de 2026.
