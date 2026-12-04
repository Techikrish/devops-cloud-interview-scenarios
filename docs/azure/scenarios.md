# 🔷 Azure — Scenario-Based Interview Questions

> **50 real-world Azure scenarios with plain-language answers** — covering governance, identity, networking, compute, data, resilience, and cost. Each answer focuses on what to check first, how to confirm the cause, and how to prevent it from happening again.

## 1. Foundations, Governance & Cost

**Q1. [L1] A VM was created in the portal, but you cannot find it in the resource group your team uses. What do you check?**

> *What the interviewer is testing:* Azure scope awareness, resource groups, and basic troubleshooting.

**Answer:**
I would first confirm the portal context: the correct tenant, subscription, resource group, and region filter. Azure resources can live in a different region from the resource group, so a region filter can hide a resource that actually exists. I would also search **All resources** and check the deployment history for the resource group.

If the VM is still missing, I would check the Activity Log for a create or delete event, and ask whether it was deployed through a pipeline, CLI, or another subscription. A common cause is a stale `az` CLI context or an IaC pipeline using a different subscription than the engineer expected. If the resource was deleted, check soft-delete or backup options, because a deleted resource group is not a simple undo.

To prevent this, I would standardize naming, use one clear subscription/resource group per workload, set the CLI defaults, and deploy through version-controlled IaC rather than ad-hoc portal changes.

---

**Q2. [L1] A developer gets an error when creating resources in a subscription. How do you tell whether it is RBAC, Azure Policy, or quota?**

> *What the interviewer is testing:* Reading Azure errors and separating authorization from policy and capacity.

**Answer:**
I would start with the exact error code and the deployment operation details. An authorization problem usually returns **403** and names the missing permission or role. Azure Policy usually mentions the policy assignment or definition and may use a **RequestDisallowedByPolicy** code. Quota problems usually return **409** or **OperationNotAllowed** and mention a limit, SKU, or region.

I would then check the effective RBAC assignments at the subscription and resource-group scope, look for deny assignments, review the effective policy at that scope, and check subscription usage for the relevant resource family. Also confirm that the resource provider is registered and that the requested SKU is available in the region.

The fix depends on the cause: grant the smallest suitable role, request a policy exemption with an expiry if there is a real exception, or request a quota increase before the deployment window. I would not solve every error by giving the developer Owner access.

---

**Q3. [L2] Your team needs dev, test, and production environments but wants to share networking and security services. How do you structure the Azure footprint?**

> *What the interviewer is testing:* Landing-zone thinking, subscription boundaries, and hub-spoke networking.

**Answer:**
I would separate environments by subscription or at least by strong resource-group and network boundaries, then connect them to a shared hub. A typical layout is a platform subscription for the hub network, Azure Firewall, private DNS, logging, and shared identity services, with separate application landing-zone subscriptions for dev, test, and production.

The hub provides centralized connectivity, inspection, and DNS. Spokes hold the application VNets and peer to the hub. Production gets stricter policy, RBAC, and change control than non-production, while dev can have a sandbox subscription with guardrails and a budget. Resource groups should follow application and lifecycle boundaries so deleting a dev environment cannot touch production.

I would implement the structure with Bicep or Terraform, management groups, Azure Policy, and budgets. The common mistake is putting every environment in one subscription and one VNet because it is easy at the start; it becomes very hard to contain blast radius later.

---

**Q4. [L2] An Azure Policy suddenly blocks a deployment that worked last week. How do you find the policy and resolve it?**

> *What the interviewer is testing:* Policy evaluation, scope, exemptions, and safe remediation.

**Answer:**
I would read the deployment error first. Azure usually names the policy assignment, definition, and resource that failed. Then I would inspect the effective policy at the management group, subscription, and resource-group scopes, because a new assignment at a higher scope can affect many subscriptions at once.

I would check whether the policy uses **Deny**, **Audit**, or **Modify**, and whether the resource violates a specific rule such as an allowed location, required tag, private endpoint, or permitted SKU. The Activity Log and policy compliance view show when the assignment changed and who changed it.

The right fix is usually to make the resource compliant or request a time-bound exemption with a business justification. Disabling the policy globally is a last resort. I would also add the policy check to the IaC pipeline so failures appear before deployment, not during a release window.

---

**Q5. [L2] You need consistent tags for cost allocation across 200 resource groups. How do you enforce them without breaking existing workloads?**

> *What the interviewer is testing:* Tag governance, policy effects, and remediation of existing resources.

**Answer:**
I would define a small mandatory tag schema first: for example `owner`, `application`, `environment`, and `costCenter`. Tags should have clear allowed values, and the resource group should carry the same tags so inheritance is possible. Then I would use Azure Policy with **Modify** or **Append** effects to inherit and fill in tags, and **Deny** only for new resources that still miss required tags.

Existing resources will not be fixed by an audit policy alone. I would run a remediation task to add missing tags, test it on a non-production scope, and exclude resource types that do not support tags. I would start in audit mode, measure compliance, fix the noise, and only then move to deny for new resources.

Cost Management can group by tags, but tags do not change the bill by themselves. I would also add budgets and periodic reports so untagged or mis-tagged spend is visible. The common mistake is enforcing ten tags at once and blocking every deployment before the organization has agreed on the taxonomy.

---

**Q6. [L3] Design an Azure landing zone for 30 product teams that need autonomy but central governance. What belongs in the platform, and what belongs to each team?**

> *What the interviewer is testing:* Management-group design, platform engineering, and delegated responsibility.

**Answer:**
I would separate the platform from the application landing zones. The platform team owns the management-group hierarchy, identity integration, connectivity hub, central DNS, Azure Firewall, Log Analytics, security baseline, policy definitions, and shared services such as Key Vault or container registry where appropriate. Each product team gets one or more landing-zone subscriptions with delegated Contributor or scoped Owner rights, budgets, and a defined network spoke.

