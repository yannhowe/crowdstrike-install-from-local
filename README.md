# Falcon Sensor and Falcon KAC Minimal Deployment Guide

## Part 1: Create API Client and Credentials

### Step 1: Create API Client in Falcon Console

1. Log into the Falcon console at https://falcon.crowdstrike.com
2. Navigate to **Support and resources > Resources and tools > API clients and keys**
3. Click **Add new API client**
4. Enter a descriptive name: `Falcon Sensor and KAC Deployment`
5. Add description: `API client for downloading Falcon sensor and KAC images`

### Step 2: Assign Required API Scopes

Select the following API scopes:

**Required Scopes:**
- ✅ **Falcon Images Download** (Read) - For downloading container images
- ✅ **Sensor Download** (Read) - For retrieving sensor packages and CID

**Optional Scopes:**
- ⚪ **Sensor update policies** (Read) - For policy management

### Step 3: Save Credentials

1. Click **Add**
2. **IMPORTANT**: Copy the **Client ID** and **Client Secret** immediately to a secure location
3. These credentials won't be shown again

### Step 4: Get Your CID with Checksum

1. In Falcon console, go to **Host setup and management > Deploy > Sensor downloads**
2. Select **Linux** tab
3. Copy your **CID with checksum** (format: `XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX-XX`)
4. Save this value securely - you'll need it for deployment

---

## Part 2: Download (Internet-Connected System)

```bash
# Set credentials
export FALCON_CLIENT_ID="<YOUR_CLIENT_ID>"
export FALCON_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
export FALCON_CID="<YOUR_CID_WITH_CHECKSUM>"

# Create working directory
mkdir -p ~/falcon-deployment && cd ~/falcon-deployment

# Download pull script
curl -sSL -o falcon-container-sensor-pull.sh \
  "https://raw.githubusercontent.com/CrowdStrike/falcon-scripts/main/bash/containers/falcon-container-sensor-pull/falcon-container-sensor-pull.sh"
chmod +x falcon-container-sensor-pull.sh

# Download Falcon Sensor image
./falcon-container-sensor-pull.sh \
  --client-id ${FALCON_CLIENT_ID} \
  --client-secret ${FALCON_CLIENT_SECRET} \
  --type falcon-sensor

# Download Falcon KAC image
./falcon-container-sensor-pull.sh \
  --client-id ${FALCON_CLIENT_ID} \
  --client-secret ${FALCON_CLIENT_SECRET} \
  --type falcon-kac

# Save images
docker save -o falcon-sensor-image.tar $(docker images --format "{{.Repository}}:{{.Tag}}" | grep falcon-sensor | head -1)
docker save -o falcon-kac-image.tar $(docker images --format "{{.Repository}}:{{.Tag}}" | grep falcon-kac | head -1)

# Download Helm charts
helm repo add crowdstrike https://crowdstrike.github.io/falcon-helm
helm repo update
mkdir -p charts
helm pull crowdstrike/falcon-sensor --untar --untardir ./charts
helm pull crowdstrike/falcon-kac --untar --untardir ./charts

# Create archive
tar -czf falcon-deployment.tar.gz falcon-sensor-image.tar falcon-kac-image.tar charts/
sha256sum falcon-deployment.tar.gz > falcon-deployment.tar.gz.sha256
```

---

## Part 3: Deploy (Restricted Environment)

