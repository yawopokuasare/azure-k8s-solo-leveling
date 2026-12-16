DAY 1 - Monday 7th December, 2026.

MY FICTIONAL MINING COMPANY NAMED OPOKU ASARE GROUP.

Opoku Asare Group is a conglomerate that extracts and refines mineral resources in the earth such as gold, diamond, copper, bauxite etc just to name a few.

Headquartered in Cantonments, Accra, HQ is responsible for business administration, reporting, planning and enterprise-wide management.

Opoku Asare Group has three remote mining sites in Ghana, specifically located at Tarkwa, Ahafo South and Obuasi.

1. Open pit - useful for haulage, ore processing and fleet operations at Tarkwa.
2. Underground mining - requires coordination of underground ventilation, personnel safety and production systems in Obuasi. 
3. Open pit - significant mining and processing operations and infrastructure in Ahafo South. 

How these sites connect to the outside world:
THE Opoku Asare Group employs three connectivity technologies and solutions;

1. Satellite connectivity (VSAT) - remote site communicates through a satellite link to a ground station & beyond. Useful where terrestrial infrastructure is unavailable, prone to latency issues, weather-assisted degradation.
2. Terrestrial microwave - directional radio links connect two locations in a straight line. Useful for connecting a mine to another facility or regional network. Prone to failure if terrain, antenna alignment and weather are not in harmony. Reduces availability.
3. Fibre and hybrid terrestrial networks - fibre provides high connectivity, low latency if available. Good for large data transfers and centralised ops. If cable integrity is compromised, connectivity will be interrupted.

for data that is transmitted from a site to HQ or other sites, these are some examples of what are the most relevant:

Category A: mobile equipment and haulage.

GPS/Location - reveals where the truck is.
Payload - how much material it carries.
cycle time - loading-to-dumping duration.

Category B: crushing and processing equipment.

* Vibration: bearing and rotating equipment condition.
* Temperature: motor, gearbox and bearing health.
* Pressure: hydraulic and lubrication systems.

Category C: Underground environmental and safety monitoring.

* Airflow velocity and direction.
* Ventilation pressure.
* Carbon monoxide.
* Oxygen concentration.

Category D: Environmental and Tailings Monitoring.

Ghana's Minerals and Mining (Health, Safety and Technical) Regulations, 2012, L.I. 2182, contain specific monitoring requirements.

Regulation 268 requires monitoring of seepage through tailings storage facility embankments using piezometer holes.
Regulation 241 addresses:

* Surface-water quality.
* Groundwater quality.
* Tailings dam monitoring.
* Water management.

This sums up my studies for Day 1. Day 2 up next.



DAY 2 - Tuesday 8th December, 2026.

MICROSOFT AZURE CLOUD: ENTRA ID (Users, Groups, Licenses, SSPR, Guests)

Microsoft Entra ID is Microsoft's cloud-based identity and access management (IAM) service.
Its job is to help organizations:

