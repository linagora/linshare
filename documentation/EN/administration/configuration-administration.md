# System Settings

  * [Path and Files](#num1)
  * [Databases](#num2)
      * [PostgreSQL](#num21)
      * [MongoDB](#num22)
  * [SMTP Settings](#num3)
  * [SSO](#num4)
      * [OIDC](#num41)
  * [ClamAV antivirus ](#num5)
  * [Job scheduler](#num6)
  * [JWT (JSON Web Token)](#num7)
  * [Application startup modes](#num8)
  * [Document storage](#num9)
  * [Thumbnail engine](#num10)
  * [Additional settings](#num11)
  * [Audit](#num12)
  * [Cross-origin requests (CORS)](#num13)
  * [Documents created from a URL](#num14)

System settings can be done in the file `/etc/linshare/linshare.properties`.
>Note:<br/>
Restarting tomcat is required so that linshare-core can take the settings from `/etc/linshare/linshare.properties` into account.

Here are all parameters from the __properties__ file:

## <a name="num1">Path and Files</a>

-   java.io.tmpdir (`/tmp/` by default).
-   log4j2.configuration (`file:/etc/linshare/log4j2.properties` by default).
-   linshare.config.path (`file:/etc/linshare/` by default).

## <a name="num2">Databases</a>

### <a name="num21">PostgreSQL</a>

-   linshare.db.driver.class : database driver.
    -   `org.postgresql.Driver` PostgreSQL database driver (by default);
    -   `org.h2.Driver` H2 database driver.
-   linshare.db.username : database username: (`linshare` by default).
-   linshare.db.password : database password: (`linshare` by default).
-   linshare.db.url : database host.
    Format : `connector:base://ip|hostname:port/database_name`: (`jdbc:postgresql://localhost:5432/linshare` by default).
-   linshare.db.pool.maxactive : maximum number of active connections (`100` by default).
-   linshare.db.pool.maxidle : maximum number of standby connections (`30` by default).
-   linshare.db.pool.maxwait : maximum number of waiting connections (`10000` by default).
-   linshare.db.pool.timebetweenevictionrunsmillis : delay between two recoveries (`180000` by default).

### <a name="num22">MongoDB</a>

-   linshare.mongo.client.uri : standard URI connection scheme to connect to (`mongodb://linshare:linshare@127.0.0.1:27017/linshare` by default)
-   linshare.mongo.gridfs.smallfiles.client.uri : standard URI connection scheme to connect to store tiny files such as thumbnails, mail attachments... (`mongodb://linshare:linshare@127.0.0.1:27017/linshare-files` by default).
-   linshare.mongo.gridfs.bigfiles.client.uri: store all files in MongoDB GridFS (`mongodb://linshare:linshare@127.0.0.1:27017/linshare-bigfiles` by default). Not recommended for production mode, it is advised to use instead **Jcloud** as a file data store (Amazon S3, Swift, Ceph, filesystem).

-   linshare.mongo.connect.timeout (`30000` by default)
-   linshare.mongo.socket.timeout (`30000` by default)
-   linshare.mongo.write.concern:
    -   `MAJORITY`: waits on a majority of servers for the write operation (by default).
    -   `JOURNALED`: Writes operations wait for the server to group commit to the journal file on disk.
    -   `ACKNOWLEDGED`: Writes operations that use this write concern will wait for acknowledgement, using the default write concern configured on the server.

## <a name="num3">SMTP Settings</a>

-   mail.smtp.host : IP address or domain to connect to SMTP service (`smtp.yourdomain.com` by default).
-   mail.smtp.port : port to connect to SMTP service (`25` by default).
-   mail.smtp.auth.needed :
    -   `true` : enable authentication by username/password in order to connect to SMTP service using `mail.smtp.user` and `mail.smtp.password`.
    -   `false` : no authentication is required (by default).
-   mail.smtp.user : username to connect to SMTP service (`user` by default).
-   mail.smtp.password : password to connect to SMTP service (`password` by default).
-   mail.smtp.charset : Charset used for the SMTP service (`UTF-8` by default).
-   mail.smtp.ssl.enable: (`false` by default)
-   mail.smtp.starttls.enable: (`false` by default)

## <a name="num4">SSO</a>

-   sso.header.allowfrom.enable:
    -   `true`: enable IP address filtering of SSO proxies (by default).
    -   `false`: disable IP address filtering of SSO proxies.
-   sso.header.allowfrom : IP address list of SSO proxies that are allowed to inject HTTP headers. Separator is comma (`127.0.0.1` by default).
-   sso.header.user : HTTP header that contains the user id that is authenticated by the SSO service.

> Note:<br />
Concret example would be the creation of several domains invited in LinShare with several URLs. It would be then possible to force each vhost to search for an authenticated user in a specific domain.

### <a name="num41">OIDC</a>

See the installation guides for the setup with [LemonLDAP::NG](../installation/sso-lemonldap-using-OIDC-opaque-tokens.md) or [Microsoft Azure](../installation/sso-microsoft-azure-using-OIDC-JWT-tokens.md).

-   oidc.on : enable OIDC (`false` by default).
-   oidc.issuerUri : URL of the identity provider (`http://auth.linshare.local` by default).
-   oidc.client.id and oidc.client.secret : LinShare client registered at the identity provider (`linshare` by default).
-   oidc.allowed.audiences (since LinShare 6.5.6) : comma-separated list of the OIDC clients whose tokens are accepted. Empty by default: only `oidc.client.id` is accepted. When it is set, it replaces `oidc.client.id`, which must be in the list too. For example, with a mobile application:
```
oidc.allowed.audiences=linshare,linshare-mobile
```

A token issued for another client is refused, and the backend logs a warning starting with `OIDC ID token refused`, `OIDC tokens refused` or `OIDC opaque token refused`. It usually gives the client to add, if you trust it.

> Note:<br />
Since LinShare 6.5.6, only the `SIMPLE` and `ADMIN` roles are taken from the OIDC role claim. Any other value gives the default role of the domain.

## <a name="num5">ClamAV antivirus</a>

-   virusscanner.clamav.host : IP address of the antivirus host (`localhost` by default).
-   virusscanner.clamav.port : Available port to connect to the host machine (`3310` by default).
-   virusscanner.limit.filesize : Any file larger than the defined size (in bytes) will not be scanned by the antivirus (`50000000`  ( 50 Mégabytes by default). by default)

>Note:<br/>
Activation of this feature can be done in the administration menu of LinShare. See [linshare-admin](linshare-admin.md) for more details.

## <a name="num6">Job scheduler</a>

-   job.document.cleaner.activation
    -   `true` enable job that removes old files ;
    -   `false` disable this job (by default).
-   job.document.cleaner.cron.expression: frequency of the job that clears old files (`00011?`, each year by default).
-   job.ldapgroups.cron.expression (`000/4**?`, every 4 hours by default).
-   job.mimetype.cron.expression: frequency of the job that checks and updates file MIME types (`0300**?`, every day at 0:30 by default).
-   job.shares.cron.expression: frequency of the job that clears expired shares (`0300**?`, every day at 0:30 by default).
-   job.shares.undownloaded.notification.cron.expression (`006**?`, every day at 6:00 by default).
-   job.users.cron.expression (`000**?`, every day at midnight by default).
-   job.users.delay.before.purge (`7` by default).

> Warning :<br />
Even if a job that clears expired data and/or expired shares is configured to run, nothing will be remove unless the setting `job.document.cleaner.activation` is not set to `true`.

Encryption at rest jobs (see [How to encrypt files at rest](how-to-encrypt-files-at-rest.md)):

-   job.encryption.migration.cron.expression: frequency of the job that encrypts the files stored before encryption was enabled (`0 45 0 * * ?`, every day at 0:45 by default). Does nothing unless `linshare.documents.encryption.write-enabled=true`.
-   job.encryption.rotation.cron.expression: frequency of the job that moves the files from the previous master key to the current one (`0 30 1 * * ?`, every day at 1:30 by default). Does nothing unless `linshare.documents.encryption.previous-key-id` is set or `linshare.documents.encryption.vault.rewrap-enabled=true`.

> Warning :<br />
In a cluster, run these two jobs on one node only (the `batches` profile).

## <a name="num7">JWT (JSON Web Token)</a>

-   jwt.global.key.private.path: private key location (by default `/etc/linshare/id_rsa`)
-   jwt.global.key.public.path: public location (by default `/etc/linshare/id_rsa.pub`)
-   jwt.issuer: token issuer of LinShare (by default `LinShare`)
-   jwt.expiration: LinShare token expiration time (by default `300`)
-   jwt.token.max.lifetime: maximum accepted token expiration time coming from any external application (by default `300`)

See [linshare-admin](../../EN/administration/how-to-use-jwt.md) for more details.

## <a name="num8">Application startup mode</a>

-   linshare.mode.production :
    -   `true` : in production (by default);
    -   `false` : otherwise: display server errors details on the clients.

## <a name="num9">Document storage (JCloud)</a>

> Remember to set your profile to `jcloud` to use those storages. `gridfs` is deprecated.

### Storage mode selection
- **linshare.documents.storage.mode**
    - `filesystem`: stores documents on file system for local storage (by default)
    - `swift-keystone`: stores documents into swift without region support (generic).
    - `openstack-swift`: stores documents into openstack swift with region support(regionId will be mandatory).
    - `aws-s3`: stores documents into Amazon S3. 
    - `s3` :  stores document through s3 protocols
- **linshare.documents.storage.providers**: is a list of supported providers, for which we tested and/or provided a specific connector. But you can try to add jcloud compatible storage modes to be used by our default implementation. Storage mode selected in `linshare.documents.storage.mode` must be available in this property.

### Storage parameters
* For local storage (by default)
  - **linshare.documents.storage.filesystem**: path to the local storage (`directory=/var/lib/linshare/filesystemstorage` by default)

* For online storage:
  - **linshare.documents.storage.endpoint**: online storage IP address (`http://127.0.0.1:5000/v2.0` by default)
  - **linshare.documents.storage.identity**: online storage username (`identity` by default)
  - **linshare.documents.storage.credential**: online storage password (`password` by default)
  - **linshare.documents.storage.bucket**: online storage bucket (`e0531829-8a75-49f8-bb30-4539574d66c7` by default)
  - **linshare.documents.storage.multipartupload**: do you want multipart upload (`false` by default)  
  - If using `openstack-swift` :
    - **linshare.documents.storage.regionId**: region id to use 
    - **linshare.documents.storage.keystone.version**: keystone version to use
    - **linshare.documents.storage.project.name**: project name to use
    - **linshare.documents.storage.multipartupload**: should be set to `true`
  - If using`s3` or `aws-s3` : 
    - **linshare.documents.storage.forceS3SignatureVersion**: integer forcing a specific signature version. Accepted values are 2 or 4; others will be ignored and version will be chosen automatically by jcloud (default is 0)
    - **linshare.documents.storage.endpoint**: becomes optional. If absent, `identity` and `credential` will be used to connect.
    
> Note: `linshare.documents.storage.identity` can be replaced by `linshare.documents.storage.user.domain` & `linshare.documents.storage.user.name` (both must be present)

### Additional jcloud parameters
There are additional jcloud properties that can be added though a configuration file inside `linshare.war` that you can edit `/WEB-INF/classes/OPTIONAL-springContext-storage-jcloud.xml` :
Here are default added properties :
```		
<property name="jcloudProperties">
    <map>
        <entry key="jclouds.trust-all-certs" value="${linshare.jclouds.trust-all-certs}" />
        <entry key="jclouds.wire.log.sensitive" value="${linshare.jclouds.wire.log.sensitive}" />
        <entry key="jclouds.headers" value="${linshare.jclouds.headers}" />
        <entry key="jclouds.wire" value="${linshare.jclouds.wire}" />
        <entry key="jclouds.user-threads" value="${linshare.jclouds.user-threads}" />
    </map>
</property>
```
`key` must correspond to a jcloud property, `value` can be added to you Linshare property file as any other property. You can modify this list at will to add new properties to jcloud configuration.

### Encryption at rest
LinShare can encrypt document contents and thumbnails before writing them to the storage (AES-256-GCM, one key per file, wrapped by a local master key or an OpenBao/Vault transit key). Disabled by default. See [How to encrypt files at rest](how-to-encrypt-files-at-rest.md) for the setup, the migration of existing files and key rotation.

- **linshare.documents.encryption.read-enabled**: decrypt encrypted files on download (`false` by default).
- **linshare.documents.encryption.write-enabled**: encrypt new files and existing ones (`false` by default). Requires `read-enabled=true`.
- **linshare.documents.encryption.allow-legacy-read**: serve files still stored in clear (`true` by default). Set it to `false` once every file is encrypted.
- **linshare.documents.encryption.chunk-size**: size of the encrypted chunks in bytes (`4194304` by default).
- **linshare.documents.encryption.key-provider**: `local` (key file, for tests) or `vault` (OpenBao/Vault, for production) (`local` by default).
- **linshare.documents.encryption.key-id** and **linshare.documents.encryption.local.master-key-file**: name and file of the local master key.
- **linshare.documents.encryption.vault.address**, **vault.token-file**, **vault.transit-key-name**, **vault.allow-insecure-http**: Vault connection.
- **linshare.documents.encryption.vault.namespace** (empty by default) and **vault.transit-mount** (`transit` by default), since LinShare 6.5.6: namespace and mount path of the transit engine.
- **linshare.documents.encryption.previous-key-id**, **previous-key-provider**, **local.previous-master-key-file**, **vault.previous-transit-key-name**, **vault.rewrap-enabled**: key rotation.

## <a name="num10">Thumbnail engine</a>

-   linshare.documents.thumbnail.enable :
    -   `true`: enable text and image files thumbnail generation
    -   `false`: Otherwise.
-   linshare.documents.thumbnail.pdf.enable :
    -   `true`: enable libreoffice and pdf document thumbnail generation
    -   `false`: Otherwise (by default).
-   linshare.linthumbnail.dropwizard.server (`http://0.0.0.0:8090/linthumbnail?mimeType=%1$s` by default)

## <a name="num11">Additional settings</a>

-   linshare.download.archive.maximum.size (`900000000` by default)
-   linshare.encipherment.tmp.dir (`/var/lib/linshare/tmp` by default)
-   linshare.multidomain.enable (`false` by default)
-   linshare.rest.files.size.validation (`true` by default)
-   linshare.warn.owner.about.guest.expiration.days.before (`7` by default)
-   mail.attchment.limit.size (`393216` by default)
-   spring.profiles.active (`default,jcloud,mongo,batches` by default)
-   uota.cron.expression (`000**?` by default)

## <a name="num12">Audit</a>

Since LinShare 6.5.5, the IP address of the client is stored in the audit log entries (MongoDB `audit_log_entries`, field `ipAddress`). It is personal data: it is not returned by the REST API nor written in the logs, and the GDPR anonymization of a user removes it from the entries made by this user (entries recorded under a system account, such as anonymous share downloads or upload request contacts, are not reached). Entries created by batches have no IP address.

-   linshare.audit.client.ip.header: HTTP header holding the IP address of the client (empty by default: the address of the connection is stored, which is the one of the last proxy, not of the client). Use the header filled by the last trusted proxy in front of LinShare:
    -   Docker, UI containers exposed directly to clients: `X-Forwarded-For`. The UI Apache adds the client address at the end of the list and LinShare uses the last value, so a client can not forge it.
    -   Kubernetes, ingress-nginx in front of the UI containers: `X-Real-IP`. The ingress overwrites it with the client address and the UI Apache passes it unchanged (`X-Forwarded-For` would give the address of the ingress pod). The ingress must see the client address (`externalTrafficPolicy: Local` on its Service, or PROXY protocol on the load balancer), otherwise a node address is stored.

> Warning :<br />
Never use `X-Real-IP` when no proxy overwrites it: a client could set any address. The header is trusted from any peer, so the backend and the UI must only be reachable through the proxy (for example with a Kubernetes NetworkPolicy). A value that is not an IP address is ignored.

With the Docker image, add the property to `linshare.extra.properties` in the configuration directory, for example:
```
linshare.audit.client.ip.header=X-Forwarded-For
```

## <a name="num13">Cross-origin requests (CORS)</a>

Since LinShare 6.5.6, a web application served on another origin (scheme, host and port) than the API can call it from a browser only if its origin is declared. The LinShare UIs served on the same origin as the API do not need it.

-   linshare.cors.allowed-origins : comma-separated list of the allowed origins (empty by default: every cross-origin request is refused by the browsers). Each origin can be:
    -   an exact origin: `https://app.example.com`;
    -   all the subdomains of a domain: `https://*.example.org`;
    -   any port of a host: `https://app.example.com:[*]`.

For example:
```
linshare.cors.allowed-origins=https://app.example.com,https://*.example.org
```

> Warning :<br />
An allowed origin can call the API with the session of the logged-in user: declare only origins you trust. LinShare refuses to start if a value is not one of these forms, `*` alone included.

## <a name="num14">Documents created from a URL</a>

LinShare can create a document from a URL: the server downloads the file itself. Since LinShare 6.5.6, only `http` and `https` URLs to public addresses are downloaded, and never through a proxy, even one configured for the JVM. Each redirect is checked too.

-   linshare.rest.files.url.allowed.networks : comma-separated list of the non-public IP addresses or networks (CIDR) from which a download is allowed, for example `10.1.0.0/16,192.168.1.10,fd00::/8` (empty by default: public addresses only).
-   linshare.rest.files.url.max.redirects : maximum number of redirects followed (`5` by default).
-   linshare.rest.files.url.idle.timeout : maximum duration, in seconds, of the connection and of each wait for data (`60` by default).
-   linshare.rest.files.url.total.timeout : maximum duration, in seconds, of a whole download (`1800` by default).

> Warning :<br />
Every user who can create a document from a URL can read what the server can reach in the allowed networks. Declare the smallest networks possible, or single addresses.
