# Agent Gateway – Deployment Models and Traffic Governance

## 1. Two Kinds of Traffic

Every row refers to one or both of these traffic types:

- **Governed Client Access (Inbound):** Something calls your agent, such as a user, an application, or another system. The gateway checks the caller's identity and policies before the request reaches the agent.
- **Governed Agent Outbound Access:** Your agent calls something else, such as an MCP tool server, an A2A agent, an API, or an LLM. The gateway checks whether that agent may reach that destination before the call leaves.

Some rows support only one direction. Check the direction first for any setup you're considering.

## 2. The Three Columns That Matter

- **Agent Host Environment:** Where your agent runs.
- **Supported Deployment Model:** Almost every row says "Agent Gateway on Google Cloud." The exception is cross-cloud, which runs outside Google Cloud. The control plane is the same in every row. What changes is the proxy.
- **Proxy Infrastructure:** This is the real difference between rows. It names the component that enforces policy, and who runs it.

## 3. Row-by-Row Deployment Models

### 3.1 Agent Runtime – Google-Managed

Google runs the gateway and its proxies. You don't provision or maintain anything.

- Supports both inbound and outbound traffic.
- Simplest deployment option.
- Minimal infrastructure management.

### 3.2 Agent Runtime – Application Load Balancer

You place a regional Application Load Balancer in your own VPC and use it as the gateway.

- Handles only inbound traffic.
- You own the network path for client access.
- Suitable when you want greater control over inbound network traffic.

### 3.3 Gemini Enterprise – Google-Managed

Same managed model as Agent Runtime, but it covers outbound traffic only.

Gemini Enterprise apps use the gateway to control which MCP servers, A2A agents, and connectors they can reach.

- Supports outbound traffic only.
- Inbound governance is not offered here.
- Google manages the gateway and proxies.

### 3.4 GKE

The proxy depends on the traffic type:

- **Inbound traffic:** Clients enter through the GKE Gateway API, which is a regional Application Load Balancer.
- **Outbound traffic:** Traffic to other clusters or external destinations goes through Secure Web Proxy.
- **Internal traffic:** Pod-to-pod traffic inside the cluster goes through Ambient networking.

**Infrastructure ownership:** You run and manage all of this in your own Google Cloud project.

### 3.5 Cloud Run

You manage the infrastructure:

- **Inbound traffic:** Goes through an Application Load Balancer.
- **Outbound traffic:** Goes through Secure Web Proxy.

### 3.6 Cross-Cloud (Non-Google Cloud Clusters)

You deploy lightweight Envoy proxies into your own cluster, such as:

- Amazon EKS
- Azure AKS
- OpenShift
- On-premises environments

Google hosts the central management plane for:

- Identities
- Registry
- Policies

**Key characteristic:** Agent traffic stays inside your environment.

## 4. How to Read the Deployment Spectrum

The deployment options range from the least operational control to the most:

### Level 1: Google-Managed

**Options:** Agent Runtime and Gemini Enterprise.

- Lowest operational effort.
- No proxy infrastructure to run.
- Google manages the gateway and proxies.

### Level 2: Your VPC with Managed Load Balancers and Secure Web Proxy

**Options:** GKE and Cloud Run.

- You own the network and certificates.
- You get inspection and perimeter control.
- You manage the supporting infrastructure.

### Level 3: Your Own Envoy Proxies Anywhere

**Option:** Cross-cloud.

- Maximum flexibility across environments.
- Supports different cloud and on-premises deployments.
- Provides greater control over proxy infrastructure.
- Requires the most operational effort.

## 5. A Quick Way to Choose

Answer these three questions to identify the appropriate deployment model.

### Question 1: Where Does the Agent Run?

The agent hosting environment determines which deployment options are available.

### Question 2: What Type of Traffic Needs Governance?

Determine whether the agent requires:

- Inbound governance
- Outbound governance
- Both inbound and outbound governance

Important considerations:

| Deployment Model | Inbound | Outbound |
|---|---|---|
| Agent Runtime – Google-Managed | Yes | Yes |
| Agent Runtime – Application Load Balancer | Yes | No |
| Gemini Enterprise – Google-Managed | No | Yes |
| GKE | Yes | Yes |
| Cloud Run | Yes | Yes |
| Cross-Cloud | Depends on proxy configuration | Depends on proxy configuration |

### Question 3: Do You Need to Own the Network Path or Certificates?

- **Yes:** Choose self-managed proxy options.
- **No:** Choose the Google-managed option wherever available.

## 6. Key Takeaways

1. **Traffic direction matters:** Inbound and outbound governance are separate capabilities.
2. **The control plane remains the same:** The main difference between deployment models is the proxy infrastructure.
3. **Google-managed is the simplest:** Agent Runtime and Gemini Enterprise minimize operational overhead.
4. **GKE and Cloud Run offer more infrastructure control:** They use managed networking components that you operate within your own project.
5. **Cross-cloud provides maximum flexibility:** Envoy proxies allow governance across multiple cloud providers and on-premises environments, but require more operational management.

**Decision principle:** Choose the deployment model based on where the agent runs, the required traffic governance direction, and how much control you need over the underlying network and proxy infrastructure.
