DAY 1 - Monday 7th December, 2026.

MY FICTIONAL MINING OPERATOR NAMED OPOKU ASARE GROUP.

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
   
3. Rachel forgets her password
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

Suppose Opoku Asare Group hires an cybersecurity consultant.

The consultant needs access to:
- A specific SharePoint folder.
- A particular application.
- A security project workspace.

The consultant is not an employee, so the best thing to do is to invite them in as a Guest User.

Putting everything together: the CloudForge scenario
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


Headquartersh Admininstrator:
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