1. Identify users and other identities.
2. Authenticate them (verify who they are).
3. Authorize access (determine what they're allowed to do).
4. Organize identities into groups.
5. Enforce security policies.
6. Manage external identities.

Microsoft Entra ID manages identities and access across five core areas;
1. Users.
2. Groups.
3. Guests.
4. SSPR.
5. Licenses.

A. Users: who exists in your organization?
A user is an identity representing a person who can authenticate into your organization's environment.

Example: 
User	 Job	              Identity

Drew	 DevOps Engineer	  drew@opokuasaregroup.org
Rachel   Finance              rachel@opokuasaregroup.org
Ibrahim  HR Manager           ibrahim@opokuasaregroup.org

Each user has a user object in the Entra directory.

Some important properties:
- Display name: The person's name.
- User Principal Name (UPN): Their sign-in identity, often an email-like address.
- Object ID: A unique identifier for that directory object.
- User type: Usually Member or Guest.
- Account enabled: Whether the account is allowed to sign in.
- Assigned licenses: Which licensed services or features they can use.
- Group memberships: Which groups they belong to.

There are two things to distinguish:
1. Creating a user.
You create an identity in your directory.

2. Assigning a role.
You give that identity administrative permissions.

For example:
- Drew exists in Entra ID.
- Drew belongs to the DevOps group.
- Drew has the appropriate Azure permissions.
- Drew can manage designated cloud resources.

This is the principle of least privilege: give people only the permissions they need.


B. Groups: Managing people as a unit, rather than individually.

In the Opoku Asare Group, there is the DevOps Team with three members. Here is how their permissions and identities are managed:

    DevOps Team
Drew     -    Member
Sarah    -    Member
Michael  -    Member

All three users inherit the access assigned to this group, subject to the resource's authorization rules.
A permission assignment is made to the group rather than separately to each user.

There are two important types of groups:
a. security groups.
b. microsoft 365 groups.

a. Security Groups:
These are primarily used to manage access and permissions.

Examples:
- DevOps-Team
- Cloud-Administrators
- Backend-Developers

You can assign access to a security group and manage membership centrally.

b. Microsoft 365 groups
These are designed for collaboration.

They can connect members to shared resources such as:
- Outlook group conversations.
- Shared calendars.
- SharePoint sites.

The distinction:

Security group	                               Microsoft 365 group

Access management	                           Collaboration
Controls resource access	                   Connects people to collaboration tools
Common in infrastructure administration	       Common in workplace productivity


C: Licenses: what is the user actually entitled to use?
A license is similar to the subscription that unlocks particular services and capabilities.

For example:
Opoku Asare Group hires Mabel, a Finance Analyst.

Mabel has an Entra ID account, but the organization might separately assign licenses for:
- Microsoft 365 applications.
- Premium identity security features.
- Other Microsoft cloud services.

Individual vs group-based licensing
You can assign a license directly to Mabel.

Alternatively, you can assign a license to the Finance group.

When Mabel joins the group, the license can automatically be assigned to her.
This makes license administration much easier at scale.
When Mabel leaves the group, the group-based assignment is removed.



D: SSPR: Self-Service Password Reset: Users are allowed to reset their passwords themselves.
SSPR allows users to reset their own passwords without requiring an administrator or helpdesk employee to perform the reset.

How it works:

1. Administrator enables SSPR
   The administrator configures which users or groups can use the service.

2. Users register authentication methods
   For example, Microsoft Authenticator, phone or another permitted verification method.
   
3. Sarah forgets her password
   She visits the password-reset portal.

4. Entra verifies Sarah's identity
   She completes the configured verification requirements.

5. Sarah creates a new password
   She regains access without waiting for the IT helpdesk.

Common methods used:

Depending on the administrator's configuration and licensing:
- Microsoft Authenticator.
- SMS verification.
- Phone call.
- Email one-time passcode.


E: Guests: bringing outsiders into your organization
This is where external users can be introduced into the organization.

Suppose Opoku Asare Group hires a cybersecurity consultant.

The consultant needs access to:
- A specific SharePoint folder.
- A particular application.
- A security project workspace.

The consultant is not an employee, so the best thing to do is to invite them in as a Guest User.

Putting everything together: the Opoku Asare scenario
Let's see how these five concepts work together in an actual organization.


SCENARIO: Opoku Asare Group hires a new Software Developer called David.
Employee onboarding workflow
1. Create David's user account.
   david@opokuasaregroup.org.
   Entra now recognizes David as an identity in the organization.

2. Add David to a group.
   Dev-Team.
   This helps organize his access and permissions.

3. Assign appropriate licenses.
   Give David access to the licensed services his job requires.

4. Enable SSPR.
   David registers his authentication methods so he can recover his account if he forgets his password.

5. Grant appropriate permissions.
   Assign the necessary Azure RBAC permissions to the Dev group.

David is ready to work.

Getting Into Actual Mining Operations:

There are some important roles in a Mining Organization.
Some key ones are: OT Vendor, HQ Admin and Site Engineer.

These three roles are particularly interesting because they represent three different sides of a mining company's technology environment:
1. Site Engineer: The person working close to the physical mining operation.
2. OT Vendor: The external technology specialist who supports industrial equipment and systems.
3. HQ Admin: The person managing things from the company's head office.


Operational Technology (OT) is the hardware and software used to monitor and control physical industrial processes.

Examples include:
- PLCs (Programmable Logic Controllers).
- SCADA systems.
- Industrial sensors.
- Control systems.

An OT vendor is an external company or specialist that supplies, maintains, configures or troubleshoots these technologies.

Imagine Opoku Asare Group purchases an industrial crushing system from Siemens.
The equipment comes with industrial automation software and control systems.
Something goes wrong with the PLC configuration.
The mining company contacts the vendor's technical specialist.

Typical responsibilities:
- Installing industrial automation systems.
- Configuring PLCs and SCADA systems.
- Troubleshooting industrial equipment.
- Performing software and firmware updates.
- Maintaining industrial communication systems.
- Providing technical support.
- Commissioning new equipment.

What technology might they access?

Technology	               Purpose

PLC	                     Industrial machine control
SCADA	                     Process monitoring and control
Engineering workstation	   Configure industrial equipment
Remote access gateway	   Secure remote troubleshooting
Industrial DMZ	            Controlled boundary between IT and OT

After hiring an OT Vendor, the company would not want to give them full unrestricted access to their mining infrastructure. 

A sensible access model for the Vendor would include:
- Entra B2B guest identity.
- MFA.
- Time-limited access.
- Approval before privileged access.
- A controlled remote-access gateway or jump server.
- Access restricted to specific systems.
- Session logging and monitoring.


Site Engineer:
The person responsible for engineering activities at the mine site.

A mining operation has a substantial amount of physical infrastructure:
- Excavators and haul trucks.
- Conveyor belts.
- Crushing and processing plants.
- Pumps and motors.
- Electrical infrastructure.
- Sensors and industrial control systems.

The site engineer helps ensure these systems operate safely, reliably and efficiently.

Typical responsibilities include:
- Inspecting mining equipment and infrastructure.
- Troubleshooting mechanical, electrical or instrumentation problems, depending on their discipline.
- Coordinating maintenance activities.
- Monitoring equipment performance.
- Investigating equipment failures.
- Working with operations and maintenance teams.
- Supporting production efficiency and safety.

Technologies they typically use:

Technology	      Purpose

SCADA	            Monitor industrial processes
HMI	            View and interact with machinery controls
Historian	      Examine historical operational data
CMMS	            Manage maintenance activities
Edge dashboards	Monitor equipment telemetry


Headquarters Admininstrator:
An HQ Admin is an administrator working from the organization's central office.

In this case, the highlight will be an HQ IT/Cloud Administrator.

Typical responsibilities
- Managing employee accounts.
- Managing identity and access permissions.
- Administering cloud resources.
- Monitoring infrastructure across mining locations.
- Managing security policies.
- Reviewing system health and alerts.
- Coordinating IT operations across multiple mine sites.
- Managing backups and disaster recovery.

Technologies they typically use:

Technology	                Purpose

Microsoft Entra ID	       Identity and access management
Azure Portal	             Manage cloud infrastructure
Azure Monitor	             Monitor infrastructure
Microsoft Defender	       Security monitoring
Azure Kubernetes Service	 Manage containerized workloads
Azure Policy	             Enforce organizational standards

The HQ Admin might manage the central Azure environment serving multiple mining locations.

For example:
- Site A (Tarkwa) sends telemetry to Azure.
- Site B (Ahafo South) sends telemetry to Azure.
- Site C (Obuasi) sends telemetry to Azure.
The HQ Admin monitors the overall environment, manages access and ensures the cloud infrastructure remains operational.

How Opoku Asare Group models their identities in Microsoft Entra ID:


Attribute	                 Site Engineer	        OT Vendor	                       HQ Admin

Identity type	              Member	                 Guest	                          Member
Internal employee?	        Yes	                    Usually, no	                    Yes
Entra account	              Yes	                    Invited identity	              Yes
MFA	                       Required	              Required	                       Required
Access scope	              Assigned mine site      Specific approved systems	     Central administration
Administrative privileges	  Limited	              Very limited	                    Role-dependent
Access duration	           Employment-based	     Contract-based	                 Employment-based

For A Group Structure:

Opoku Asare Group
│
├── Site-Engineers
│   ├── Site-A-Engineers
│   ├── Site-B-Engineers
│   └── Site-C-Engineers
│
├── OT-Vendors
│   ├── Vendor-A
│   └── Vendor-B
│
└── HQ-Administrators
    ├── Cloud-Admins
    ├── Security-Admins
    └── Identity-Admins

Appropriate permissions assigned to each group.



DAY 3 - Wednesday 9th December, 2026.

Azure Governance and Access Control.
Governance in Azure is the set of rules, tools and processes you use to keep you rcloud environment controlled, secure, compliant and cost-effective as it grows.

Azure provides several mechanisms to ensure this.
1. Azure RBAC (Role-Based Access Control).
2. Custom Roles.
3. Scopes.
4. Azure POlicy.
5. Resource Locks.
6. Tags.

AZURE RBAC: detemines who can perform what actions on Azure resources.
The three ingredients of RBAC:

Every Azure role assignment has three fundamental components:
1. Security Principal: WHO?
The identity receiving permission.
Examples: User, Entra security group, service principal or managed identity.

2. Role Definition: WHAT?
The collection of permissions being granted.
Examples: Reader, Contributor, Virtual Machine Contributor.

3. Scope: WHERE?
The Azure resources to which the permissions apply.
Examples: Subscription, resource group, individual storage account.

Principal + Role + Scope = Role Assignment

Example.
Opoku Asare Group has an Entra group called Site-Engineers-Tarkwa.

We assign it the Azure Reader role on the Tarkwa resource group.

What have we achieved?
- WHO: Site-Engineers-Tarkwa.
- WHAT: Read Azure resource information.
- WHERE: Tarkwa resource group and its applicable child resources.

They can inspect the resources but cannot modify them through that Reader permission.

This is the foundation of least privilege.

Built-in Azure roles: Microsoft provides predefined roles. You don't have to create everything yourself.

Here are some important ones:
Role	                           What it allows
Owner	                           Manage resources and grant access
Contributor	                     Manage resources, but cannot grant Azure RBAC access
Reader	                        View resources without modifying them
User Access Administrator	      Manage access to Azure resources
Virtual Machine Contributor	   Manage virtual machines, but not grant access
Storage Blob Data Reader	      Read blob data

One important distinction:
Contributor is not Owner.
A Contributor can create, update and delete resources within their assigned scope, but cannot grant other people access through Azure RBAC.

An Owner can do both.

Also, Reader and Storage Blob Data Reader are different. The former reads Azure resource configuration; the latter reads the actual data inside Blob Storage.

This is the distinction between the management plane and the data plane.


SCOPES: controlling where permissions apply.

Azure has four major RBAC scope levels:

Management Group - Highest organizational scope
Subscription - Contains resource groups
Resource Group - Contains related Azure resources
Individual Resource - A specific VM, storage account, etc.

In Opoku Asare Group's organizational structure:

- Management Group: Opoku Asare Group.
- Subscription: Opoku Asare Group - Acquisitions.
- Resource Group: Tarkwa Site's telemetry infrastructure.
- Resource: a specific storage account like a Blob.

The important principle:
Permissions assigned at a parent scope flow down to its child scopes.

For example, if HQ Admins receive Reader access at the subscription level, that access extends to the resource groups and resources beneath it.

But if we give Site Engineers Reader access only to the Tarkwa resource group, they don't automatically gain access to Obuasi.

This is why Microsoft recommends using the smallest scope necessary.


CUSTOM ROLES: these are the permissions granted to a user that are not the typical, default, built-in ones provided by Microsoft Azure.

Imagine our Site Engineer needs to:
- View virtual machines.
- View monitoring information.
- Restart an assigned site's VM.
- NOT create or delete virtual machines.
- NOT modify networking infrastructure.

The built-in Reader role is too restrictive because it cannot restart VMs.
Virtual Machine Contributor might grant more permissions than necessary.

We need something in between.

That's where a custom role comes in.

A custom Azure role definition can contain:

Property	           Purpose

Actions	           Allowed management-plane operations
NotActions	        Exclusions from Actions
DataActions	        Allowed data-plane operations
NotDataActions	     Exclusions from DataActions
AssignableScopes	  Where the role can be assigned

One important technical detail: NotActions is not a global deny list. It subtracts permissions from the role's Actions, but another role assignment could still grant those permissions.

Example custom role:
{
  "Name": "Mining Site VM Operator",
  "IsCustom": true,
  "Description": "Limited VM operations",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/SUBSCRIPTION_ID"
  ]
}


