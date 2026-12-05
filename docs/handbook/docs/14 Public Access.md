---
tags: [kindell247, public-access, cloudflare, security]
updated: 2026-12-05
---

# Public Access

Back to [Home](index.md). How people outside the lab machine reach the
developer portal, Grafana and the apps they create, and why nothing else is
reachable.

## Purpose

Let **named people** use the platform from anywhere, while keeping
**everything else closed**:

- **One way in.** The portal is where people work. Grafana (the dashboards the
  portal links to) and the apps people create are published too, so those links
  work. Argo CD, Prometheus, Loki, the databases and the Kubernetes APIs aren't.
- **Login before the lab.** Cloudflare Access checks who you are at
  Cloudflare's edge. Strangers never reach a single pod.
- **No open ports.** Each cluster dials out to Cloudflare through a tunnel.
  Nothing listens on your router, and your home IP address isn't published.
- **Off by default.** Nothing changes until `lab_public_domain` is set.

## At a glance

| | |
|---|---|
| Turn on | `lab_public_domain` in `lab.yml` + `make deploy` |
| Who may sign in | `lab_public_allowed_emails` (a one-time code is emailed) |
| Portal | `https://portal.<public domain>` (also its only URL once on) |
| Grafana | `https://grafana.<public domain>`, signed in as **Viewer** from the Access login |
| Apps | `https://<app>-dev.<public domain>`, linked from **Operate → Open the application** |
| Connector | `cloudflared`, namespace `public-access`, on the hub and on dev |
| Cloudflare side | Tunnels, DNS records and the Access app, all reconciled by Ansible |

## How a request gets in

<figure style="margin:1.2em 0;display:block;width:100%;max-width:960px"><svg viewBox="0 0 960 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Named people sign in at Cloudflare Access; Cloudflare's edge forwards through tunnels dialled out from each cluster to the gateway's public listener, which serves the portal and Grafana on the hub and apps on dev; nothing else is published" style="display:block;width:100%;height:auto;max-width:960px;font-family:var(--font-interface, system-ui, sans-serif);color:var(--text-normal, var(--md-default-fg-color, #222))"><defs><marker id="pa-arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity="0.8"/></marker><marker id="pa-acc" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)))"/></marker></defs><g><rect x="20" y="130" width="130" height="56" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="85.0" y="155.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">named people</text><text x="85.0" y="170.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">any browser</text></g><rect x="180" y="20" width="240" height="280" rx="9" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="6 4"/><text x="192" y="37" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="currentColor" fill-opacity="0.65">CLOUDFLARE</text><g><rect x="200" y="60" width="200" height="56" rx="7" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill-opacity:0.10;stroke-width:2"/><text x="300.0" y="85.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">Cloudflare Access</text><text x="300.0" y="100.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">email code · allow list</text></g><g><rect x="200" y="200" width="200" height="60" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="300.0" y="227.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">Cloudflare edge</text><text x="300.0" y="242.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">DNS · TLS · tunnels</text></g><rect x="470" y="20" width="480" height="135" rx="9" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="6 4"/><text x="482" y="37" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="currentColor" fill-opacity="0.65">HUB CLUSTER</text><g><rect x="490" y="60" width="130" height="56" rx="7" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill-opacity:0.10;stroke-width:2"/><text x="555.0" y="85.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">cloudflared</text><text x="555.0" y="100.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">dials out only</text></g><g><rect x="650" y="60" width="120" height="56" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="710.0" y="85.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">gateway</text><text x="710.0" y="100.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">public :8443</text></g><g><rect x="800" y="40" width="140" height="40" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="870.0" y="64.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">portal</text></g><g><rect x="800" y="96" width="140" height="40" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="870.0" y="120.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">Grafana</text></g><rect x="470" y="180" width="480" height="120" rx="9" fill="none" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="6 4"/><text x="482" y="197" font-size="10.5" font-weight="600" letter-spacing="0.06em" fill="currentColor" fill-opacity="0.65">DEV CLUSTER</text><g><rect x="490" y="220" width="130" height="56" rx="7" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));fill-opacity:0.10;stroke-width:2"/><text x="555.0" y="245.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">cloudflared</text><text x="555.0" y="260.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">dials out only</text></g><g><rect x="650" y="220" width="120" height="56" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="710.0" y="245.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">gateway</text><text x="710.0" y="260.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">public :8443</text></g><g><rect x="800" y="220" width="140" height="56" rx="7" stroke="currentColor" stroke-opacity="0.55" fill="currentColor" fill-opacity="0.05"/><text x="870.0" y="245.5" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">your apps</text><text x="870.0" y="260.5" text-anchor="middle" font-size="11" fill="currentColor" fill-opacity="0.72">&lt;app&gt;-dev.&lt;domain&gt;</text></g><polyline points="150,150 165,150 165,88 198,88" fill="none" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));stroke-width:2" marker-end="url(#pa-acc)"/><text x="165" y="120" text-anchor="middle" font-size="11" style="fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));paint-order:stroke;stroke:var(--background-primary, var(--md-default-bg-color, #ffffff));stroke-width:4px;stroke-linejoin:round">1 · sign in</text><polyline points="300,116 300,198" fill="none" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));stroke-width:2" marker-end="url(#pa-acc)"/><text x="300" y="160" text-anchor="middle" font-size="11" style="fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));paint-order:stroke;stroke:var(--background-primary, var(--md-default-bg-color, #ffffff));stroke-width:4px;stroke-linejoin:round">2 · allowed</text><polyline points="400,215 445,215 445,88 488,88" fill="none" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));stroke-width:2" marker-end="url(#pa-acc)"/><text x="453" y="172" text-anchor="start" font-size="11" style="fill:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));paint-order:stroke;stroke:var(--background-primary, var(--md-default-bg-color, #ffffff));stroke-width:4px;stroke-linejoin:round">3 · tunnel</text><polyline points="400,248 488,248" fill="none" style="stroke:var(--interactive-accent, var(--md-accent-fg-color, var(--md-primary-fg-color, #3b82f6)));stroke-width:2" marker-end="url(#pa-acc)"/><polyline points="620,88 648,88" fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#pa-arr)"/><polyline points="620,248 648,248" fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#pa-arr)"/><polyline points="770,80 785,80 785,60 798,60" fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#pa-arr)"/><polyline points="770,96 785,96 785,116 798,116" fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#pa-arr)"/><polyline points="770,248 798,248" fill="none" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#pa-arr)"/><text x="20" y="320" text-anchor="start" font-size="11" fill-opacity="0.75" style="fill:currentColor;paint-order:stroke;stroke:var(--background-primary, var(--md-default-bg-color, #ffffff));stroke-width:4px;stroke-linejoin:round">Not published: Argo CD · Prometheus · Loki · databases · Kubernetes APIs</text></svg><figcaption style="font-size:0.85em;color:var(--text-muted, var(--md-default-fg-color--light, #666));margin-top:0.4em">The only way in from the internet. Cloudflare Access checks who you are before anything reaches the lab; the tunnel is dialled out from inside each cluster, so no port is open at home; the connector can only talk to the gateway's public listener, which only it can reach.</figcaption></figure>

1. **Sign in.** The first visit to any public hostname goes to Cloudflare
   Access. It emails you a code if your address is on the list. The login lasts
   `lab_public_session_duration` (24 hours by default), across every hostname.
2. **Forward.** Cloudflare's edge sends the request into the tunnel for that
   hostname: the portal and Grafana go to the hub's tunnel, `*.<domain>` (the
   apps) to dev's.