Management groups would distinguish platform, production landing zones, non-production landing zones, sandbox, and decommissioned workloads. Policy and RBAC apply at the management-group level so teams cannot accidentally remove the guardrails. Prod and non-prod should have different policy and approval paths, and each workload should have an owner, cost center, and support model.

The team owns its application resources, pipelines, and day-two operations inside the guardrails. The platform team provides golden modules, templates, and a paved road rather than approving every ticket. The common mistake is giving every team subscription Owner at the tenant root; that creates autonomy without a blast-radius boundary.

---

**Q7. [L3] A regional launch needs hundreds of extra vCPUs, but the subscription is near its quota. How do you plan capacity and avoid a failed launch?**

> *What the interviewer is testing:* Azure quota mechanics, capacity planning, and regional risk.

**Answer:**
I would inventory the required VM families, quantities, regions, and Availability Zone spread, then compare that with the subscription's current usage and quota for each family and region. Azure quotas are typically per subscription and region, with separate limits for total regional vCPUs and specific VM families, so a healthy total does not guarantee the family you need is available.

I would request quota increases early, because support approval can take time, and keep proof of the approved limits. I would also validate actual capacity by test-deploying the target SKUs, spread workloads across zones and possibly regions, and reserve capacity where the business case justifies it. Non-production can use smaller or spot capacity, but production should not depend on eviction-prone capacity.

During launch I would monitor quota usage, deployment failures, and regional health, and keep a fallback region or SKU plan. The common mistake is assuming an approved quota means the physical capacity is guaranteed; quota is a limit, not a reservation.

---

**Q8. [L2] A contractor deleted a resource group. How do you recover what you can, and what should have prevented it?**

> *What the interviewer is testing:* Azure recovery limits, activity logs, and deletion protection.

**Answer:**
I would first check the Activity Log to identify who deleted the resource group, when, and from where. Then I would inventory what can be recovered: some services such as Storage and Key Vault have soft delete, Azure SQL has point-in-time restore, and VMs may still have disks or backups. A deleted resource group itself is not a reliable self-service undo, so I would open a support case only after checking backups and service-specific recovery.

For prevention, I would put **CanNotDelete** locks on production resource groups and critical resources, scope Contributor access carefully, and use PIM for elevated roles. Deletion should require a change record and, for high-impact scopes, a second approval. I would also export Activity Logs to Log Analytics and alert on resource-group deletion events.

The common mistake is relying on a backup for everything without testing restores. Locks stop accidents; backups and tested restore procedures handle the cases locks cannot.

---

## 2. Identity, Security & Secrets

**Q9. [L1] A developer can manage users in Entra ID but cannot create a VM. Why are both true?**

> *What the interviewer is testing:* The difference between Entra ID roles and Azure RBAC.

**Answer:**
Entra ID roles and Azure RBAC control different things. Entra ID roles manage the directory: users, groups, app registrations, administrative units, and tenant settings. Azure RBAC manages Azure resources: management groups, subscriptions, resource groups, and resources such as VMs and storage accounts.

A user can be a User Administrator in Entra ID and still have no Azure subscription role, so they can create a user but cannot create a VM. The reverse is also possible: an Azure Contributor can deploy resources but cannot manage tenant identities. Both types of access usually use Entra groups, but the assignment scope and role definitions are different.

I would check the effective Azure role assignments at the subscription and resource-group scope, then confirm the user is in the right group. The common mistake is granting a directory role when the request is really about Azure resource access.

---

**Q10. [L1] A VM needs to read a secret from Key Vault without storing credentials. What is the cleanest Azure approach?**

> *What the interviewer is testing:* Managed identities, Key Vault authorization, and secretless design.

**Answer:**
I would give the VM a managed identity and grant that identity access to the specific Key Vault secret. A system-assigned identity is tied to the VM lifecycle; a user-assigned identity can be shared across resources and survives rebuilds. The application then requests a token from the instance metadata endpoint and uses the Key Vault SDK, with no password or client secret in code or on disk.

For the vault, I would use Azure RBAC and assign **Key Vault Secrets User** at the narrowest scope, or use the vault access-policy model with only the required secret permissions. I would also confirm the vault firewall or private endpoint allows the VM's network path, and check the diagnostic logs if access fails.

The common mistake is giving the identity Contributor over the whole subscription. A managed identity still needs least privilege, and the secret should be rotated independently of the VM.

---

**Q11. [L2] A service principal secret expired and production authentication broke. How do you recover and stop it happening again?**

> *What the interviewer is testing:* Incident recovery, credential lifecycle, and passwordless migration.

**Answer:**
I would confirm the failure is the expired credential by checking the app registration, the authentication error, and the secret's expiry date. Then I would create a new secret or certificate, store it in Key Vault, update the application configuration through the deployment pipeline, and restart or redeploy the affected service. I would not put the new secret in chat or commit it to source control.

After service is restored, I would migrate the workload to a managed identity or workload identity federation where possible. If a secret must remain, I would automate rotation, store it in Key Vault, and alert at 60, 30, and 7 days before expiry. I would also check for other app registrations with expiring credentials and add ownership metadata.

The common mistake is creating a secret with a long expiry and no owner. Expiry is predictable; it should be monitored like a certificate, not discovered during an outage.

---

**Q12. [L2] A vendor needs temporary access to one resource group. How do you grant it safely?**

> *What the interviewer is testing:* B2B access, PIM, scoped RBAC, and access reviews.

**Answer:**
I would invite the vendor as a guest in Entra ID, require MFA and Conditional Access, and give them a time-bound, eligible assignment through PIM at the resource-group scope. The role should be the minimum needed, usually Reader for investigation or a narrowly scoped custom role, never Owner at the subscription or tenant level.

If the vendor needs to deploy, I would use a separate service principal or workload identity with federated credentials and a deployment pipeline, rather than a human account with standing access. For cross-tenant managed-service scenarios, Azure Lighthouse can provide delegated management with scoped authorization and an audit trail.

