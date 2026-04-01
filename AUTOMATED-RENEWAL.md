# Automated Certificate Renewal on IBM i with DCM-tools

## Strategy for Solutions (Let's Encrypt) and INFOCON (GoDaddy) Certificate Lines

---

## Background: Why Automation Is Now Required

The CA/Browser Forum has approved a roadmap to progressively shorten TLS certificate maximum validity periods:

| Effective Date | Max Certificate Validity |
| -------------- | ------------------------ |
| 2026 (current) | ~200 days                |
| 2027           | ~100 days                |
| 2028           | ~47 days                 |

At 47-day lifetimes, manual certificate renewal becomes operationally infeasible. Automation is no longer optional — it is a hard requirement by 2028 at the latest. Planning and implementing automation now is strongly recommended.

---

## Environment

| Component                              | Value                             |
| -------------------------------------- | --------------------------------- |
| IBM i Certificate Store                | Digital Certificate Manager (DCM) |
| DCM Automation Tool                    | DCM-tools (ThePrez/DCM-tools)     |
| INFOCON DNS Host                       | EasyDNS                           |
| INFOCON CA                             | GoDaddy (commercial)              |
| Solutions DNS Host for gmdvision.org   | googledomains.com                 |
| Solutions DNS Host for gmdsolution.com | panelbox.net                      |
| Solutions CA                           | Let's Encrypt (free, ACME-native) |

**Important:** The two product lines use **three different DNS providers**. Each requires its own DNS-01 hook scripts. There is no shared DNS infrastructure between Solutions and INFOCON.

---

## How ACME Certificate Renewal Works

