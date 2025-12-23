# Operations Runbook

Operational procedures for the cross-region disaster recovery infrastructure.

## Daily Operations

### Health Check Verification

```bash
# Check primary region API
curl -s https://api.yourcompany.com/health | jq .

# Check secondary region directly
curl -s https://us-west-2.api.yourcompany.com/health | jq .

# Verify replication lag
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name AuroraGlobalDBReplicationLag \
  --dimensions Name=DBClusterIdentifier,Value=financial-app-primary \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 60 \
  --statistics Average
```

### Dashboard Review

Check these CloudWatch dashboards daily:
- `financial-app-dr-us-east-2-prod` - Primary region
- `financial-app-dr-us-west-2-prod` - Secondary region

Key metrics to monitor:
- API latency p99 < 200ms
- Error rate < 0.1%
- Replication lag < 50ms
- Health check pass rate = 100%

## Incident Response

### Scenario 1: Primary Region Degraded

**Symptoms:**
- Increased latency from us-east-2
- Health check failures
- CloudWatch alarms triggered

**Response:**

1. **Assess** (5 min)
   ```bash
   # Check if failover already triggered
   aws stepfunctions list-executions \
     --state-machine-arn arn:aws:states:us-east-2:ACCOUNT:stateMachine:failover \
     --status-filter RUNNING

   # Check Route53 routing
   aws route53 get-health-check-status \
     --health-check-id HC_ID
   ```

2. **Monitor Automatic Failover** (5-10 min)
   - Step Functions will automatically promote secondary
   - Watch SNS alerts for status updates

3. **Verify Failover Complete**
   ```bash
   # Confirm traffic routing
   dig api.yourcompany.com +short

   # Verify new primary is serving
   curl -s https://api.yourcompany.com/health | jq .region
   ```

4. **Post-Incident**
   - Review failover logs in CloudWatch
   - Document timeline
   - Plan original primary recovery

### Scenario 2: Database Replication Lag Spike

**Symptoms:**
- Replication lag > 50ms
- CloudWatch alarm triggered

**Response:**

1. **Check Current Lag**
   ```bash
   aws rds describe-db-clusters \
     --db-cluster-identifier financial-app-secondary \
     --query 'DBClusters[0].GlobalWriteForwardingStatus'
   ```

2. **Identify Cause**
   - Large transaction batches?
   - Network issues?
   - Instance resource constraints?

3. **Mitigation Options**
   - Temporary: Pause non-critical batch jobs
   - Scale: Increase replica instance size
   - Long-term: Review write patterns

### Scenario 3: Manual Failover Required

When automatic failover is disabled or needs override:

```bash
# 1. Promote secondary to standalone cluster
aws rds promote-read-replica-db-cluster \
  --db-cluster-identifier financial-app-secondary

# 2. Update application connection strings
aws ssm put-parameter \
  --name /financial-app/db/endpoint \
  --value "new-primary-endpoint" \
  --overwrite

# 3. Update Route53 manually
aws route53 change-resource-record-sets \
  --hosted-zone-id ZONE_ID \
  --change-batch file://failover-dns-change.json
```

## Maintenance Procedures

### Planned Database Maintenance

1. **Schedule during low-traffic window**
2. **Notify stakeholders 24h in advance**
3. **Procedure:**
   ```bash
   # Enable maintenance mode
   aws ssm put-parameter \
     --name /financial-app/maintenance-mode \
     --value "true" --overwrite

   # Apply maintenance to secondary first
   aws rds modify-db-cluster \
     --db-cluster-identifier financial-app-secondary \
     --apply-immediately

   # Wait for secondary to complete
   # Then apply to primary
   aws rds modify-db-cluster \
     --db-cluster-identifier financial-app-primary \
     --apply-immediately

   # Disable maintenance mode
   aws ssm put-parameter \
     --name /financial-app/maintenance-mode \
     --value "false" --overwrite
   ```

### Chaos Testing Execution

**Pre-requisites:**
- Non-production environment only
- Stakeholder notification
- Runbook review

```bash
# Deploy with chaos testing enabled
cdk deploy -c enableChaosTests=true -c environmentSuffix=staging

# Trigger chaos test
aws lambda invoke \
  --function-name chaos-test-trigger-staging \
  --payload '{"scenario": "primary-db-failure"}' \
  response.json

# Monitor failover
aws stepfunctions get-execution-history \
  --execution-arn EXECUTION_ARN
```

## Recovery Procedures

### Restoring Original Primary

After failover, to restore original topology:

1. **Create new replica from current primary**
   ```bash
   aws rds create-db-cluster \
     --db-cluster-identifier financial-app-restored \
     --source-region us-west-2 \
     --replication-source-identifier arn:aws:rds:us-west-2:ACCOUNT:cluster:financial-app-secondary
   ```

2. **Wait for sync** (can take hours for large databases)

3. **Plan controlled failback during maintenance window**

4. **Execute failback** using same failover procedure

### Point-in-Time Recovery

```bash
# List available restore points
aws rds describe-db-cluster-snapshots \
  --db-cluster-identifier financial-app-primary

# Restore to specific time
aws rds restore-db-cluster-to-point-in-time \
  --db-cluster-identifier financial-app-recovered \
  --source-db-cluster-identifier financial-app-primary \
  --restore-to-time 2024-01-15T10:00:00Z
```

## Contacts

| Role | Contact | Escalation |
|------|---------|------------|
| On-call Engineer | PagerDuty | Auto-escalates after 15 min |
| Database Admin | dba@yourcompany.com | Within business hours |
| Cloud Architect | cloud-team@yourcompany.com | For architecture decisions |
| Management | management-alerts@yourcompany.com | Major incidents only |
