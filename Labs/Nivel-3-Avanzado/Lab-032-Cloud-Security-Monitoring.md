---
created: 2025-01-01
type: lab
level: 3
lab-number: 32
estimated-time: 90min
status: not-started
tags:
  - lab
  - cloud
  - aws
  - azure
  - monitoring
---

# Lab 032: Monitoreo de Seguridad en Cloud

## Objetivo

Aprender a monitorear y detectar amenazas en ambientes cloud (AWS/Azure).

---

## Prerequisitos

- Cuenta AWS o Azure (free tier)
- Conocimiento basico de servicios cloud
- Acceso a logs (CloudTrail/Azure Activity)

---

## Parte 1: AWS CloudTrail

### Logs disponibles

```
CloudTrail captura:
- Management Events (API calls)
- Data Events (S3, Lambda)
- Insight Events (anomalias)

Campos clave:
- eventTime
- eventSource
- eventName
- userIdentity
- sourceIPAddress
- userAgent
- requestParameters
- responseElements
```

### Ejercicio 1.1: Queries basicas (Athena)

```sql
-- Todas las llamadas API
SELECT eventtime, eventsource, eventname, useridentity.username, sourceipaddress
FROM cloudtrail_logs
WHERE eventtime > date_add('day', -1, current_date)
LIMIT 100;

-- Llamadas desde IPs externas
SELECT eventtime, eventname, useridentity.username, sourceipaddress
FROM cloudtrail_logs
WHERE sourceipaddress NOT LIKE '10.%'
  AND sourceipaddress NOT LIKE '172.%'
  AND sourceipaddress NOT LIKE '192.168.%'
ORDER BY eventtime DESC;
```

### Ejercicio 1.2: En Splunk

```spl
index=aws sourcetype=aws:cloudtrail
| table _time, eventSource, eventName, userIdentity.userName, sourceIPAddress
| sort -_time

# Errores de acceso
index=aws sourcetype=aws:cloudtrail errorCode=*
| stats count by eventName, errorCode
| sort -count
```

---

## Parte 2: Deteccion de Amenazas AWS

### Ejercicio 2.1: IAM Anomalies

```spl
# Creacion de usuarios/roles
index=aws sourcetype=aws:cloudtrail
  eventName IN ("CreateUser", "CreateRole", "CreateAccessKey", "AttachUserPolicy")
| table _time, eventName, userIdentity.userName, requestParameters.userName

# Escalacion de privilegios
index=aws sourcetype=aws:cloudtrail
  eventName IN ("AttachUserPolicy", "AttachRolePolicy", "PutUserPolicy", "PutRolePolicy")
| where match(requestParameters.policyArn, "(?i)admin|full")
| table _time, eventName, userIdentity.userName, requestParameters.policyArn
```

### Ejercicio 2.2: S3 Data Access

```spl
# Acceso a S3 sensible
index=aws sourcetype=aws:cloudtrail eventSource="s3.amazonaws.com"
  eventName IN ("GetObject", "PutObject", "DeleteObject")
| stats count sum(requestParameters.contentLength) as total_bytes by
    requestParameters.bucketName, userIdentity.userName
| where total_bytes > 1000000000
| sort -total_bytes

# S3 bucket made public
index=aws sourcetype=aws:cloudtrail eventSource="s3.amazonaws.com"
  eventName IN ("PutBucketAcl", "PutBucketPolicy")
| where match(requestParameters, "(?i)public|allUsers")
| table _time, requestParameters.bucketName, userIdentity.userName
```

### Ejercicio 2.3: EC2 Suspicious Activity

```spl
# Instance launched in unusual region
index=aws sourcetype=aws:cloudtrail eventName="RunInstances"
| where NOT match(awsRegion, "us-east-1|us-west-2")
| table _time, awsRegion, requestParameters.instanceType, userIdentity.userName

# Security group modified
index=aws sourcetype=aws:cloudtrail eventSource="ec2.amazonaws.com"
  eventName IN ("AuthorizeSecurityGroupIngress", "AuthorizeSecurityGroupEgress")
| where match(requestParameters.ipPermissions, "0.0.0.0/0")
| table _time, eventName, requestParameters.groupId, userIdentity.userName
```

