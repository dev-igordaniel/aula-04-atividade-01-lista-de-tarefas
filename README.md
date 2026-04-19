markdown
# Atividade 1: Sistema de Gerenciamento de Tarefas

Aplicação desenvolvida com Java 21 e Spring Boot para gestão de tarefas com filtros de status e contadores de produtividade.

**Estudante:** Igor Farias
**Projeto:** Projeto Integrador - Aula 04

## Tecnologias

- Java 21
- Spring Boot 3.x
- Thymeleaf
- Maven
- Bean Validation (Jakarta Validation)

## Instruções de Execução

### Windows (Prompt de Comando ou PowerShell)
1. Navegue até a pasta raiz do projeto.
2. Execute o comando:
```cmd
.\mvnw.cmd spring-boot:run
```

### Linux / macOS (Terminal)
1. Navegue até a pasta raiz do projeto.
2. Execute o comando:
```bash
./mvnw spring-boot:run
```

### Execução Manual (IDE)
1. Importe o projeto Maven na sua IDE.
2. Localize e execute a classe `com.biopark.tarefas.TarefasAppApplication`.

Acesse em: http://localhost:8080/tarefas

## Funcionalidades e Rotas de Teste

O sistema utiliza parâmetros de requisição para filtrar a lista e exibe contadores dinâmicos no topo da página.

### 1. Filtros de Status
- Listar todas as tarefas: `GET /tarefas`
- Filtrar pendentes: `GET /tarefas?filtro=pendentes`
- Filtrar concluídas: `GET /tarefas?filtro=concluidas`

### 2. Rotas de Operação
- Novo formulário: `GET /tarefas/novo`
- Salvar/Atualizar: `POST /tarefas/salvar`
- Editar: `GET /tarefas/editar/{id}`
- Excluir: `POST /tarefas/excluir/{id}`
- Alternar Status: `GET /tarefas/status/{id}`

## Estrutura do Projeto
- `TarefaController`: Processamento de rotas e lógica de filtros (@RequestParam).
- `TarefaService`: Métodos de filtragem de listas e contagem (Streams).
- `TarefaRepository`: Armazenamento de dados em memória (List).
- `lista.html`: Template Thymeleaf com lógica de destaque visual para filtros ativos.
