<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20200921002657/https://support.bondtech.se/api/2.0/doc/Internal from 2020-09-21. Text and pictures belong to Bondtech AB.

# API v2.0 - Internal Documentation - Step By Step Guides

# Internal

Misc internal endpoints that will probably never be used by users

### GET /internal/guide\_banner\_ad/{guideid}

Returns html for a banner ad suitable for the given guide.

#### Route Parameters

guideid — Required — *integer*
:   Unique identifier of the guide that will be displaying the banner ad.

#### Response

```
Status: 200 OK
```

```
```
"<div class='banner-ad'><span>Battery Kits for iPhone<\/span><span>Parts + tools for just $24.95<\/span><span>24.95<\/span><span>\/Store\/iPhone\/iPhone-6-Replacement-Battery\/IF268-002-4<\/span><\/div>"
```
```