I would set an access review and an expiry date, monitor Activity Log and sign-in logs, and remove the guest when the engagement ends. The common mistake is giving a vendor a permanent Contributor assignment because the procurement process is slow.

---

**Q13. [L2] Key Vault returns 403 for an application that worked yesterday. How do you debug it?**

> *What the interviewer is testing:* Key Vault authorization models, identity, and network access.

**Answer:**
I would separate management-plane access from data-plane access and confirm which identity the application is actually using. Then I would check whether the vault uses Azure RBAC or access policies, and whether that identity has the required secret permissions at the right scope. A role assignment on the resource group does not automatically grant data-plane access if the vault uses access policies, and vice versa.

Next I would check the vault firewall, private endpoint, DNS resolution, and whether the application's subnet or IP is allowed. A 403 can be an authorization failure or a network restriction presented as forbidden, so the response headers and Key Vault diagnostic logs matter. I would also check for a recent identity change, secret rotation, or deployment that replaced a managed identity.

The fix is to restore the narrowest permission or network path, not to open the vault publicly. I would add a synthetic check for secret retrieval and alert on 403 rates so the next change is caught before users are affected.

---

**Q14. [L3] You suspect a storage account key was leaked. What is your incident response?**

> *What the interviewer is testing:* Credential rotation, blast-radius reduction, and storage security.

**Answer:**
I would treat it as a security incident: preserve evidence, notify the security team, and identify what the key can access. Then I would rotate both storage account keys, update every application that uses them, and revoke or expire SAS tokens that may have been issued. If shared key access is not required, I would disable it and move workloads to Entra ID authentication with managed identities.

I would review storage logs, diagnostic settings, and Defender for Storage alerts for unusual access, data exfiltration, or new public containers. I would restrict network access with private endpoints or firewall rules, check for persisted access such as SAS or delegated keys, and consider customer-managed keys if the data classification requires it.

The common mistake is rotating only one key and leaving the other valid. A leaked account key is effectively a master credential, so the response must cover both keys, SAS tokens, network exposure, and detection.

---

**Q15. [L3] How do you design Key Vault for a multi-region application with strict availability requirements?**

> *What the interviewer is testing:* Regional service limits, secret replication, and failover design.

**Answer:**
I would not treat a single regional vault as a global active-active service. Key Vault is regional, even though its data is replicated for durability within the region pair. For a multi-region application, I would use one vault per deployment stamp or region, with the same secret names and a controlled replication process, and point each application instance at its regional vault through configuration.

Each region needs its own private endpoint, private DNS records, managed identity, and RBAC assignments. Secrets can be replicated with a pipeline, Key Vault backup and restore, or a configuration service, but the process needs drift detection, rotation coordination, and a break-glass procedure. I would test restoring a secret into the secondary region before an outage, not during one.

The tradeoff is operational complexity versus availability. A single global vault is simpler but becomes a cross-region dependency and a blast-radius risk. The common mistake is assuming paired-region replication means the secondary vault is writable and ready for immediate failover.

---

**Q16. [L2] A team stores database connection strings in App Service settings. How do you move them to managed identity and Key Vault?**

> *What the interviewer is testing:* Secretless migration, App Service identity, and deployment safety.

**Answer:**
I would first inventory every setting and identify which ones are true secrets. For Azure SQL, I would enable Entra ID authentication and give the App Service managed identity the required database user and role, removing the password from the connection string. For services that still require a secret, I would store it in Key Vault and use a Key Vault reference in the App Service configuration.

The App Service needs a system-assigned or user-assigned identity, access to the vault through RBAC or access policies, and network access if the vault is private. I would deploy the identity and permissions first, test in a staging slot, then swap or restart production. I would also remove old secrets from deployment logs, pipeline variables, and source history where possible.

The common mistake is moving the secret to Key Vault but still putting it in app settings as plaintext. The goal is not a different storage location; it is removing standing credentials and making access auditable.

---

## 3. Networking

**Q17. [L1] Two VMs in the same VNet cannot ping each other. What do you check?**

> *What the interviewer is testing:* NSGs, guest firewalls, and basic Azure network troubleshooting.

**Answer:**
I would first confirm the two VMs are in the subnets I think they are, and check the effective NSG rules on both the subnet and the NIC. Azure's default rules allow traffic within a VNet, but a custom deny rule or an NSG attached at the wrong scope can override that. I would also check effective routes for any appliance or forced-tunneling path.

Next I would check the guest operating system firewall. Windows blocks ICMP by default, and Linux distributions often do the same. A failed `ping` does not prove the network path is broken. I would test a real application port with `Test-NetConnection`, `nc`, or `curl`, and use Network Watcher connection troubleshoot or NSG flow logs to see whether packets are allowed.

The fix might be as simple as allowing ICMP for diagnostics or opening the correct TCP port. I would avoid opening all ports between subnets just to make ping work. The common mistake is changing NSGs repeatedly without checking whether the guest firewall is the actual blocker.

---

**Q18. [L1] A VM has a public IP, but SSH connections time out. How do you troubleshoot it?**

> *What the interviewer is testing:* Azure public IP, NSG, routing, and OS-level access.

**Answer:**
I would confirm the public IP is actually associated with the VM's NIC, not an unused IP or a load balancer frontend. Then I would check the effective NSG rules for TCP 22 from my source IP, including rules on both the subnet and NIC, and look for a deny rule or a higher-priority rule that overrides the allow.

If the network path looks correct, I would check the VM status and boot diagnostics, the guest firewall, and whether `sshd` is running and listening. A route table sending traffic to an appliance or a broken return path can also cause timeouts. For a VM that will not boot, the serial console or a repair VM with the OS disk attached may be needed.