This role allows the specified VM operations.

Notice something: we haven't included VM deletion, creation or network modification permissions.

Also, AssignableScopes determines where the role definition can be assigned. It doesn't automatically grant access. You still need to create a role assignment for the relevant identity.


AZURE POLICY: Organizational rules

Assuming Opoku Asare Group HQ establishes a rule:
Every Azure resource deployed for the mining project must have an approved environment tag.

A developer attempts to deploy a virtual machine without that tag.

Then Azure must reject the deployment.

Azure Policy specifies whether the VM satisfies our organization's deployment requirements.

That's the difference.
A. How Azure Policy works
There are three important concepts:
1. Policy Definition: The rule itself.
2. Policy Assignment: Applying the rule to a particular scope.
3. Policy Initiative: A collection of related policy definitions.

Concept	Mining example
Definition -	Every resource must have an environment tag
Assignment - 	Apply this requirement to the mining subscription
Initiative - 	Bundle tagging, location, encryption and resource-type requirements

An initiative is also called a policy set definition.

An initiative can be likened to a governance package containing multiple rules.

B. Azure Policy effects: Policies can produce different outcomes.
These are the important effects to understand:

Effect	                  What happens

Audit	                     Records non-compliance
Deny	                     Blocks non-compliant deployments or updates
Modify	                  Changes or adds resource properties
Append	                  Adds properties to supported requests
DeployIfNotExists	         Deploys supporting resources when conditions are met
AuditIfNotExists	         Audits missing related resources
Disabled	                  Disables the policy effect

