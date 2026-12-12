# Identity Brokerage: Microsoft Entra ID, Okta, and Jenkins

A hands-on identity brokerage lab connecting **Microsoft Entra ID**, **Okta**, and **Jenkins**. The intended authentication path uses Entra ID as the upstream identity provider, Okta as the identity broker, and Jenkins as the downstream application.

The lab uses **OpenID Connect (OIDC)** between Entra ID and Okta, and an Okta OIDC application integration for Jenkins. Jenkins is exposed over HTTPS using a local hostname and a certificate generated with `mkcert`. Docker and NGINX are used to run and expose the lab services.

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Objectives](#2-objectives)
- [3. Architecture](#3-architecture)
- [4. Technology Stack](#4-technology-stack)
- [5. Repository Structure](#5-repository-structure)
- [6. Prerequisites](#6-prerequisites)
- [7. Implementation Walkthrough](#7-implementation-walkthrough)
  - [Step 1: Prepare HTTPS for Jenkins](#step-1-prepare-https-for-jenkins)
  - [Step 2: Configure local hostname resolution](#step-2-configure-local-hostname-resolution)
  - [Step 3: Configure NGINX and container certificate trust](#step-3-configure-nginx-and-container-certificate-trust)
  - [Step 4: Build and start the Docker environment](#step-4-build-and-start-the-docker-environment)
  - [Step 5: Install Jenkins authentication plugins](#step-5-install-jenkins-authentication-plugins)
  - [Step 6: Register the application in Microsoft Entra ID](#step-6-register-the-application-in-microsoft-entra-id)
  - [Step 7: Configure Entra ID as an inbound OIDC identity provider in Okta](#step-7-configure-entra-id-as-an-inbound-oidc-identity-provider-in-okta)
  - [Step 8: Configure Okta identity-provider routing](#step-8-configure-okta-identity-provider-routing)
  - [Step 9: Create the Jenkins application integration in Okta](#step-9-create-the-jenkins-application-integration-in-okta)
  - [Step 10: Configure Jenkins OpenID Connect Security Realm](#step-10-configure-jenkins-openid-connect-security-realm)
  - [Step 11: Configure Role-Based Authorization Strategy in Jenkins](#step-11-configure-role-based-authorization-strategy-in-jenkins)
- [8. Identity Flow and Protocol Roles](#8-identity-flow-and-protocol-roles)
- [9. Validation Checklist](#9-validation-checklist)
- [10. Security Considerations](#10-security-considerations)
- [11. Troubleshooting Checks](#11-troubleshooting-checks)
- [12. Configuration Gaps to Complete](#12-configuration-gaps-to-complete)
- [13. Future Improvements](#13-future-improvements)
- [14. Author](#14-author)

---

## 1. Project Overview

Identity brokerage allows an organization to use one identity provider to authenticate users while another identity platform brokers access to applications.

In this lab:

1. Microsoft Entra ID is registered as an upstream OIDC identity provider.
2. Okta is configured to trust Entra ID as an inbound OIDC identity provider.
3. Okta routing rules determine when authentication should be directed to Entra ID.
4. Jenkins is registered in Okta as a downstream OIDC web application.
5. Jenkins is exposed at `https://jenkins.ib` using NGINX and a locally trusted HTTPS certificate.

The intended user journey is:

`User → Jenkins → Okta → Microsoft Entra ID → Okta → Jenkins`


## 2. Objectives

- Expose Jenkins through a local HTTPS endpoint.
- Generate a certificate for the Jenkins hostname using `mkcert`.
- Configure local hostname resolution for `jenkins.ib`.
- Configure NGINX as the HTTPS-facing reverse proxy.
- Ensure the Jenkins container trusts the local certificate authority where required.
- Deploy the lab services using Docker Compose.
- Install the Jenkins OIDC authentication and role-based authorization plugins.
- Register an application in Microsoft Entra ID for the upstream OIDC relationship.
- Create Entra application roles and assign users to those roles.
- Configure Entra ID as an inbound OIDC identity provider in Okta.
- Configure an Okta identity-provider routing rule.
- Create an OIDC web application integration in Okta for Jenkins.

## 3. Architecture

### 3.1 Logical architecture

```mermaid
flowchart LR
    USER["User / Browser"]

    subgraph LAB["Local lab environment"]
        NGINX["NGINX reverse proxy<br/>HTTPS"]
        JENKINS["Jenkins<br/>OIDC client / relying application"]
        TRUST["mkcert local CA<br/>certificate trust"]
        NGINX --> JENKINS
        TRUST -. "TLS trust" .-> NGINX
        TRUST -. "Container trust setup" .-> JENKINS
    end

    subgraph BROKER["Identity broker"]
        OKTA["Okta<br/>Identity Broker"]
        ROUTE["Identity Provider<br/>Routing Rule"]
        OKTA --- ROUTE
    end

    ENTRA["Microsoft Entra ID<br/>Upstream OIDC Identity Provider"]

    USER -->|"https://jenkins.ib"| NGINX
    JENKINS <-->|"OIDC authentication"| OKTA
    OKTA <-->|"Inbound OIDC federation"| ENTRA
```

### 3.2 Intended authentication journey

```mermaid
sequenceDiagram
    actor User
    participant Jenkins
    participant Okta
    participant Entra as Microsoft Entra ID

    User->>Jenkins: Open https://jenkins.ib
    Jenkins-->>User: Redirect to Okta for authentication
    User->>Okta: Start sign-in
    Okta->>Okta: Evaluate identity-provider routing rule
    Okta-->>User: Redirect to Entra ID
    User->>Entra: Authenticate
    Entra-->>Okta: Return OIDC authentication response
    Okta->>Okta: Resolve or provision the Okta user
    Okta-->>Jenkins: Complete downstream OIDC sign-in
    Jenkins-->>User: Establish authenticated session
```


### 3.3 Component responsibilities

| Component | Responsibility |
|---|---|
| Microsoft Entra ID | Upstream OIDC identity provider; contains the registered application, app roles, and user assignments |
| Okta | Identity broker; trusts Entra ID as an inbound OIDC IdP, applies routing rules, and exposes the downstream Jenkins application |
| Jenkins | Downstream application; intended to authenticate through Okta using OIDC |
| Jenkins OIDC authentication plugin | Provides OIDC authentication integration in Jenkins |
| Jenkins Role-Based Strategy plugin | Provides role-based authorization capabilities in Jenkins |
| NGINX | Reverse proxy for the Jenkins HTTPS endpoint |
| mkcert | Creates a locally trusted certificate for `jenkins.ib` |
| Docker Compose | Starts the containerized lab environment |

## 4. Technology Stack

| Technology | Role |
|---|---|
| Microsoft Entra ID | Upstream identity provider |
| OpenID Connect (OIDC) | Federation protocol between Entra ID and Okta, and intended downstream authentication protocol for Jenkins |
| Okta | Identity broker and downstream application integration platform |
| Jenkins | Application protected by federated authentication |
| OIDC Authentication plugin | Jenkins authentication integration |
| Role-Based Strategy plugin | Jenkins role-based authorization |
| NGINX | Reverse proxy |
| Docker / Docker Compose | Container deployment |
| mkcert | Local certificate generation |
| Linux `/etc/hosts` | Local hostname resolution |
| TLS/HTTPS | Protects browser access to the Jenkins endpoint |


## 6. Prerequisites

- Linux host.
- Docker Engine and Docker Compose plugin.
- `mkcert`.
- `libnss3-tools` where required by the local browser trust-store setup.
- NGINX configuration for the Jenkins hostname.
- Docker Compose YAML defining the services.
- Jenkins Dockerfile for the container certificate trust configuration.
- Access to Microsoft Entra admin center.
- Access to Okta Admin Console.
- A Jenkins instance that can be reached through the configured HTTPS hostname.

Install the host utilities on a Debian/Ubuntu-based system if they are not already installed:

```bash
sudo apt update
sudo apt install -y libnss3-tools curl
```

Install `mkcert` using the package source appropriate for your Linux distribution, then confirm it is available:

```bash
mkcert -version
```

## 7. Implementation Walkthrough

### Step 1: Prepare HTTPS for Jenkins

Generate a certificate and private key for the lab hostname:

```bash
mkcert -cert-file lab.crt -key-file lab.key jenkins.ib
```

The command creates:

- `lab.crt` — the certificate for `jenkins.ib`.
- `lab.key` — the corresponding private key.

Keep `lab.key` private. Do not commit it to GitHub.

### Step 2: Configure local hostname resolution

Edit the host's `/etc/hosts` file:

```bash
sudo nano /etc/hosts
```

Add:

```text
127.0.0.1    jenkins.ib
```

Save the file. The local machine should now resolve `jenkins.ib` to loopback.

The intended Jenkins URL is:

`https://jenkins.ib`

### Step 3: Configure NGINX and container certificate trust

#### NGINX configuration

1. Create an `nginx` directory in the Docker project directory if it does not already exist.
2. Place the `nginx.conf` file in that directory.
3. Ensure the configuration routes requests for `jenkins.ib` to the Jenkins service.
4. Ensure the TLS certificate and key paths in the NGINX configuration match the actual mounted paths used by the deployment.

#### Configure certificate trust inside Jenkins

The host browser may trust the mkcert certificate authority, but containers do not automatically inherit the host's certificate trust.

1. Create a `jenkins` directory in the project directory.
2. Locate the mkcert CA directory:

   ```bash
   mkcert -CAROOT
   ```

3. Locate `rootCA.pem` in the directory returned by the command.
4. Copy `rootCA.pem` into the `jenkins` directory.
5. Create or update the Jenkins `Dockerfile` so that the CA certificate is added to the container trust store.
6. Ensure the Docker Compose configuration builds Jenkins using this Dockerfile.


### Step 4: Build and start the Docker environment

The YAML file is placed in the project root and used to start the lab.

From the directory containing the Compose file, run:

```bash
docker compose up -d
```

Check the service status:

```bash
docker compose ps
```

Inspect logs if a service does not start:

```bash
docker compose logs
```

Use the actual Compose file as the source of truth.

### Step 5: Install Jenkins authentication plugins

1. Open Jenkins at `https://jenkins.ib`.
2. Sign in to Jenkins with an administrator account.
3. Open the Jenkins plugin management page.
4. Install the OIDC authentication plugin.
5. Install the Role-Based Strategy plugin.
6. Restart Jenkins after the plugins have been installed.

The OIDC plugin is intended to provide the authentication integration. The Role-Based Strategy plugin provides role-based authorization capabilities. Installing the plugins alone does not complete the identity provider configuration; the Jenkins OIDC settings must also be configured and tested.

### Step 6: Register the application in Microsoft Entra ID

1. Sign in to the Microsoft Entra admin center.
2. Navigate to **Identity → Applications → App registrations**.
3. Select **New registration**.
4. Enter the application name:

   `Okta-Identity-Broker`

5. Under supported account types, select:

   `Accounts in this organizational directory only (Single tenant)`

6. Under Redirect URI, select **Web**.
7. Enter the Okta OIDC callback URL.


   ```text
   https://<your-okta-domain>/oauth2/v1/authorize/callback
   ```

   Replace `<your-okta-domain>` with the actual Okta organization domain and confirm the callback URL expected by the Okta identity-provider configuration.

8. Select **Register**.

#### Create users and application roles

1. Create or identify the Entra users required for the lab.
2. Open the newly registered app under **App registrations**.
3. Navigate to **App roles**.
4. Create the application roles required by the implementation.
5. Open the corresponding **Enterprise application**.
6. Navigate to **Users and groups**.
7. Select **Add user/group**.
8. Select the user or group.
9. Select the application role to assign.
10. Submit the assignment.

#### Record the application identifiers

Return to the app registration's **Overview** page and record:

- Application (client) ID.
- Directory (tenant) ID.

These values are used when configuring Entra ID as an inbound OIDC identity provider in Okta.

Do not publish the client secret or other credentials. Store secrets in a secure secret store or protected local configuration.

### Step 7: Configure Entra ID as an inbound OIDC identity provider in Okta

1. Sign in to the Okta Admin Console.
2. Navigate to **Security → Identity Providers**.
3. Select **Add Identity Provider**.
4. Choose **OpenID Connect IDP**.
5. Configure the identity provider.

| Setting | Value |
|---|---|
| Name | `Entra ID` |
| Client ID | Entra application client ID |
| Client Secret | Entra application client secret |
| Scopes | `openid profile email groups` |
| Issuer | `https://login.microsoftonline.com/<Entra-Tenant-ID>/v2.0` |
| Authorization endpoint | `https://login.microsoftonline.com/<Entra-Tenant-ID>/oauth2/v2.0/authorize` |
| Token endpoint | `https://login.microsoftonline.com/<Entra-Tenant-ID>/oauth2/v2.0/token` |
| JWKS endpoint | `https://login.microsoftonline.com/<Entra-Tenant-ID>/discovery/v2.0/keys` |

Replace `<Entra-Tenant-ID>` with the actual Entra tenant ID.

6. Set **IdP Username** to the chosen incoming identity value:
   - `idpuser.email`, or
   - `idpuser.subject`.
7. Set **Match against** to **Okta Username**, or enable Just-In-Time (JIT) provisioning if the lab is intended to create users who do not already exist in Okta.
8. Save the identity provider.

**Important:** The implementatioin.md list `groups` as a requested scope. Whether group claims are returned depends on the Entra application configuration and token/claim setup. Confirm the actual claims received by Okta rather than assuming the scope alone guarantees group information.

### Step 8: Configure Okta identity-provider routing

1. In Okta Admin Console, navigate to **Security → Identity Providers → Routing Rules**.
2. Select **Add Routing Rule**.
3. Set the rule name to:

   `Route-to-EntraID`

4. Define the routing conditions. The implementation.md give examples:
   - Route users whose email domain matches the organization's domain.
   - Route all users accessing the Jenkins application.
5. Set the action to:

   **Use Identity Provider → Entra ID**

6. Activate the rule.

The routing condition should be narrow enough to send only the intended sign-in traffic to Entra ID. Confirm the rule priority and behavior if other routing rules exist.

### Step 9: Create the Jenkins application integration in Okta

1. In Okta Admin Console, navigate to **Applications → Applications**.
2. Select **Create App Integration**.
3. Choose **OIDC - OpenID Connect**.
4. Select **Web Application**.
5. Configure the integration.

| Setting | Value |
|---|---|
| App Integration Name | `Jenkins-okta-entra` |
| Sign-in redirect URI | `https://jenkins.ib/securityRealm/finishLogin` |
| Sign-out redirect URI | `https://jenkins.ib/logout` |

6. Save the application integration.
7. Record the client ID and client secret generated by Okta.
8. Keep the client secret secure. It will be required when completing the Jenkins OIDC configuration.

### Step 10: Configure Jenkins OpenID Connect Security Realm


1. In Jenkins, navigate to **Manage Jenkins → Security**.
2. Under **Security Realm**, select **OpenID Connect**.
3. Configure the following values:

   | Jenkins Field | Setting / Value |
   |---|---|
   | Client ID | *(Paste copied Application ID)* |
   | Client Secret | *(Paste copied Client Secret Value)* |
   | Well-known configuration Endpoint | `paste your wellknown endpoint` |
   | Username field name | `preferred_username` |
   | Full name field name | `name` |
   | Email field name | `email` |
   | Groups field name | `groups` |

4. Click **Save**.

### Step 11: Configure Role-Based Authorization Strategy in Jenkins

1. Go to **Manage Jenkins → Security**.
2. Under **Authorization**, select **Role-Based Strategy** and save.
3. Navigate to **Manage Jenkins → Manage and Assign Roles → Manage Roles**.
4. Create roles matching okta group values (e.g., create an `admin` role with Global Admin permissions).
5. Go to **Assign Roles**.
6. Under **Global Roles**, click **Add user or group**, type the okta group value (`jenkins-admin`), and assign it the `admin` permission checkbox.
7. Click **Save**.


## 8. Identity Flow and Protocol Roles

| Connection | Protocol | Role |
|---|---|---|
| Jenkins to Okta | OIDC (intended downstream application integration) | Okta authenticates users for Jenkins |
| Okta to Entra ID | OIDC | Entra ID acts as the upstream identity provider |
| User to Jenkins | HTTPS | Protects browser communication with Jenkins |
| NGINX to Jenkins | Reverse proxy connection | Routes requests to the Jenkins service; exact upstream transport is defined in NGINX configuration |

### Identity brokerage model

```text
                 Upstream identity
              Microsoft Entra ID
                      |
                      | OIDC
                      v
                 Okta Identity
                   Broker
                      |
                      | OIDC
                      v
                    Jenkins
              Downstream application
```

The distinction is important: Entra ID authenticates the user upstream; Okta brokers that identity to the downstream Jenkins application.

## 9. Validation Checklist

Use this checklist to validate the deployed environment and record the actual results.

| Area | Validation | Expected result |
|---|---|---|
| Local DNS | Resolve `jenkins.ib` from the host | Resolves to the configured local address |
| HTTPS certificate | Open `https://jenkins.ib` in the browser | Browser trusts the certificate |
| Reverse proxy | Access Jenkins through `jenkins.ib` | NGINX routes the request to Jenkins |
| Container certificate trust | Verify required HTTPS connections from Jenkins | Container trusts the required CA certificate |
| Jenkins plugins | Review installed plugins | OIDC authentication and Role-Based Strategy plugins are installed |
| Entra app registration | Review the application overview | Client ID and tenant ID are available |
| Entra app roles | Review app roles and enterprise application assignments | Intended users/groups have the intended role assignments |
| Okta inbound IdP | Review the Entra ID identity provider configuration | OIDC endpoints and client details are configured |
| Okta routing | Trigger sign-in matching the routing condition | Okta routes authentication to Entra ID |
| Okta downstream app | Review the Jenkins OIDC application integration | Redirect and sign-out URIs match Jenkins |
| End-to-end authentication | Sign in to Jenkins through the configured broker flow | User returns to Jenkins authenticated |
| Authorization | Test users with different assigned roles/groups | Jenkins grants only the intended application permissions |


## 10. Security Considerations

- **TLS private key:** Keep `lab.key` outside version control and restrict access to it.
- **mkcert root CA:** Do not distribute or commit `rootCA-key.pem`. Only the public CA certificate should be copied where trust configuration requires it.
- **Entra client secret:** Treat the Entra application client secret as a credential. Do not include it in README files, screenshots, Dockerfiles, or committed environment files.
- **Okta client secret:** Protect the downstream Jenkins application's client secret and store it outside source control.
- **Application assignments:** Assign only the intended users and groups to Entra application roles.
- **Routing rules:** Use explicit routing conditions. Avoid routing a broader population to an upstream identity provider unintentionally.
- **JIT provisioning:** If enabled, define how newly created Okta users are governed and deprovisioned.
- **Group claims:** Verify the actual group/role claims and their mappings. Do not assume a requested OIDC scope automatically provides the desired authorization data.
- **Jenkins authorization:** Authentication and authorization are separate. Configure Jenkins roles deliberately and validate effective permissions for each test user.
- **Container trust:** Add only the public CA certificate needed for trust. Never copy private CA keys into containers.
- **Repository review:** Scan the repository and screenshots for secrets, private keys, tokens, tenant-specific sensitive values, and personal information before publishing.

## 11. Troubleshooting Checks

The following are general diagnostic checks, not claims that these problems occurred during the lab.

| Symptom | Checks |
|---|---|
| `jenkins.ib` does not resolve | Confirm the `/etc/hosts` entry and hostname spelling |
| Browser reports a certificate warning | Confirm the certificate includes `jenkins.ib` and the mkcert CA is trusted by the browser |
| Jenkins container cannot establish a trusted HTTPS connection | Confirm the public `rootCA.pem` is installed in the container trust store and the image was rebuilt |
| Jenkins is not reachable through NGINX | Check the NGINX configuration, service name, upstream port, container network, and service logs |
| Okta cannot use Entra as an inbound IdP | Verify the Entra client ID/secret, tenant ID, issuer, authorization endpoint, token endpoint, and JWKS endpoint |
| Entra sign-in returns to an unexpected URL | Verify the redirect URI registered in Entra matches the callback URL expected by Okta |
| Okta does not route the user to Entra | Check routing rule activation, priority, and conditions |
| User can authenticate upstream but cannot access Jenkins | Check Okta user matching/JIT settings, downstream app assignment, Jenkins OIDC configuration, and redirect URI |
| User signs in but receives incorrect Jenkins permissions | Inspect the claims received by Jenkins and the role/group mapping in Jenkins |


## 14. Author

**Yusuf Isiaq**

- GitHub: [github.com/yusufisiaqcyber](https://github.com/yusufisiaqcyber)
- LinkedIn: [linkedin.com/in/cybernuggetz](https://www.linkedin.com/in/cybernuggetz/)

---

This project is licensed under the MIT License - see the LICENSE file for details.# Identity-Brokerage-EntraID-Okta-Jenkins
