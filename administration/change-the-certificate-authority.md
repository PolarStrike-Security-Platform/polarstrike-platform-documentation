---
description: "Keep the key of the certificate authority away from the Control Plane, change the authority that signs without a new join of any component, and act after a theft."
tags: [Platform, Administration, Certificates]
publishedAt: "2026-12-24"
updatedAt: "2027-01-01"
---

# Change the certificate authority

The Control Plane signs the certificates with which Nodes, Indexers and Control Planes know each other. The installation makes the authority for this by itself, and you have to do nothing. Change it when its key must not lie on the Control Plane, when your rules ask for a new one from time to time, or after a theft.

| You want to | Read |
| --- | --- |
| Take the key of the authority off the Control Plane | [Make an issuing authority](#make-an-issuing-authority) |
| Replace an issuing authority | [Make an issuing authority](#make-an-issuing-authority) |
| Know what to do after a theft | [After a theft](#after-a-theft) |

## Before you begin

- A computer with OpenSSL. After the change, the key of the root stays there or on a medium that you lock away.
- An administrator account on the host of the Control Plane, and a [backup](../infrastructure/back-up-and-move.md) of it.
- The version that you run now on every Node, Indexer and Control Plane.

## What changes

The first authority is the root: every component keeps it from its join and accepts no other, until you [change the keys](../infrastructure/control-planes.md#change-the-keys) of the platform. An issuing authority is signed by the root and signs the certificates in its place. When it changes, every component renews its own certificate, and none has to join again.

During the change both authorities count, until the moment that you set. A component gets a certificate of the new one at its next contact.

## Make an issuing authority

The files of the root are `var/lib/pki/ca.pem` and `etc/secrets/pki-ca-key` in the [folder of the Control Plane](../reference/services-folders-and-ports.md#folders). Bring both to the computer with OpenSSL, for example on an encrypted USB drive. When you replace an issuing authority, use the root that you locked away.

```bash
umask 077
openssl ecparam -name prime256v1 -genkey -noout | openssl pkcs8 -topk8 -nocrypt -out issuing-2027.key
openssl req -new -key issuing-2027.key -subj "/CN=PolarStrike Issuing CA 2027" -out issuing-2027.csr
printf 'basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign\n' > issuing.cnf
openssl x509 -req -in issuing-2027.csr -CA ca.pem -CAkey pki-ca-key -CAcreateserial \
  -days 1825 -sha256 -extfile issuing.cnf -out issuing-2027.pem
openssl verify -CAfile ca.pem issuing-2027.pem
```

The last line has to answer `issuing-2027.pem: OK`. This authority is valid for five years. Replace it before that time ends: afterwards no component gets a certificate. Administrators of the platform get a notice 180, 90, 60, 30 and 7 days before, and **Administration**, **Secrets**, **Cryptography** shows the end at any time.

## Put it to work

1. Copy `issuing-2027.pem` to `var/lib/pki` and `issuing-2027.key` to `etc/secrets` on the Control Plane.
2. On Linux, give both files to the account of the service. On Windows they get the rights of their folders:

```sh
cd /opt/PolarStrike/Suite/ControlPlane
sudo chown --reference=etc/control-plane.toml var/lib/pki/issuing-2027.pem etc/secrets/issuing-2027.key
sudo chmod 600 etc/secrets/issuing-2027.key
```

3. Add these lines to the section `[pki]` of `etc/control-plane.toml`. The settings that end in `_secret` hold the name of a file in `etc/secrets`:

```toml
root_ca_cert_path = "var/lib/pki/ca.pem"
intermediate_ca_cert_path = "var/lib/pki/issuing-2027.pem"
intermediate_ca_key_secret = "issuing-2027.key"
previous_ca_cert_path = "var/lib/pki/ca.pem"
previous_ca_key_secret = "pki-ca-key"
previous_ca_valid_until = "2027-02-01T00:00:00Z"
```

| Setting | What it means |
| --- | --- |
| `root_ca_cert_path` | The root. It never changes. |
| `intermediate_ca_cert_path`, `intermediate_ca_key_secret` | The new authority, which signs from now on. |
| `previous_ca_cert_path`, `previous_ca_key_secret` | The authority that signed until now: the root at the first change, afterwards the issuing authority before. |
| `previous_ca_valid_until` | The end of the change. A component that was off for the whole time has to join again, so take at least 30 days. |

4. Check the file with `polarstrike-control-plane check-config`, and [restart the service](../infrastructure/change-an-installation.md) `polarstrike-control-plane`.
5. With more than one Control Plane, copy the files and the settings to all of them, and restart them one after the other without a pause.

In **Nodes** and **Indexers** every component stays online. The audit trail and the logs show **The certificate was renewed** for each of them.

## When the change is over

After the moment in `previous_ca_valid_until`:

1. Remove the three lines that begin with `previous_ca`.
2. Delete the key of the authority before from `etc/secrets`. At the first change this is `pki-ca-key`: first make sure that the copy on your medium can be read, because the next issuing authority needs it.
3. Restart the service.

{% hint style="warning" %}
Without the key of the root nobody can make another issuing authority. Every component would then have to join again. Keep two copies in two places.
{% endhint %}

## After a theft

| What was stolen | What to do |
| --- | --- |
| The key of one Node | Use **Revoke access** on its page, and let it join again. |
| The key of one Indexer | Select **Remove** on its page, [erase it on its computer](../infrastructure/remove-software.md#erase-what-is-left), and add it again as a new one. Its key stays the same for its whole life, so joining again would bring the stolen key back. When no other Indexer has its records, add one that [keeps a copy](../infrastructure/plan-your-indexers.md#keep-a-copy-on-another-computer) first. |
| The key of an issuing authority | Make a new one and put it to work as above, and set `previous_ca_valid_until` to a few days from now. Wait five minutes. When **Indexers** then shows every Indexer online, remove the line `previous_ca_key_secret`, delete that key from `etc/secrets`, and restart the service again. The first start needs the key, because only with it an Indexer learns of the new authority. After the second one the components refuse certificates of the stolen authority and renew their own at the next contact. An Indexer that was off the whole time has to join again. |
| The key of the first authority while it was on the Control Plane, or a computer that had all keys | [Change the keys](../infrastructure/control-planes.md#change-the-keys) with your recovery code. The platform makes a new root, every component takes it by itself, and none joins again. |
| The key of a root that you keep on a medium of your own | Everything under it can be forged. Install the Control Plane again and let every component join again. Talk to support first. |

## If something goes wrong

The Control Plane does not start with files that do not fit. `polarstrike-control-plane status` shows the reason.

| You see | Why | What to do |
| --- | --- | --- |
| **the key does not belong to the certificate** | The two files are not from the same run. | Copy both again. |
| **does not count under the root** | Another root signed the authority. | Sign it with the root that the components know, `ca.pem`. |
| **The issuing authority is not newer than the previous one** | The settings name the two authorities the wrong way round. | Exchange them. |
| **is not usable as the certificate of an authority** | The file is missing, or it holds more than one certificate. | Copy the one file that `openssl x509` wrote. |

A component that still shows an old certificate when the change is over was off or cut off. Let it join again: see [Enroll a Node](../infrastructure/enroll-a-node.md).