Example:
HQ wants all storage accounts to use approved configurations.

- Audit:                 Identify storage accounts that violate the standard.
- Deny:                  Stop new non-compliant storage accounts from being deployed.
- Modify:                Add or correct supported properties.
- DeployIfNotExists:     Deploy a missing diagnostic setting through a remediation process.

Important: Modify and DeployIfNotExists can require remediation configuration and appropriate managed identity permissions. They don't magically fix every existing resource.

C. A practical mining scenario
Assuming Opoku Asare Group has a policy:

Only allow Azure resources in approved locations.
Our company approves two regions for this project.
A developer attempts to deploy a resource in an unapproved region.
Azure Policy evaluates the request.
Developer requests VM deployment

Azure Policy evaluates location
Approved

Deployment can proceed, subject to other controls.
Unapproved

Deployment denied.


The developer could have Contributor permissions and still be blocked by the policy.
That's because authorization and compliance are two separate checks.
Microsoft actually recommends starting with Audit before moving to enforcement effects like Deny, especially when introducing new governance rules.


AZURE RESOURCE LOCKS: Protecting important resources.

Enter Resource Locks.

Azure offers two principal lock types:
1. CanNotDelete (Delete protection)
Users can still read and modify the resource, but cannot delete it while the lock remains in place.
ReadOnly

2. Modification protection
Users can read the resource but cannot modify or delete it through the protected management operations.

Example:

Suppose Opoku Asare Group has a production storage account holding historical telemetry data.

The company would not want someone accidentally deleting it.

Therefore, a CanNotDelete lock is applied.

Now an authorized Contributor cannot delete that resource while the lock remains.

But they can still modify it.

Suppose instead the company has a critical production configuration that must not be modified casually.

A ReadOnly lock may be appropriate, provided we understand the operational consequences.

Where can we apply locks?
- Subscription
- Resource Group
- Individual Resource
Locks applied at a parent scope are inherited by child resources.

For example, a CanNotDelete lock on the production resource group protects the resources inside it against deletion through the management plane.

Important technical distinction: Resource Locks are not a replacement for data protection.

They primarily govern Azure Resource Manager control-plane operations. They don't automatically protect the actual contents of a storage account against data-plane deletion or modification.

A ReadOnly lock can also interfere with operations that appear harmless, such as restarting a VM or listing storage account keys.


AZURE TAGS: Organizing the mining environment.

Imagine opening Azure Portal and seeing 150 resources.

You find:
- 30 virtual machines.
- 12 storage accounts.
- 8 virtual networks.
- 20 monitoring resources.
- Several Kubernetes-related resources.
How do you know which site owns each resource? Which ones are production? Which department pays for them? What sensitivity of data do they handle?

You use tags.

A tag is a key-value pair attached to an Azure resource.

For example:
site = tarkwa
environment = production
cost-centre = CC-204
data-class = confidential

Tags are essentially labels that help you organize, filter, report on and manage resources.

A. Our mining project's tagging standard.
You specified four required tags. Let's establish a consistent standard.

Mining Cloud Tagging Standard
Proposed convention for Opoku Asare Group portfolio architecture
1. site:
Identifies the mining site or shared infrastructure owner.
ahafo-south
tarkwa
obuasi
shared

2. environment:
Identifies the deployment environment.
production
staging
development
testing

3. cost-centre:
Identifies the department or budget responsible for the resource.
CC-204
CC-310
CC-450
[Illustrative codes only.]

