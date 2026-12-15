This is my mail server project.

I know you're going to tell me yet another open source mail server distribution... your right !

I searched another mail server distribution... and i've tested some like mailcow...mailu...iredmail...mail-in-a-box...kopano... openxchange...
But not reponds to my need... principaly to work in full container without adherence to the host... to be abel to work fluently also on kubernetes...

<img width="740" height="422" alt="Carbone-Mail-Server-+-6" src="https://github.com/user-attachments/assets/eb4b2802-6a90-465a-b68b-e5c2c08e7c61" />


```mermaid
flowchart TB
    subgraph External["External Zone (Internet)"]
        Browser["Web Browser"]
        MailClient["Mail Client<br/>(Thunderbird / Mobile)"]
        ExtMX["External MX Servers"]
    end

    subgraph DMZ["DMZ / Public Entry Zone"]
        RP["Reverse Proxy<br/>(HAProxy / Caddy / Traefik)<br/>TCP 80 / 443"]
    end

    subgraph Internal["Internal Network (Containers / Cluster)"]
        Bulwark["Bulwark Webmail<br/>(JMAP Client)<br/>TCP 8080"]
        Casdoor["Casdoor IdP<br/>(OIDC / OAuth2 / LDAP)<br/>HTTP 8000 | LDAP 389"]
        Stalwart["Stalwart Mail Server<br/>JMAP 8080 | SMTP 25,465,587 | IMAPS 993"]
    end

    subgraph Storage["Persistence Zone"]
        DB_Casdoor[("Casdoor DB<br/>(PostgreSQL)")]
        DB_Stalwart[("Stalwart Storage<br/>(Index + S3/FS Blobs)")]
    end

    %% Web & JMAP Flows via Reverse Proxy
    Browser -- "HTTPS (443)<br/>mail / auth / jmap" --> RP
    RP -- "HTTP (8080)<br/>Webmail UI" --> Bulwark
    RP -- "HTTP (8000)<br/>OIDC Login" --> Casdoor
    RP -- "HTTPS/JMAP (8080)<br/>JMAP API & Admin" --> Stalwart

    %% Direct Mail Flows (or via Proxy Protocol)
    ExtMX <-- "SMTP (25)<br/>MTA-to-MTA + STARTTLS" --> Stalwart
    MailClient -- "IMAPS (993) / SMTPS (465, 587)" --> Stalwart

    %% Internal Authentication & API Flows
    Bulwark -- "OIDC Code Exchange<br/>HTTP (8000)" --> Casdoor
    Bulwark -- "JMAP Requests + Bearer JWT<br/>HTTP (8080)" --> Stalwart
    Stalwart -- "JWKS / OIDC Validation (8000)<br/>or LDAP Bind (389)" --> Casdoor

    %% Persistence
    Casdoor --- DB_Casdoor
    Stalwart --- DB_Stalwart
```

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Web as Bulwark (Webmail)
    participant IdP as Casdoor (IdP)
    participant Mail as Stalwart Mail
    participant MX as External MX Server

    rect rgb(240, 248, 255)
        Note over User, Mail: Flow 1: Webmail SSO Authentication (OIDC + JMAP)
        User->>Web: Access https://mail.domain.tld
        Web-->>User: 302 Redirect to Casdoor (/login/oauth/authorize)
        User->>IdP: Authenticate (Login + MFA)
        IdP-->>Web: Callback with Authorization Code
        Web->>IdP: Exchange Code -> access_token (JWT) + id_token
        Web->>Mail: JMAP Request (Authorization: Bearer <JWT>)
        Mail->>IdP: Verify JWT signature (/.well-known/jwks)
        IdP-->>Mail: Valid public key
        Mail-->>Web: JMAP JSON Response (Email list)
    end

    rect rgb(245, 255, 245)
        Note over User, MX: Flow 2: SMTP / IMAP Sending & Receiving
        User->>Mail: Connect IMAPS (993) / SMTPS (465)
        Mail->>IdP: Verify XOAUTH2 or LDAP Bind (389)
        IdP-->>Mail: Authentication OK
        User->>Mail: Send email (SMTP Submission)
        Mail->>MX: Outbound SMTP delivery (Port 25 + DKIM/SPF)
    end
```

Features roadmap :
- [ ] All in container (container engine agnostic, all rootless, no special cap needed, no host dependence)
- [ ] SSO Everywhere : OpenIdc/xoauth2
- [ ] MFA where possible
- [ ] All user stored in database (rockdb and files and after maybe mysql or postgresql) for Stalwart
- [ ] IMAP/JMAP
- [ ] Webmail
- [ ] Sieve filter
- [ ] Active Sync for the mobile sync
- [ ] MTA for all mail traffic and routing
- [ ] Dkim, SPF and DMarc support
- [ ] SSO with the IDP 
- [ ] fail2ban at reverse proxy level (haproxy/nginx/envoy i've not chosen for the moment, but not iptable that are outside of the container)
- [ ] Admin Web tool to manage the user in the database (and protected with OpenIdc too)
- [ ] Antispam support
- [ ] Mail statistics and Dmarc report dashboard 
- [ ] Regulards Check/alarms : mx, dkim, spf, dmarc per domain.
- [ ] Client autoconfiguration support for auto-discovery protocoles (mozilla autoconfig, microsoft autodiscover, apple mobileconfig)
- [ ] API Graph [Libregraph](https://libregraph.github.io/) (JMAP seem to cover this aspect) ?! 

Componants lists :
- ~~[ ] Dovecot for IMAP and Sieve filter~~ (Integrated in Stalwart)
- ~~[ ] Postfix for SMTP~~ (Integrated in Stalwart)
- ~~[ ] rspamd for antispam~~ (Antispam are already integreted in stalwart, but in futur we can add rspamd with milter protocol)
- ~~[ ] automx2 or email-autoconf for client autoconfiguration protocoles~~ (integreted in Stalwart)
- [ ] Mail Serveur jmap/imap/pop3/manage sieve/active sync/smtp/Dkim/SPF and DMarc : [Stalwart](https://stalw.art)

- ~~[ ] Sogo for webmail, calendar, contact and active sync~~ (Replaced by Bulkwart Mail)
- [ ] WebMail : [Bulkwart Mail](https://bulwarkmail.org)

- ~~[ ] Mysql/Postgresql for SQL databases~~  (Stalwart use rockdb and file, and Bulkwart use JMAP with Stalwart)

- ~~[ ] Keycloak for SSO~~ (Replaced by casdoor)
- [ ] SSO IDP [Casdoor](https://casdoor.ai/)

- [ ] reverse proxy : haproxy/envoy ou nginx
- [ ] clickhouse for statistic
- [ ] grafana for dashboard + prometheus (to scrap Stalwart and Bulkwart Mail metrics)
