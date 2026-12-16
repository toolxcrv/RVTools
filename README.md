# RVTools

Download latest version from Releases:       
https://github.com/rvnex/RVTools/releases/tag/v4.8.2

## Introduction

RVTools is a Windows-based reporting and inventory utility for VMware vSphere environments. It connects to VMware vCenter Server or individual ESXi hosts and collects detailed information about virtual infrastructure, including virtual machines, hosts, datastores, networks, resource pools, clusters, and virtual machine hardware. The collected data is presented in an Excel-compatible workbook, allowing virtualization administrators to analyze infrastructure configurations, identify resource allocation issues, and prepare operational reports.

The application uses VMware vSphere APIs to retrieve configuration and inventory information. After connecting to a vCenter Server or ESXi host with appropriate credentials, RVTools queries the managed environment and organizes the results into separate worksheets. Each worksheet focuses on a specific infrastructure component, making it easier to inspect large virtual environments without manually navigating multiple vSphere Client views.

RVTools provides information about virtual machine CPU and memory allocation, provisioned and consumed storage, virtual disk configuration, network adapters, VMware Tools status, snapshots, and resource utilization. It also includes dedicated views for ESXi hosts, clusters, datastores, distributed switches, port groups, and other vSphere objects. These reports help administrators understand infrastructure dependencies and maintain an accurate virtual machine inventory.

Typical use cases include VMware environment audits, capacity planning, infrastructure migrations, troubleshooting, and configuration reviews. Administrators can export inventory data, apply spreadsheet filters, compare configurations, and identify virtual machines with outdated tools, excessive snapshots, or unusual resource allocations.

By consolidating vSphere inventory information into structured reports, RVTools simplifies routine VMware administration and provides a practical foundation for infrastructure analysis and operational planning.

## How to Connect to VMware vCenter and Generate RVTools Reports

To generate a VMware infrastructure report, launch RVTools on a Windows workstation that can communicate with the target vCenter Server or ESXi host. Enter the server address and authentication credentials in the connection dialog. Use an account with sufficient read permissions to access the inventory objects and configuration properties required for reporting. For centralized environments, connecting to vCenter Server is generally preferable because it provides visibility into the managed clusters, hosts, virtual machines, and datastores.

After establishing the connection, RVTools retrieves inventory information through the vSphere API. The results are organized into worksheets representing different infrastructure components. Common views include vInfo for virtual machine inventory, vCPU for processor configuration, vMemory for memory allocation, vDisk for virtual disks, vNetwork for network adapters, vHost for ESXi hosts, and vDatastore for storage information.

Additional worksheets provide details about snapshots, VMware Tools, resource pools, clusters, distributed switches, and other vSphere objects. Administrators can switch between these views to investigate specific configuration areas. For example, the vDisk worksheet helps identify virtual machines with large provisioned disks, while vTools provides information about VMware Tools installation and version status

Use the export functionality to save the collected information in an Excel-compatible format. The resulting workbook can be filtered, sorted, and shared with infrastructure teams. For repeatable reporting, use consistent connection targets and collection procedures. If inventory data appears incomplete, verify account permissions, vCenter connectivity, API availability, and the scope of the selected connection.

---

### Key Features

| Feature                      | Description                                              |
|-----------------------------|----------------------------------------------------------|
| Full Inventory           | VMs, Hosts, Clusters, Datastores, Networks and more      |
| Detailed Information     | CPU, Memory, Disks, Snapshots, VMware Tools, etc.        |
| Easy Export              | Export all data to Excel (.xlsx) or CSV                  |
| Health Checks            | Quickly find misconfigurations and potential issues      |
| Fast & Lightweight       | No agents required, very low resource usage              |
| Read-only                | Safe to use — does not make any changes to the environment |
| Completely Free          | No license, no registration, no limitations              |

---

### What Information Does It Collect?

RVTools shows data across many tabs, including:

- **vInfo** — General VM information  
- **vCPU** — CPU configuration and usage  
- **vMemory** — Memory settings and consumption  
- **vDisk** — Virtual disks details  
- **vPartition** — Guest partitions  
- **vNetwork** — Network adapters and settings  
- **vSnapshot** — Snapshot information  
- **vTools** — VMware Tools status  
- **vHost** — ESXi host details  
- **vCluster** — Cluster configuration  
- **vDatastore** — Datastore information  
- And many more...

---

### Why Use RVTools?

- Extremely useful for **audits** and **documentation**
- Great for **capacity planning**
- Helps find **orphaned VMs**, old snapshots, and misconfigurations
- Perfect for preparing migration or upgrade projects
- Widely used by VMware administrators worldwide for over 15 years

---

### System Requirements

- Windows operating system
- .NET Framework 4.7.2 or higher
- Access to vCenter Server or ESXi host (read-only credentials are enough)

Supported environments: **vSphere 5.x → 8.0**

---

### How to Use

1. Install RVTools
2. Launch the application
3. Go to **File → Connect to vCenter / ESXi**
4. Enter server address and credentials
5. Wait for the data collection
6. Explore the tabs or export everything to Excel
