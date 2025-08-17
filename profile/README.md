# 🎪 OPC-GH Demo Organization

Welcome to the **OPC-GH** demonstration organization! This is a testing and demonstration environment for **OpenID Provider Commands (OPC)** with GitHub lifecycle management.

## 🎯 What is this organization for?

This organization serves as a **live demo environment** to showcase how [OpenID Provider Commands](https://openid.net/specs/openid-provider-commands-1_0.html) can be used to manage GitHub organization lifecycle operations including:

- 👥 **User provisioning** and deprovisioning
- 🔐 **Role management** across teams and repositories  
- 📊 **Audit and compliance** reporting
- 🔄 **Automated lifecycle** management
- 🚀 **Real-time callbacks** for invitation workflows

## 🏗️ Built with OPC-GitHub

This demo environment is managed by **[OPC-GitHub](https://github.com/hellocoop/opc-github)** - an open-source service built by [**Hellō**](https://hello.coop) that translates OpenID Provider Commands into GitHub API operations.

### 🔗 **Key Links:**
- **📦 Main Project**: [hellocoop/opc-github](https://github.com/hellocoop/opc-github)
- **🏢 Built by**: [Hellō](https://hello.coop) - Co-operatively building the Internet Identity Layer
- **📋 OPC Specification**: [OpenID Provider Commands 1.0](https://openid.net/specs/openid-provider-commands-1_0.html)

## 🎪 Demo Environment

This organization contains:

### 👥 **Teams for Testing:**
- **`developers`** - Development team for testing role management
- **`admins`** - Admin team for testing administrative functions  
- **`qa`** - Quality Assurance team for testing workflows

### 📁 **Sample Repositories:**
- **`demo-project`** - Demo project for testing OPC lifecycle management
- **`sample-api`** - Sample API project for demonstrating repository-level permissions

## 🚀 **Try It Yourself**

Want to see OPC-GitHub in action? This organization demonstrates all supported OPC commands:

- **`metadata`** - Discover available roles and commands
- **`audit_tenant`** - Stream all organization members and their roles
- **`audit`** - Get detailed user permission audit
- **`async_activate`** - Invite users with real-time callback notifications
- **`maintain`** - Intelligently manage user roles across teams and repositories
- **`suspend`** - Temporarily suspend user access while preserving membership
- **`reactivate`** - Restore user access from suspension
- **`delete`** - Complete user removal from organization

## 🔧 **How It Works**

1. **Identity Provider** sends OPC commands to OPC-GitHub service
2. **OPC-GitHub** translates commands to GitHub API operations
3. **GitHub** processes the changes (teams, repos, permissions)
4. **Webhooks** trigger real-time callbacks for async operations
5. **Audit trails** provide compliance and reporting

## 🌟 **Production Ready**

While this is a demo organization, **OPC-GitHub** is production-ready and supports:

- ✅ **Multi-tenant architecture** with dynamic configuration
- ✅ **GitHub App integration** for secure, long-term API access
- ✅ **Webhook-based callbacks** for real-time notifications
- ✅ **Environment detection** (GitHub.com, Enterprise Server, Enterprise Cloud)
- ✅ **Comprehensive role management** (org, team, repository levels)
- ✅ **State preservation** for suspend/reactivate workflows

## 📚 **Learn More**

- **Documentation**: See the [main repository](https://github.com/hellocoop/opc-github) for setup guides and API documentation
- **OpenID Foundation**: Learn about [OpenID Provider Commands](https://openid.net/specs/openid-provider-commands-1_0.html)
- **Hellō Platform**: Discover [Hellō's identity solutions](https://hello.coop)

---

**🎯 This demo organization showcases the power of standardized identity lifecycle management with GitHub!**

*Built with ❤️ by the [Hellō](https://hello.coop) team*
