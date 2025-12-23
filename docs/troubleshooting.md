# Troubleshooting Guide

Common issues and solutions for the cross-region disaster recovery infrastructure.

## Deployment Issues

### CDK Bootstrap Required

**Error:**
```
This stack uses assets, so the toolkit stack must be deployed
```

**Solution:**
```bash
# Bootstrap both regions
cdk bootstrap aws://ACCOUNT_ID/us-east-2
cdk bootstrap aws://ACCOUNT_ID/us-west-2
```

### Cross-Region Reference Errors

**Error:**
```
Export XXXXX cannot be deleted as it is in use
```

**Solution:**
```bash
# Deploy in correct order - primary first
npm run deploy:primary
# Wait for completion
npm run deploy:secondary
```

### Aurora Global Database Creation Failed

**Error:**
```
Cannot create Aurora Global Database in this region
```

**Cause:** Aurora Global Database not available in selected region.

**Solution:** Use supported regions:
- us-east-1, us-east-2, us-west-2
- eu-west-1, eu-west-2, eu-central-1
- ap-southeast-1, ap-southeast-2, ap-northeast-1

## Runtime Issues

### High Replication Lag

**Symptoms:**
- Replication lag > 100ms
- Secondary region data stale

**Diagnosis:**
```bash
# Check instance metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=financial-app-secondary-instance-1 \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average
```

**Solutions:**
1. Scale up replica instance size
2. Review large write batches
3. Check network path quality

### Health Check Failures

**Symptoms:**
- Route53 health checks failing
- Traffic not routing correctly

**Diagnosis:**
```bash
# Check Lambda logs
aws logs tail /aws/lambda/health-check-us-east-2-prod --follow

# Check Route53 health check status
aws route53 get-health-check-status --health-check-id HC_ID
```

**Common Causes:**
1. **Lambda timeout** - Increase timeout to 30s
2. **Security group** - Ensure Lambda can reach database
3. **VPC endpoints** - Verify Secrets Manager endpoint exists

### Failover Not Triggering

**Symptoms:**
- Primary region down but no failover
- Step Functions not executing

**Diagnosis:**
```bash
# Check CloudWatch alarm state
aws cloudwatch describe-alarms \
  --alarm-names "financial-app-primary-health-alarm"

# Check EventBridge rule
aws events list-rules --name-prefix "failover-trigger"

# Check Step Functions executions
aws stepfunctions list-executions \
  --state-machine-arn ARN \
  --status-filter RUNNING
```

**Solutions:**
1. Verify alarm threshold configuration
2. Check EventBridge rule is enabled
3. Verify Step Functions IAM permissions

### Lambda Cold Starts

**Symptoms:**
- First request latency > 5s
- Intermittent slow responses

**Solutions:**

```typescript
// Use provisioned concurrency for critical functions
new lambda.Function(this, 'TransactionProcessor', {
  // ... other config
  currentVersionOptions: {
    provisionedConcurrentExecutions: 10,
  },
});
```

Or use Lambda SnapStart (for Java) or keep-warm strategies.

## Database Issues

### Connection Pool Exhaustion

**Error:**
```
too many connections for role
```

**Diagnosis:**
```sql
SELECT count(*) FROM pg_stat_activity WHERE datname = 'financial_transactions';
```

**Solutions:**
1. Use RDS Proxy for connection pooling
2. Reduce Lambda reserved concurrency
3. Implement connection pooling in application

### Secrets Manager Access Denied

**Error:**
```
AccessDeniedException: User is not authorized to perform secretsmanager:GetSecretValue
```

**Solution:**
Verify Lambda execution role has correct permissions:

```typescript
credentials.grantRead(transactionProcessor);
```

### Aurora Cluster Failover Stuck

**Symptoms:**
- Failover initiated but not completing
- Cluster in "failing-over" state > 10 minutes

**Manual Resolution:**
```bash
# Force complete the failover
aws rds failover-db-cluster \
  --db-cluster-identifier financial-app-primary \
  --target-db-instance-identifier financial-app-primary-instance-2
```

## Monitoring Issues

### Missing CloudWatch Metrics

**Symptoms:**
- Dashboard shows "No data"
- Alarms stuck in INSUFFICIENT_DATA

**Solutions:**
1. Check metric namespace is correct
2. Verify metric filter patterns
3. Confirm Lambda is emitting metrics

```typescript
// Ensure metric emission
cloudwatch.putMetricData({
  Namespace: 'FinancialApp/DR',
  MetricData: [{
    MetricName: 'TransactionLatency',
    Value: latency,
    Unit: 'Milliseconds',
  }],
});
```

### SNS Notifications Not Received

**Diagnosis:**
```bash
# Check subscription status
aws sns list-subscriptions-by-topic --topic-arn TOPIC_ARN

# Check delivery status
aws sns get-topic-attributes --topic-arn TOPIC_ARN
```

**Common Causes:**
1. Email subscription not confirmed
2. Spam filter blocking emails
3. SNS delivery policy too restrictive

## Performance Issues

### API Gateway Throttling

**Error:**
```
429 Too Many Requests
```

**Solutions:**
```typescript
// Increase throttling limits
const api = new apigateway.RestApi(this, 'Api', {
  deployOptions: {
    throttlingRateLimit: 10000,
    throttlingBurstLimit: 5000,
  },
});
```

### DynamoDB Throttling

**Error:**
```
ProvisionedThroughputExceededException
```

**Solutions:**
1. Enable auto-scaling
2. Switch to on-demand capacity
3. Review access patterns for hot partitions

```typescript
const table = new dynamodb.Table(this, 'Sessions', {
  billingMode: dynamodb.BillingMode.PAY_PER_REQUEST,
});
```

## Cleanup Issues

### Stack Deletion Failed

**Error:**
```
Export XXXXX cannot be deleted as it is in use by STACK
```

**Solution:**
Delete in reverse order:
```bash
cdk destroy TapStackdev-us-west-2
cdk destroy TapStackdev
```

### S3 Bucket Not Empty

**Error:**
```
The bucket you tried to delete is not empty
```

**Solution:**
```bash
aws s3 rm s3://bucket-name --recursive
cdk destroy
```

## Getting Help

1. Check CloudWatch Logs for detailed error messages
2. Review AWS Service Health Dashboard
3. Use AWS Support for infrastructure issues
4. Open GitHub issue for code-related problems