4. data-class:
Identifies the sensitivity classification of data handled by the resource.
public
internal
confidential
restricted
[Proposed classifications, subject to the organization's approved information-classification policy.]

B. Suppose we deploy these resources:
Azure resource	                    site	          environment	    data-class
 
Tarkwa telemetry VM	              tarkwa	          production	       internal
Ahafo storage account	           ahafo-south	    production	       confidential
Obuasi test VM	                    obuasi	          testing	          internal
Shared monitoring workspace	     shared	          production	       internal


Notice the shared value; some resources serve multiple mining sites. Forcing them into a single site category would create misleading information.

C. Why tags matter:
There are four major benefits.

1. Cost management
You can group Azure expenditure by site, department or environment.
For example, finance could investigate how much the Tarkwa environment costs compared with Obuasi.

2. Resource ownership
When something breaks, you can identify the department responsible for the resource.

3. Security and compliance
The data-class tag can help identify resources that require additional security controls.
For example, resources handling confidential telemetry might need stricter access, encryption and monitoring requirements.

4. Automation
Scripts and automation workflows can identify resources based on their tags.
For instance, an automation process might identify development VMs that are eligible for scheduled shutdown.

D. Important limitations of tags:
- Tags are metadata, not security controls. Setting data-class=restricted does not automatically encrypt or protect the resource.
- Tags do not automatically inherit from resource groups to their child resources. You can use Azure Policy to enforce or propagate tagging conventions.
- Tags can be missing, incorrectly applied or inconsistent unless governance rules enforce the standard.
For example, Production, production and prod could represent the same environment but cause messy reporting.
Our standard should therefore use lowercase, consistent values.


Mining Cloud Governance:

Mining Cloud Governance Model
Microsoft Entra ID

1. Identities and groups:
- HQ-Cloud-Admins
- Site-Engineers
- OT-Vendors
- DevOps-Team

RBAC role assignments

2. Azure resource hierarchy
Management Group → Subscription → Resource Groups → Resources
- Site-Tarkwa-RG
- Site-Ahafo-RG
- Site-Obuasi-RG
- Shared-Monitoring-RG


Azure Policy
Enforce allowed regions, required tags and approved configurations.


Resource Locks
Protect critical production resources from accidental modification or deletion.



Tagging standard
site · environment · cost-centre · data-class


How the individual personas interact with this architecture:
Persona	           Proposed access

Site Engineer	     Reader on assigned site's resource group; precisely operational permissions where needed
OT Vendor	         Time-limited, approved access to specifically required Azure resources
HQ Admin	         Administrative access according to their assigned responsibilities
DevOps Engineer	   Deployment and infrastructure management permissions within designated scopes



DAY 4 - Thursday 10th December, 2026.

Cost Management, Azure CLI, ARM & Bicep

1. Azure Cost Management.

Every resource has a cost.

Some charge based on uptime, some on storage consumed, some on transactions, and others on data transferred.

Azure Cost Management helps us understand, monitor and control that expenditure.

The four critical concepts:
a. Cost Analysis
Shows what you're spending, where the money is going, and which resources or services are responsible.
Clue: Where did our money go?

b. Budgets
Set spending thresholds for a subscription, resource group or other supported scope.
Clue: How much are we willing to spend?

c. Alerts
Notify designated recipients when actual or forecasted costs reach configured thresholds.
Clue: Tell us before things get expensive.

d. Forecasting
Estimates future expenditure based on available spending patterns.
Clue: Where are we heading financially?

Understanding budgets
Assuming Opoku Asare Group allocates GHS-equivalent $500 per month to its development environment.

We configure a monthly Azure budget of $500.

Threshold	Action

50%	      Notification
75%	      Notification
90%	      Escalation
100%	    Final budget notification

One critical distinction:
An Azure budget is not automatically a spending limit.
If the company reaches $500, Azure does not automatically shut down all resources.
Budgets primarily provide monitoring and notification.

Cost management in our mining environment
Consider this scenario:

Opoku Asare Group's site engineers complain that their development environment is becoming expensive.

We investigate Cost Analysis and discover:

Resource         	    Monthly cost

Development VM	      $120
Storage account	      $45
Kubernetes cluster	  $180
Networking	          $35
Other services	      $20
Total	                $400

The Kubernetes cluster is consuming 45% of the budget.
We now have evidence to investigate whether its node configuration, uptime, workload or resource allocation needs optimisation.

It is wise to approach grouping expenditure by:
- Resource group.
- Service name.
- Resource.
- Location.
- Tag.


Azure CLI and PowerShell:
Azure gives us several ways to interact with its infrastructure:

a. Azure Portal
Graphical interface. Click, configure, inspect and manage.

b. Azure CLI
Command-line interface. Commands generally begin with az.

c. Azure PowerShell
PowerShell module containing Azure-specific cmdlets, generally beginning with verbs such as Get, New, Set and Remove.

d. ARM / Bicep
Define the infrastructure you want Azure to create and maintain.


2.1 Azure CLI
Azure CLI is a command-line tool for interacting with Azure.

For example, instead of opening the Portal and manually creating a resource group, you can execute:

</> Bash
az group create \
  --name rg-mining-dev \
  --location southafricanorth

Just like that, Azure creates the resource group.

Some essential commands to know:
1. Authentication
</> Bash
az login

2. Check your account:
</> Bash
az account show

3. List available subscriptions:
</> Bash
az account list --output table

4. Select a subscription:
</> Bash
az account set --subscription "SUBSCRIPTION_ID"

5. Resource groups
i. List resource groups:
</> Bash
az group list --output table

ii. Create one:
</> Bash
az group create \
  --name rg-mining-dev \
  --location southafricanorth

iii. Inspect one:
</> Bash
az group show --name rg-mining-dev

iv. Delete one:
</> Bash
az group delete \
  --name rg-mining-dev \
  --yes

Destructive command; The final command deletes the resource group and its contained resources. Use cautiously.

6. Tags
i. Add tags:
</> Bash
az group update \
  --name rg-mining-dev \
  --set tags.environment=dev \
        tags.site=ahafo \
        tags.cost-centre=mining-operations


ii. Inspect tags:
</> Bash
az group show \
  --name rg-mining-dev \
  --query tags


Azure PowerShell:
Azure CLI and Azure PowerShell accomplish many of the same tasks, but they use different command structures.

For example:
Task	            Azure CLI	          Azure PowerShell

Login	            az login	             Connect-AzAccount
List groups	      az group list	       Get-AzResourceGroup
Create group	   az group create	    New-AzResourceGroup
Inspect group	   az group show	       Get-AzResourceGroup
Delete group	   az group delete	    Remove-AzResourceGroup

PowerShell example:
</> powershell
Connect-AzAccount

Get-AzResourceGroup

New-AzResourceGroup `
  -Name "rg-mining-dev" `
  -Location "South Africa North"


ARM and Bicep: Infrastructure as Code

The manual infrastructure problem
Assuming I was building Opoku Asare Group's development environment.

I'd need:
- One resource group.
- Three virtual machines.
- Two storage accounts.
- A virtual network.
- Several network security groups.
- Resource tags.
- Governance policies.

Assuming I manually created everything through Azure Portal.
A month later, the company wants an identical environment for testing.
I'd repeat the entire process.
Then another engineer joins the team and needs to recreate it.

Problems start appearing:
- Different configurations.
- Missing tags.
- Inconsistent naming.
- Forgotten security settings.
- Human error.
- No reliable record of exactly what was deployed.

This is configuration drift and infrastructure inconsistency waiting to happen.
Infrastructure as Code (IaC) solves this by allowing us to describe infrastructure in files.
Instead of manually clicking 20 times, we describe what we want and let Azure deploy it.

What is ARM?
ARM stands for Azure Resource Manager.
ARM could be described as the management layer between you (the cloud engineer/architect) and Azure's resources.

When you:
- Create a virtual machine.
- Assign a role.
- Create a resource group.
- Deploy a storage account.
- Configure infrastructure.

ARM coordinates those management operations.
Your Azure Portal, Azure CLI, PowerShell and Bicep deployments all ultimately interact with Azure's management infrastructure.
ARM templates allow you to define infrastructure using JSON.
For example, an ARM template describes a resource, its configuration, dependencies and other properties.

The problem?
JSON ARM templates can become quite verbose.
This problem is solved in Bicep.


What is Bicep?
Bicep is Microsoft's domain-specific language for deploying Azure infrastructure.
It provides a much cleaner way to write Azure infrastructure definitions.

Here's the relationship:
You write Bicep (main.bicep)
↓
Bicep compiler
Converts Bicep into ARM JSON
↓
ARM deployment engine
Processes the deployment
↓
Azure infrastructure
Your resources are deployed

Bicep is not a replacement for ARM.
It is a more convenient language for defining ARM deployments.
Bicep is declarative.
You describe the desired state, not every individual instruction required to achieve it.

For example:
</> bicep
resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'miningstorage123'
  location: 'southafricanorth'
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}

