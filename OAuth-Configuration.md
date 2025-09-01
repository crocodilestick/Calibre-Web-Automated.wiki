# OAuth Authentication Configuration 🔐

![OAuth Banner](https://img.shields.io/badge/OAuth-2.0%20%2B%20OIDC-blue?style=for-the-badge&logo=oauth)

**Calibre-Web Automated** supports advanced OAuth 2.0 and OpenID Connect (OIDC) authentication, allowing users to log in using external identity providers like Keycloak, Authentik, Google, Microsoft Azure AD, and many others. This guide covers everything you need to know about configuring and using OAuth authentication in CWA.

---

## 🌟 Features Overview

CWA's OAuth implementation provides enterprise-grade authentication with the following features:

- ✅ **Auto-Discovery**: Automatic endpoint configuration via OIDC metadata URLs
- ✅ **Manual Override**: Full manual control over OAuth endpoints when needed  
- ✅ **Field Mapping**: Configurable JWT field extraction for usernames and emails
- ✅ **Custom Scopes**: Flexible OAuth scope configuration
- ✅ **Admin Groups**: Automatic admin role assignment based on OAuth groups
- ✅ **Group-Based Roles**: Users with configured groups automatically get admin privileges
- ✅ **Built-in Providers**: GitHub, Google, and one configurable Generic provider
- ✅ **Generic Provider**: Support for any OAuth 2.0/OIDC compliant provider
- ✅ **Testing Tools**: Built-in connection testing and validation
- ⚙️ **Custom Branding**: Configurable login button text (admin panel only, login page shows "Log in with SSO")

---

## 🏗️ System Architecture

### How OAuth Works in CWA

```mermaid
graph LR
    A[User] -->|1. Click Login| B[CWA]
    B -->|2. Redirect| C[OAuth Provider]
    C -->|3. User Login| C
    C -->|4. Authorization Code| B
    B -->|5. Exchange Code| C
    C -->|6. Access Token| B
    B -->|7. Get User Info| C
    C -->|8. User Profile| B
    B -->|9. Create/Login User| A
```

### Configuration Priority System

CWA uses a smart priority system for OAuth configuration:

1. **🥇 Metadata URL** (Highest Priority)
   - If provided, CWA fetches all endpoints automatically
   - Overrides all manual configuration

2. **🥈 Manual Endpoints** (Medium Priority)  
   - Individual endpoint URLs when metadata URL is not used
   - Gives full control over each OAuth endpoint

3. **🥉 Base URL Auto-Discovery** (Fallback)
   - Uses base URL + `/.well-known/openid-configuration`
   - Standard OIDC discovery fallback

---

## ⚙️ Configuration Guide

### Accessing OAuth Settings

1. Log in as an **Admin** user
2. Navigate to **Admin Panel** → **Basic Configuration**
3. Scroll down to the **OAuth Settings** section

### 🚀 Quick Setup (Auto-Discovery)

**For most OAuth providers, this is the easiest method:**

1. **Get Metadata URL** from your OAuth provider:
   - **Keycloak**: `https://your-keycloak.com/realms/your-realm/.well-known/openid-configuration`
   - **Authentik**: `https://your-authentik.com/application/o/your-app/.well-known/openid-configuration`
   - **Google**: `https://accounts.google.com/.well-known/openid-configuration`
   - **Microsoft**: `https://login.microsoftonline.com/your-tenant/.well-known/openid-configuration`

2. **Enter Configuration**:
   ```
   Metadata URL: [paste your metadata URL here]
   OAuth Client ID: [your client ID]
   OAuth Client Secret: [your client secret]
   ```

3. **Test Connection**: Click the **"Test Metadata"** button to verify the configuration

4. **Save**: Click **Submit** to apply the configuration

### 🔧 Advanced Setup (Manual Configuration)

**For custom setups or when auto-discovery isn't available:**

1. **Check "Use Manual Endpoint URLs"** checkbox
2. **Configure Individual Endpoints**:
   ```
   OAuth Base URL: https://your-provider.com
   Authorization Endpoint: https://your-provider.com/auth
   Token Endpoint: https://your-provider.com/token  
   UserInfo Endpoint: https://your-provider.com/userinfo
   ```

3. **Test Connection**: Use the **"Test Connection"** button with your base URL

4. **Save Configuration**

### 🎯 Field Mapping Configuration

Configure how CWA extracts user information from JWT tokens:

| Field | Purpose | Default Value | Examples |
|-------|---------|---------------|----------|
| **Username Field** | JWT claim for username | `preferred_username` | `sub`, `username`, `email` |
| **Email Field** | JWT claim for email | `email` | `mail`, `emailAddress`, `user_email` |
| **OAuth Scopes** | Requested permissions | `openid profile email` | Add `groups` for admin functionality |

### 👑 Admin Group Configuration

**CWA supports automatic role assignment based on OAuth provider groups:**

#### How Group-Based Roles Work

1. **Group Detection**: CWA checks the `groups` claim in JWT tokens from your OAuth provider
2. **Admin Assignment**: Users belonging to the configured admin group automatically get admin privileges
3. **Default Role**: Users without the admin group get standard user privileges
4. **Automatic Updates**: Role assignment happens during every login

#### Configuration Steps

1. **Enable Groups in OAuth Scopes**: 
   ```
   OAuth Scopes: openid profile email groups
   ```
   *Note: The `groups` scope is required for group-based role assignment*

2. **Set Admin Group Name**:
   ```
   OAuth group for Admin: admin
   ```
   *This should match the exact group name from your OAuth provider*

#### Example JWT Token Structure

When a user logs in, CWA looks for groups in the JWT token:

```json
{
  "sub": "user123",
  "preferred_username": "john.doe", 
  "email": "john@example.com",
  "groups": ["admin", "users", "editors"]
}
```

In this example, if **OAuth group for Admin** is set to `admin`, this user will get admin privileges.

#### Group Configuration by Provider

| Provider | Group Claim | Configuration Notes |
|----------|-------------|-------------------|
| **Keycloak** | `groups` | Configure group mappings in client scopes |
| **Authentik** | `ak_proxy.user.groups` or `groups` | Depends on configuration |
| **Azure AD** | `groups` | Requires group claims configuration |
| **Google** | `groups` | Requires Google Workspace with group API |

#### Troubleshooting Groups

- **Users not getting admin role**: Verify `groups` is in OAuth scopes and group name matches exactly
- **Group claim missing**: Check provider configuration for group claims
- **Wrong group format**: Some providers use arrays, others use strings

---

## 🔧 Provider-Specific Setup Guides

### Keycloak

1. **Create Client** in your Keycloak realm:
   ```
   Client Type: OpenID Connect
   Client ID: calibre-web-automated
   Valid Redirect URIs: https://your-cwa.com/login/generic/authorized
   ```

2. **Get Metadata URL**:
   ```
   https://your-keycloak.com/realms/your-realm/.well-known/openid-configuration
   ```

3. **CWA Configuration**:
   ```
   Metadata URL: [metadata URL from step 2]
   Client ID: calibre-web-automated
   Client Secret: [from Keycloak client credentials]
   OAuth Scopes: openid profile email groups
   Username Field: preferred_username
   Email Field: email
   Admin Group: admin
   ```

### Authentik

1. **Create Application**:
   ```
   Name: Calibre-Web Automated
   Slug: calibre-web-automated
   Provider: OAuth2/OpenID Provider
   ```

2. **Create Provider**:
   ```
   Authorization flow: default-authorization-flow
   Client type: Confidential
   Redirect URIs: https://your-cwa.com/login/generic/authorized
   Scopes: openid profile email ak_proxy
   ```

3. **CWA Configuration**:
   ```
   Metadata URL: https://your-authentik.com/application/o/calibre-web-automated/.well-known/openid-configuration
   Client ID: [from Authentik application]
   Client Secret: [from Authentik application]
   Username Field: preferred_username
   Email Field: email
   ```

### Google OAuth

1. **Google Cloud Console**:
   - Create OAuth 2.0 credentials
   - Add redirect URI: `https://your-cwa.com/login/generic/authorized`

2. **CWA Configuration**:
   ```
   Metadata URL: https://accounts.google.com/.well-known/openid-configuration
   Client ID: [your-client-id].apps.googleusercontent.com
   Client Secret: [your-client-secret]
   Username Field: email
   Email Field: email
   ```

### Microsoft Azure AD

1. **Azure Portal**:
   - Register new application
   - Add redirect URI: `https://your-cwa.com/login/generic/authorized`
   - Generate client secret

2. **CWA Configuration**:
   ```
   Metadata URL: https://login.microsoftonline.com/[tenant-id]/.well-known/openid-configuration
   Client ID: [application-id]
   Client Secret: [client-secret]
   Username Field: preferred_username
   Email Field: email
   ```

---

## 🧪 Testing & Troubleshooting

### Built-in Test Tools

CWA provides two testing methods:

1. **Metadata URL Test**: 
   - Validates metadata URL accessibility
   - Checks endpoint discovery
   - Shows available endpoints

2. **OIDC Connection Test**:
   - Tests base URL connectivity  
   - Validates `.well-known/openid-configuration` endpoint
   - Verifies endpoint discovery

### Common Issues & Solutions

#### ❌ "Unable to fetch OAuth metadata"
**Cause**: Metadata URL is incorrect or inaccessible
**Solution**: 
- Verify the metadata URL in a browser
- Check network connectivity
- Ensure SSL certificates are valid

#### ❌ "Login failed: User profile incomplete"
**Cause**: Required JWT fields are missing
**Solution**:
- Check **Username Field** and **Email Field** mappings
- Verify OAuth scopes include required claims
- Use provider's token inspector to see available fields

#### ❌ "Invalid redirect URI"
**Cause**: Redirect URI mismatch
**Solution**:
- Ensure redirect URI is: `https://your-cwa-domain.com/login/generic/authorized`
- Check for trailing slashes and HTTP vs HTTPS

#### ❌ Users not getting admin privileges
**Cause**: Group mapping issues
**Solution**:
- Add `groups` to OAuth scopes
- Verify **Admin Group** field matches provider group name
- Check JWT token contains groups claim

### Debug Mode

Enable debug logging to troubleshoot OAuth issues:

1. Set log level to **Debug** in CWA admin panel
2. Check container logs for detailed OAuth flow information
3. Look for JWT token contents and endpoint responses

---

## 🔒 Security Best Practices

### SSL/TLS Requirements
- **Always use HTTPS** for production OAuth deployments
- OAuth providers typically require HTTPS redirect URIs
- Self-signed certificates may cause issues with some providers

### Client Secret Security
- Store client secrets securely
- Rotate credentials regularly
- Use different credentials for development/production

### Scope Minimization
- Request only necessary OAuth scopes
- Be cautious with administrative scopes
- Review provider documentation for available scopes

### Network Security
- Restrict OAuth provider access to necessary networks
- Use firewall rules to control access
- Monitor OAuth-related logs for suspicious activity

---

## 🆘 Support & Resources

### Getting Help

1. **Check Logs**: Enable debug logging and check container logs
2. **Test Configuration**: Use built-in test tools to validate setup
3. **Community Support**: Join our [Discord](https://discord.gg/EjgSeek94R) for help
4. **GitHub Issues**: Report bugs or request features on [GitHub](https://github.com/crocodilestick/Calibre-Web-Automated/issues)

### Useful Resources

- [OAuth 2.0 RFC](https://tools.ietf.org/html/rfc6749)
- [OpenID Connect Specification](https://openid.net/connect/)
- [JWT Token Inspector](https://jwt.io/)
- [OAuth Debugger](https://oauthdebugger.com/)

### Provider Documentation

- [Keycloak Documentation](https://www.keycloak.org/documentation)
- [Authentik Documentation](https://goauthentik.io/docs/)
- [Google OAuth Documentation](https://developers.google.com/identity/protocols/oauth2)
- [Microsoft Azure AD Documentation](https://docs.microsoft.com/en-us/azure/active-directory/)

---

## 📝 Changelog & Updates

### Recent Enhancements (v3.1+)

- ✅ **Auto-Discovery**: OIDC metadata URL support for automatic configuration
- ✅ **Manual Override**: Checkbox toggle for manual endpoint configuration
- ✅ **Field Mapping**: Configurable JWT field extraction
- ✅ **Enhanced Testing**: Improved connection testing with detailed feedback
- ✅ **Better UX**: Organized UI with collapsible sections
- ✅ **Custom Scopes**: Full OAuth scope customization
- ✅ **Group-based Admin Assignment**: Automatic admin role based on OAuth groups
- ✅ **Login Branding**: Configurable login button text

### Future Planned Features

- 🔄 **Multiple Providers**: Support for configuring multiple OAuth providers simultaneously
- 🔄 **Dynamic Login Branding**: Login page integration for custom button text
- 🔄 **Advanced Group Mapping**: Multiple role assignments beyond admin/user (e.g., editor, viewer roles)
- 🔄 **Session Management**: Enhanced session timeout and refresh token handling
- 🔄 **Audit Logging**: Detailed OAuth authentication logging

---

*This documentation covers CWA's enhanced OAuth implementation. For additional help, please visit our [Discord community](https://discord.gg/EjgSeek94R) or check the [GitHub repository](https://github.com/crocodilestick/Calibre-Web-Automated).*