For the long term, I would avoid exposing SSH to the internet and use Azure Bastion, Just-in-Time access, or a private access path. The common mistake is adding a broad `0.0.0.0/0` rule on port 22 and calling it fixed.

---

**Q19. [L2] You need private connectivity between on-premises and Azure. When do you choose VPN versus ExpressRoute?**

> *What the interviewer is testing:* Hybrid connectivity tradeoffs, latency, cost, and redundancy.

**Answer:**
A site-to-site VPN runs over the public internet with IPsec, is relatively quick to deploy, and is usually cheaper. It is a good fit for smaller workloads, temporary connectivity, or a backup path. Its weakness is that latency and throughput depend on the internet path, so it may not meet strict production requirements.

ExpressRoute uses a dedicated private circuit through a connectivity provider. It offers more predictable latency, higher bandwidth, and a stronger SLA, but it costs more and takes longer to provision. ExpressRoute is not encrypted by default, so regulated traffic may still need IPsec over the private circuit or another encryption layer.

I would choose based on bandwidth, latency, compliance, budget, and recovery time. A common production design is ExpressRoute as the primary path with a VPN as backup, with BGP failover tested. The common mistake is comparing only the monthly circuit price and ignoring lead time, redundancy, and operational ownership.

---

**Q20. [L2] An App Service needs to reach an Azure SQL database privately. How do you design that?**

> *What the interviewer is testing:* VNet integration, private endpoints, and private DNS.

**Answer:**
I would use regional VNet integration for the App Service outbound path and a private endpoint for Azure SQL. The App Service integration subnet must be delegated to `Microsoft.Web/serverFarms`, and the app must be able to resolve the SQL server's private endpoint name through the correct private DNS zone.

The private DNS zone for SQL, usually `privatelink.database.windows.net`, must be linked to the VNet that the app uses, and the private endpoint must be in a subnet that allows the required traffic. I would also disable public network access on SQL once the private path is proven, and use a managed identity for database authentication rather than a SQL password.

I would test DNS resolution from the App Service's Kudu console or a debug endpoint and confirm it returns the private IP, then test the actual connection. The common mistake is creating the private endpoint but forgetting the DNS link, so the app still resolves the public endpoint and times out or gets blocked.

---

**Q21. [L2] A private endpoint works from one VNet but not from another. What is the likely cause?**

> *What the interviewer is testing:* Private DNS zones, VNet links, and hub-spoke resolution.

**Answer:**
The private endpoint itself is reachable over the network, but the second VNet is probably resolving the service name to its public IP. I would run `nslookup` or `Resolve-DnsName` from a VM in each VNet and compare the results. If the working VNet returns a private address and the broken one returns a public address, the issue is DNS.

I would check whether the private DNS zone is linked to the second VNet, or whether the hub DNS resolver has a conditional forwarder for that zone. In a hub-spoke design, the spoke may use the hub DNS server, but the private zone still needs a link or forwarding path that reaches it. Overlapping private zones or a stale DNS cache can also cause the wrong answer.

After fixing DNS, I would test the TCP port and check NSGs on the private endpoint subnet and any firewall in the path. The common mistake is assuming VNet peering automatically shares private DNS zones; it does not.

---

**Q22. [L2] You need to inspect and filter outbound internet traffic from 50 VNets. How do you do it without putting a firewall in every VNet?**

> *What the interviewer is testing:* Hub-and-spoke egress, Azure Firewall, and route design.

**Answer:**
I would centralize egress through a hub VNet with Azure Firewall, then use user-defined routes in each spoke to send `0.0.0.0/0` to the firewall's private IP. The firewall policy would allow only the required FQDNs, ports, and destinations, with logging to a central workspace.

For name-based rules, the spokes need to use the firewall as their DNS proxy, or the firewall needs a DNS configuration that can resolve the names. I would plan the address space so the hub and spokes do not overlap, and make sure the return path is symmetric. Azure Virtual WAN with a secured virtual hub is another option when there are many branches and VNets.

I would roll it out one spoke at a time, monitor firewall deny logs, and keep a break-glass path for operations. The common mistake is adding a UDR without checking the gateway or return path, which creates asymmetric routing and mysterious drops.

---

**Q23. [L3] Design DNS for an environment with on-premises, a hub VNet, multiple spokes, and private endpoints.**

> *What the interviewer is testing:* Hybrid DNS architecture, private DNS zones, and forwarding.

**Answer:**
I would make the hub the DNS integration point. Azure DNS Private Resolver can provide an inbound endpoint that on-premises DNS forwards to, and an outbound endpoint with forwarding rules for on-premises zones. The private DNS zones for Azure services are linked to the hub and, where needed, to the spokes that must resolve them directly.

On-premises DNS would use conditional forwarders for the Azure private zones and the Azure custom domain, pointing at the resolver's inbound IP. Spokes would use the hub resolver or a DNS server that forwards to it, not a random public resolver. I would document zone ownership and avoid overlapping namespaces.

I would test forward and reverse resolution, private endpoint names, failover of the resolver, and the path from a spoke to on-premises. The common mistake is linking a private zone only to one VNet and assuming every peered VNet will inherit it; DNS resolution and network routing are separate concerns.

---

**Q24. [L3] After adding a firewall to a hub-spoke network, traffic works in one direction but times out in the other. What is happening?**

> *What the interviewer is testing:* Asymmetric routing, UDRs, and stateful firewall behavior.

**Answer:**
This sounds like asymmetric routing. The request may go from the spoke through the firewall, but the response returns directly from the gateway or another path, so the stateful firewall never sees the complete flow and drops it. I would check effective routes on the workload NIC, the gateway subnet, and any NVA subnet, then trace the forward and return paths separately.

Common causes are a UDR applied only to the application subnet, an on-premises route that points directly at the spoke instead of the firewall, or multiple network paths with different next hops. I would use Network Watcher next-hop and connection troubleshoot, plus firewall and NSG flow logs, to confirm where the return packet goes.