### Tarea

1. Detecta creacion de credenciales IAM
2. Busca S3 buckets hechos publicos
3. Identifica security groups abiertos

---

## Parte 3: Azure Activity Logs

### Estructura de logs

```json
{
    "time": "2024-01-01T10:00:00Z",
    "resourceId": "/subscriptions/.../resourceGroups/...",
    "operationName": "Microsoft.Compute/virtualMachines/write",
    "category": "Administrative",
    "caller": "user@domain.com",
    "callerIpAddress": "1.2.3.4",
    "properties": {...}
}
```

### Ejercicio 3.1: Queries basicas

```kql
// Azure Log Analytics

// Todas las operaciones administrativas
AzureActivity
| where TimeGenerated > ago(24h)
| where CategoryValue == "Administrative"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup
| take 100

// Operaciones fallidas
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failed"
| summarize count() by OperationNameValue, Caller
| order by count_ desc
```

### Ejercicio 3.2: Azure AD Sign-ins

```kql
// Sign-ins fallidos
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType != 0
| summarize FailedCount=count() by UserPrincipalName, IPAddress
| where FailedCount > 10
| order by FailedCount desc

// Sign-ins desde ubicaciones inusuales
SigninLogs
| where TimeGenerated > ago(24h)
| where ResultType == 0
| summarize by UserPrincipalName, Location
| join kind=leftanti (
    SigninLogs
    | where TimeGenerated between (ago(30d) .. ago(24h))
    | summarize by UserPrincipalName, Location
) on UserPrincipalName, Location
```

---

## Parte 4: Deteccion de Amenazas Azure

### Ejercicio 4.1: Role Assignments

```kql
// Nuevos roles asignados
AzureActivity
| where TimeGenerated > ago(24h)
| where OperationNameValue == "Microsoft.Authorization/roleAssignments/write"
| project TimeGenerated, Caller, ResourceGroup, Properties
| extend RoleDefinition = tostring(parse_json(Properties).requestbody)

// Owner role assigned
AzureActivity
| where OperationNameValue == "Microsoft.Authorization/roleAssignments/write"
| where Properties contains "Owner"
| project TimeGenerated, Caller, ResourceGroup
```

### Ejercicio 4.2: Storage Account Security

```kql
// Storage access changes
AzureActivity
| where OperationNameValue contains "Microsoft.Storage"
| where OperationNameValue contains "write"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup

// Network rules modified
AzureActivity
| where OperationNameValue == "Microsoft.Storage/storageAccounts/write"
| where Properties contains "networkAcls"
| project TimeGenerated, Caller, ResourceGroup, Properties
```

### Ejercicio 4.3: Key Vault Access

```kql
// Secret access
AzureDiagnostics
| where ResourceType == "VAULTS"
| where OperationName contains "Secret"
| project TimeGenerated, CallerIPAddress, OperationName, id_s
| summarize count() by CallerIPAddress, OperationName

// Failed access attempts
AzureDiagnostics
| where ResourceType == "VAULTS"
| where ResultType != "Success"
| project TimeGenerated, CallerIPAddress, OperationName, ResultDescription
```

### Tarea

1. Detecta asignaciones de rol Owner
2. Monitorea cambios en storage accounts
3. Identifica acceso anomalo a Key Vault

---

## Parte 5: Multi-Cloud Correlation

### Ejercicio 5.1: Normalizar eventos