This basically says:
"I want a storage account with these properties."

You're not writing a sequence of instructions such as:
1. Open Azure.
2. Click Create.
3. Select Storage.
4. Choose redundancy.
5. Enter the name.
6. Deploy.

Azure Resource Manager handles the deployment process.

Imperative vs declarative:

Imperative	                     Declarative
Explain how to do something	   Describe what you want
Step-by-step instructions	      Desired configuration
Example: Bash script	            Example: Bicep
Focus on execution	            Focus on desired state


3.5 Why Bicep matters in this project.
Consider this scenario:
Opoku Asare Group has three operational sites.
Each site requires a similar cloud foundation.
Instead of creating each environment manually, engineers can write reusable Bicep modules.

azure-k8s-solo-leveling/
│
├── infrastructure/
│   ├── main.bicep
│   ├── modules/
│   │   ├── networking.bicep
│   │   ├── monitoring.bicep
│   │   └── storage.bicep
│   │
│   └── parameters/
│       ├── dev.bicepparam
│       └── prod.bicepparam
│
├── documentation/
│
└── README.md

One infrastructure design.
Different deployment parameters.
Consistent architecture.



DAY 5 - Friday 11th December, 2026.

AZURE GOVERNANCE, POLICY AS CODE & COMPLIANCE

First principles: what are we governing?
Let's return to Opoku Asare Group.

It is established that the company now has Azure infrastructure supporting:
- Headquarters in Cantonments.
- Mining operations in Tarkwa.
- Mining operations in Ahafo South.
- Underground operations in Obuasi.

Different teams create and manage cloud resources. Developers deploy applications, engineers manage infrastructure, security teams monitor compliance, and finance wants to understand expenditure.

Here's the problem:
Without governance, every team can start making its own decisions.

One developer deploys in an inappropriate region. Another creates an untagged storage account. Someone exposes a service publicly. A third creates expensive resources without approval.

Eventually, the cloud environment becomes inconsistent.

Governance solves this by establishing organizational rules and mechanisms to enforce them.
The governance ecosystem
Let's connect what we learned on Days 2 – 4.

How Azure governance fits together
Microsoft Entra ID - Who are you? 

Azure RBAC - What are you allowed to do?

Azure Policy - Does the resource comply with organizational rules?

Resource Locks - Can someone accidentally delete or modify protected resources?

Tags and Cost Management - Who owns the resource, what is it for, and what does it cost?


Think of the distinction:

Component	           Question it answers

Entra ID	           Who is this identity?
RBAC	               What actions can it perform?
Policy	             What conditions must resources satisfy?
Locks	               What operations should be protected against?
Tags	               How do we classify and identify resources?
Cost Management	     How much are we spending?


Azure Policy: the rule engine
Azure Policy is a service that evaluates resources against organizational requirements.

A policy definition has two central components:
1. if: the condition being evaluated.
2. then: the action Azure takes when the condition is satisfied.
For example:
If a resource is missing its required environment tag, audit it.

Conceptually:
IF - Does the resource have the required environment tag?

YES - Resource passes this policy check.
NO - Resource is reported non-compliant under Audit.


The effects you need to understand

Effect	               What happens

Audit	                  Records non-compliance without blocking the operation.
Deny	                  Blocks a non-compliant resource operation.
Modify	               Modifies resource properties or tags when applicable.
Append	               Adds specified properties to resource requests.
DeployIfNotExists	      Deploys related resources when conditions aren't met, with the necessary permissions.
AuditIfNotExists	      Audits whether a related resource or configuration exists.
Disabled	               Disables the policy's evaluation effect.

For our initial implementation, we're choosing Audit.

Why?

Assuming suddenly introducing a Deny policy into an organization with 500 existing workloads. Applications might stop deploying because some resources don't satisfy a new requirement.

That's not a good governance rollout.

A sensible engineering sequence is:
1. Define the rule.
2. Validate the rule.
3. Audit existing resources.
4. Examine compliance results.
5. Fix exceptions and non-compliant resources.
6. Introduce enforcement when ready.


Policy definition versus policy assignment
- Definition: The rule itself.
- Assignment: Where the rule applies and which parameters it uses.

Example:
You write a policy definition requiring a particular tag.

You can assign that same definition to different scopes:
- Subscription A: require environment.
- Subscription B: require site.
- A resource group: require cost-centre.
The definition is reusable. The assignment determines its application.

Policy assignments can inherit their applicability through Azure's scope hierarchy.



DAY 6 - Saturday 12th December, 2026.

AZURE STORAGE ACCOUNTS.

Azure Storage is an ecosystem of storage services.

The Storage Account: the foundation

A Storage Account is the top-level Azure resource that provides a namespace for your storage services.

It gives you a place to manage:
- Data storage.
- Network access.
- Security and authentication.
- Replication.
- Performance and pricing.
- Data protection.

It looks like this;
Azure Subscription - Contains and governs Azure resources

↓

Storage Account:

1. Blob Storage - Objects and files
2. Azure Files - File shares
3. Queue Storage - Messages
4. Table Storage - NoSQL data 

Suppose the Obuasi mine has a storage account called "minetelemetryprod".

It might hold:
- Data	Storage service
- Excavator sensor readings	Blob
- Shared engineering documents	Files
- Alerts awaiting processing	Queue
- Simple equipment metadata	Table

It is wise also to use separate storage accounts to isolate environments, security boundaries, performance requirements or costs.

