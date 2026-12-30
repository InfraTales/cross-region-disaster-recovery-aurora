# Cross-Region Disaster Recovery with Aurora Global Database

Cross-region disaster-recovery **reference architecture** for applications that need a second AWS Region ready to take over. Aurora Global Database is **single-writer**: one Region accepts writes and the secondary cluster is a read replica that must be promoted during failover — this is active-passive for writes, not active-active database replication.

> **Honest status:** availability and replication-lag figures in this repo (for example 99.999% and <50ms) are **design targets, not measured results or an SLA**. No live failover test evidence is committed here, and RPO/RTO are therefore not established. Validate them with a timed failover drill in your own account before relying on them.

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

- **Regional APIs**: Both regions can serve read/API traffic with latency-based routing; database writes go to the Aurora primary Region until promotion
- **Aurora Global Database**: Cross-region replication for transactional data (sub-50ms lag is a design target to verify under your workload, not a guarantee)
- **DynamoDB Global Tables**: Multi-region session state with automatic conflict resolution
- **Automated Failover**: Step Functions orchestration with custom health checks
- **Chaos Testing**: Built-in chaos engineering for failover validation
- **Throughput target**: API throttling is configured at 10,000 requests/second in code; this has not been load-tested here and is not a proven TPS capacity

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

## Cost Estimate (illustrative)

The table below is a **modelled estimate for illustration**, not a measured bill. Prices, instance choices, request volumes and the INR conversion all move; re-price with the AWS Pricing Calculator for your Regions and workload before budgeting.

| Component | Monthly Cost (USD) | Monthly Cost (INR) |
|-----------|-------------------|-------------------|
| Aurora Global (2 regions) | ~$800 | ~67,000 |
| API Gateway (10M requests) | ~$35 | ~2,900 |
| Lambda (compute) | ~$50 | ~4,200 |
| DynamoDB Global Tables | ~$100 | ~8,400 |
| Route53 Health Checks | ~$10 | ~840 |
| CloudWatch | ~$30 | ~2,500 |
| **Total** | **~$1,025** | **~85,840** |

*Illustrative estimates only. Dev/test environments would be significantly lower.*

## Trade-offs

| Decision | Benefit | Cost |
|----------|---------|------|
| Aurora over DynamoDB for transactions | Strong consistency, SQL support | Higher latency, more complex failover |
| Regional APIs + single-writer Aurora | Reads can be served in both Regions; one clear writer | Failover requires promotion; write RTO is not zero |
| Step Functions for failover | Auditable, pausable orchestration | Cold start latency on trigger |
| Custom health checks | Application-layer validation | More maintenance complexity |

## Limitations

- Aurora Global Database failover is not instantaneous; promotion plus DNS/health-check propagation takes time, and the exact RTO/RPO here are **untested** — no timed drill evidence is committed
- Availability/lag numbers are design targets, not an SLA or measured result
- **Lambda handlers are placeholders:** the asset directories the stack referenced were missing from the repo; `lib/lambda/*/index.js` now contains clearly-labelled 501 stubs so synth/tests can run. They implement no transaction, health-check, chaos or replica-promotion behaviour — replace them before any deployment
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

- [Cost Analysis](docs/cost.md)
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

Built with AWS CDK by [Rahul Ladumor](https://rahulladumor.com) · Part of the [InfraTales](https://github.com/InfraTales) collection of AWS reference architectures.
