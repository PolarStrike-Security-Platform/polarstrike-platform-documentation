---
description: "Read the Console's error panel, copy its details for a support case, and look up the code in those details to learn what was refused."
tags: [Platform, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-24"
---

# Error messages and codes

When the Control Plane refuses or fails a request, the Console shows an error panel that says what failed, why it may have happened and what to do. The panel never shows a code. **Copy error details** puts the code on your clipboard, and this page explains the usual ones.

## Read the error panel

<figure><picture><source srcset="../.gitbook/assets/platform-ops-error-panel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/platform-ops-error-panel.webp" alt="The error panel on a page whose data was refused, with the title, the service's sentence, the possible causes, what to do, and the Retry and Copy error details buttons"></picture><figcaption><p>The error panel</p></figcaption></figure>

1. **Title**: what went wrong, in plain words, for example "You do not have permission to do this". Under it, the Control Plane's own sentence when it sent one.
2. **Possible causes**: the usual reasons for this refusal.
3. **What to do**: the steps that resolve it, most likely first.
4. **Retry**: sends the request again. It shows only where retrying can help. Where it cannot, the panel offers **Sign in again** when your session ended, or **Verify identity** when the action needs a fresh second step.
5. **Copy error details**: copies one line for a support case. It holds the title, the Control Plane's sentence and a reference made of the code, the response status and the request's reference number, separated by " | ".

A short notice after a failed action, such as a save, uses the same words as the panel: the sentence first, then the first thing to do. It never shows a code either.

## Find the code in the copied details

Paste the copied line anywhere. The reference is at the end: first the code or codes, such as `AUTHZ_DENIED`, then the response status, then the request reference. Give the whole line to whoever helps you: the request reference lets them find the exact request in the Control Plane's records.

Look the code up below. The title tells you the same as the panel; the code tells you exactly which rule refused the request. Several codes can share one title.

## Codes and titles

### Sign-in

| Code | Title on the panel |
| --- | --- |
| `AUTH_LOGIN_003` | Sign-in failed |
| `LDAP_LOGIN_001` | The directory refused the sign-in |
| `LDAP_BIND_001` | The directory could not be reached for sign-in |
| `LDAP_PROVIDER_001` | This directory does not take sign-ins |
| `AUTH_LOGIN_LOCKED` | Too many sign-in attempts |
| `AUTH_LOGIN_BUSY` | Another sign-in is in progress |
| `LOCAL_LOGIN_DISABLED` | Password sign-in is turned off |
| `TEMPORARY_ADMIN_EXPIRED` | The temporary credential expired |
| `TEMPORARY_ADMIN_INVALID` | The temporary credential was refused |

### Sessions

| Code | Title on the panel |
| --- | --- |
| `UNAUTHENTICATED` | Your session ended |
| `SESSION_IDLE_TIMEOUT` | You were signed out after a period of inactivity |
| `SESSION_REVOKED` | Your session was ended |
| `REAUTHENTICATION_REQUIRED` | Please confirm it is you |
| `STEP_UP_REQUIRED` | This action needs a fresh identity check |

### Second step and passkeys

| Code | Title on the panel |
| --- | --- |
| `MFA_ENROLLMENT_REQUIRED` | Multi-factor authentication is required |
| `AUTH_MFA_001` | A second sign-in step is needed |
| `AUTH_MFA_002` | The code was not accepted |
| `AUTH_MFA_003` | Your organization requires a second sign-in method |
| `AUTH_MFA_004` | No mail account is ready to send |
| `AUTH_PASSKEY_REQUIRED` | A passkey is required |
| `PASSKEY_REQUIRED_BY_POLICY` | Your organization requires a passkey |
| `PASSKEY_ENROLLMENT_REQUIRED` | Add a passkey to continue |
| `PASSKEYS_NOT_CONFIGURED` | Passkeys are not set up here |
| `PASSKEY_ALREADY_REGISTERED` | This passkey is already registered |
| `PASSKEY_CEREMONY_INVALID` | The passkey check did not complete |
| `PASSKEY_LIMIT_REACHED` | You have the maximum number of passkeys |
| `PASSKEY_NAME_INVALID` | The passkey name was not accepted |
| `PASSKEY_NOT_RECOGNIZED` | This passkey was not recognized |
| `PASSKEY_NOT_REGISTERED` | No passkey is registered |
| `PASSKEY_SESSION_REQUIRED` | Sign in again with your passkey |
| `PASSKEY_SIGN_IN_DISABLED` | Passkey sign-in is turned off |
| `PASSKEY_SIGN_IN_FAILED` | Passkey sign-in failed |
| `PASSKEY_SUSPENDED` | This passkey is suspended |

### Passwords and account state

| Code | Title on the panel |
| --- | --- |
| `AUTH_PASSWORD_004` | The password does not meet the rules |
| `AUTH_PASSWORD_REUSED` | That password was used before |
| `PASSWORD_CHANGE_REQUIRED` | A password change is required first |
| `REALM_SUSPENDED` | This account is suspended |

### Permissions and request safety

| Code | Title on the panel |
| --- | --- |
| `FORBIDDEN` | You do not have permission to do this |
| `AUTHZ_DENIED` | You do not have permission to do this |
| `API_KEY_SCOPE_001` | The scopes of the key were not accepted |
| `PRIVILEGE_ESCALATION_DENIED` | You cannot grant more access than you hold |
| `AUTH_CSRF_001` | This page's security check is out of date |
| `RATE_LIMITED` | Too many requests |

### General

| Code | Title on the panel |
| --- | --- |
| `VALIDATION_001` | Some of what you entered was not accepted |
| `CONFLICT` | This cannot be done in the current state |
| `INTERNAL` | Something failed on our side |
| `INTERNAL_ERROR` | Something failed on our side |
| `FEATURE_NOT_LICENSED` | This feature is not in your license |

### Members, roles and groups

| Code | Title on the panel |
| --- | --- |
| `ROLE_NAME_TAKEN` | Something with that name or value already exists |

### Single sign-on, directories and provisioning

| Code | Title on the panel |
| --- | --- |
| `SAML_REQUEST_NOT_BOUND` | Single sign-on did not complete |
| `SAML_ASSERTION_INVALID` | PolarStrike did not accept the answer of the identity provider |
| `SAML_ASSERTION_REPLAYED` | This sign-in was already used |
| `SAML_AUTHN_FAILED` | The sign-in provider refused the sign-in |
| `SAML_NO_NAMEID` | The sign-in provider did not send your email address |
| `SAML_LOGIN_DISABLED` | This way to sign in is turned off |
| `OIDC_LOGIN_DISABLED` | This way to sign in is turned off |
| `LDAP_LOGIN_DISABLED` | This way to sign in is turned off |
| `SAML_PROVIDER_DISABLED` | This identity provider is turned off |
| `SAML_PROVIDER_NOT_FOUND` | This identity provider does not exist any more |
| `SAML_METADATA_INVALID` | The metadata of the identity provider cannot be used |
| `SAML_SIGNING_KEY_INVALID` | The signing key for SAML cannot be used |
| `SAML_ACCOUNT_UNAVAILABLE` | Your single sign-on account cannot be used |
| `SAML_IDENTITY_CONFLICT` | Another account has this email address |
| `SAML_PROVIDER_CHANGED` | This changed while you were working on it |
| `SAML_ROLE_NOT_FOUND` | The default role of the identity provider does not exist |
| `LDAP_EMAIL_CHANGE_REQUIRES_REVIEW` | An email change from the directory needs review |
| `LDAP_CONNECTION_001` | The directory could not be reached |
| `LDAP_FILTER_001` | The directory did not accept the search |
| `LDAP_SEARCH_001` | The directory did not finish the search |
| `LDAP_SYNC_REFERRAL_REQUIRED` | A part of the directory lies on another server |
| `OIDC_DISCOVERY_001` | The sign-in provider gave no usable configuration |
| `OIDC_JWKS_001` | The signing keys of the sign-in provider could not be used |
| `OIDC_LOGIN_001` | Single sign-on was not completed |
| `OIDC_TOKEN_001` | The sign-in provider did not confirm the sign-in |
| `OIDC_CLAIMS_001` | The sign-in provider did not send what the sign-in needs |
| `OIDC_JIT_001` | You have no account for this way to sign in |
| `OIDC_MAPPING_001` | You have no role here |
| `OIDC_PROVIDER_001` | This identity provider does not take sign-ins |
| `OIDC_PROVIDER_CHANGED` | The identity provider was changed during your sign-in |
| `OIDC_SSRF_BLOCKED` | An address of the sign-in provider cannot be used |
| `LDAP_SYNC_INCOMPLETE` | The directory sync did not finish |
| `SCIM_UNAUTHORIZED` | The provisioning token was refused |
| `SCIM_CLIENT_CONFLICT` | Something with that name or value already exists |
| `SCIM_CLIENT_UNAVAILABLE` | A service needed for this is not answering |
| `SCIM_GROUP_TOO_LARGE` | A limit was reached |
| `SCIM_MEMBERSHIP_RESPONSE_TOO_LARGE` | A limit was reached |
| `SCIM_MUTABILITY` | That field cannot be changed |
| `SCIM_NO_TARGET` | Some of what you entered was not accepted |
| `SCIM_TOKEN_NAME_REQUIRED` | Some of what you entered was not accepted |
| `SCIM_USERNAME_REQUIRED` | Some of what you entered was not accepted |

### License

| Code | Title on the panel |
| --- | --- |
| `LICENSE_EXPIRED` | The license expired |
| `LICENSE_REVOKED` | The license was withdrawn |
| `LICENSE_NO_TRUSTED_KEY` | The license cannot be checked |
| `LICENSE_SIGNING_KEY_UNTRUSTED` | The license was signed with a key this deployment does not trust |
| `LICENSE_UNKNOWN_SIGNING_KEY` | The license was signed with an unknown key |
| `LICENSE_CAPACITY_EXHAUSTED` | The license limit was reached |
| `LICENSE_CAPACITY_NOT_GRANTED` | The license does not cover this |
| `LICENSE_CAPACITY_AUTHORITY_UNAVAILABLE` | A service needed for this is not answering |
| `LICENSE_RELEASE_ALREADY_STARTED` | A move is already in progress |
| `LICENSE_RELEASE_NO_LICENSE` | That record was not found |

### Legal hold, retention and audit

| Code | Title on the panel |
| --- | --- |
| `LEGAL_HOLD_ALREADY_ACTIVE` | A legal hold is already in place |

### Notifications and email

| Code | Title on the panel |
| --- | --- |
| `NOTIFICATION_ASSET_UNSUPPORTED` | This file type is not supported |
| `SMTP_CONFIG_002` | The password of the mail account cannot be read |
| `SMTP_TEST_002` | The test email could not be sent |
| `SMTP_VERIFY_003` | The test email has no address to go to |
| `EMAIL_SENDER_INVALID_SECRET_REF` | The email sender's secret cannot be read |
| `EMAIL_SENDER_TEST_FAILED` | The test email failed |
| `DELIVERY_UNAVAILABLE` | A service needed for this is not answering |

### Secrets, keys and certificates

| Code | Title on the panel |
| --- | --- |
| `SECRET_REF_001` | The chosen secret cannot be used |
| `SECRET_REF_404` | That record was not found |
| `SECRET_FIELD_001` | Some of what you entered was not accepted |
| `SECRET_FIELD_002` | Some of what you entered was not accepted |
| `CRYPTO_KEY_001` | A secret could not be opened |
| `CRYPTO_PURPOSE_001` | The key is for a different purpose |
| `CRYPTO_SUITE_001` | A secret was saved by a newer version |
| `PKI_CSR_001` | The certificate request was not accepted |
| `PKI_DISABLED` | Certificates are not available |
| `TRUST_SERVICE_UNAVAILABLE` | A service needed for this is not answering |

### Indexers, Nodes and enrollment

| Code | Title on the panel |
| --- | --- |
| `INDEXER_UNAVAILABLE` | Search is temporarily unavailable |
| `INDEXER_QUERY_001` | The search was not accepted |
| `INDEXER_ENROLLMENT_ATTEMPT_INVALID` | The Indexer join attempt was refused |
| `INDEXER_ENROLLMENT_ATTEMPT_MISMATCH` | The Indexer join attempt does not match |
| `INDEXER_ENROLLMENT_AUTHORIZATION_INVALID` | The Indexer join token was refused |
| `NODE_ENROLLMENT_ATTEMPT_MISMATCH` | The Node join attempt does not match |
| `NODE_ENROLLMENT_UNCERTAIN` | The Node has not joined yet |
| `NODE_POLICY_UNPUBLISHED_EDITS` | The Node policy has unpublished edits |
| `TELEMETRY_ROUTING_NOT_CONFIGURED` | Telemetry has nowhere to go |
| `PRODUCT_HARD_LOCKED` | This technology is locked |
| `PRODUCT_SOFT_LOCKED` | This technology is in its grace period |

For a code that is not listed here, the title and the steps of the panel apply. The documentation of each technology lists the codes of that technology.

## Next steps

- [Troubleshoot sign-in and access](../troubleshooting/troubleshoot-sign-in.md)
- [Troubleshoot enrollment](../troubleshooting/troubleshoot-enrollment.md)
- [Troubleshoot licensing](../troubleshooting/troubleshoot-licensing.md)