Storage account naming rules
Azure storage account names have some strict requirements:
- 3–24 characters.
- Lowercase letters and numbers only.
- Globally unique across Azure.
- No hyphens or special characters.

For example:
minetelemetryprod01
Valid.

Mine-Telemetry-Prod
Invalid.

The four storage services:

A. Blob Storage
Blob stands for Binary Large Object.
It is designed to store large amounts of unstructured data.

Examples:
- Images.
- Videos.
- CSV files.
- Application logs.
- Backups.
- Sensor data.
- Historical datasets.
It can be likened to a massive warehouse for digital objects.

Its structure:
Storage Account
- Container: equipment-data
 - excavator-001.csv
 - excavator-002.csv
 - equipment-video.mp4


The hierarchy is:
Storage Account → Container → Blob

Technical detail: traditional Blob Storage uses a flat namespace. Folder-like paths are often just part of the blob name. Hierarchical namespace, enabled for Azure Data Lake Storage Gen2, provides actual directory semantics.


B. Azure Files
Azure Files provides managed file shares in the cloud.

Assuming five engineers need access to the same maintenance documentation.
Instead of emailing files back and forth, they can access a shared file system.

It supports:
- SMB file shares.
- NFS file shares in supported configurations.
- Shared access from multiple machines.
- Hybrid environments through Azure File Sync.

Example: Engineering teams access shared maintenance documents and operational reports.


C. Queue Storage
Queue Storage holds messages that applications can process asynchronously.
This is particularly important for distributed systems.

Assume an excavator monitoring system detects abnormal engine temperature.
1. The monitoring application generates an alert.
2. It places a message in a queue.
3. A background processing service retrieves the message.
4. The service processes it and triggers the appropriate workflow.

Why use a queue?
Because the monitoring application doesn't need to wait for every downstream service to finish working.

This helps decouple systems and absorb temporary processing spikes.

D. Table Storage
Azure Table Storage is a NoSQL key-value store.
It stores structured, non-relational data in entities.

For example:
PartitionKey	     RowKey	           Equipment	           Status

Site-A	           EQ001	           Excavator	           Active
Site-A	           EQ002	           Bulldozer	           Maintenance
Site-B	           EQ003	           Drill	               Active

Two concepts matter:
- PartitionKey: Groups related entities and helps distribute data.
- RowKey: Uniquely identifies an entity within its partition.
Unlike a traditional relational database, Table Storage doesn't require a fixed relational schema.


Storage redundancy: what happens when things break?
Redundancy means maintaining additional copies of data to protect against infrastructure failures.
Azure provides several options.

The four major redundancy configurations
1. LRS: Locally Redundant Storage
Lowest-cost redundancy option.
- Maintains three synchronous copies of data within a single physical datacenter.
- Protects against certain hardware failures.
- Does not protect against loss of the entire datacenter.
Mining application: Non-critical temporary datasets where the company accepts the risk of losing the local datacenter.

2. ZRS: Zone-Redundant Storage
- Replicates data synchronously across three availability zones in the primary region.
- Protects against a failure affecting an individual availability zone.
- Does not provide geographic disaster recovery.
Mining application: Operational data requiring resilience against a datacenter or zone failure.

3. GRS: Geo-Redundant Storage
- Maintains three copies in the primary region.
- Asynchronously replicates data to a secondary region.
- Maintains three copies in that secondary region.
Mining application: Protecting important historical production records against regional disasters.

4. GZRS: Geo-Zone-Redundant Storage
- Uses zone redundancy in the primary region.
- Asynchronously replicates data to a secondary region.
- Maintains three copies in the secondary region.
Mining application: Important operational datasets requiring both availability-zone resilience and regional disaster recovery.

There are also two read-access variants:
- RA-GRS: Read access to the secondary region.
- RA-GZRS: Read access to the secondary region.

Without the read-access option, the secondary copy is not ordinarily available for direct application reads during normal operation.

Comparing them;

Configuration	    Local hardware failure	   Zone failure	                       Regional failure

LRS	              Yes	                       No	                                 No
ZRS	              Yes	                       Yes	                               No
GRS	              Yes	                       No guaranteed zone protection	     Yes
GZRS	            Yes	                       Yes	                               Yes

These are simplified protection characteristics, not guarantees against every possible failure.

Important distinction: Replication is not the same as backup.
If an application accidentally deletes important data, replication may faithfully replicate that deletion too.


Access tiers: how much should storing data cost?

Each Opoku Asare Group mine sites has:
- Equipment telemetry generated every second.
- Maintenance reports accessed weekly.
- Production records accessed occasionally.
- Historical datasets that haven't been touched in three years.

All this data cost the same to store?

Azure Blob Storage offers access tiers that let you optimize storage costs based on access patterns.

Frequent Access Section:
1. Hot
Highest storage cost.
Generally lowest access cost.
Data accessed frequently, such as active operational telemetry and application assets.

2. Cool
Lower storage cost.
Higher access costs than Hot.
Infrequently accessed data that needs to remain immediately available. Minimum recommended storage duration: 30 days.

3. Cold
Even lower storage cost
Higher access costs than Cool.
Rarely accessed data that still needs online availability. Minimum recommended storage duration: 90 days.



Long-term Retention Section:

1. Archive 
Lowest storage cost.
Highest retrieval cost and latency.
Long-term historical records. Data must be rehydrated before it can be read normally. Minimum recommended storage duration: 180 days.

Key: Archive is offline storage, to access it you need to bring it online first. This can take hours.

Mining example:

Dataset	                                    Suitable tier

Current equipment telemetry	                Hot
Recently completed maintenance reports	    Cool
Older production records	                  Cold
Long-term historical compliance records	    Archive


Data protection: replication is not backup
Explained further:

Concept	                    What it protects against

Replication	                Infrastructure and location failures
Backup	                    Accidental deletion, corruption and recovery needs
Soft delete	                Recovery of recently deleted data within its retention period

Azure Blob Storage supports several protection capabilities:
- Blob soft delete.
- Container soft delete.
- Blob versioning.
- Blob snapshots.
- Point-in-time restore, subject to configuration and supported account capabilities.
- Lifecycle management.

