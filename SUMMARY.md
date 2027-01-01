# Table of contents

## Get started

* [Platform overview](README.md)
* [Getting started](getting-started.md)
* [Before you begin](before-you-begin.md)
* [Download the software](download-software.md)
* [Read security advisories](read-security-advisories.md)

## Working with the technologies

* [Features across technologies](cross-product-features.md)

## Concepts

* [Console layout and navigation](concepts/console-layout.md)
* [Tenants and scopes](concepts/realms-and-scopes.md)
* [How enrollment works](concepts/how-enrollment-works.md)
* [Licensing states](concepts/licensing-states.md)

## Sign in and your account

* [Create the first administrator](account/create-the-first-administrator.md)
* [Sign in to the Console](account/sign-in.md)
* [Reset a forgotten password](account/reset-a-forgotten-password.md)
* [Set up multi-factor authentication](account/set-up-mfa.md)
* [Manage your profile and preferences](account/manage-your-profile.md)
* [Review your sessions](account/review-your-sessions.md)

## Tenants

* [Switch tenant or platform scope](realms/switch-scope.md)
* [Create a tenant](realms/create-a-tenant.md)
* [Offboard and delete a tenant](realms/offboard-a-tenant.md)

## Identity and access

* [See who has access](identity/access-overview.md)
* [Add a user](identity/add-a-user.md)
* [Manage a user account](identity/manage-a-user.md)
* [Create a group](identity/create-a-group.md)
* [Create a custom role](identity/create-a-role.md)
* [Assign a role](identity/assign-a-role.md)
* [Configure OIDC single sign-on](identity/configure-oidc.md)
* [Configure SAML sign-in](identity/configure-saml.md)
* [Connect an LDAP directory](identity/connect-ldap.md)
* [Move people to single sign-on](identity/move-people-to-single-sign-on.md)
* [Provision users with SCIM](identity/provision-with-scim.md)
* [Create an API key](identity/create-an-api-key.md)
* [Create a service account](identity/create-a-service-account.md)
* [Run an access review](identity/run-an-access-review.md)

## Infrastructure

* [Install the Control Plane](infrastructure/install-the-control-plane.md)
* [Publish installer artifacts](infrastructure/publish-installers.md)
* [Plan your Indexers](infrastructure/plan-your-indexers.md)
* [Enroll an Indexer](infrastructure/enroll-an-indexer.md)
* [Create and publish a Node Policy](infrastructure/publish-a-node-policy.md)
* [Enroll a Node](infrastructure/enroll-a-node.md)
* [Deploy Nodes at scale](infrastructure/deploy-nodes-at-scale.md)
* [Install a component by hand](infrastructure/install-by-hand.md)
* [Manage a Node](infrastructure/manage-a-node.md)
* [Group Nodes](infrastructure/group-nodes.md)
* [Manage enrollment and uninstall tokens](infrastructure/manage-tokens.md)
* [Manage an Indexer](infrastructure/manage-an-indexer.md)
* [Move old records to an object storage](infrastructure/object-storage-for-old-records.md)
* [Publish an Indexer Policy](infrastructure/publish-an-indexer-policy.md)
* [Update Nodes, Indexers and the Control Plane](infrastructure/update-software.md)
* [Restart a computer](infrastructure/restart-computers.md)
* [Change an installed component](infrastructure/change-an-installation.md)
* [Use a proxy](infrastructure/use-a-proxy.md)
* [Repair or recover an installation](infrastructure/repair-or-recover-an-installation.md)
* [The backup of the Control Plane](infrastructure/backup.md)
* [Back up, restore and move a component](infrastructure/back-up-and-move.md)
* [Remove software from a host](infrastructure/remove-software.md)
* [Several Control Planes](infrastructure/control-planes.md)
* [When a Control Plane is down](infrastructure/when-a-control-plane-is-down.md)
* [Two buildings](infrastructure/two-buildings.md)
* [Link a deployment](infrastructure/link-a-deployment.md)
* [Smart LLM Pools](infrastructure/smart-llm-pools.md)

## Administration

* [Change Control Plane configuration](administration/change-configuration.md)
* [Set the tenant Security Policy](administration/set-the-security-policy.md)
* [Override a setting with Scoped Settings](administration/scoped-settings.md)
* [Store and rotate secrets](administration/manage-secrets.md)
* [Change the certificate authority](administration/change-the-certificate-authority.md)
* [Configure email delivery](administration/configure-smtp.md)
* [Add an integration from the Catalog](administration/add-an-integration.md)
* [Send events to your own programs with webhooks](administration/webhooks.md)
* [Import a License](administration/import-a-license.md)
* [Monitor background jobs](administration/monitor-jobs.md)
* [Review the audit trail](administration/review-the-audit-trail.md)
* [Send records to a syslog server](administration/send-records-to-a-syslog-server.md)
* [Content packs on the platform](administration/content-packs.md)

## Notifications, approvals and Vela

* [Read and manage notifications](notifications/notification-center.md)
* [Set your notification preferences](notifications/notification-preferences.md)
* [Send a broadcast](notifications/send-a-broadcast.md)
* [Approve or reject a request](approvals/decide-a-request.md)
* [Ask Vela from the Console](vela/ask-vela.md)

## Reference

* [Services, folders and ports](reference/services-folders-and-ports.md)
* [Connections between components](reference/connections-between-components.md)
* [Commands and exit codes](reference/commands.md)
* [Permissions](reference/permissions.md)
* [Node roles](reference/node-roles.md)
* [Preferred models](reference/preferred-models.md)
* [Data tables](reference/data-tables.md)
* [Rich notification content](reference/rich-notifications.md)
* [Error messages and codes](reference/error-codes.md)
* [Records of the platform](reference/platform-records.md)
  * [Events of every component](reference/events/every-component.md)
  * [Control Plane events](reference/events/control-plane.md)
  * [Control Plane audit trail](reference/events/control-plane-audit.md)
  * [Node events](reference/events/nodes.md)
  * [Indexer events](reference/events/indexers.md)
  * [Atlas events](reference/events/atlas.md)
  * [Atlas audit trail](reference/events/atlas-audit.md)
  * [Frontier events](reference/events/frontier.md)
  * [Keystone events](reference/events/keystone.md)
  * [Polaris events](reference/events/polaris.md)
  * [Forecast events](reference/events/forecast.md)
  * [Forecast audit trail](reference/events/forecast-audit.md)
  * [Platform metrics](reference/platform-metrics.md)
* [API reference](reference/api.md)

## Troubleshooting

* [Troubleshoot sign-in and access](troubleshooting/troubleshoot-sign-in.md)
* [Troubleshoot enrollment](troubleshooting/troubleshoot-enrollment.md)
* [Troubleshoot licensing locks](troubleshooting/troubleshoot-licensing.md)
