## Setting Up Office 365 / Azure Ad Federation Using a PowerShell Script.

This wiki explains how to federate an Office 365 (Microsoft 365) / Azure AD domain with an external identity provider (commonly AD FS or a SAML IdP) using PowerShell. It covers prerequisites, a reusable script outline, step-by-step actions, verification, rollback, and common troubleshooting notes.

> [!NOTE]
> Make sign-in for users in `yourdomain.com` redirect to your on-premises IdP (SSO) instead of Azure AD handling credentials.

### Prerequisites
- Global administrator account for the Microsoft 365 tenant.
- MSOnline (Azure AD) PowerShell module installed (or the newer AzureAD/AzureADPreview where appropriate). You’ll typically use the Windows Azure Active Directory Module / MSOnline for these federation cmdlets.
- A working IdP configured and reachable (AD FS, Okta, PingFederate, etc.). If using AD FS you must have AD FS installed and a certificate for the federation service name.
- The IdP’s metadata URL (federationmetadata.xml) or the sign-in, sign-out endpoints and the signing certificate exported in .cer format.
- DNS for the domain verified in Azure AD (domain must already be added and verified).

### Steps to configure Federation authentication under an email domain in azure/O365.
1. Connect to Azure AD via PowerShell.

```Powershell
# Run PowerShell as Administrator

Install-Module MSOnline -Force   # if not already installed
Import-Module MSOnline
$cred = Get-Credential           # enter tenant global admin
Connect-MsolService -Credential $cred

```
> [!NOTE]
> Why: `Connect-MsolService` authenticates your PowerShell session so you can run federation cmdlets (Get/Set/Convert).

2. Verify the domain is present and currently “Managed” (not already federated).

```Powershell
# Run PowerShell as Administrator

Get-MsolDomain -DomainName yourdomain.com
# or show federation settings if present
Get-MsolDomainFederationSettings -DomainName yourdomain.com

```
> [!NOTE]
> - If Authentication is Managed, you can convert to federated.
> - If already Federated, review existing settings before changing.

3. Gather IdP endpoints + signing certificate (or federation metadata).
   - MetadataExchangeUri (federation metadata, e.g. https://adfs.company.com/federationmetadata/2007-06/federationmetadata.xml) or explicit values below.
   - PassiveLogOnUri — browser (ws-fed or SAML) sign-in endpoint (redirect target for interactive logins).
   - ActiveLogOnUri — endpoint for active clients (legacy WS-Trust/active scenarios).
   - LogOffUri — logout endpoint for IdP.
   - SigningCertificate — public cert used to sign tokens (PEM/base64 or .cer contents).
   - IssuerUri — unique issuer identifier of the IdP (relying party trust identifier).
   - PreferredAuthenticationProtocol — `SAMLP` (SAML 2.0) or `WsFed` / WsTrust depending on IdP.

4. Run a PowerShell script that sets the domain federation settings (Set-MsolDomainAuthentication or Convert-MsolDomainToFederated).
   - Use this when you want to explicitly set the federation endpoints and certificate. (Alternatively, `Convert-MsolDomainToFederated` can be used if you have an AD FS environment and want a simplified conversion process.

```Powershell
# Run PowerShell as Administrator

# Variables — edit for your environment
$DomainName = "yourdomain.com"
$FederationBrandName = "YourCompany SSO"
$MetadataExchangeUri = "https://adfs.yourcompany.com/federationmetadata/2007-06/federationmetadata.xml"
$PassiveLogOnUri = "https://adfs.yourcompany.com/adfs/ls/"
$ActiveLogOnUri = "https://adfs.yourcompany.com/adfs/services/trust"
$LogOffUri = "https://adfs.yourcompany.com/adfs/ls/?wa=wsignout1.0"
$IssuerUri = "http://adfs.yourcompany.com/adfs/services/trust"
$PreferredAuthenticationProtocol = "SAMLP"   # or "WsFed"
$SigningCertificate = Get-Content "C:\certs\adfs-signing.cer" -Raw

# Connect first (assumes Connect-MsolService already run)
Set-MsolDomainAuthentication `
  -DomainName $DomainName `
  -FederationBrandName $FederationBrandName `
  -Authentication Federated `
  -MetadataExchangeUri $MetadataExchangeUri `
  -PassiveLogOnUri $PassiveLogOnUri `
  -ActiveLogOnUri $ActiveLogOnUri `
  -SigningCertificate $SigningCertificate `
  -IssuerUri $IssuerUri `
  -LogOffUri $LogOffUri `
  -PreferredAuthenticationProtocol $PreferredAuthenticationProtocol

```
5. Verify federation is active and test an SSO sign-in with a test user.

    1. Check domain state:

```Powershell

Get-MsolDomain -DomainName yourdomain.com
# should show Authentication : Federated
Get-MsolDomainFederationSettings -DomainName yourdomain.com

```
   2. Test user sign-in: create a test user with UPN in the domain (or use existing), ensure they have a license, then attempt browser sign-in to Microsoft 365 — you should be redirected to the IdP.