Why does this matter?
Suppose an engineer accidentally overwrites an important equipment calibration file.
With versioning enabled, previous versions can be retained and potentially restored.
Suppose somebody deletes a blob.
With soft delete enabled, it can be recovered within the configured retention period.
Suppose historical data is no longer frequently accessed.
Lifecycle management can automatically move eligible data between access tiers or delete it according to defined rules.

These are buttresses against human errors and rare hardware failures.


Storage security: who gets access?
A storage account can contain highly sensitive operational information.
This needs selective and intentional access to certain users and roles.
Azure provides multiple access-control mechanisms.

Mechanism	                     Purpose

Microsoft Entra ID	           Identity-based authentication
Azure RBAC	                   Controls what identities can do
Managed identities	           Allows Azure workloads to authenticate without storing credentials
SAS tokens	                   Grants limited, delegated access
Storage account keys	         Provides broad shared-key access
Network rules	                 Restricts which networks can access storage
Private endpoints	             Provides private connectivity through an Azure virtual network

For example:
- A monitoring application gets a managed identity.
- That identity receives only the necessary Blob Storage data permissions.
- An engineer gets access to relevant storage resources through RBAC.
- An external vendor receives narrowly scoped temporary access if required.

Security principle: least privilege.
You don't give someone full storage account access when they only need to read a particular dataset.



DAY 7 - Sunday 13th December, 2026

AZURE STORAGE SECURITY


It is given that Opoku Asare Group is a mining operator with three sites and a headquarters.
Each site generates:
- Equipment vibration readings.
- Temperature and pressure readings.
- Maintenance reports.
- Operational logs.
- Potentially sensitive engineering documents.
The focus of this topic is to protect the data from the wrong networks, devices and people accessing it.
It is also concerned about how data can be made available to the right systems without making it available to everybody.

1. Blob Storage vs Azure Files

Blob Storage
Object storage. Excellent for large quantities of unstructured data.

Azure Files
Managed file shares accessible through standard file-sharing protocols.

They can be differentiated in this way:
- Blob Storage is a warehouse for objects.
- Azure Files is a shared office filing cabinet.

Mining example	                               Appropriate service

Historical sensor readings	                   Blob Storage
Equipment images	                             Blob Storage
Archived operational logs	                     Blob Storage
Shared engineering documents	                 Azure Files
Shared application configuration files	       Azure Files

One important distinction: Blob Storage is not automatically a replacement for a traditional file server. Azure Files supports file-share semantics, while Blob Storage is object storage.

2. Shared Access Signatures (SAS)

Scenario:
An OT vendor needs to upload a diagnostic file to Opoku Asare Group's storage account.

It would be inappropriate to:
- Give the vendor the storage account key.
- Create a permanent account for the vendor.
- Give them unrestricted access to company data.
Instead, a Shared Access Signature (SAS) is issued to them.

A SAS is a token that grants limited access to a resource for a specified period.
It can be attributed to a temporary pass that is time-bound.

The company now controls:
1. Resource: Which blob, container or supported storage resource?
2. Permissions: Read, write, delete, list?
3. Duration: When does access expire?
4. Protocol: Require HTTPS.

For example;
OT vendor access policy:
- Resource - Diagnostic upload container.
- Permissions - Write only.
- Expiry - 2 hours.
- Protocol - HTTPS only.
Notice that the Principle of Least Privilege is applied.

There are three SAS types:

Type	                          Signing mechanism

User delegation SAS	            Microsoft Entra credentials
Service SAS	                    Storage account key
Account SAS	                    Storage account key


3. Storage firewall and network security
This is where the endpoints of the storage accounts are protected from attacks over and from the internet.

Azure Storage network controls help determine which networks can reach the storage endpoint.

Three concepts matter:
1. Storage Firewall
Restricts network access using permitted IP addresses, virtual networks and other supported rules.

2. Private Endpoint
Gives an Azure service a private IP address in your virtual network to access the storage service through Private Link.

3. Public Network Access
Controls whether the storage account's public endpoint can be reached at all.

Scenario;
Suppose:
- HQ applications need historical sensor data.
- Remote Site A uploads telemetry.
- An external OT vendor occasionally uploads diagnostics.
- The public internet should not have unrestricted access.
This design therefore should use private connectivity where practical, narrowly scoped access permissions and temporary vendor access.


4. Encryption
Two terms are essential:
Type	                        What it protects

Encryption at rest	          Stored data
Encryption in transit	        Data travelling between systems

- Encryption at rest
Data stored in Azure Storage is encrypted at rest by default using Microsoft-managed encryption keys. Customer-managed keys are an additional control for organisations requiring greater key-management control.

- Encryption in transit
Use HTTPS/TLS to protect data moving between clients and storage services.

For the Opoku Asare Group:
- Sensor telemetry should be transmitted over secure channels.
- Engineering reports should be encrypted while stored.
- Credentials and keys should never be hardcoded into application source code.


5. AzCopy

AzCopy is Microsoft's command-line utility for transferring data to, from and between Azure Storage accounts.

Typical operations include:
- Uploading files.
- Downloading files.
- Copying between storage locations.
- Synchronising directories.

Example:
</> Bash

azcopy copy \
  "./sensor-logs/*" \
  "https://storageaccount.blob.core.windows.net/telemetry?<SAS_TOKEN>" \
  --recursive=true

This illustrates uploading local sensor logs to a Blob container.
Notice the SAS token in the URL. Anyone obtaining that URL may gain the delegated access it provides.

Security Checklist
For Opoku Asare Group, the following baseline is established:

Control	                              Desired configuration

Anonymous blob access	                Disabled
Public network access	                Disabled where private connectivity is viable
Storage firewall	                    Default deny, explicit exceptions
Authorization	                        Entra ID and RBAC
Shared keys	                          Disabled where compatible
SAS	                                  Short-lived, least privilege
Encryption at rest	                  Enabled
Secure transfer	                      HTTPS required
Secrets	                              Never stored in source code
Monitoring	                          Access and authorization failures monitored