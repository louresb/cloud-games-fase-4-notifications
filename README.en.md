# FIAP Cloud Games - Notifications (Phase 4)

Microservice responsible for consuming events from the user and payment domains and generating notifications. Email delivery is represented by a console implementation, allowing the flow to be validated without depending on an external provider.

## Architecture

The main runtime is a .NET 10 Worker, packaged in Docker and prepared to run on Amazon EKS. Messaging can be configured in two ways:

- RabbitMQ with MassTransit, used in local execution and the main Kubernetes flow.
- Amazon SQS, consumed by the Worker itself when `MESSAGING_PROVIDER=SQS`.

The repository also contains an optional AWS Lambda handler for consuming SQS events directly. Both the Worker and Lambda are part of the solution and are validated by the CI pipeline.

```mermaid
flowchart LR
    Users[Users Service] --> Broker[RabbitMQ or Amazon SQS]
    Payments[Payments Service] --> Broker
    Broker --> Worker[Notifications Worker]
    Broker --> Lambda[Optional AWS Lambda]
    Worker --> Email[Console Email Service]
    Lambda --> Email
    Worker --> Logs[Serilog / Loki]
    Lambda --> CloudWatch[CloudWatch Logs]
```

## Responsibilities

- Consume asynchronous user and payment events.
- Deserialize and route each event to the corresponding handler.
- Generate notification content.
- Log processing with correlation and tenant context.
- Allow processing through RabbitMQ or SQS without changing domain contracts.

Handled events include:

- `UserSignedUpEvent`
- `UserEmailConfirmedEvent`
- `UserInvitedEvent`
- `UserForgotPasswordEvent`
- `UserPasswordResetedEvent`
- `PaymentLinkGeneratedEvent`
- `PaymentSucceededEvent`
- `PaymentRefundedEvent`
- `PaymentFailedEvent`

## Local execution

### Prerequisites

- .NET 10 SDK
- RabbitMQ
- Loki, optional for log centralization

Local infrastructure can be started through the [orchestration repository](https://github.com/louresb/cloud-games-fase-4-orchestration-aws):

```bash
docker compose -f docker-compose.fase4.yaml up -d
```

In the Notifications repository:

```bash
dotnet restore
dotnet run --project src/Fiap.CloudGames.Worker
```

Health checks:

- `GET /health/live`
- `GET /health/ready`

## Processing with Amazon SQS

To run the Worker in SQS mode:

```text
MESSAGING_PROVIDER=SQS
MAIN_SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/123456789012/notifications
AWS_REGION=us-east-1
```

In AWS environments, credentials must be provided through an IAM Role. Explicit credentials are only required in local environments without an associated role.

The alternative handler in `functions/NotificationLambda` receives `SQSEvent` events and uses the same application contracts and services:

```bash
dotnet build functions/NotificationLambda/NotificationLambda.csproj
```

## Deployment

The `.github/workflows/deploy.yml` workflow builds, tests, creates the Docker image, and publishes it to Amazon ECR. Deployment to Amazon EKS is optional and controlled by the `ENABLE_EKS_DEPLOY` variable.

The shared infrastructure and runtime manifests are documented in the [orchestration repository](https://github.com/louresb/cloud-games-fase-4-orchestration-aws).

## Folder structure

```text
.
|-- functions/
|   `-- NotificationLambda/
|-- src/
|   |-- Fiap.CloudGames.Application/
|   |-- Fiap.CloudGames.Domain/
|   |-- Fiap.CloudGames.Infrastructure/
|   `-- Fiap.CloudGames.Worker/
|-- tests/
|   `-- Fiap.CloudGames.Tests/
|-- k8s/
|-- Dockerfile
`-- cloud-games-fase-4-notifications.sln
```

## Technologies

- .NET 10
- RabbitMQ and MassTransit
- Amazon SQS and AWS Lambda
- Docker and Kubernetes
- Amazon ECR and EKS
- Serilog and Grafana Loki

## Environment variables

| Variable | Usage |
|---|---|
| `MESSAGING_PROVIDER` | `RabbitMQ` by default or `SQS` |
| `RabbitMq__HostName` | RabbitMQ host |
| `RabbitMq__UserName` | RabbitMQ username |
| `RabbitMq__Password` | RabbitMQ password |
| `Queues__Notifications__Commands` | Command queue |
| `Queues__Notifications__Events` | Event queue |
| `MAIN_SQS_QUEUE_URL` | Queue URL when SQS mode is active |
| `AWS_REGION` | Region used by the AWS SDK |
| `Loki__Url` | Grafana Loki endpoint |

## Related repositories

- [Orchestration](https://github.com/louresb/cloud-games-fase-4-orchestration-aws)
- [Users](https://github.com/louresb/cloud-games-fase-4-users)
- [Catalog](https://github.com/louresb/cloud-games-fase-4-catalog)
- [Payments](https://github.com/louresb/cloud-games-fase-4-payments)
- [Audit](https://github.com/louresb/cloud-games-fase-4-audit)