The fix is to make both directions use the same inspected path, often by adding the correct UDR to the gateway subnet and ensuring the firewall has a route back to the spoke. The common mistake is assuming a firewall automatically becomes the return path for every subnet.

---

**Q25. [L2] When would you use Azure Load Balancer, Application Gateway, or Front Door for a web application?**

> *What the interviewer is testing:* Layer 4 versus Layer 7 and regional versus global traffic management.

**Answer:**
Azure Load Balancer is a regional Layer 4 service for TCP and UDP. It is a good fit for high-throughput internal or public load balancing where I do not need HTTP-aware routing, TLS termination, or a WAF. Application Gateway is a regional Layer 7 service with URL-based routing, TLS termination, session affinity, and WAF capabilities, which makes it a good fit for a regional web workload.

Front Door is a global Layer 7 service with anycast, CDN, WAF, and multi-region failover. For a multi-region web app, I would typically put Front Door in front, then use Application Gateway or Load Balancer in each region behind it. Front Door handles global routing and edge protection; the regional service handles the local backend pool.

The choice depends on protocol, region scope, WAF requirements, and latency goals. The common mistake is using a Layer 4 load balancer for path-based HTTP routing or expecting a regional service to provide global failover.

---

**Q26. [L3] A public-facing application is hit by a DDoS attack. How do you respond, and how should it have been protected?**

> *What the interviewer is testing:* DDoS response, edge protection, and resilience.

**Answer:**
I would activate the incident process and check Azure metrics, WAF logs, and the application's health. I would enable or verify DDoS Network Protection for the VNet or DDoS IP Protection for the public IP, put Front Door and WAF in front if they are not already there, and use rate limiting, geo-filtering, and caching to reduce load. Autoscaling and a tested runbook help absorb legitimate traffic while the attack is filtered.

I would not rely on NSGs alone; they are not a DDoS mitigation service. I would hide origin IPs behind Front Door or a private endpoint, restrict management ports, and keep the application stateless enough to scale. For a severe attack, I would open a Microsoft support case and follow the DDoS response guidance.

Afterward, I would review WAF rules, false positives, capacity, and cost, and update the runbook. The common mistake is waiting until the application is saturated before enabling protection; DDoS readiness is an architecture and testing problem, not just a switch.

---

## 4. Compute & Containers

**Q27. [L1] A VM is unreachable after a reboot. What do you check first?**

> *What the interviewer is testing:* Boot diagnostics, VM health, and recovery options.

**Answer:**
I would check the VM's power state and status in the portal, then look at boot diagnostics and the serial console. A screenshot can show a boot loader, a kernel panic, a disk error, or a login prompt, which immediately narrows the problem. I would also check the Activity Log for a recent resize, extension, or policy change.

If the VM is running but the network is down, I would check the effective NSG rules, public IP association, routes, and the guest firewall. If it is failing to boot, I would snapshot the OS disk and attach it to a repair VM, or use the serial console to fix the boot configuration. I would avoid rebuilding blindly before capturing the disk state.

Prevention includes boot diagnostics, VM health alerts, backup, and testing patches before production. The common mistake is assuming "unreachable" means the network is broken when the VM is actually stuck at boot.

---

**Q28. [L1] You need to run a small script every night with minimal operations. Which Azure service do you choose?**

> *What the interviewer is testing:* Serverless compute choices and operational tradeoffs.

**Answer:**
For a small, short-running script, I would start with an Azure Function using a timer trigger. It is serverless, has built-in scheduling, and can use a managed identity to access other Azure resources. I would keep the function idempotent and send failures to a queue, alert, or dead-letter path.

If the job needs connectors, approvals, or a visual workflow, Logic Apps may be a better fit. If it is an existing PowerShell or Python runbook that manages VMs, an Azure Automation account may be simpler. For a containerized job that needs more control, Container Apps Jobs is another option.

The choice depends on runtime, timeout, networking, dependencies, and who will own it. The common mistake is putting a cron job on a VM because it is familiar, then forgetting patching, monitoring, and credential rotation.

---

**Q29. [L2] App Service starts returning 502 errors after a deployment. How do you debug it?**

> *What the interviewer is testing:* App Service diagnostics, startup failures, and rollback.

**Answer:**
A 502 means the front end could not get a valid response from the app. I would check the App Service health, Log Stream, Application Insights, and Kudu logs for a crash, startup timeout, port mismatch, or dependency failure. I would also confirm the app is listening on the port and host that App Service expects.

I would compare the deployment with the previous version, check app settings and connection strings, and look for a bad migration or a missing environment variable. If the issue started immediately after a slot swap, I would swap back or redeploy the last known-good build while I investigate.

I would also check platform health and scaling, because a sudden load spike or an unhealthy instance can produce 502s. The common mistake is restarting repeatedly without reading the logs; that destroys evidence and rarely fixes a startup bug.

---

**Q30. [L2] AKS pods cannot pull an image from Azure Container Registry. How do you troubleshoot it?**

> *What the interviewer is testing:* AKS identity, ACR permissions, and private registry networking.

**Answer:**
I would start with `kubectl describe pod` and the node events to see whether the error is `ImagePullBackOff`, an authentication failure, or a DNS/timeout problem. Then I would confirm the image name and tag exist in the registry and that the pod is using the correct ACR login server.

For authentication, I would check whether the AKS kubelet identity has the **AcrPull** role on the registry, or whether the pod has a valid image pull secret. `az aks check-acr` is a quick way to validate the path. If the registry is private, I would check the private endpoint, DNS resolution, firewall rules, and network policy from the node.

The fix might be a role assignment, a corrected image tag, or a network path. The common mistake is using registry admin credentials in a secret when the cluster identity should be granted least-privilege pull access.

---

**Q31. [L2] Requests through an AKS ingress return 503. What do you check?**

> *What the interviewer is testing:* Kubernetes service routing, readiness, and ingress diagnostics.

