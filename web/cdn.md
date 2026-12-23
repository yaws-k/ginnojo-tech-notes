---
---
# CDN

Cloudflare offers a Content Delivery Network (CDN) service with WAF capabilities and the cloud DNS service.  
It improves the performance and security of websites by caching content at edge locations and protecting against various online threats.

## Add a domain

To use Cloudflare's CDN service, add the domain to Cloudflare's nameservers.  
Cloudflare will take care of routing and CDN edge servers start working to protect the site.

On "Domains" page on the Cloudflare dashboard, click "Add a Site" and follow the prompts to add the domain. Cloudflare will check the existing DNS records and show what to do. The free plan should be sufficient for most basic CDN and security needs.

`A` and `AAAA` records should be "Proxied" to protect the origin server behind the Cloudflare CDN.

Change the nameservers defined at the domain registrar to the ones provided by Cloudflare.

## SSL/TLS mode

The connection between Cloudflare edge servers and browsers must be encrypted, and Cloudflare automatically takes care of it by default.

The connection between the origin server and Cloudflare edge servers must also be encrypted.

Go to the "SSL/TLS" section on the dashboard and push "Configure" to select "Full (Strict)" mode.

{% include figure popup=true image_path="/assets/images/web/cdn/strict_mode.png" alt="strict mode" %}

This will require a valid SSL/TLS certificate on the origin server. The Let's Encrypt certificate should work fine.

## IP Whitelisting

Accept the traffic only through Cloudflare by whitelisting Cloudflare's IP ranges on the origin server side.

...But, do this only if you can. If any of the sites provided from the same origin server doesn't use Cloudflare, whitelisting will block legitimate traffic to those sites.