```bash
# Verify and extract
sha256sum -c falcon-deployment.tar.gz.sha256
tar -xzf falcon-deployment.tar.gz
cd falcon-deployment

# Load images
docker load -i falcon-sensor-image.tar
docker load -i falcon-kac-image.tar

# Set variables
export PRIVATE_REGISTRY="myregistry.com/crowdstrike"
export FALCON_CID="<YOUR_CID_WITH_CHECKSUM>"
export FALCON_NAMESPACE="falcon-system"
export SENSOR_IMAGE=$(docker images --format "{{.Repository}}:{{.Tag}}" | grep falcon-sensor | head -1)
export KAC_IMAGE=$(docker images --format "{{.Repository}}:{{.Tag}}" | grep falcon-kac | head -1)
export SENSOR_TAG=$(echo $SENSOR_IMAGE | cut -d':' -f2)
export KAC_TAG=$(echo $KAC_IMAGE | cut -d':' -f2)

# Tag and push to private registry
docker login ${PRIVATE_REGISTRY}
docker tag $SENSOR_IMAGE ${PRIVATE_REGISTRY}/falcon-sensor:${SENSOR_TAG}
docker tag $KAC_IMAGE ${PRIVATE_REGISTRY}/falcon-kac:${KAC_TAG}
docker push ${PRIVATE_REGISTRY}/falcon-sensor:${SENSOR_TAG}
docker push ${PRIVATE_REGISTRY}/falcon-kac:${KAC_TAG}

# Create pull secret
export FALCON_IMAGE_PULL_TOKEN=$(cat ~/.docker/config.json | base64 -w 0)

# Create namespace for Falcon Sensor
kubectl create namespace $FALCON_NAMESPACE
kubectl label ns --overwrite $FALCON_NAMESPACE pod-security.kubernetes.io/enforce=privileged

# Install Falcon Sensor (no proxy)
helm install falcon-sensor ./charts/falcon-sensor \
  -n $FALCON_NAMESPACE \
  --set falcon.cid=$FALCON_CID \
  --set node.image.repository=${PRIVATE_REGISTRY}/falcon-sensor \
  --set node.image.tag=$SENSOR_TAG \
  --set node.image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN

# Install Falcon Sensor (with proxy)
export PROXY_HOST="proxy.company.com"
export PROXY_PORT="8080"

helm install falcon-sensor ./charts/falcon-sensor \
  -n $FALCON_NAMESPACE \
  --set falcon.cid=$FALCON_CID \
  --set node.image.repository=${PRIVATE_REGISTRY}/falcon-sensor \
  --set node.image.tag=$SENSOR_TAG \
  --set node.image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN \
  --set falcon.aph=${PROXY_HOST} \
  --set falcon.app=${PROXY_PORT}

# Install Falcon KAC (no proxy)
# IMPORTANT: KAC must be installed in its own dedicated namespace
helm install falcon-kac ./charts/falcon-kac \
  -n falcon-kac --create-namespace \
  --set falcon.cid=$FALCON_CID \
  --set image.repository=${PRIVATE_REGISTRY}/falcon-kac \
  --set image.tag=$KAC_TAG \
  --set image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN \
  --set clusterName="<cluster-name-or-resource-id>"

# Install Falcon KAC (with proxy and NO_PROXY exclusions)
export PROXY_URL="http://${PROXY_HOST}:${PROXY_PORT}"
export NO_PROXY="localhost,127.0.0.1,.svc,.svc.cluster.local,.cluster.local,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.internal.company.com"

helm install falcon-kac ./charts/falcon-kac \
  -n falcon-kac --create-namespace \
  --set falcon.cid=$FALCON_CID \
  --set image.repository=${PRIVATE_REGISTRY}/falcon-kac \
  --set image.tag=$KAC_TAG \
  --set image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN \
  --set clusterName="<cluster-name-or-resource-id>" \
  --set env[0].name=HTTPS_PROXY \
  --set env[0].value=${PROXY_URL} \
  --set env[1].name=HTTP_PROXY \
  --set env[1].value=${PROXY_URL} \
  --set env[2].name=NO_PROXY \
  --set env[2].value=${NO_PROXY} \
  --set env[3].name=no_proxy \
  --set env[3].value=${NO_PROXY}
```

---

## Important Notes for KAC Deployment

### Cluster Name Configuration

**For AKS clusters:**
```bash
export CLUSTER_NAME="/subscriptions/<subscriptionID>/resourcegroups/<resourceGroup>/providers/microsoft.containerservice/managedclusters/<clusterName>"
```

**For EKS clusters:**
```bash
export CLUSTER_NAME="arn:aws:eks:<region>:<account>:cluster/<clusterName>"
```

**For GKE and self-managed clusters:**
```bash
export CLUSTER_NAME="<your-cluster-name>"
```

Then use in Helm install:
```bash
--set clusterName="${CLUSTER_NAME}"
```

### Namespace Requirements

**CRITICAL:** Falcon KAC must be installed in its own dedicated namespace (recommended: `falcon-kac`). This is both a Kubernetes and security best practice. The admission controller does not monitor its own namespace.

```bash
# Create dedicated namespace for KAC
kubectl create namespace falcon-kac
```

### KAC Visibility and Protection Features

By default, KAC provides both visibility and protection:

