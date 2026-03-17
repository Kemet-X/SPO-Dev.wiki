**Below is a fully detailed, end‑to‑end, step‑by‑step walkthrough**
# Step1: Create a new Azure (Entra ID) application
	1. Sign in to https://entra.microsoft.com
	2. Go to Identity → Applications → App registrations
	3. Click + New registration
	4. Fill in: 
		○ Name: SP-SPA-SitesSelected-Repro
		○ Supported account types: ✅ Accounts in this organizational directory only (Single tenant)
		○ Redirect URI: 
			§ Platform: Single-page application (SPA)
			§ URI: http://localhost:3000
			
	5. Click Register
	6. From the Overview page, copy and save: 
		○ Application (client) ID
		○ Directory (tenant) ID

# Step2: Set the app authentication type to SPA

	1. In the app registration, go to Authentication
	2. Under Platform configurations, confirm Single-page application exists
	3. Ensure: 
		○ ✅ Authorization code flow with PKCE (default for SPA)
		○ ❌ Do NOT create a client secret (SPAs must be public clients)
	4. Under Advanced settings: 
		○ ✅ Allow public client flows → Yes
This ensures the app can perform interactive OAuth 2.0 + PKCE login.
[[learn.microsoft.com]](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-spa-app-configuration)
# Step3: Assign SharePoint REST API delegated permissions
	1. Go to API permissions → Add a permission
	2. Select SharePoint
	3. Choose Delegated permissions
	4. Add: 
		○ ✅ AllSites.Read (or equivalent read permission)
	5. Click Add permissions
	6. Click Grant admin consent
✅ This permission applies to SharePoint REST (_api), not Graph.

# Step4: Assign Microsoft Graph delegated permissions
	1. In API permissions → Add a permission
	2. Select Microsoft Graph
	3. Choose Delegated permissions
	4. Add: 
		○ ✅ Mail.Send
		○ ✅ User.Read.All
	5. Click Add permissions
	6. Click Grant admin consent
These permissions are unrelated to SharePoint lists but are part of your repro.
[learn.microsoft.com]

# Step5: Create a SharePoint site and a custom list
	1. Go to https://.sharepoint.com
	2. Create a new Team site 
		○ Example URL: https://contoso.sharepoint.com/sites/SitesSelectedTest
	3. Inside the site: 
		○ Go to Site contents
		○ Create a new List
		○ Name it: TestList
At this point, the site contains:
	• User Information List (system)
	• TestList (custom)
✅ Confirm both exist in the UI.

# Step6: Assign the site to the app using Sites.Selected
	_**Important:**_ Sites.Selected does nothing by itself. You must explicitly grant the site permission.
## 6.1 Add Sites.Selected (Application permission)
	1. Go to API permissions
	2. Add Microsoft Graph → Application permissions
	3. Add: 
		○ ✅ Sites.Selected
	4. Grant admin consent
## 6.2 Grant the app access to the specific site
	1. Get the Site ID: GET https://graph.microsoft.com/v1.0/sites/contoso.sharepoint.com:/sites/SitesSelectedTest
	2. Use Graph Explorer (or Postman) with an admin token
	3. Call: POST https://graph.microsoft.com/v1.0/sites/{site-id}/permissions
	4. Body: {"roles": ["read"],"grantedToIdentities": [{"application": {"id": "<APPLICATION_ID>","displayName": "SP-SPA-SitesSelected-Repro"}}]}
✅ The app now has read access to this site — but only through APIs that support Sites.Selected.

# Step7: test with SPA MSAL
	1. Create a folder with structure index.html & app.js 
	2. The content of the files can be found in PKCE folder
	3. Open CMD and write **npx serve -l 3000** to run the server
✅ Run it
From the folder:
`Shellnpx serve -l 3000` 
Then open:
http://localhost:3000 and a pop-up with authentication so the test user can login

Code files can be found in this [path](https://github.com/Kemet-X/SPO-Dev/tree/main/pkce-test)
