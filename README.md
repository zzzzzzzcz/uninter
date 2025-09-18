# Projeto tarefas (Spring Boot)

Projeto mínimo para a atividade prática de Desenvolvimento Web Back-end.

## Arquivos gerados
- `TarefasApplication.java` - classe principal
- `Tarefa.java` - entidade JPA
- `TarefaRepository.java` - repositório JPA
- `TarefaController.java` - endpoints REST
- `application.properties` - configurações (MySQL)
- `pom.xml` - build Maven

---

## Como usar (passo-a-passo)

### 1) Criar banco MySQL (duas opções)

**Opção A — com Docker (recomendado para testes locais):**

```bash
docker run --name mysql-tarefas -e MYSQL_ROOT_PASSWORD=rootpass -e MYSQL_DATABASE=tarefasdb -e MYSQL_USER=tarefas_user -e MYSQL_PASSWORD=senha123 -p 3306:3306 -d mysql:8.0
```

**Opção B — MySQL instalado localmente (CLI):**

```sql
-- conecte como root
CREATE DATABASE tarefasdb;
CREATE USER 'tarefas_user'@'%' IDENTIFIED BY 'senha123';
GRANT ALL PRIVILEGES ON tarefasdb.* TO 'tarefas_user'@'%';
FLUSH PRIVILEGES;
```

Atualize `src/main/resources/application.properties` com as credenciais que você escolheu.

### 2) Rodar a aplicação
- Com Maven (precisa ter o Maven instalado):
  ```bash
  mvn spring-boot:run
  ```
- Ou gerar jar e executar:
  ```bash
  mvn package
  java -jar target/tarefas-0.0.1-SNAPSHOT.jar
  ```
- Ou abrir no IntelliJ / STS e rodar a classe `TarefasApplication`.

### 3) Testar os endpoints (exemplos com cURL)

**Criar tarefa (IMPORTANTE: inclua seu NOME e RU no payload para evidência):**
```bash
curl -X POST http://localhost:8080/tarefas \
  -H "Content-Type: application/json" \
  -d '{"nome":"Trabalho - Seu Nome - RU: 123456","dataEntrega":"2025-09-30","responsavel":"Seu Nome"}'
```

**Listar tarefas:**
```bash
curl http://localhost:8080/tarefas
```

**Buscar por id:**
```bash
curl http://localhost:8080/tarefas/1
```

**Atualizar tarefa:**
```bash
curl -X PUT http://localhost:8080/tarefas/1 \
  -H "Content-Type: application/json" \
  -d '{"nome":"Atualizado - Seu Nome - RU: 123456","dataEntrega":"2025-10-05","responsavel":"Seu Nome"}'
```

**Remover tarefa:**
```bash
curl -X DELETE http://localhost:8080/tarefas/1
```

### 4) Verificar no MySQL (consultas úteis)

```sql
-- mostrar tabelas
SHOW TABLES IN tarefasdb;

-- descrição da tabela
DESCRIBE tarefas;

-- buscar o registro com seu RU
SELECT * FROM tarefas WHERE nome LIKE '%RU: 123456%';
```

### 5) Observações e dicas de troubleshooting
- Use formato de data ISO `YYYY-MM-DD` (ex.: `2025-09-30`) no JSON para `dataEntrega`.
- Se a tabela não aparecer, confira os logs da aplicação; com `spring.jpa.show-sql=true` você verá as queries executadas.
- Se usar Docker, garanta que a porta 3306 não esteja ocupada por outra instância local do MySQL.

---

## Entrega / Evidências (sugestão)
1. Suba o projeto no GitHub (adicione `README.md` explicando como executar).
2. No Postman (ou cURL) faça os 4 testes exigidos pela disciplina e tire **prints** mostrando seu **NOME** e **RU** dentro do registro criado (por ex: campo `nome` = "Trabalho - Seu Nome - RU: 123456").
3. Gere um PDF com o link do repositório e os prints; entregue conforme instruções da disciplina.