- **Visibility**: Resource Watcher (real-time events) and Resource Snapshots (periodic captures)
- **Protection**: Admission Control (validates requests before API server processes them)

To disable features if needed:

```bash
# Disable admission control (keeps visibility only)
--set admissionControl.enabled=false

# Disable resource watcher
--set clusterVisibility.resourceWatcher.enabled=false

# Disable resource snapshots
--set clusterVisibility.resourceSnapshots.enabled=false
```

### KAC Offline Mode Behavior

- **Before policy download**: KAC allows all admission requests
- **After policy download**: KAC enforces policy and queues events while offline
- **Upon reconnection**: Queued events are sent to CrowdStrike cloud

---

## Proxy Configuration Reference

### NO_PROXY Exclusions

Configure these to bypass proxy for internal traffic:

```bash
# Standard Kubernetes exclusions
export NO_PROXY="localhost,127.0.0.1,.svc,.svc.cluster.local,.cluster.local"

# Add private IP ranges (RFC 1918)
export NO_PROXY="${NO_PROXY},10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"

# Add your internal domains
export NO_PROXY="${NO_PROXY},.internal.company.com,.corp.company.com"

# Add specific IPs or hostnames
export NO_PROXY="${NO_PROXY},registry.company.com,10.100.50.25"
```

### Common NO_PROXY Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| `localhost` | Local loopback | `localhost` |
| `127.0.0.1` | IPv4 loopback | `127.0.0.1` |
| `::1` | IPv6 loopback | `::1` |
| `.svc` | Kubernetes services | `.svc` |
| `.cluster.local` | Cluster domain | `.cluster.local` |
| `10.0.0.0/8` | Private Class A | `10.0.0.0/8` |
| `172.16.0.0/12` | Private Class B | `172.16.0.0/12` |
| `192.168.0.0/16` | Private Class C | `192.168.0.0/16` |
| `.internal.domain` | Internal DNS suffix | `.internal.company.com` |
| `specific.host` | Specific hostname | `registry.company.com` |
| `10.1.2.3` | Specific IP | `10.1.2.3` |

### Falcon Sensor Proxy Parameters

```bash
--set falcon.aph=${PROXY_HOST}  # Proxy hostname
--set falcon.app=${PROXY_PORT}  # Proxy port
--set falcon.apd=false          # Enable proxy (default is true/disabled)
```

### Falcon KAC Proxy Environment Variables

```bash
--set env[0].name=HTTPS_PROXY \
--set env[0].value=${PROXY_URL} \
--set env[1].name=HTTP_PROXY \
--set env[1].value=${PROXY_URL} \
--set env[2].name=NO_PROXY \
--set env[2].value=${NO_PROXY} \
--set env[3].name=no_proxy \
--set env[3].value=${NO_PROXY}
```

### Complete Proxy Configuration Example

```bash
# Set proxy details
export PROXY_HOST="proxy.company.com"
export PROXY_PORT="8080"
export PROXY_USERNAME="proxyuser"  # Optional
export PROXY_PASSWORD="proxypass"  # Optional

# Build proxy URL
export PROXY_URL="http://${PROXY_HOST}:${PROXY_PORT}"
# Or with authentication:
# export PROXY_URL="http://${PROXY_USERNAME}:${PROXY_PASSWORD}@${PROXY_HOST}:${PROXY_PORT}"

# Configure NO_PROXY with all exclusions
export NO_PROXY="localhost,127.0.0.1,::1,.svc,.svc.cluster.local,.cluster.local,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.internal.company.com,registry.company.com"

# Install Falcon Sensor with proxy
helm install falcon-sensor ./charts/falcon-sensor \
  -n $FALCON_NAMESPACE \
  --set falcon.cid=$FALCON_CID \
  --set node.image.repository=${PRIVATE_REGISTRY}/falcon-sensor \
  --set node.image.tag=$SENSOR_TAG \
  --set node.image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN \
  --set falcon.aph=${PROXY_HOST} \
  --set falcon.app=${PROXY_PORT}

# Install Falcon KAC with proxy and NO_PROXY
helm install falcon-kac ./charts/falcon-kac \
  -n falcon-kac --create-namespace \
  --set falcon.cid=$FALCON_CID \
  --set image.repository=${PRIVATE_REGISTRY}/falcon-kac \
  --set image.tag=$KAC_TAG \
  --set image.registryConfigJSON=$FALCON_IMAGE_PULL_TOKEN \
  --set clusterName="${CLUSTER_NAME}" \
  --set env[0].name=HTTPS_PROXY \
  --set env[0].value=${PROXY_URL} \
  --set env[1].name=HTTP_PROXY \
  --set env[1].value=${PROXY_URL} \
  --set env[2].name=NO_PROXY \
  --set env[2].value=${NO_PROXY} \
  --set env[3].name=no_proxy \
  --set env[3].value=${NO_PROXY}
```

