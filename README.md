# Cross-Region Disaster Recovery with Aurora Global Database

Production-grade cross-region disaster recovery infrastructure for mission-critical financial applications. Implements active-active database replication with automated failover targeting 99.999% availability and <50ms replication lag.

## Architecture Overview

```mermaid
graph TB
    subgraph "Primary Region (us-east-2)"
        R53[Route53 Latency Routing]
        APIG1[API Gateway]
        L1[Lambda Functions]
        Aurora1[(Aurora Primary)]
        DDB1[(DynamoDB Sessions)]
        HC1[Health Check System]
    end

    subgraph "Secondary Region (us-west-2)"
        APIG2[API Gateway]
        L2[Lambda Functions]
        Aurora2[(Aurora Replica)]
        DDB2[(DynamoDB Global Table)]
        HC2[Health Check System]
    end

    subgraph "Failover Control"
        SF[Step Functions Orchestrator]
        CW[CloudWatch Alarms]
        SNS[Alert Topics]
    end

    Users --> R53
    R53 --> APIG1
    R53 --> APIG2
    APIG1 --> L1 --> Aurora1
    APIG2 --> L2 --> Aurora2
    Aurora1 -.->|Async Replication| Aurora2
    DDB1 -.->|Global Tables| DDB2
    HC1 --> CW
    HC2 --> CW
    CW --> SF --> SNS
```

## Key Features

- **Active-Active Architecture**: Both regions serve traffic with latency-based routing
- **Aurora Global Database**: Sub-50ms cross-region replication for transactional data
- **DynamoDB Global Tables**: Multi-region session state with automatic conflict resolution
- **Automated Failover**: Step Functions orchestration with custom health checks
- **Chaos Testing**: Built-in chaos engineering for failover validation
- **10,000 TPS Capacity**: Designed for high-throughput financial transactions

## Quick Start

```bash
# Install dependencies
npm install

# Configure AWS credentials for both regions
export AWS_PROFILE=your-profile
export ALERT_EMAIL=alerts@yourcompany.com

# Deploy to primary region
npm run deploy:primary

# Deploy to secondary region
npm run deploy:secondary

# Or deploy all at once
npm run deploy
```

## Cost Estimate

| Component | Monthly Cost (USD) | Monthly Cost (INR) |
|-----------|-------------------|-------------------|
| Aurora Global (2 regions) | ~$800 | ~67,000 |
| API Gateway (10M requests) | ~$35 | ~2,900 |
| Lambda (compute) | ~$50 | ~4,200 |
| DynamoDB Global Tables | ~$100 | ~8,400 |
| Route53 Health Checks | ~$10 | ~840 |
| CloudWatch | ~$30 | ~2,500 |
| **Total** | **~$1,025** | **~85,840** |

*Estimates for production workload. Dev/test environments significantly lower.*

## Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Aurora over DynamoDB for transactions | Strong consistency, SQL support | Higher latency, more complex failover |
| Active-active over active-passive | Lower RTO, better latency | Data conflict potential, higher cost |
| Step Functions for failover | Auditable, pausable orchestration | Cold start latency on trigger |
| Custom health checks | Application-layer validation | More maintenance complexity |

## Limitations

- Aurora Global Database failover is not instantaneous (~1 minute)
- Cross-region writes require careful conflict resolution strategy
- Chaos testing should only run in non-production environments
- Route53 health check propagation can take 1-2 minutes

## Project Structure

```
.
├── bin/tap.ts                    # CDK app entry point
├── lib/
│   ├── tap-stack.ts              # Main stack definition
│   ├── constructs/
│   │   ├── global-database.ts    # Aurora Global Database
│   │   ├── regional-api.ts       # API Gateway + Lambda
│   │   ├── health-check.ts       # Health monitoring
│   │   ├── failover-orchestrator.ts  # Step Functions
│   │   └── chaos-testing.ts      # Chaos engineering
│   ├── lambda/                   # Lambda function code
│   └── utils/                    # Constants and helpers
├── test/                         # Unit and integration tests
├── docs/                         # Detailed documentation
└── diagrams/                     # Architecture diagrams
```

## Documentation

- [Architecture Deep Dive](docs/ARCHITECTURE.md)
- [Cost Analysis](docs/cost.md)
- [Security Guide](docs/security.md)
- [Operations Runbook](docs/runbook.md)
- [Troubleshooting](docs/troubleshooting.md)

## Testing

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Enable chaos testing (non-prod only)
cdk deploy -c enableChaosTests=true
```

## License

MIT License - see [LICENSE](LICENSE) for details.

---

*Built with AWS CDK. Part of the [InfraTales](https://github.com/InfraTales) collection.*