**Answer:**
I would check the ingress controller logs first, then confirm the ingress points to the right service and port. A 503 often means the controller has no healthy backend, so I would inspect the service endpoints, pod readiness, and the deployment's labels and selectors.

I would test from inside the cluster with `curl` against the service and pod IP, and check readiness and liveness probes. A probe that is too aggressive or points to the wrong path can remove healthy pods from rotation. Network policies, NSGs, and the ingress class can also block traffic.

If a recent deployment caused it, I would roll back while investigating. The common mistake is restarting the ingress controller when the actual problem is a service selector mismatch or pods that never become ready.

---

**Q32. [L2] How do you deploy an App Service update with zero downtime?**

> *What the interviewer is testing:* Deployment slots, warm-up, and safe rollback.

**Answer:**
I would use a staging deployment slot, deploy the new build there, and warm it up before swapping. App Service can swap with a preview, which lets me validate the staging version against production settings before switching traffic. I would keep slot-specific settings such as connection strings and app settings marked appropriately so they do not move unexpectedly.

The application should be backward compatible with the database during the transition, and health checks should confirm the new slot is actually ready. If the swap causes a problem, swapping back is usually fast. For a gradual rollout, I can route a small percentage of traffic to the staging slot before the full swap.

The common mistake is swapping immediately after deployment without warming up or checking dependencies. A slot swap is a production change and should be tested and observable.

---

**Q33. [L3] Design AKS for multiple teams with different isolation and cost requirements.**

> *What the interviewer is testing:* Multi-tenancy, Kubernetes controls, and cluster boundaries.

**Answer:**
I would start with the isolation requirement. Namespaces, RBAC, network policies, resource quotas, and LimitRanges can separate teams on a shared cluster, but they are not a hard security boundary. For regulated or hostile tenants, separate clusters or subscriptions are safer.

For a shared cluster, I would use dedicated node pools for workloads with different SKU, GPU, or compliance needs, with taints and tolerations. Azure Policy can enforce labels, allowed registries, and no public load balancers. Workload identity gives each app its own Azure permissions, and cost allocation labels feed showback.

I would also standardize ingress, logging, backup, and upgrade windows. The common mistake is giving every team cluster-admin and a namespace, then calling it multi-tenant; that provides organization, not isolation.

---

**Q34. [L3] A VM Scale Set is not scaling during a traffic spike. What do you check?**

> *What the interviewer is testing:* Autoscale rules, metrics, quota, and application readiness.

**Answer:**
I would check the autoscale profile first: minimum and maximum instances, the metric and threshold, the aggregation window, and the cool-down period. Then I would compare the metric graph with the traffic spike to see whether the rule should have fired. The Activity Log will show scale attempts and any failures.

Next I would check subscription and regional quota, the VMSS model's ability to create new instances, and whether new instances become healthy behind the load balancer. A slow startup, a failing health probe, or a bad custom image can make scale-out look like it did nothing. If the app is bottlenecked on a database, adding VMs will not help.

I would fix the actual constraint, test scale-out under load, and add alerts for failed scale operations. The common mistake is lowering the CPU threshold repeatedly without checking quota or application startup time.

---

**Q35. [L2] A small team wants to run a containerized API with minimal platform work. Should they use Container Apps, AKS, or App Service?**

> *What the interviewer is testing:* PaaS versus Kubernetes tradeoffs and team maturity.

**Answer:**
For a small team with a straightforward API, I would start with Azure Container Apps or App Service. Container Apps gives serverless containers, revision-based deployments, KEDA-based scaling, and scale-to-zero without asking the team to operate a Kubernetes control plane. App Service is even simpler for a standard web API and provides deployment slots, easy TLS, and managed platform features.

AKS makes sense when the team needs full Kubernetes APIs, custom controllers, DaemonSets, fine-grained networking, or a shared platform for many services. It also brings cluster upgrades, node-pool management, ingress, policy, and a larger operational burden. Choosing AKS for one small API usually adds cost and risk without adding business value.

I would compare networking requirements, scaling patterns, expected growth, compliance, and who will be on call. The common mistake is choosing the most powerful platform first and discovering that the team spends more time maintaining it than shipping the product.

---

**Q36. [L3] A production VM's disk is full and the application is down. How do you recover it and prevent a repeat?**

> *What the interviewer is testing:* Emergency recovery, disk management, and operational prevention.

**Answer:**
I would confirm which disk is full and whether the VM is still reachable. If it is, I would use the serial console or Run Command to clear safe temporary files and rotate logs, then expand the managed disk and extend the partition and filesystem inside the guest. If the VM will not boot, I would snapshot the disk and attach it to a repair VM rather than deleting data blindly.

I would check what filled the disk: application logs, container images, Windows Update, crash dumps, or a runaway process. I would move persistent data to a separate data disk, configure log rotation and retention, and add disk-space alerts at 70 and 85 percent. For stateless workloads, an ephemeral OS disk or a managed data disk with a clear lifecycle can reduce the problem.

The common mistake is resizing the Azure disk but forgetting to extend the guest partition, so the operating system still sees the old size. Recovery should include a snapshot and a post-incident check of every other VM with the same image.

---

## 5. Data & Storage

**Q37. [L1] A user gets access denied when opening a blob URL, even though the URL is correct. What do you check?**

> *What the interviewer is testing:* Blob authorization, SAS, networking, and storage account settings.

**Answer:**
I would first determine how the request is authenticated. A blob URL alone does not grant access unless the container is public or the URL includes a valid SAS token. I would check whether public access is disabled, whether the container is private, and whether the user has a data-plane role such as **Storage Blob Data Reader** through Entra ID.

If a SAS is used, I would check its start and expiry time, permissions, IP restrictions, and whether it was revoked. I would also check the storage firewall, private endpoint, and DNS path, because a network restriction can look like an authorization failure. The storage diagnostic logs usually show whether the failure is authentication, authorization, or network-related.