---

## Part 4: Validate

```bash
# Check Falcon Sensor pods are running
kubectl get pods -n falcon-system

# Get sensor pod name
export SENSOR_POD=$(kubectl get pod -n falcon-system -l app.kubernetes.io/name=falcon-sensor -o jsonpath='{.items[0].metadata.name}')

# Check Falcon Sensor Agent ID (AID)
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --aid

# Check Falcon Sensor CID
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --cid

# Check Falcon Sensor connection state
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --rfm-state

# Check Falcon Sensor version
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --version

# Verify Falcon Sensor proxy settings (if configured)
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --aph
kubectl exec -n falcon-system -it $SENSOR_POD -- /opt/CrowdStrike/falconctl -g --app

# Check Falcon KAC pods are running
kubectl get pods -n falcon-kac

# Verify Falcon KAC deployment
kubectl get deployments -n falcon-kac

# Check Falcon KAC Agent ID (AID)
kubectl exec deployment/falcon-kac -n falcon-kac -c falcon-ac -- falconctl -g --aid

# Check Falcon KAC CID
kubectl exec deployment/falcon-kac -n falcon-kac -c falcon-ac -- falconctl -g --cid

# Check Falcon KAC version
kubectl exec deployment/falcon-kac -n falcon-kac -c falcon-ac -- falconctl -g --version

# Check Falcon KAC proxy environment variables (if configured)
export KAC_POD=$(kubectl get pod -n falcon-kac -l app.kubernetes.io/name=falcon-kac -o jsonpath='{.items[0].metadata.name}')
kubectl exec -n falcon-kac -it $KAC_POD -c falcon-ac -- env | grep -i proxy
```

**Expected Output:**

**Falcon Sensor:**
- `--aid`: Should return a valid Agent ID (e.g., `aid="abc123def456..."`)
- `--cid`: Should match your CID with checksum
- `--rfm-state`: Should show connection status
- `--version`: Should show sensor version

**Falcon KAC:**
- `--aid`: Should return a valid Agent ID (not all zeros)
- `--cid`: Should match your CID with checksum
- `--version`: Should show KAC version

If both AIDs are present and valid, the sensor and KAC are successfully deployed and communicating with CrowdStrike cloud.

---

## API Scopes Reference

### Required API Scopes for Deployment

| Scope Name | Permission | Purpose |
|------------|-----------|---------|
| **Falcon Images Download** | Read | Download container images from CrowdStrike registry |
| **Sensor Download** | Read | Retrieve sensor packages and auto-discover CID |

### Optional API Scopes

| Scope Name | Permission | Purpose |
|------------|-----------|---------|
| **Sensor update policies** | Read | Manage sensor update policies |
| **Kubernetes Protection** | Read/Write | Manage KAC admission control policies |

---

## Troubleshooting

### API Client Issues

```bash
# Test API credentials
curl -X POST "https://api.crowdstrike.com/oauth2/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=${FALCON_CLIENT_ID}&client_secret=${FALCON_CLIENT_SECRET}"

# Expected response should include an access_token
```

### Image Pull Issues

```bash
# Verify pull script can authenticate
./falcon-container-sensor-pull.sh \
  --client-id ${FALCON_CLIENT_ID} \
  --client-secret ${FALCON_CLIENT_SECRET} \
  --type falcon-sensor \
  --get-pull-token

# Should return a valid token
```

### Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `401 Unauthorized` | Invalid API credentials | Verify CLIENT_ID and CLIENT_SECRET |
| `403 Forbidden` | Missing required scopes | Add Falcon Images Download and Sensor Download scopes |
| `CID not found` | Sensor Download scope not assigned | Add Sensor Download (Read) scope to API client |
| `Image not found` | Wrong image type or region | Verify image type and cloud region |
