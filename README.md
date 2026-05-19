# 🔄 AWS Step Functions — Orquestração de Workflows na Nuvem

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Step%20Functions-orange?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-Lambda-yellow?style=for-the-badge&logo=awslambda&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon-S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Amazon-DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white"/>
  <img src="https://img.shields.io/badge/DIO-Desafio-purple?style=for-the-badge"/>
</p>

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [O que é AWS Step Functions?](#-o-que-é-aws-step-functions)
- [Conceitos Fundamentais](#-conceitos-fundamentais)
- [Tipos de Workflow](#-tipos-de-workflow)
- [Estados (States)](#-estados-states)
- [Serviços Integrados](#-serviços-integrados)
- [Casos de Uso Práticos](#-casos-de-uso-práticos)
- [Exemplo de State Machine (ASL)](#-exemplo-de-state-machine-asl)
- [Boas Práticas](#-boas-práticas)
- [Monitoramento e Observabilidade](#-monitoramento-e-observabilidade)
- [Conclusão e Aprendizados](#-conclusão-e-aprendizados)
- [Referências](#-referências)

---

## 📌 Sobre o Projeto

Este repositório documenta o aprendizado e a prática com **AWS Step Functions**, serviço de orquestração de fluxos de trabalho que permite coordenar múltiplos serviços AWS de forma visual e automatizada.

O objetivo foi explorar como criar, executar e monitorar **workflows** para validar arquivos, acionar funções Lambda, coordenar serviços como S3, SNS, SQS e DynamoDB, aplicando boas práticas de arquitetura em nuvem.

---

## ☁️ O que é AWS Step Functions?

O **AWS Step Functions** é um serviço gerenciado da Amazon que permite **orquestrar** componentes de aplicações distribuídas por meio de fluxos de trabalho visuais chamados **State Machines** (Máquinas de Estado).

Em vez de escrever código complexo para gerenciar a sequência, o estado e a lógica de retry entre serviços, o Step Functions cuida disso visualmente — com pouco ou nenhum código adicional.

### Por que usar Step Functions?

| Problema Sem Step Functions | Solução Com Step Functions |
|---|---|
| Lógica de retry espalhada pelo código | Retry e backoff configurados declarativamente |
| Difícil rastrear o estado de um fluxo | Visualização do estado em tempo real |
| Código acoplado entre serviços | Serviços desacoplados, orquestrados centralmente |
| Tratamento de erros complexo | Catch/retry nativo por estado |
| Difícil auditar o que aconteceu | Histórico completo de execuções |

---

## 🧩 Conceitos Fundamentais

### State Machine (Máquina de Estado)
É o **fluxo de trabalho** em si — define todos os estados possíveis, as transições entre eles e o que acontece em cada etapa. É descrita no formato **Amazon States Language (ASL)**, baseado em JSON.

### State (Estado)
Cada **passo** dentro do fluxo de trabalho. Um estado pode executar uma tarefa, tomar uma decisão, aguardar um evento, entre outros.

### Execution (Execução)
Cada vez que uma State Machine é **iniciada**, isso é chamado de execução. Cada execução é independente, com seu próprio histórico e dados de entrada/saída.

### Amazon States Language (ASL)
Linguagem baseada em **JSON** usada para definir a State Machine. Descreve os estados, transições, condições e configurações de erro.

---

## 🔀 Tipos de Workflow

### Standard Workflows
- Duração máxima: **1 ano**
- Execução: **exatamente uma vez**
- Ideal para processos de longa duração (processamento de pedidos, fluxos de aprovação)
- Cobrado por **transição de estado**
- Histórico completo de execuções disponível

### Express Workflows
- Duração máxima: **5 minutos**
- Execução: **pelo menos uma vez** (at-least-once)
- Ideal para fluxos de alta frequência e curta duração (processamento de IoT, streaming)
- Cobrado por **número de execuções e duração**
- Logs via CloudWatch

---

## 🔧 Estados (States)

O Step Functions oferece 8 tipos de estados:

| Estado | Descrição | Uso Comum |
|---|---|---|
| `Task` | Executa uma tarefa (Lambda, ECS, etc.) | Processar dados, chamar APIs |
| `Choice` | Roteamento condicional (if/else) | Validações, decisões de fluxo |
| `Wait` | Pausa por tempo ou até data específica | Aguardar aprovação, delay entre etapas |
| `Parallel` | Executa ramificações em paralelo | Processamentos simultâneos |
| `Map` | Itera sobre um array de itens | Processar lotes de registros |
| `Pass` | Passa dados sem executar nada | Transformar/filtrar o input |
| `Succeed` | Finaliza o fluxo com sucesso | Ponto de saída bem-sucedido |
| `Fail` | Finaliza o fluxo com falha | Tratamento de erros terminais |

---

## 🔌 Serviços Integrados

O Step Functions se integra com dezenas de serviços AWS de forma nativa:

### AWS Lambda
Executa código serverless em resposta a cada estado `Task`. Ideal para validações, transformações e processamentos customizados.

```
Step Functions → invoca → Lambda Function → retorna resultado → próximo estado
```

### Amazon S3
Permite verificar a existência de objetos, copiar, mover e disparar fluxos a partir de uploads no S3.

```
Arquivo enviado ao S3 → EventBridge detecta → aciona Step Functions → valida e processa arquivo
```

### Amazon SNS (Simple Notification Service)
Envia notificações (e-mail, SMS, push) em pontos específicos do fluxo — sucesso, erro ou necessidade de aprovação humana.

### Amazon SQS (Simple Queue Service)
Integra filas de mensagens ao fluxo. Step Functions pode enviar mensagens para uma fila ou aguardar o processamento de uma mensagem antes de prosseguir.

### Amazon DynamoDB
Lê e grava dados diretamente em tabelas do DynamoDB sem necessidade de uma função Lambda intermediária, utilizando as **SDK integrations**.

### Outros serviços suportados
- Amazon ECS / Fargate
- Amazon Glue
- Amazon Athena
- Amazon Bedrock
- Amazon API Gateway
- AWS Batch

---

## 💡 Casos de Uso Práticos

### 1. Validação e Processamento de Arquivos

```
Upload S3
    │
    ▼
Verificar se arquivo existe (Lambda)
    │
    ├── [Inválido] → Notificar via SNS → Fail
    │
    └── [Válido] ──▶ Processar arquivo (Lambda)
                         │
                         ▼
                    Salvar resultado (DynamoDB)
                         │
                         ▼
                    Notificar sucesso (SNS)
                         │
                         ▼
                       Succeed
```

### 2. Fluxo de Aprovação Humana

```
Solicitação recebida
    │
    ▼
Validar dados (Lambda)
    │
    ▼
Notificar aprovador (SNS)
    │
    ▼
Aguardar resposta (Wait — taskToken)
    │
    ├── [Aprovado] → Processar (Lambda) → Succeed
    │
    └── [Rejeitado] → Notificar rejeição (SNS) → Fail
```

### 3. Pipeline de ETL com Processamento em Paralelo

```
Iniciar Pipeline
    │
    ▼
Extrair dados (Lambda)
    │
    ▼
Parallel ──┬──▶ Transformar dados A (Lambda)
           │
           └──▶ Transformar dados B (Lambda)
    │
    ▼
Consolidar resultados (Lambda)
    │
    ▼
Carregar no DynamoDB
    │
    ▼
Succeed
```

---

## 📄 Exemplo de State Machine (ASL)

Abaixo, um exemplo de State Machine que valida um arquivo no S3 e processa seu conteúdo:

```json
{
  "Comment": "Workflow de validação e processamento de arquivo",
  "StartAt": "ValidarArquivo",
  "States": {
    "ValidarArquivo": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:validar-arquivo",
      "Next": "ArquivoValido?",
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "NotificarErro"
        }
      ]
    },
    "ArquivoValido?": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.valido",
          "BooleanEquals": true,
          "Next": "ProcessarArquivo"
        }
      ],
      "Default": "NotificarArquivoInvalido"
    },
    "ProcessarArquivo": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123456789:function:processar-arquivo",
      "Next": "SalvarResultado"
    },
    "SalvarResultado": {
      "Type": "Task",
      "Resource": "arn:aws:states:::dynamodb:putItem",
      "Parameters": {
        "TableName": "ResultadosProcessamento",
        "Item": {
          "id": { "S.$": "$.arquivoId" },
          "status": { "S": "PROCESSADO" }
        }
      },
      "Next": "NotificarSucesso"
    },
    "NotificarSucesso": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:123456789:notificacoes",
        "Message": "Arquivo processado com sucesso!"
      },
      "End": true
    },
    "NotificarArquivoInvalido": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:123456789:notificacoes",
        "Message": "Arquivo inválido recebido."
      },
      "Next": "FalhaValidacao"
    },
    "FalhaValidacao": {
      "Type": "Fail",
      "Error": "ArquivoInvalido",
      "Cause": "O arquivo enviado não passou na validação."
    },
    "NotificarErro": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:us-east-1:123456789:notificacoes",
        "Message": "Erro inesperado no processamento."
      },
      "Next": "ErroGeral"
    },
    "ErroGeral": {
      "Type": "Fail",
      "Error": "ErroInesperado",
      "Cause": "Ocorreu um erro durante o processamento."
    }
  }
}
```

---

## ✅ Boas Práticas

### 1. Idempotência
Projete cada estado para ser **idempotente** — executar o mesmo estado mais de uma vez deve produzir o mesmo resultado, sem efeitos colaterais duplicados.

### 2. Tratamento de Erros
Use sempre blocos `Catch` e `Retry` nos estados `Task` para lidar com falhas transitórias:

```json
"Retry": [
  {
    "ErrorEquals": ["Lambda.ServiceException", "Lambda.AWSLambdaException"],
    "IntervalSeconds": 2,
    "MaxAttempts": 3,
    "BackoffRate": 2
  }
]
```

### 3. Granularidade dos Estados
Prefira estados **menores e focados**. Um estado que faz muita coisa é mais difícil de debugar e reusar.

### 4. Controle de Permissões (IAM)
Conceda apenas as permissões necessárias à role da State Machine — princípio do menor privilégio.

### 5. Dados de Input/Output
Utilize `InputPath`, `OutputPath` e `ResultPath` para controlar quais dados fluem entre os estados, evitando payloads desnecessariamente grandes.

### 6. Limite de Payload
O payload máximo entre estados é de **256 KB**. Para dados maiores, armazene no S3 e passe apenas a referência (URI do objeto).

---

## 📊 Monitoramento e Observabilidade

O Step Functions oferece visibilidade completa sobre as execuções:

### Console Visual
- Visualização gráfica do fluxo em tempo real
- Cada estado exibe seu status: ✅ Succeeded, ⏳ Running, ❌ Failed, ⏭️ Skipped

### Amazon CloudWatch
- Métricas automáticas: `ExecutionsStarted`, `ExecutionsSucceeded`, `ExecutionsFailed`, `ExecutionThrottled`
- Configuração de alarmes para falhas acima de um threshold

### AWS X-Ray
- Rastreamento distribuído entre Step Functions, Lambda e demais serviços
- Identificação de gargalos de performance e erros em cadeia

### Histórico de Execuções
- Cada execução registra todos os eventos com timestamps
- Input e output de cada estado ficam disponíveis para análise

---

## 🎓 Conclusão e Aprendizados

Estudar o **AWS Step Functions** trouxe uma nova perspectiva sobre como construir sistemas distribuídos robustos na nuvem. Os principais aprendizados foram:

- **Orquestração vs. Coreografia**: Step Functions representa o padrão de orquestração, onde um componente central coordena os demais, oferecendo maior visibilidade e controle sobre o fluxo.

- **Serverless end-to-end**: A combinação Step Functions + Lambda + S3 + DynamoDB permite construir pipelines completos sem gerenciar nenhum servidor.

- **Resiliência nativa**: Retry, backoff exponencial e tratamento de erros declarativo reduzem drasticamente a complexidade do código.

- **Visualização facilita a comunicação**: O diagrama visual da State Machine serve tanto como documentação quanto como ferramenta de alinhamento com times não-técnicos.

- **SDK Integrations**: A possibilidade de integrar diretamente com DynamoDB, SNS e SQS sem passar por Lambda reduz latência e custo.

---

## 📚 Referências

- [AWS Step Functions — Documentação Oficial](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Amazon States Language (ASL)](https://states-language.net/spec.html)
- [AWS Step Functions — Página do Produto](https://aws.amazon.com/pt/step-functions/)
- [Step Functions Workshop](https://workshop.aws/step-functions/)
- [Padrões de Integração de Serviços](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-service-integrations.html)
- [DIO — Digital Innovation One](https://www.dio.me/)

---

<p align="center">
  Feito com ☁️ e ☕ durante o desafio da <a href="https://www.dio.me/">DIO</a>
</p>
