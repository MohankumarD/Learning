Two kinds of traffic

Every row refers to one or both of these:

Governed client access (inbound): Something calls your agent, such as a user, an application, or another system. The gateway checks the caller's identity and policies before the request reaches the agent.
Governed agent outbound access: Your agent calls something else, such as an MCP tool server, an A2A agent, an API, or an LLM. The gateway checks whether that agent may reach that destination before the call leaves.

Some rows support only one direction. Check the direction first for any setup you're considering.

The three columns that matter
Agent host environment: Where your agent runs.
Supported deployment model: Almost every row says "Agent Gateway on Google Cloud." The exception is cross-cloud, which runs outside Google Cloud. The control plane is the same in every row. What changes is the proxy.
Proxy infrastructure: This is the real difference between rows. It names the component that enforces policy, and who runs it.
Row by row

Agent Runtime, Google-managed. Google runs the gateway and its proxies. You don't provision or maintain anything. It supports both inbound and outbound traffic. This is the simplest option.

Agent Runtime, Application Load Balancer. You place a regional Application Load Balancer in your own VPC and use it as the gateway. It handles only inbound traffic. Choose it if you want to own the network path for client access.

Gemini Enterprise, Google-managed. Same managed model as Agent Runtime, but it covers outbound traffic only. Gemini Enterprise apps use the gateway to control which MCP servers, A2A agents, and connectors they can reach. Inbound governance is not offered here.

GKE. The proxy depends on the traffic type:

Inbound clients enter through the GKE Gateway API, which is a regional Application Load Balancer.
Outbound traffic to other clusters or external destinations goes through Secure Web Proxy.
Pod-to-pod traffic inside the cluster goes through Ambient networking.

You run all of this in your own project.

Cloud Run. You manage the infrastructure:

Inbound traffic goes through an Application Load Balancer.
Outbound traffic goes through Secure Web Proxy.

Cross-cloud (non-Google Cloud clusters). You deploy lightweight Envoy proxies into your own cluster, such as EKS, AKS, OpenShift, or on-premises. Google hosts the central management plane for identities, registry, and policies. Agent traffic stays inside your environment.

How to read the spectrum

The rows run from the least control to the most:

Google-managed (Agent Runtime, Gemini Enterprise): Lowest effort, no proxy to run.
Your VPC with managed load balancers and Secure Web Proxy (GKE, Cloud Run): You own the network and certificates, and you get inspection and perimeter control.
Your own Envoy proxies anywhere (cross-cloud): Maximum flexibility across environments, with the most operational work.
A quick way to choose

Answer three questions:

Where does the agent run? That selects the row.
Does it need inbound governance, outbound governance, or both? Gemini Enterprise is outbound only, and the Agent Runtime load balancer option is inbound only. GKE and Cloud Run support both.
Do you need to own the network path or certificates? If yes, choose the self-managed proxy options. If no, choose the Google-managed option where it's available.
