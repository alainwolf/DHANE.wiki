DNS providers often just support a subset of the [DNS record types](https://en.wikipedia.org/wiki/List_of_DNS_record_types).
Additionally, for the certificates to be validated by [DANE](https://en.wikipedia.org/wiki/DNS-based_Authentication_of_Named_Entities), the domain needs to be signed and trusted with [DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions).

Also to be useful for a fully automated solution, they have to provide access trough an API.

Here is a list of DNS providers who support DNSSEC and let you manage TLSA records trough their API:

| Provider      | DNSSEC Support | TLSA Support  |API|
| ------------- | -------------- | ------------- |---|
|[Cloudflare](https://www.cloudflare.com/)|Yes|Yes|Yes|
|[EasyDNS](https://easydns.com/)|Yes|Yes|Yes|
|[Gandi](https://www.gandi.net/en)|Yes|Yes|Yes|
|[OVH](https://www.ovh.com/)|Yes|Yes|Yes|
|[Google Cloud DNS](https://cloud.google.com/dns/)|Yes|Yes|Yes|
|[Rage 4](https://rage4.com/)|Yes|Yes|Yes|



See also [this list from heise.de](https://www.heise.de/ct/artikel/Hoster-und-Registrare-mit-DNSSEC-Diensten-2643530.html) in german and focused on german providers. - Last updated: April 2017