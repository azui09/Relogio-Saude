# Relógio de Saúde

Sistema simulado de smartwatch de saúde: um projeto pessoal de estudo que reproduz, em software, um relógio de saúde open source real (inviável de importar para o Brasil). A arquitetura usa microsserviços poliglotas conversando entre si via BLE, REST e gRPC.

## Arquitetura

```
[firmware-ble] --BLE--> [mobile-app] --REST--> [backend-core] --gRPC--> [data-service]
   (C/BlueZ)          (React Native)         (Spring Boot)              (FastAPI)
                                                    |
                                                    v
                                              [PostgreSQL]
```

| Serviço | Tecnologia | Papel |
|---|---|---|
| `firmware-ble/` | C + BlueZ | Simula o relógio, atua como periférico BLE |
| `mobile-app/` | React Native | App cliente, atua como central BLE |
| `backend-core/` | Spring Boot (Java) | Gateway principal: CRUD, JWT, persistência |
| `data-service/` | FastAPI (Python) | Processamento de dados e IA (actigrafia, sono) |
| `proto/` | Protobuf | Contratos gRPC compartilhados entre backend-core e data-service |

## Pré-requisitos

Antes de começar, você precisa ter instalado:

- **[Docker](https://docs.docker.com/engine/install/) e Docker Compose** — orquestra o banco de dados e demais serviços de infraestrutura
- **[Java 25 (LTS)](https://adoptium.net/)** — necessário para rodar o `backend-core`
- **Git** — para clonar o repositório

> **Por que Docker?** O Docker garante que qualquer pessoa, em qualquer sistema operacional, rode exatamente o mesmo PostgreSQL, com a mesma configuração, sem precisar instalar e configurar um banco de dados manualmente. Isso elimina inconsistências entre máquinas diferentes.

## Configuração inicial

### 1. Clonar o repositório

```bash
git clone https://github.com/azui09/Relogio-Saude.git
cd relogio-saude
```

### 2. Configurar variáveis de ambiente

Este projeto usa **um arquivo `.env` por serviço/pasta** (não um `.env` único compartilhado). Cada pasta que precisa de segredos tem seu próprio `.env.example` documentando o que é necessário.

Para cada `.env.example` encontrado, copie para `.env` na mesma pasta e preencha os valores:

```bash
# Na raiz do projeto (usado pelo Docker Compose)
cp .env.example .env

# Dentro do backend-core (usado pelo Spring Boot)
cp backend-core/.env.example backend-core/.env
```

Edite os dois arquivos `.env` recém-criados com valores reais (usuário, senha e nome do banco). Os dois devem usar os **mesmos valores** para `POSTGRES_USER`, `POSTGRES_PASSWORD` e `POSTGRES_DB`, já que o Docker Compose cria o banco com essas credenciais e o Spring Boot se conecta usando as mesmas.

> **Nunca commite arquivos `.env`** (apenas os `.env.example`). Eles já estão no `.gitignore`, mas vale sempre conferir com `git status` antes de commitar.

### 3. Ajustar o timezone do sistema (Linux)

Se o seu sistema operacional usa um nome de timezone legado (como `Brazil/East`), a conexão do Spring Boot com o PostgreSQL falha, porque o driver JDBC envia o timezone do sistema operacional na conexão, e o Postgres não reconhece nomes legados.

Verifique seu timezone atual:

```bash
timedatectl
```

Se não estiver no formato IANA moderno (ex: `America/Sao_Paulo`), corrija com:

```bash
sudo timedatectl set-timezone America/Sao_Paulo
```

(Ajuste `America/Sao_Paulo` para seu fuso horário, se diferente.)

### 4. Subir a infraestrutura (PostgreSQL)

Na raiz do projeto:

```bash
docker compose up -d
```

Isso sobe o PostgreSQL 17 em segundo plano. Confirme que subiu corretamente:

```bash
docker compose ps
```

Você deve ver o container `relogio-saude-postgres` com status `Up`.

### 5. Rodar o backend-core

```bash
cd backend-core
./gradlew bootRun
```

Na primeira execução, o Gradle Wrapper baixa automaticamente a versão correta do Gradle e todas as dependências, isso pode levar alguns minutos. Execuções seguintes são bem mais rápidas.

Se tudo estiver correto, o servidor sobe na porta `8080`. Você pode confirmar com:

```bash
curl -I http://localhost:8080
```

Uma resposta `HTTP/1.1 401` é esperada (o Spring Security está ativo por padrão) e confirma que o servidor está de pé.

## Parando o ambiente

Para parar o backend, use `Ctrl+C` no terminal onde ele está rodando.

Para parar o PostgreSQL:

```bash
docker compose down
```

Isso remove o container, mas preserva os dados (guardados num volume Docker). Para apagar também os dados salvos:

```bash
docker compose down -v
```

## Problemas comuns

**Erro de porta 5432 já em uso ao rodar `docker compose up`**
Você provavelmente tem um PostgreSQL instalado nativamente no seu sistema, ocupando a mesma porta. Pare o serviço nativo antes de subir o container:
```bash
sudo systemctl stop postgresql
sudo systemctl disable postgresql
```

**`password authentication failed` ao rodar o backend-core**
Confirme que os valores em `.env` (raiz) e `backend-core/.env` são idênticos. Se você mudou o `.env` depois de já ter criado o container do Postgres, os dados persistidos no volume ainda usam as credenciais antigas. Recrie o container do zero:
```bash
docker compose down -v
docker compose up -d
```

**`invalid value for parameter "TimeZone"` ao rodar o backend-core**
Veja o passo 3 acima (ajuste de timezone do sistema).

## Status do projeto

- [x] Estrutura do monorepo definida
- [x] `backend-core` conectado ao PostgreSQL
- [ ] Primeiro endpoint REST
- [ ] `firmware-ble` (C + BlueZ)
- [ ] `mobile-app` (React Native)
- [ ] `data-service` (FastAPI)
- [ ] Comunicação gRPC entre backend-core e data-service

## Licença

Veja [LICENSE](./LICENSE).
