# Cost Analysis

Detailed cost breakdown for the cross-region disaster recovery infrastructure.

## Monthly Cost Estimate

### Production Environment (2 regions, 10,000 TPS)

| Service | Configuration | Monthly USD | Monthly INR |
|---------|--------------|-------------|-------------|
| **Aurora Global Database** | | | |
| - Primary (us-east-2) | db.r6g.xlarge, 500GB storage | $450 | 37,700 |
| - Secondary (us-west-2) | db.r6g.xlarge, 500GB storage | $350 | 29,300 |
| **DynamoDB Global Tables** | | | |
| - Session storage | 25 RCU/WCU per region | $50 | 4,200 |
| - Global replication | Data transfer | $50 | 4,200 |
| **API Gateway** | | | |
| - REST API (2 regions) | 10M requests/month each | $70 | 5,900 |
| **Lambda** | | | |
| - Transaction processors | 128MB, 10M invocations | $30 | 2,500 |
| - Health checks | 256MB, continuous | $15 | 1,250 |
| - Failover handlers | 512MB, on-demand | $5 | 420 |
| **Route53** | | | |
| - Hosted zone | 1 zone | $0.50 | 42 |
| - Health checks | 4 endpoints | $8 | 670 |
| - DNS queries | 10M queries | $4 | 335 |
| **CloudWatch** | | | |
| - Metrics | Custom + standard | $15 | 1,250 |
| - Logs | 50GB ingestion | $25 | 2,100 |
| - Dashboards | 3 dashboards | $9 | 750 |
| - Alarms | 20 alarms | $2 | 170 |
| **Step Functions** | | | |
| - State transitions | On-demand failover | $5 | 420 |
| **Secrets Manager** | | | |
| - Secrets (2 regions) | 4 secrets | $3.20 | 270 |
| **Data Transfer** | | | |
| - Cross-region | Aurora replication | $50 | 4,200 |
| - Internet egress | API responses | $20 | 1,680 |
| | | | |
| **Total** | | **~$1,162** | **~97,400** |

### Development Environment (Single region, reduced capacity)

| Service | Configuration | Monthly USD | Monthly INR |
|---------|--------------|-------------|-------------|
| Aurora (single region) | db.t4g.medium, 20GB | $80 | 6,700 |
| DynamoDB | On-demand, minimal | $5 | 420 |
| API Gateway | 100K requests | $0.35 | 30 |
| Lambda | Minimal usage | $2 | 170 |
| CloudWatch | Basic | $10 | 840 |
| | | | |
| **Total** | | **~$97** | **~8,160** |

## Cost Optimization Strategies

### 1. Reserved Instances for Aurora

```
On-demand db.r6g.xlarge: $0.58/hour = $423/month
1-year reserved (no upfront): $0.37/hour = $270/month
3-year reserved (all upfront): $0.25/hour = $182/month

Savings: 36-57% on compute costs
```

### 2. Provisioned Capacity for DynamoDB

If traffic is predictable:
```
On-demand: ~$1.25 per million WCU
Provisioned: ~$0.65 per WCU/month

For 25 WCU/RCU baseline = $32.50/month vs $50+ on-demand
```

### 3. Lambda Power Tuning

Run AWS Lambda Power Tuning to find optimal memory:
- Health check functions: 128MB may be sufficient
- Transaction processors: Test 256MB vs 512MB

### 4. Log Retention Policies

```typescript
// Set appropriate retention to reduce costs
new logs.LogGroup(this, 'Logs', {
  retention: logs.RetentionDays.TWO_WEEKS, // vs INFINITE
});
```

### 5. Consider Spot Instances for Non-Prod

For testing chaos/failover scenarios, use Spot instances for:
- Load generation
- Integration testing
- CI/CD runners

## Cost Monitoring

### CloudWatch Alarms for Budget

```typescript
new cloudwatch.Alarm(this, 'BudgetAlarm', {
  metric: new cloudwatch.Metric({
    namespace: 'AWS/Billing',
    metricName: 'EstimatedCharges',
    statistic: 'Maximum',
    period: cdk.Duration.hours(6),
  }),
  threshold: 1500,
  evaluationPeriods: 1,
});
```

### AWS Budgets

Set up budgets for:
- Total account spend: $1,500/month alert
- Per-service alerts for Aurora, Lambda
- Anomaly detection for unexpected spikes

## Cost vs Availability Trade-offs

| Availability Target | Configuration | Est. Monthly Cost |
|---------------------|--------------|-------------------|
| 99.9% (8.76h downtime/year) | Single region, manual failover | ~$500 |
| 99.95% (4.38h downtime/year) | Multi-AZ, single region | ~$700 |
| 99.99% (52min downtime/year) | Multi-region, warm standby | ~$900 |
| 99.999% (5min downtime/year) | Multi-region, active-active | ~$1,200 |

This solution targets 99.999% with full active-active deployment.

## ROI Calculation

For a financial application:
- Downtime cost: ~$10,000/minute (transactions, reputation)
- Traditional DR (manual failover): 60min MTTR = $600,000 risk/incident
- This solution: <5min MTTR = $50,000 risk/incident

**Annual savings potential**: $550,000 per incident avoided
**Breakeven**: <1 incident every 4 years