I would fix the narrowest issue and avoid making the container public. The common mistake is regenerating keys when the real problem is an expired SAS or a missing RBAC role.

---

**Q38. [L2] You need to retain about 100 TB of backups with rare access at low cost. How do you design the storage?**

> *What the interviewer is testing:* Storage tiers, lifecycle management, redundancy, and restore tradeoffs.

**Answer:**
I would start with the recovery requirements: how often backups are taken, how long they are kept, and how quickly a restore must complete. For rare access, Blob Storage with Cool or Archive tiers and lifecycle rules can be much cheaper than keeping everything hot. Azure Backup archive tier or a backup vault may be a better fit when application-consistent backups and catalog-based restores are required.

I would choose redundancy based on risk: LRS is cheapest but only protects within one region; ZRS protects zones; GRS or GZRS protects against regional loss at a higher cost. I would use immutable retention or legal hold where required, and account for archive rehydration time and early-deletion charges.

The design must include restore testing and monitoring, not just storage. The common mistake is optimizing the monthly storage price so aggressively that a restore takes days or the backup cannot be read when needed.

---

**Q39. [L2] Azure SQL becomes slow after a deployment. How do you diagnose it?**

> *What the interviewer is testing:* SQL performance analysis, resource bottlenecks, and change correlation.

**Answer:**
I would correlate the slowdown with the deployment time and check the database's CPU, IO, memory, and wait statistics. Query Store and Query Performance Insight can show plan regressions, a new expensive query, or a changed index. I would also check for blocking, deadlocks, and a connection storm from the application.

If the database is hitting its DTU or vCore limit, I would confirm whether the workload grew or the tier is undersized. If the workload is fine but one query regressed, I would look at statistics, parameter sniffing, missing indexes, and recent schema changes. Scaling up can restore service, but it should not replace fixing the query.

I would use the actual execution plan and wait types, not just CPU percentage. The common mistake is adding indexes blindly or scaling the database when the real issue is a blocking transaction or an application connection leak.

---

**Q40. [L2] Cosmos DB is returning 429 responses under load. How do you fix it?**

> *What the interviewer is testing:* Request units, partitioning, and Cosmos DB data modeling.

**Answer:**
A 429 means the request exceeded the available request units or hit a hot partition. I would check the request charge, the partition key distribution, and whether queries are crossing partitions. A single hot partition can throttle even when the account has plenty of total RU/s.

I would fix the data model or partition key first, then optimize the query and indexing policy. If the workload is legitimately bursty, autoscale or a higher provisioned RU/s can help, but only after the hot-partition issue is understood. The SDK should retry 429s with backoff, and the application should set a sensible timeout and concurrency limit.

The common mistake is increasing RU/s repeatedly while every request lands on the same partition key. Cosmos DB scaling works best when the partition key matches the access pattern.

---

**Q41. [L3] Design disaster recovery for Azure SQL and Blob Storage with clear RPO and RTO targets.**

> *What the interviewer is testing:* Data replication, backup strategy, and recovery testing.

**Answer:**
I would start with the business's RPO and RTO, because they determine the architecture. For Azure SQL, a failover group or geo-replication can provide a secondary region and a listener endpoint; backup retention and point-in-time restore cover logical errors and shorter recovery windows. For Blob Storage, RA-GRS or RA-GZRS provides read access to the secondary region, and a customer-initiated account failover can promote it if the primary is lost.

The application needs to switch connection strings or use a stable endpoint, and private endpoints and DNS must exist in the secondary region. I would document the expected data loss, the failover decision maker, and the steps to validate the secondary before sending traffic. After failover, I would reconcile data and plan failback.

I would test a real failover in a non-production environment and measure the actual RTO. The common mistake is assuming geo-redundant storage is a zero-RPO backup; replication is not the same as point-in-time recovery.

---

**Q42. [L3] Users in multiple regions report high latency reading Blob Storage. How do you improve it?**

> *What the interviewer is testing:* Read locality, caching, and multi-region storage patterns.

**Answer:**
I would check where the storage account is written and where the users are reading from. A standard storage account has a primary region; cross-region reads add latency unless the account uses read-access geo-redundant storage or the application reads from a regional copy.

For public or cacheable content, I would put Azure Front Door or Azure CDN in front of the blobs so users read from an edge location. For private application data, I would deploy regional copies or use a multi-region data model, with a clear consistency and ownership strategy. Private endpoints and DNS must route each stamp to its local storage.

I would measure cache hit rate, origin latency, and egress cost, not just average response time. The common mistake is enabling geo-replication and expecting writes to become local everywhere; the write region still determines consistency and latency.

---

## 6. Operations, Resilience & Observability

**Q43. [L1] You need to find out who deleted an Azure resource. Where do you look?**

> *What the interviewer is testing:* Activity Log, diagnostic settings, and audit trails.

**Answer:**
I would start with the Azure Activity Log at the subscription or resource-group scope. It records control-plane operations such as delete, who initiated them, the caller's IP address, and the correlation ID. I would filter by the resource name and the time window, then inspect the event details.

The Activity Log is retained for 90 days by default, so I would also check whether diagnostic settings export it to Log Analytics, a storage account, or an event hub. If the deletion was part of a resource-group operation, the resource-level event may be nested under the group deletion. I would preserve the logs before they expire.

For prevention, I would add resource locks, alert on delete operations, and use PIM for privileged roles. The common mistake is looking only at the resource's own logs; control-plane deletion is recorded at the Azure Resource Manager layer.

---

**Q44. [L2] An alert did not fire during an outage. How do you debug the alerting pipeline?**

> *What the interviewer is testing:* Alert rules, action groups, and monitoring gaps.

**Answer:**
I would check whether the alert rule existed, was enabled, and was scoped to the right resource. Then I would verify the signal, aggregation, threshold, dimensions, and evaluation frequency against the actual metric data. A rule that evaluates an average over an hour may never fire during a short outage.