The ACME protocol (used by Let's Encrypt and others) requires proving you control the domain before issuing a certificate. The two most common methods are:

- **HTTP-01** — Place a token file at `http://yourdomain.com/.well-known/acme-challenge/`. Requires port 80 to be publicly accessible.
- **DNS-01** — Create a `_acme-challenge.yourdomain.com` TXT record via your DNS provider's API. Works even if your IBM i is behind a firewall and is the preferred method for IBM i environments.

**DNS-01 is the recommended approach for all three domains** since it works regardless of firewall configuration, but each domain requires its own hook scripts targeting its respective DNS provider API.

---

## Architecture Overview

```
+-------------------------------------------------------------+
|                        IBM i (PASE)                         |
|                                                             |
|  +-------------+    +--------------+    +---------------+   |
|  | acme-client |--->| dcmrenewacme |--->| DCM *SYSTEM   |   |
|  |  or Certbot |    | (dcmimport)  |    |  Key Store    |   |
|  +------+------+    +--------------+    +---------------+   |
|         |                                                   |
+---------+---------------------------------------------------+
          | DNS-01 Challenges (separate per domain)
          |
          +---> EasyDNS API          (INFOCON domains)
          |
          +---> Google Domains API   (gmdvision.org)
          |
          +---> panelbox.net API     (gmdsolution.com)
```

Each DNS provider requires its own deploy/cleanup hook scripts. The ACME client (acme-client or Certbot) calls the appropriate hook based on which domain is being renewed.

---

## Important: What `dcmrenewacme` Actually Does

The `dcmrenewacme` command does **not** call Certbot internally. It calls:

```
/QOpenSys/pkgs/bin/acme-client -F <domain>
```

This is the **OpenBSD `acme-client`** tool, available as a PASE package on IBM i. It is a lightweight ACME client that talks to Let's Encrypt. After `acme-client` obtains the certificate files, `dcmrenewacme` passes them to `CertRenewer` which calls `dcmimport` to load them into DCM.

This is important because:

- You need `acme-client` installed in PASE, not Certbot, for the native `dcmrenewacme` path
- `acme-client` is configured via `/QOpenSys/etc/acme-client.conf`, not Certbot's config files
- Certbot is still an option but is used differently (see INFOCON section below)

---

## Solutions Product Line: Let's Encrypt

Solutions uses Let's Encrypt as the CA across two domains with two different DNS providers.

### Step 1: Install Required PASE Packages

SSH into your IBM i and run:

```bash
yum install acme-client
yum install ca-certificates-mozilla
```

### Step 2: Import Mozilla Root Certificates into DCM

Let's Encrypt certificates chain to a root that DCM may not have by default:

```bash
dcmimport --installed-certs -y
```

### Step 3: Configure `acme-client`

Create or edit `/QOpenSys/etc/acme-client.conf` with both Solutions domains, each referencing its own DNS hook scripts:

```conf
authority letsencrypt {
    api url "https://acme-v02.api.letsencrypt.org/directory"
    account key "/QOpenSys/etc/acme/letsencrypt-account.key"
}

# gmdvision.org — DNS hosted at Google Domains
domain gmdvision.org {
    alternative names { www.gmdvision.org }
    domain key "/QOpenSys/etc/acme/gmdvision.org.key"
    domain full chain certificate "/QOpenSys/etc/acme/gmdvision.org.fullchain.pem"
    sign with letsencrypt
    challengetype dns-01
    dns challengetype dns-01 "/QOpenSys/etc/acme/googledomains-deploy.sh" "/QOpenSys/etc/acme/googledomains-cleanup.sh"
}

# gmdsolution.com — DNS hosted at panelbox.net
domain gmdsolution.com {
    alternative names { www.gmdsolution.com }
    domain key "/QOpenSys/etc/acme/gmdsolution.com.key"
    domain full chain certificate "/QOpenSys/etc/acme/gmdsolution.com.fullchain.pem"
    sign with letsencrypt
    challengetype dns-01
    dns challengetype dns-01 "/QOpenSys/etc/acme/panelbox-deploy.sh" "/QOpenSys/etc/acme/panelbox-cleanup.sh"
}
```

### Step 4a: Google Domains DNS-01 Hook Scripts (gmdvision.org)

> **Important Note:** Google Domains was acquired by Squarespace in 2023 and domains are being migrated. If your domain has been migrated to Squarespace, use the Squarespace DNS API instead. Check your domain's current management portal to confirm which applies.

**For Google Domains (pre-migration):**

Google Domains supports ACME DNS challenges via per-domain ACME credentials found in the domain's DNS settings under "ACME DNS API".

**Get credentials:**

1. Go to Google Domains → your domain → DNS → ACME DNS API
2. Enable ACME DNS and note the Access Token for the `_acme-challenge` subdomain

**Create `/QOpenSys/etc/acme/googledomains-deploy.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Deploy DNS-01 challenge for gmdvision.org via Google Domains ACME API
# Args: $1=domain, $2=token-value

GOOGLE_ACCESS_TOKEN="your-google-domains-acme-token"
DOMAIN="gmdvision.org"

curl -s -X POST \
  -H "Authorization: Bearer ${GOOGLE_ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{\"payload\": \"$2\"}" \
  "https://acmedns.googleapis.com/v1/acmeChallengeSets/${DOMAIN}:rotateChallenges"
```

**Create `/QOpenSys/etc/acme/googledomains-cleanup.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Cleanup DNS-01 challenge for gmdvision.org — Google Domains handles
# challenge rotation automatically, so explicit cleanup is typically not needed.
# This script can remain empty or be used for logging.
echo "Google Domains challenge cleanup called for $1"
```

Make both scripts executable:

```bash
chmod 750 /QOpenSys/etc/acme/googledomains-deploy.sh
chmod 750 /QOpenSys/etc/acme/googledomains-cleanup.sh
```

**For Squarespace (post-migration):**

If gmdvision.org has been migrated to Squarespace, you will need to use the Squarespace DNS API. Squarespace provides a DNS management API; consult their developer documentation for the correct endpoints and authentication method for creating TXT records on `_acme-challenge.gmdvision.org`.

### Step 4b: panelbox.net DNS-01 Hook Scripts (gmdsolution.com)

> **Action required:** Obtain the panelbox.net DNS API documentation and credentials before implementing these scripts. The endpoint URLs and authentication method below are placeholders — replace them with the actual panelbox.net API details.

**Get credentials:**

1. Log into your panelbox.net control panel
2. Locate the DNS API or developer access section
3. Note the API endpoint, key, and authentication method

**Create `/QOpenSys/etc/acme/panelbox-deploy.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Deploy DNS-01 challenge for gmdsolution.com via panelbox.net DNS API
# Args: $1=domain, $2=token-value
# TODO: Replace placeholders with actual panelbox.net API details

PANELBOX_API_KEY="your-panelbox-api-key"
DOMAIN="gmdsolution.com"
SUBDOMAIN="_acme-challenge"

# Replace this URL and request format with actual panelbox.net API
curl -s -X POST \
  -H "Authorization: Bearer ${PANELBOX_API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"${SUBDOMAIN}\",\"type\":\"TXT\",\"value\":\"$2\",\"ttl\":300}" \
  "https://api.panelbox.net/dns/${DOMAIN}/records"
```

**Create `/QOpenSys/etc/acme/panelbox-cleanup.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Cleanup DNS-01 challenge for gmdsolution.com via panelbox.net DNS API
# Args: $1=domain, $2=token-value
# TODO: Replace placeholders with actual panelbox.net API details

PANELBOX_API_KEY="your-panelbox-api-key"
DOMAIN="gmdsolution.com"

# Get the TXT record ID then delete it
RECORD_ID=$(curl -s \
  -H "Authorization: Bearer ${PANELBOX_API_KEY}" \
  "https://api.panelbox.net/dns/${DOMAIN}/records" \
  | grep -A2 "_acme-challenge" | grep "id" | head -1 | tr -d '"id: ,')

curl -s -X DELETE \
  -H "Authorization: Bearer ${PANELBOX_API_KEY}" \
  "https://api.panelbox.net/dns/${DOMAIN}/records/${RECORD_ID}"
```

Make both scripts executable:

```bash
chmod 750 /QOpenSys/etc/acme/panelbox-deploy.sh
chmod 750 /QOpenSys/etc/acme/panelbox-cleanup.sh
```

### Step 5: Test Each Domain Individually

Run manually first to verify each domain end-to-end:

```bash
acme-client -v gmdvision.org
acme-client -v gmdsolution.com
```

If successful, certificate files will be created at the paths defined in `acme-client.conf`.

### Step 6: Import into DCM with `dcmrenewacme`

```bash
dcmrenewacme -y gmdvision.org
dcmrenewacme -y gmdsolution.com
```

Each call obtains/renews the cert and automatically imports it into the DCM `*SYSTEM` store.

To target a specific DCM store instead of `*SYSTEM`, use `dcmimport` directly:

```bash
acme-client gmdvision.org
dcmimport --dcm-store=/path/to/your.kdb \
          --cert=GMDVISION_CERT_LABEL \
          /QOpenSys/etc/acme/gmdvision.org.fullchain.pem
```

### Step 7: Automate with PASE Cron

```bash
crontab -e
```

Add entries to run at 2am on the 1st and 15th of every month:

```bash
0 2 1,15 * * /QOpenSys/pkgs/bin/dcmrenewacme -y gmdvision.org >> /tmp/certrenew-gmdvision.log 2>&1
0 3 1,15 * * /QOpenSys/pkgs/bin/dcmrenewacme -y gmdsolution.com >> /tmp/certrenew-gmdsolution.log 2>&1
```

> Stagger the times (2am and 3am) to avoid simultaneous API calls.

---

## INFOCON Product Line: GoDaddy Certificates via EasyDNS

INFOCON uses GoDaddy as the CA with EasyDNS hosting the DNS. The DNS-01 challenge records must be written to EasyDNS regardless of which CA option below applies.

### EasyDNS DNS-01 Hook Scripts

**Get your EasyDNS API credentials:**

1. Log into your EasyDNS account
2. Navigate to Account → API Access
3. Generate an API token and note your API key and token

**Create `/QOpenSys/etc/acme/easydns-deploy.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Deploy DNS-01 challenge via EasyDNS REST API
# Args: $1=domain, $2=token-value

EASYDNS_KEY="your-api-key"
EASYDNS_TOKEN="your-api-token"
DOMAIN="yourinfocon-domain.com"
SUBDOMAIN="_acme-challenge"

curl -s -X PUT \
  -H "Content-Type: application/json" \
  -u "${EASYDNS_KEY}:${EASYDNS_TOKEN}" \
  -d "{\"host\":\"${SUBDOMAIN}\",\"type\":\"TXT\",\"rdata\":\"$2\",\"ttl\":\"300\"}" \
  "https://rest.easydns.net/zones/records/add/${DOMAIN}/TXT"
```

**Create `/QOpenSys/etc/acme/easydns-cleanup.sh`:**

```bash
#!/QOpenSys/pkgs/bin/bash
# Cleanup DNS-01 challenge via EasyDNS REST API
# Args: $1=domain, $2=token-value

EASYDNS_KEY="your-api-key"
EASYDNS_TOKEN="your-api-token"
DOMAIN="yourinfocon-domain.com"

RECORD_ID=$(curl -s \
  -u "${EASYDNS_KEY}:${EASYDNS_TOKEN}" \
  "https://rest.easydns.net/zones/records/all/${DOMAIN}" \
  | grep -A2 "_acme-challenge" | grep "id" | head -1 | tr -d '"id: ,')

curl -s -X DELETE \
  -u "${EASYDNS_KEY}:${EASYDNS_TOKEN}" \
  "https://rest.easydns.net/zones/records/${DOMAIN}/${RECORD_ID}"
```

```bash
chmod 750 /QOpenSys/etc/acme/easydns-deploy.sh
chmod 750 /QOpenSys/etc/acme/easydns-cleanup.sh
```

### Option B1: GoDaddy as CA with ACME Support (Preferred)

GoDaddy has an ACME endpoint. If your GoDaddy account supports it, this is the most automated path.

> **Action required:** Confirm with GoDaddy support whether your account/plan supports ACME certificate issuance. If it does, the ACME directory URL will be similar to:
> `https://acme.godaddy.com/v2/DV`

Add a GoDaddy authority block to `/QOpenSys/etc/acme-client.conf`:

```conf
authority godaddy {
    api url "https://acme.godaddy.com/v2/DV"
    account key "/QOpenSys/etc/acme/godaddy-account.key"
}

domain yourinfocon-domain.com {
    domain key "/QOpenSys/etc/acme/yourinfocon-domain.com.key"
    domain full chain certificate "/QOpenSys/etc/acme/yourinfocon-domain.com.fullchain.pem"
    sign with godaddy
    challengetype dns-01
    dns challengetype dns-01 "/QOpenSys/etc/acme/easydns-deploy.sh" "/QOpenSys/etc/acme/easydns-cleanup.sh"
}
```

Then renew and import:

```bash
acme-client yourinfocon-domain.com
dcmimport --cert=INFOCON_CERT_LABEL \
          /QOpenSys/etc/acme/yourinfocon-domain.com.fullchain.pem
```

### Option B2: GoDaddy via Their Certificate REST API (non-ACME)

If your GoDaddy plan does not support ACME, use GoDaddy's certificate management REST API with a custom wrapper script.

1. Trigger certificate renewal via the GoDaddy API
2. DNS validation uses the EasyDNS hook scripts above
3. Download the issued certificate via the GoDaddy API
4. Import into DCM using `dcmimport`

Create `/QOpenSys/etc/acme/godaddy-renew.sh`:

```bash
#!/QOpenSys/pkgs/bin/bash
GODADDY_KEY="your-godaddy-api-key"
GODADDY_SECRET="your-godaddy-api-secret"
CERT_ID="your-certificate-id"
DEST="/QOpenSys/etc/certs/yourinfocon-domain.com.pem"

# Download renewed certificate from GoDaddy API
curl -s -X GET \
  -H "Authorization: sso-key ${GODADDY_KEY}:${GODADDY_SECRET}" \
  "https://api.godaddy.com/v1/certificates/${CERT_ID}/download" \
  -o "${DEST}"

# Import into DCM
/QOpenSys/pkgs/bin/dcmimport \
  --cert=INFOCON_CERT_LABEL \
  "${DEST}"
```

Schedule this script via cron the same way as the Solutions domains.

---

## Recommended Renewal Schedule

Given the trajectory toward 47-day certificates, build your automation to handle that now:

| Frequency           | Rationale                                                               |
| ------------------- | ----------------------------------------------------------------------- |
| Every 30 days       | Safe at 47-day lifetimes; 17-day buffer for failures                    |
| Run twice per month | Two attempts per month catches transient DNS/API failures               |
| Stagger run times   | Avoid simultaneous API calls across multiple domains                    |
| Alert on failure    | Monitor log or send an IBM i message to operator queue on non-zero exit |

---

## Monitoring and Alerting

Create a wrapper script per domain that alerts on failure:

```bash
#!/QOpenSys/pkgs/bin/bash
# /QOpenSys/etc/acme/renew-all.sh

renew_cert() {
  DOMAIN=$1
  LOGFILE="/tmp/certrenew-${DOMAIN}.log"

  dcmrenewacme -y "${DOMAIN}" >> "${LOGFILE}" 2>&1
  RC=$?

  if [ $RC -ne 0 ]; then
    system "SNDBRKMSG MSG('Certificate renewal FAILED for ${DOMAIN}. Check ${LOGFILE}') TOMSGQ(QSYSOPR)"
  fi
}

renew_cert gmdvision.org
renew_cert gmdsolution.com
# renew_cert yourinfocon-domain.com  # once INFOCON ACME is confirmed
```

Add a single cron entry for the wrapper:

```bash
0 2 1,15 * * /QOpenSys/etc/acme/renew-all.sh
```

---

## Summary

|                  | Solutions (gmdvision.org)      | Solutions (gmdsolution.com)    | INFOCON                                           |
| ---------------- | ------------------------------ | ------------------------------ | ------------------------------------------------- |
| CA               | Let's Encrypt                  | Let's Encrypt                  | GoDaddy                                           |
| DNS Provider     | Google Domains                 | panelbox.net                   | EasyDNS                                           |
| DNS-01 Hook      | Google Domains ACME API script | panelbox.net API script        | EasyDNS REST API script                           |
| IBM i Tool       | `dcmrenewacme`                 | `dcmrenewacme`                 | `acme-client` + `dcmimport` (if ACME supported)   |
| ACME Support     | Native (Let's Encrypt)         | Native (Let's Encrypt)         | Verify with GoDaddy account                       |
| Schedule         | Cron every 30 days             | Cron every 30 days             | Cron every 30 days                                |

**Each domain requires its own DNS-01 hook scripts.** There is no shared DNS infrastructure across the three domains, so each set of hook scripts must be implemented and tested independently before enabling automated renewal.

---

## Outstanding Action Items

Before full automation can be enabled, the following must be confirmed:

- [ ] Confirm whether gmdvision.org DNS is still on Google Domains or has migrated to Squarespace, and obtain the correct API credentials
- [ ] Obtain panelbox.net DNS API documentation and update the hook script placeholders for gmdsolution.com
- [ ] Confirm with GoDaddy support whether the INFOCON account supports ACME certificate issuance
- [ ] Test each DNS-01 hook script manually before enabling scheduled renewal
