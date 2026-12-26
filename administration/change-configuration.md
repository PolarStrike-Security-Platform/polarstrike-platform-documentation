---
description: "Change the configuration of the Control Plane in Platform administration, and the Security Policy, Telemetry and Vela limits of a tenant in Tenant settings."
tags: [Platform, Administration, Configuration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Change Control Plane configuration

**Platform settings**, **Configuration** opens one of two pages, depending on the scope you work in. In Platform administration it shows the configuration of the Control Plane itself. In a tenant it shows **Tenant settings**: how its people sign in and where its records go. Each section is saved on its own.

| You want to | Read |
| --- | --- |
| Change how the Control Plane runs | [Change the Control Plane configuration](#change-the-control-plane-configuration) |
| Change the settings of a tenant | [Change a tenant's settings](#change-a-tenants-settings) |
| Choose what the Control Plane records about itself | [Choose what is recorded](#choose-what-is-recorded) |
| Send a copy of the records to a SIEM | [Send records to a syslog server](send-records-to-a-syslog-server.md) |
| Choose where people land after sign-in | [Choose the default application](#choose-the-default-application) |

## Change the Control Plane configuration

<figure><picture><source srcset="../.gitbook/assets/platform-ops-cp-configuration-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-cp-configuration.webp" alt="The Control Plane configuration page with what is in effect, how many settings differ from the default, the Save changes bar and the configuration sections"></picture><figcaption><p>Control Plane configuration</p></figcaption></figure>

Switch to Platform administration and open **Configuration**. See [Tenants and scopes](../concepts/realms-and-scopes.md). The header shows the **Control Plane** that answered, the **Saved configuration**, and **In effect** once every instance applied it.

1. **Changed from default**: how many settings differ from their default.
2. **Save changes**: saves what you changed in every section. **Discard changes** beside it drops your edits.
3. **Network and web**: one of the sections, listed below.

| Section | What it holds |
| --- | --- |
| **Network and web** | Where the Control Plane answers, who may call it, and the Console it serves. |
| **Identity and access** | Sessions, sign-in limits, passkeys, single sign-on and API keys of the whole deployment. |
| **Trust and PKI** | Certificate lifetimes, and how tenants' secrets are sealed. |
| **Telemetry** | The Control Plane's logs, metrics and audit trail: what is recorded, and where it is kept. |
| **Syslog servers** | Other systems that get a copy of the records. |
| **Runtime** | The deployment and the process itself. |
| **Vela models**, **Vela limits** | The model pool Vela uses, and the question limits a tenant gets without its own. |
| **Software updates** | How the last look for new releases went. |
| **Default application** | The technology that opens after sign-in in a browser that has not opened one yet, and whose artwork the sign-in page shows. |

To change a setting:

1. Edit it in its section. A changed field shows **Changed from its default**, and **Use the default again** brings the default back.
2. Select **Save changes**. **Review configuration changes** opens, with the **Currently effective** and the **Previously saved** value of each change, and whether it **Applies at once**.
3. Select **Save reviewed changes**.

Saved changes apply while the Control Plane runs. Each instance reports when it applied them; until then the page reads **Not fully applied yet**. A secret field shows only where the secret comes from, never the secret.

## Change a tenant's settings

<figure><picture><source srcset="../.gitbook/assets/platform-ops-tenant-settings-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-tenant-settings.webp" alt="The Tenant settings page with its sections for the Security Policy, Telemetry, syslog servers and Vela"></picture><figcaption><p>Tenant settings</p></figcaption></figure>

In a tenant, open **Configuration**. The page reads **Tenant settings**.

1. **Security policy**: how people sign in to the tenant. See [Set the tenant Security Policy](set-the-security-policy.md).
2. **Telemetry**: the records the platform keeps for the tenant, the Index of each kind, and what waits until an Indexer takes it.
3. **Syslog servers**: other systems that get a copy of these records. See [Send records to a syslog server](send-records-to-a-syslog-server.md).

**Vela models** chooses the model pool Vela uses in the tenant, and **Vela limits** its question limits. A tenant without its own Vela limits uses the platform's. Save each section with the **Save changes** bar that appears when you edit it.

How long records are kept is a setting of each Index, not of the tenant.

## Choose what is recorded

In Platform administration, **Telemetry** holds the records the Control Plane makes about itself. They belong to no tenant.

| Part | What you set |
| --- | --- |
| **Logs on this machine** | From which severity the log is written, as text or JSON, whether it is kept in files, and for how many days and megabytes. |
| **Logs in the Index** | Whether the log is also sent to the Index `internal` of the platform space, and from which severity. |
| **Metrics** | Whether and how often the Control Plane measures itself, how long it keeps the values, and whether they go to the Index `metrics` of the platform space. |
| **Waiting for the Index** | How much room records have while no Indexer takes them, and what waits now. |
| **Audit trail** | Always recorded, in the database of the Control Plane. |

**Syslog servers** beside a part names the servers that get a copy. Each target stands alone: a server can get the logs while the Index does not.

The room for waiting records is shared by all tenants, but no tenant can use up the part of another: half of it is kept apart for them in equal parts. When there is no room for a record of a tenant, it is refused and its Node or its sender keeps it. **No room to wait** names the tenant and says how often that happened in the last seven days.

Records of tenants that wait lie in the database, and any Control Plane sends them. The logs and metrics of a Control Plane itself wait on its own disk: they are lost with that computer while no Indexer takes them.

The logs of Nodes and Indexers are set in their policies, in the same words.

## Choose the default application

In Platform administration, under **Default application**, choose the technology that opens when a person signs in with a browser that has not opened one yet. After that, a browser returns to the technology it used last. **Automatic** keeps working when the License changes, and only licensed technologies are offered. When nothing is licensed, signing in opens Management.

## Who can do what

| You want to | Permission |
| --- | --- |
| Open the Control Plane configuration | `control_plane:read` |
| Save the Control Plane configuration | `control_plane:manage` |
| Open Tenant settings | `settings:read` |
| Change the syslog servers | `telemetry:manage` |
| Change the default application | `settings:update` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| "Configuration changed. Review the latest settings before saving." | Someone saved a newer configuration while you edited. | Select **Discard changes**, then make your change again. |
| "A section cannot be saved as it is. It says why." | A value in one section is not valid. | Open the section, correct the marked field, then save. |
| "The saved configuration is invalid, so this Control Plane keeps running on its last valid one." | A saved value cannot be used. | Correct the setting the page marks, or bring back its default. |
| "Configuration save outcome awaiting confirmation." | The Console did not hear back from the Control Plane. | Select **Check saved result** before you change anything else. |
| "Changing this requires the control_plane:manage permission." | You can read the configuration but not change it. | Ask a platform administrator. |

## Next steps

- [Set the tenant Security Policy](set-the-security-policy.md)
- [Send records to a syslog server](send-records-to-a-syslog-server.md)
- [Override a setting with Scoped Settings](scoped-settings.md)
- [Several Control Planes](../infrastructure/control-planes.md)
