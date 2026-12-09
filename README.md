# Agendador de Tarefas: BFF

Porta de entrada de um sistema de agendamento de tarefas dividido em quatro microsserviços. O usuário cadastra tarefas com data e hora, e o sistema envia um e-mail de lembrete quando o evento se aproxima. Este serviço (Backend for Frontend) expõe a API pública, documentada com Swagger, repassa as chamadas aos demais serviços com OpenFeign e roda o job agendado que dispara as notificações.

## Arquitetura

| Serviço | Porta | Responsabilidade | Banco |
|---|---|---|---|
| [bff-agendador-tarefas](https://github.com/vsalescode/bff-agendador-tarefas) | 8083 | API pública, Swagger e job de notificações | - |
| [usuario](https://github.com/vsalescode/usuario) | 8080 | Cadastro, login e emissão do token JWT | PostgreSQL |
| [agendador-tarefas](https://github.com/vsalescode/agendador-tarefas) | 8081 | CRUD de tarefas e busca por período | MongoDB |
| [notificacao](https://github.com/vsalescode/notificacao) | 8082 | Envio do e-mail em HTML com Thymeleaf | - |

Fluxo de uma notificação:

1. A cada 5 minutos o job (`@Scheduled`) faz login no serviço de usuário com uma conta técnica.
2. Busca no serviço de tarefas as tarefas `PENDENTE` com evento na próxima hora.
3. Para cada tarefa, pede ao serviço de notificação que envie o e-mail.
4. Marca a tarefa como `NOTIFICADO`. Se uma tarefa falhar, o erro é registrado e as demais continuam.

## Funcionalidades

- Cadastro e login de usuários, com endereços e telefones
- CRUD de tarefas do usuário autenticado e busca por período
- Alteração do status da notificação (`PENDENTE`, `NOTIFICADO`, `CANCELADO`)
- Job agendado que envia os lembretes por e-mail
- Documentação interativa da API com Swagger (springdoc-openapi)
- Erros dos serviços internos traduzidos para respostas HTTP por um `ErrorDecoder` do Feign

## Tecnologias

Java 17, Spring Boot 4, Spring Cloud OpenFeign, springdoc-openapi, Lombok e Gradle.

## Rodando localmente

Pré-requisitos: Java 17, PostgreSQL e MongoDB locais e uma conta SMTP para o envio de e-mails. Os quatro serviços precisam estar no ar; suba nesta ordem:

```powershell
# em pastas separadas
git clone https://github.com/vsalescode/usuario.git
git clone https://github.com/vsalescode/agendador-tarefas.git
git clone https://github.com/vsalescode/notificacao.git
git clone https://github.com/vsalescode/bff-agendador-tarefas.git

# em um terminal para cada serviço
.\gradlew.bat bootRun
```

Cada repositório explica a sua configuração. No BFF, as variáveis de ambiente são:

| Variável | Padrão | Uso |
|---|---|---|
| `USUARIO_URL` | `localhost:8080/usuario` | Serviço de usuário |
| `TAREFAS_URL` | `localhost:8081/tarefas` | Serviço de tarefas |
| `NOTIFICACAO_URL` | `localhost:8082/email` | Serviço de notificação |
| `JOB_USUARIO_EMAIL` | `admin@admin.com` | Conta técnica que o job usa para fazer login |
| `JOB_USUARIO_SENHA` | `admin@admin` | Senha dessa conta |

A conta técnica precisa estar cadastrada no serviço de usuário. O horário do job fica em `cron.horario`, no `application.properties`.

Com tudo no ar, a documentação fica em `http://localhost:8083/swagger-ui/index.html`.

## Uso

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/usuario` | Cadastra um usuário |
| `POST` | `/usuario/login` | Autentica e devolve o token `Bearer` |
| `GET` | `/usuario?email=` | Busca um usuário pelo e-mail |
| `PUT` | `/usuario` | Atualiza o usuário do token |
| `POST` / `PUT` | `/usuario/endereco`, `/usuario/telefone` | Cadastra ou atualiza endereço e telefone |
| `DELETE` | `/usuario/{email}` | Remove um usuário |
| `POST` | `/tarefas` | Cria uma tarefa para o usuário do token |
| `GET` | `/tarefas` | Lista as tarefas do usuário do token |
| `GET` | `/tarefas/eventos?dataInicial=&dataFinal=` | Lista tarefas por período |
| `PUT` | `/tarefas?id=` | Atualiza uma tarefa |
| `PATCH` | `/tarefas?id=&status=` | Altera o status da notificação |
| `DELETE` | `/tarefas?id=` | Remove uma tarefa |

Exemplo do fluxo principal:

```powershell
$token = Invoke-RestMethod -Method Post http://localhost:8083/usuario/login `
  -ContentType 'application/json' -Body '{ "email": "ana@exemplo.com", "senha": "123456" }'

Invoke-RestMethod -Method Post http://localhost:8083/tarefas `
  -Headers @{ Authorization = $token } -ContentType 'application/json' `
  -Body '{ "nomeTarefa": "Reunião", "descricao": "Revisar sprint", "dataEvento": "20-12-2026 14:30:00" }'
```

As datas usam o formato `dd-MM-yyyy HH:mm:ss`.

## Testes

Ainda não há testes automatizados. O CI no GitHub Actions compila o projeto em cada pull request para a `master`.

## Decisões de projeto

- **BFF como porta única:** o cliente fala só com um serviço, e as URLs e os detalhes dos serviços internos ficam escondidos atrás dele.
- **Bancos diferentes por serviço:** usuários são relacionais (PostgreSQL); tarefas são documentos independentes (MongoDB).
- **Job no BFF:** o agendamento fica no serviço que já conhece os outros três, sem acoplar o serviço de tarefas ao de e-mail.

## Limitações e próximos passos

- Testes automatizados de unidade e de integração
- Docker Compose para subir os quatro serviços e os bancos com um comando
- Fila de mensagens no lugar das chamadas síncronas do job, para reprocessar falhas de envio
