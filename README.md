## 🧱 Architecture Overview

### Secure Access Management Overview Architecture Diagram
![VPC network Infrastructure of production solution design](./diagram/secure-access-mgmt.png)

## 🛡️ Secure Access Management via AWS Systems Manager (SSM)

This architecture implements a secure, bastion-less access model for EC2 instances using AWS Systems Manager Session Manager.

* **Zero-Inbound Access:** Connect securely to EC2 instances in private subnets without opening any inbound ports or using traditional SSH.
* **No Long-Lived Credentials:** Eliminates the need to generate, rotate, or manage static SSH keys, relying entirely on IAM-based authentication and authorization.
* **Bastion-Less Architecture:** Removes the operational overhead and security vulnerabilities associated with provisioning and maintaining public-facing jump hosts.
* **Private AWS Backbone Routing:** Utilizes AWS PrivateLink (VPC Interface Endpoints) to ensure all session traffic routes securely over the AWS backbone network, completely bypassing the public internet.

---