## How to encrypt files at rest

### 1) Introduction

Since LinShare 6.5.5, LinShare can encrypt the content of files itself, before writing them to the
storage (filesystem, S3, Swift or MongoDB GridFS). The storage only receives encrypted data: someone
who reads the disk or the bucket directly cannot read the files.

* **Encrypted**: document contents (personal space, shares, workgroups, upload requests) and their
  thumbnails.
* **Not encrypted**: mail attachments (such as the mail logo), signatures, and metadata (file names, sizes,
  checksums), which stay in PostgreSQL and MongoDB.
* **Disabled by default**: upgrading to 6.5.5 changes nothing until you enable it.
* **Transparent for users**: the REST API, ui-user, ui-admin and ui-upload-request are unchanged.
  Files are encrypted on upload and decrypted on download by linshare-core.

> Warning:<br/>
Once files are encrypted, they can only be read with their master key. **Losing the master key means
losing the files.** Back it up as carefully as the database.

### 2) How it works

LinShare uses envelope encryption:

1. Each file gets its own random **data key** (AES-256).
2. The content is split into chunks (4 MiB by default). Each chunk is encrypted with AES-256-GCM and
   bound to its position and to its file: a chunk that is modified, swapped or moved fails to decrypt.
3. The data key is encrypted (wrapped) by a **master key**, which is either:
   * a **local key file** on the LinShare server, for development and tests;
   * a **transit key in OpenBao or HashiCorp Vault**, for production. The master key never leaves
     Vault: LinShare sends the data key to Vault to have it wrapped or unwrapped.
4. The stored file starts with a header (`LSE1`) that records the format version, the chunk size, the
   name of the master key and the wrapped data key. The encrypted chunks follow.

Partial downloads (HTTP `Range` header) only decrypt the chunks they need; on S3 and Swift, only those
chunks are read from the storage.

### 3) Configuration

All the settings are in `/etc/linshare/linshare.properties`. Restart Tomcat after any change.

#### Enabling encryption

