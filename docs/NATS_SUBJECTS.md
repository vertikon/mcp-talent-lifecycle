# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-talent-lifecycle.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-talent-lifecycle.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-talent-lifecycle.state.mcp.create` - Criação de novo MCP
- `mcp-talent-lifecycle.state.mcp.update` - Atualização de MCP existente
- `mcp-talent-lifecycle.state.mcp.delete` - Exclusão de MCP
- `mcp-talent-lifecycle.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-talent-lifecycle.state.events.>` - Todos os eventos de estado
- `mcp-talent-lifecycle.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-talent-lifecycle.state.events.template` - Eventos relacionados a templates
- `mcp-talent-lifecycle.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-talent-lifecycle.state.cache.invalidate` - Invalidação de cache
- `mcp-talent-lifecycle.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-talent-lifecycle.mcp.generate` - Geração de projeto MCP
- `mcp-talent-lifecycle.mcp.validate` - Validação de projeto MCP
- `mcp-talent-lifecycle.mcp.deploy` - Deploy de projeto MCP
- `mcp-talent-lifecycle.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-talent-lifecycle.mcp.handlers.>` - Todos os handlers MCP
- `mcp-talent-lifecycle.mcp.handlers.tools` - Handlers de tools
- `mcp-talent-lifecycle.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-talent-lifecycle.ai.chat` - Requisições de chat
- `mcp-talent-lifecycle.ai.rag` - Operações de RAG
- `mcp-talent-lifecycle.ai.memory` - Operações de memória
- `mcp-talent-lifecycle.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-talent-lifecycle.ai.models.>` - Operações com modelos
- `mcp-talent-lifecycle.ai.models.load` - Carregamento de modelo
- `mcp-talent-lifecycle.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-talent-lifecycle.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-talent-lifecycle.infrastructure.storage.>` - Operações de storage
- `mcp-talent-lifecycle.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-talent-lifecycle.services.orchestration.>` - Operações de orquestração
- `mcp-talent-lifecycle.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-talent-lifecycle.monitoring.metrics.>` - Publicação de métricas
- `mcp-talent-lifecycle.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-talent-lifecycle.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-talent-lifecycle.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-talent-lifecycle.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-talent-lifecycle.<componente>.<evento>` ou `mcp-talent-lifecycle.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-talent-lifecycle-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-talent-lifecycle.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-talent-lifecycle.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-talent-lifecycle.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-talent-lifecycle.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