```spl
# Crear campos comunes para AWS y Azure

# AWS
index=aws sourcetype=aws:cloudtrail
| eval cloud_provider="AWS"
| eval user=coalesce('userIdentity.userName', 'userIdentity.arn')
| eval action=eventName
| eval resource_type=eventSource
| eval result=if(errorCode="*", "failure", "success")
| eval source_ip=sourceIPAddress

# Azure
index=azure sourcetype=azure:activity
| eval cloud_provider="Azure"
| eval user=Caller
| eval action=OperationNameValue
| eval resource_type=ResourceProviderValue
| eval result=ActivityStatusValue
| eval source_ip=CallerIPAddress
```

### Ejercicio 5.2: Correlacion cross-cloud

```spl
# Detectar mismo usuario/IP en multiples clouds
(index=aws sourcetype=aws:cloudtrail) OR (index=azure sourcetype=azure:activity)
| eval cloud=case(
    sourcetype="aws:cloudtrail", "AWS",
    sourcetype="azure:activity", "Azure"
)
| eval user=coalesce('userIdentity.userName', Caller)
| stats dc(cloud) as clouds_accessed, values(cloud) as cloud_list by user
| where clouds_accessed > 1
```

---

## Parte 6: Alertas Cloud-Specific

### AWS Critical Alerts

```spl
# Alert 1: Root account used
index=aws sourcetype=aws:cloudtrail userIdentity.type="Root"
| table _time, eventName, sourceIPAddress

# Alert 2: CloudTrail disabled
index=aws sourcetype=aws:cloudtrail
  eventName IN ("StopLogging", "DeleteTrail")
| table _time, eventName, userIdentity.userName

# Alert 3: KMS key deleted
index=aws sourcetype=aws:cloudtrail eventSource="kms.amazonaws.com"
  eventName="ScheduleKeyDeletion"
| table _time, requestParameters.keyId, userIdentity.userName
```

### Azure Critical Alerts

```kql
// Alert 1: Global admin role assigned
AuditLogs
| where OperationName == "Add member to role"
| where TargetResources contains "Global Administrator"

// Alert 2: Conditional Access policy deleted
AuditLogs
| where OperationName == "Delete conditional access policy"
| project TimeGenerated, InitiatedBy, TargetResources

// Alert 3: Diagnostic settings disabled
AzureActivity
| where OperationNameValue contains "diagnosticSettings/delete"
```

---

## Parte 7: Compliance Monitoring

### Ejercicio 7.1: CIS Benchmark Checks

```spl
# AWS: Check MFA on root
index=aws sourcetype=aws:cloudtrail
  userIdentity.type="Root"
  NOT 'additionalEventData.MFAUsed'="Yes"
| table _time, eventName, sourceIPAddress

# Check for unencrypted S3 buckets
index=aws sourcetype=aws:cloudtrail eventName="PutBucketEncryption"
  errorCode="*"
| table _time, requestParameters.bucketName, errorMessage
```

### Ejercicio 7.2: Audit Reports

```spl
# Resumen de actividad por usuario
index=aws sourcetype=aws:cloudtrail earliest=-7d
| stats count by userIdentity.userName, eventSource
| sort -count

# Recursos creados/eliminados
index=aws sourcetype=aws:cloudtrail
  eventName IN ("Run*", "Create*", "Delete*", "Terminate*")
| stats count by eventName, date_mday(_time)
| sort date_mday
```

---

## Ejercicio Final: Cloud Security Monitoring

### Scenario

Tu organizacion usa AWS y Azure. Implementa:

```
1. Deteccion de:
   - IAM/RBAC changes
   - Storage security changes
   - Logging disabled
   - Unusual geographic access

2. Dashboard con:
   - Overview de actividad
   - Top users
   - Failed operations
   - Critical alerts

3. Playbook para:
   - Credential compromise response
   - Data exposure response
```

### Entregables

1. Queries de deteccion
2. Dashboard config
3. Playbook documentado
4. Alert thresholds

---

## Verificacion

Responde:
1. Que captura CloudTrail?
2. Como detectas escalacion de privilegios en AWS?
3. Que es Azure Activity Log?
4. Como correlacionas eventos multi-cloud?