| Property | Default | Description |
|---|---|---|
| `linshare.documents.encryption.read-enabled` | `false` | Decrypt encrypted files on download. On its own, it encrypts nothing. |
| `linshare.documents.encryption.write-enabled` | `false` | Encrypt new files. Requires `read-enabled=true`. Also enables the migration batch, which encrypts the existing files (see [section 5](#migration)). |
| `linshare.documents.encryption.allow-legacy-read` | `true` | Serve files still stored in clear (uploaded before encryption was enabled). Set it to `false` once every file is encrypted. `false` requires `write-enabled=true`. |
| `linshare.documents.encryption.chunk-size` | `4194304` | Size of the encrypted chunks, in bytes (4 MiB). It is recorded in each file: changing it only affects new files. |

#### Master key

| Property | Default | Description |
|---|---|---|
| `linshare.documents.encryption.key-provider` | `local` | `local` (key file) or `vault` (OpenBao/Vault). |
| `linshare.documents.encryption.key-id` | `default` | `local` only: name of the master key, recorded in each file. |
| `linshare.documents.encryption.local.master-key-file` | | `local` only: file holding the master key (exactly 32 raw bytes). |
| `linshare.documents.encryption.vault.address` | | `vault` only: Vault URL, e.g. `https://openbao.example.com:8200`. |
| `linshare.documents.encryption.vault.allow-insecure-http` | `false` | Accept an `http://` Vault address. The Vault token is then sent in clear on the network: for tests, or for a Vault on the same host only. |
| `linshare.documents.encryption.vault.token-file` | | `vault` only: file holding the Vault token. The token is never written in the properties file. The file is read again whenever Vault refuses the token (HTTP 403), so a Vault Agent can renew it without restarting LinShare. |
| `linshare.documents.encryption.vault.transit-key-name` | | `vault` only: name of the transit key. With `vault`, this name is used as key id and `key-id` is ignored. |
| `linshare.documents.encryption.vault.namespace` | | `vault` only, since 6.5.6: OpenBao/Vault namespace holding the transit engine, e.g. `secnumcloud/deployment-1`. Empty: the root namespace. The token must come from this namespace or from a parent. |
| `linshare.documents.encryption.vault.transit-mount` | `transit` | `vault` only, since 6.5.6: mount path of the transit engine in that namespace, e.g. `linshare-transit`. |

#### Key rotation (optional)

| Property | Default | Description |
|---|---|---|
| `linshare.documents.encryption.previous-key-id` | | Key id (or transit key name) of the previous master key. Setting it enables the rotation batch. |
| `linshare.documents.encryption.previous-key-provider` | same as `key-provider` | `local` or `vault`. Allows moving from a local key to Vault. |
| `linshare.documents.encryption.local.previous-master-key-file` | | File holding the previous local master key. |
| `linshare.documents.encryption.vault.previous-transit-key-name` | | Name of the previous transit key. |
| `linshare.documents.encryption.vault.rewrap-enabled` | `false` | Rotation inside Vault: after a new version of the same transit key is created, moves each file onto the latest version. |

#### Batches

The two batches run with the `batches` Spring profile.

| Property | Default | Description |
|---|---|---|
| `job.encryption.migration.cron.expression` | `0 45 0 * * ?` (0:45 every day) | Encrypts the files still stored in clear. Runs only when `write-enabled=true`. |
| `job.encryption.rotation.cron.expression` | `0 30 1 * * ?` (1:30 every day) | Moves the files from the previous master key to the current one. Runs only when `previous-key-id` is set or `vault.rewrap-enabled=true`. |

Both batches can run as often as needed: a file already processed is skipped at little cost. Each file
is written to a temporary copy, checked (read back and compared with the checksum recorded at upload),
then replaces the original.

> Warning:<br/>
In a cluster, enable the `batches` profile on **one node only**. The nodes do not coordinate: two
nodes working on the same file report errors for files that the other node processed. No file is
damaged, but the reports are wrong.

#### Startup checks

LinShare refuses to start, with a message naming the properties, when:

* `write-enabled=true` and `read-enabled=false`;
* `allow-legacy-read=false` and `write-enabled=false`;
* the Vault address uses `http://` and `vault.allow-insecure-http=false`;
* a required property of the chosen key provider is missing;
* the local key file is missing, unreadable or not exactly 32 bytes long.

Since 6.5.6, LinShare also tries the access to OpenBao/Vault at startup, by encrypting and decrypting
with the transit key. If the token is refused, or if the server is sealed or does not answer, LinShare
**starts anyway** and logs an error with the likely cause: uploads and downloads of encrypted files fail
until it is solved. A server that does not answer delays the startup by about 10 seconds.

### 4) Enabling encryption

#### With a local key (development and tests)

Generate a 32-byte key, readable by the Tomcat user only:

```
head -c 32 /dev/urandom > /etc/linshare/keys/master.key
chown tomcat:tomcat /etc/linshare/keys/master.key
chmod 400 /etc/linshare/keys/master.key
```

Then in `linshare.properties`:

```
linshare.documents.encryption.read-enabled=true
linshare.documents.encryption.write-enabled=true
linshare.documents.encryption.key-provider=local
linshare.documents.encryption.key-id=master-2026
linshare.documents.encryption.local.master-key-file=/etc/linshare/keys/master.key
```

#### With OpenBao or Vault (production)

Create the transit key, a policy and a token for LinShare. The examples use the `bao` command; with
HashiCorp Vault, use `vault` instead.

```
bao secrets enable transit
bao write -f transit/keys/linshare-kek
```

Policy `linshare.hcl`:

```
path "transit/encrypt/linshare-kek" { capabilities = ["update"] }
path "transit/decrypt/linshare-kek" { capabilities = ["update"] }
# Only for vault.rewrap-enabled=true (rotation inside Vault):
path "transit/rewrap/linshare-kek"  { capabilities = ["update"] }
path "transit/keys/linshare-kek"    { capabilities = ["read"] }
```

```
bao policy write linshare linshare.hcl
bao token create -policy=linshare -period=24h -field=token > /etc/linshare/vault/token
chown tomcat:tomcat /etc/linshare/vault/token
chmod 400 /etc/linshare/vault/token
```

A periodic token must be renewed before its period ends: use a Vault Agent that writes the renewed
token to the same file.

Then in `linshare.properties`:

```
linshare.documents.encryption.read-enabled=true
linshare.documents.encryption.write-enabled=true
linshare.documents.encryption.key-provider=vault
linshare.documents.encryption.vault.address=https://openbao.example.com:8200
linshare.documents.encryption.vault.token-file=/etc/linshare/vault/token
linshare.documents.encryption.vault.transit-key-name=linshare-kek
```

If the transit engine is in a namespace, or mounted on another path than `transit`, run the commands
above in this namespace, replace `transit/` with the mount path in the commands and in the policy, and add
for example:

```
linshare.documents.encryption.vault.namespace=secnumcloud/deployment-1
linshare.documents.encryption.vault.transit-mount=linshare-transit
```

After the restart, every new file is encrypted. If Vault cannot be reached, uploads fail with error
`3013` and downloads of encrypted files with error `3012`.

### 5) <a name="migration">Encrypting the existing files</a>

When `write-enabled=true`, the migration batch encrypts the files uploaded before encryption was
enabled, at 0:45 every night. Meanwhile, these files are still served in clear
(`allow-legacy-read=true`).

At the end of each run, the batch logs how many files are still in clear. Once everything is encrypted,
it logs:

```
Every document and thumbnail is encrypted: linshare.documents.encryption.allow-legacy-read can now be set to false.
```

Then set `allow-legacy-read=false` and restart. From then on, a file found in clear is refused instead
of being served.

> Note:<br/>
On S3, a file larger than 5 GiB is replaced with a multipart copy. Add a lifecycle rule to the bucket
that aborts incomplete multipart uploads, so that a copy interrupted by a server stop does not stay in
the bucket.

### 6) Rotating the master key

Rotation never encrypts the file contents again: it only re-wraps the data key in each file header,
which is fast.

#### Moving to a new key

Keep the previous key available, set the new key as the current one, and name the previous one. For
example, from a local key to OpenBao:

```
linshare.documents.encryption.key-provider=vault
linshare.documents.encryption.vault.address=https://openbao.example.com:8200
linshare.documents.encryption.vault.token-file=/etc/linshare/vault/token
linshare.documents.encryption.vault.transit-key-name=linshare-kek

linshare.documents.encryption.previous-key-provider=local
linshare.documents.encryption.previous-key-id=master-2026
linshare.documents.encryption.local.previous-master-key-file=/etc/linshare/keys/master.key
```

New files use the new key, and files not yet rotated are still readable with the previous one. The
rotation batch then moves every file onto the new key. Once a run reports `errors: 0`, remove the
`previous-*` properties, restart, and retire the previous key.

> Warning:<br/>
A previous transit key is read in the same namespace and on the same mount path as the current one. Files
encrypted with a transit key of another namespace or mount path cannot be rotated to the new one: do not
change these two settings once files have been encrypted.

#### New version of the same Vault key

```
bao write -f transit/keys/linshare-kek/rotate
```

Then set `linshare.documents.encryption.vault.rewrap-enabled=true`. The token needs the `rewrap` and
`keys` permissions shown in the policy above. The rotation batch moves every file onto the latest
version with the transit `rewrap` endpoint: the data key never leaves Vault. Once a run reports
`errors: 0`, the older versions can be retired in Vault (`min_decryption_version`).

### 7) Disabling encryption

There is no batch that decrypts the files. Setting `write-enabled=false` only stops encrypting new
files: the files already encrypted stay encrypted, and they need `read-enabled=true` and their key to
be read. With `read-enabled=false`, encrypted files are refused (error `3012`), never served encrypted.

### 8) Errors

| Code | Meaning |
|---|---|
| `3012` `FILE_CONTENT_UNREADABLE` | The file cannot be decrypted: key missing or refused, file altered, or encrypted file while `read-enabled=false`. |
| `3013` `FILE_ENCRYPTION_FAILED` | The file could not be encrypted on upload, for example because Vault cannot be reached. |