I would confirm the action group is configured and test it, and check alert processing rules, suppression windows, and maintenance mode. Email or webhook delivery can fail independently of the alert. I would also check whether the resource was deleted or moved, and whether the metric was emitted at all.

The fix is to test alerts as part of the deployment and to monitor the monitoring system. The common mistake is assuming an alert exists because it was created once; rules, action groups, and notification channels all drift.

---

**Q45. [L2] The monthly Azure bill jumped 40 percent. How do you investigate and reduce it?**

> *What the interviewer is testing:* Cost analysis, attribution, and unit economics.

**Answer:**
I would use Cost Analysis to compare the current period with the previous period, then break the delta down by subscription, service, resource, and tag. The largest line item is usually the fastest lead: a new VM family, an oversized App Service plan, increased Log Analytics ingestion, data egress, or backup retention.

I would correlate the increase with deployments, autoscaling changes, retention changes, and new environments. I would look for orphaned disks, public IPs, unused App Service plans, idle SQL databases, and non-production resources running overnight. Budgets and cost alerts should have caught the trend earlier.

The fix might be rightsizing, autoscaling, reserved instances or savings plans, lifecycle rules, log filtering, or simply deleting unused resources. The common mistake is looking only at the total bill; cost is an engineering signal that should be attributed to a team and a workload.

---

**Q46. [L2] How do you implement and verify backups for Azure VMs and Azure SQL?**

> *What the interviewer is testing:* Backup policies, retention, and restore validation.

**Answer:**
For VMs, I would use Azure Backup with a Recovery Services vault or Backup vault, a policy that meets the RPO, and appropriate retention. For Azure SQL, I would use built-in point-in-time restore plus long-term retention where required, and configure geo-backup if the recovery plan needs it. Access to the vault should be restricted with RBAC, and soft delete or immutability should protect against ransomware and accidental deletion.

I would monitor backup jobs and alert on failures. More importantly, I would perform scheduled restore tests into an isolated resource group and measure how long the restore actually takes. A successful backup job is not proof that the application can recover.

The common mistake is assuming the default retention is enough or that a backup in the same region protects against a regional outage. Backup design must follow the same RPO, RTO, and blast-radius thinking as the application.

---

**Q47. [L3] Design multi-region active-passive disaster recovery for a production web application.**

> *What the interviewer is testing:* Traffic management, data replication, and operational readiness.

**Answer:**
I would deploy the application as identical regional stamps, with Front Door or Traffic Manager providing global health checks and failover. The primary region serves traffic; the secondary is warm and can be promoted. I would use paired regions where possible, replicate data with the required RPO, and keep secrets, identities, DNS, and private endpoints available in both regions.

The failover decision should be documented: who declares a disaster, what signals are required, how traffic shifts, and how data is validated. I would automate as much as is safe, but keep a manual approval for destructive steps. I would test the runbook regularly, including a real failback.

The main tradeoff is cost versus recovery time. Active-passive is cheaper but requires discipline; active-active is more resilient but much more complex. The common mistake is building a secondary region that has never received production-like traffic or been tested under load.

---

**Q48. [L3] A major Azure region outage affects production. Walk me through your response.**

> *What the interviewer is testing:* Incident command, failover execution, and communication.

**Answer:**
I would declare an incident, confirm the scope from Azure status and our own telemetry, and protect the safety of the primary system before attempting a failover. If the recovery plan says fail over, I would shift traffic with Front Door or Traffic Manager, promote the data tier, validate dependencies, and scale the secondary if needed.

Throughout the process I would communicate impact, current status, and next update time to stakeholders. I would verify that DNS, certificates, secrets, quotas, and network paths work in the secondary, because those are common hidden dependencies. After the region recovers, I would reconcile data and plan a controlled failback rather than moving traffic back immediately.

The post-incident review should cover detection time, decision time, data loss, and any manual steps that should be automated. The common mistake is failing over without a tested capacity plan or without knowing whether the secondary can handle production load.

---

**Q49. [L2] Log Analytics ingestion costs are growing fast. How do you reduce them without losing observability?**

> *What the interviewer is testing:* Telemetry economics, data collection rules, and retention design.

**Answer:**
I would break ingestion down by table, resource, and workspace to find the noisiest sources. Common culprits are verbose application logs, duplicate collection, chatty diagnostics, and long retention on data nobody queries. I would use data collection rules to filter or transform events at the source, sample high-volume traces, and send only security-relevant or debug-relevant data to the analytics tier.

I would set retention per table, use archive or basic logs where appropriate, and separate security logs from application logs if their retention and access requirements differ. Daily caps can prevent a runaway bill, but they can also hide an incident, so I would use them carefully and alert when they are reached.

The goal is to preserve the signals used by alerts, dashboards, and investigations. The common mistake is deleting all logs to save money; that makes the next incident much more expensive.

---

**Q50. [L3] You inherit an Azure environment with no documentation. How do you assess and stabilize it?**

> *What the interviewer is testing:* Discovery, risk prioritization, and pragmatic platform ownership.

**Answer:**
I would build an inventory first using Azure Resource Graph, the subscription and management-group hierarchy, Cost Management, Advisor, Defender for Cloud, and the Activity Log. I would map the network topology, identity and role assignments, public endpoints, backups, policy compliance, and ownership tags. The goal is to understand what is critical, what is exposed, and what is unowned.

I would prioritize quick risk reductions: enable MFA and PIM, remove public management ports, confirm backups and test one restore, add resource locks on production, patch critical systems, and set budgets and alerts. In parallel, I would document the architecture and start importing the most important resources into IaC.

I would not try to fix everything at once. A useful sequence is discover, secure the crown jewels, establish monitoring and backup, then standardize with policy and infrastructure as code. The common mistake is starting a large redesign before knowing which workloads actually matter.

