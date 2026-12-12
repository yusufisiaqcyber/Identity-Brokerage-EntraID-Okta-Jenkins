#### This lab set up Identity Brokerage using entra ID-okta-jenkins####

# THe client will be running over https so we first set up the certificate ##


a, run "mkcert -cert-file lab.crt -key-file lab.key jenkins.ib" to set up the certificate

b, map the custom domain in the /etc/hosts file by adding this lines 

		127.0.0.1	jenkins.ib


e, paste the nginx.conf file under the nginx directory created from the directory the docker is running.

 	## while the browser will trust the Certficate, the container will not do so by default, we have to make it ##

f, in the directory, create a folder named jenkins. create the Dockerfile and then, copy the rootCA.pem into this folder

g, the root certificate can be find by running

			mkcert -CAROOT

h, set up the dockerfile inside the jenkins folder.

j, set up the yml file in the folder root  and spin up.


h, install oic-auth and role based stretegy plugin and restart the docker

i, 	Step 1.1: Register the Application in Entra ID

    Log into Microsoft Entra Admin Center.

    Navigate to Identity → Applications → App registrations → New registration.

    Name: Okta-Identity-Broker.

    Supported account types: Accounts in this organizational directory only (Single tenant).

    Redirect URI: Select Web. Enter Okta’s OIDC callback URL:
    	https://.okta.com/oauth2/v1/authorize/callback

    Click Register.


 create users and under the new app, create app roles. the app roles can be created by selecting app regsitration
	 and an app roles will be in the dropdown.

k, navigate to enterprise app just below the app registration, select the client, click users and groups, click add user/group, under the user
	click none selected, search the user you want to add to the role, select user, click none selected under select a role, click assign.
l, navigate back to app registration, select app, clickon overview, copy application Id and tenant ID, 



Step 2.1: Add Entra ID as an Inbound OIDC IdP in Okta

    Log into Okta Admin Console.

    Navigate to Security → Identity Providers → Add Identity Provider.

    Choose OpenID Connect IDP.

    Configure the parameters:

        Name: Entra ID

        Client ID: <Entra-Application-Client-ID>

        Client Secret: <Entra-Client-Secret-Value>

        Scopes: openid profile email groups

        Issuer: https://login.microsoftonline.com/<Entra-Tenant-ID>/v2.0

        Authorization endpoint: https://login.microsoftonline.com/<Entra-Tenant-ID>/oauth2/v2.0/authorize

        Token endpoint: https://login.microsoftonline.com/<Entra-Tenant-ID>/oauth2/v2.0/token

        JWKS endpoint: https://login.microsoftonline.com/<Entra-Tenant-ID>/discovery/v2.0/keys

    Set IdP Username to idpuser.email or idpuser.subject.

    Set Match against to Okta Username (or enable JIT / Just-In-Time Provisioning if users don't exist in Okta yet).

    Save the Identity Provider.


Step 2.2: Set Up IdP Routing Rules

    In Okta, go to Security → Identity Providers → Routing Rules.

    Click Add Routing Rule.

    Name it Route-to-EntraID.

    Define conditions (e.g., if domain equals yourdomain.com or for all users accessing the Jenkins app).

    Set action: Use Identity Provider → Entra ID.

    Activate the rule.





Step 2.3: Create the Jenkins Downstream App Integration in OktaIn Okta, navigate to Applications → Applications → Create App Integration.  

In Okta, navigate to Applications → Applications → Create App Integration.  
Choose OIDC - OpenID Connect → Web Application.  

Configure settings:App Integration Name: Jenkins-okta-entra redirect URIs: https://jenkins.ib/securityRealm/finishLogin
Sign-out redirect URIs: https://jenkins.ib/logout

Step 3: Federating the User with appropriate permissions in Jenkins.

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

Step 3.2: Configure Role-Based Authorization Strategy in Jenkins

1. Go to **Manage Jenkins → Security**.
2. Under **Authorization**, select **Role-Based Strategy** and save.
3. Navigate to **Manage Jenkins → Manage and Assign Roles → Manage Roles**.
4. Create roles matching okta group values (e.g., create an `admin` role with Global Admin permissions).
5. Go to **Assign Roles**.
6. Under **Global Roles**, click **Add user or group**, type the okta group value (`jenkins-admin`), and assign it the `admin` permission checkbox.
7. Click **Save**.

save application. The setup is complete and user should be able to login.