3. **Deliver.** `cloudflared` passes it to the gateway's **public listener**
   over TLS. That listener is a separate entrance from the one you use on the
   lab machine, and only routes marked public attach to it.

## What keeps everything else closed

| Layer | What it allows | Where it's set |
|---|---|---|
| Cloudflare Access | Only listed emails, on every public hostname (one wildcard app) | `public_access` role |
| Tunnel routes | Portal + Grafana (hub), `*.<domain>` (dev); anything else gets a 404 | `public_access` role |
| Public listener | Only routes that opt in: the portal, Grafana, each service's `-public` route | gateway chart, route templates |
| Envoy NetworkPolicy | Only `cloudflared` may reach the public port | `cluster-addons/gateway` |
| Connector NetworkPolicy | Out: DNS, Cloudflare's tunnel port 7844 (no private ranges), the gateway. In: metrics only | `cluster-addons/public-access` |
| Connector pod | Non-root, read-only filesystem, no capabilities, no Kubernetes API token | `cluster-addons/public-access` |
| Argo CD project | `public-access` may only create a Deployment, PDB, NetworkPolicy, Certificate and PodMonitor in one namespace | `bootstrap/cluster-addons.yaml` |

> [!note] Why a second entrance on the gateway?
> The lab CA is name-constrained to the lab domain, so it can't sign
> certificates for a public domain. The public listener has its own private
> CA (`public-origin`) that only `cloudflared` trusts. Your browser sees
> Cloudflare's certificate; the hop inside the cluster is still encrypted.

## Signing in to each tool

- **Portal.** After Access, the portal's own sign-in still applies: GitHub, for
  people in the catalog. Turning public access on moves the portal to its
  public URL, so update the GitHub OAuth App's callback to
  `https://portal.<public domain>/api/auth/github/handler/frame`.
- **Grafana.** Signed in automatically from the Access login (the
  `Cf-Access-Jwt-Assertion` header, checked against Cloudflare's signing keys
  and this app's audience), as **Viewer**. The admin password still works for
  break-glass.
- **Apps.** Behind the same login; nothing to do in the app.

## Set it up

1. **A domain on Cloudflare.** Add one you own, or buy one with Cloudflare
   Registrar.
2. **Zero Trust.** In the Cloudflare dashboard, open *Zero Trust* once, pick a
   team name, and choose the Free plan (up to 50 users).
3. **An API token** (*My Profile → API Tokens → Create custom token*) with:
   - Account: *Cloudflare Tunnel: Edit*, *Access: Apps and Policies: Edit*,
     *Access: Organizations, Identity Providers, and Groups: Edit*
   - Zone (your domain): *DNS: Edit*, *Zone: Read*

   Save it from your own terminal, never in chat or Git:
   ```
   install -d -m 700 ~/.local/share/lab-secrets/<lab domain>/cloudflare
   (umask 077; read -rs T && printf '%s' "$T" > ~/.local/share/lab-secrets/<lab domain>/cloudflare/api-token)
   ```
4. **lab.yml:** set `lab_public_domain` and `lab_public_allowed_emails`.
5. **Deploy:** `make deploy`. Then update the portal's GitHub OAuth callback
   (above).

To turn it off, empty `lab_public_domain` and `make deploy`. The tunnel
tokens are removed and Argo CD deletes the connectors. The Cloudflare objects
stay, but with no connector they lead nowhere.

## Limits

- **Apps from one environment.** Free certificates cover one level below the
  domain, so apps are `<app>-<env>`, and the wildcard DNS record points at one
  cluster (`lab_public_app_environment`, dev by default).
- **Argo CD links** in Operate still point at the lab hostname. They only work
  on the lab machine, by design.
- **Port 7844 to any public address.** Cloudflare's edge addresses change, so
  the connector's egress is limited by port and by excluding private ranges,
  not by a fixed list of addresses.
