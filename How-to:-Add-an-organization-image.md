Images are not held locally, but are pointed to. 

Files for organisations are in the format
```yaml
---
schema: default
title: Aberdeen City Council
description: Local authority for the Aberdeen City Council area
logo: 'https://upload.wikimedia.org/wikipedia/en/6/69/Aberdeen_City_Council_logo.svg'
type:
  - Local authority
portal_url: ''
org_url: 'http://www.aberdeencity.gov.uk/'
twitter_handle: AberdeenCC
gss_code: S12000033
wikidata_org_qid: ''
wikidata_portal_qid: ''
wdtk_id: aberdeen_city_council
---
```

To add an image, 

1. Clone the repo from [here](https://github.com/OpenDataScotland/jkan)

2. Navigate to the "_organizations" folder. 

3. Open the MD file for the target organization e.g. Aberdeenshire council.

4. Go to Wikipedia and find the organization (eg https://en.wikipedia.org/wiki/Aberdeenshire )
5. Find the organization's logo and right-click - "copy link"
6. In the MD file edit the line 
```yaml
logo: ''
```
and add the link between the single quotes.
```yaml
logo: 'https://en.wikipedia.org/wiki/File:Aberdeenshire_Council.svg'
```

- Save

7. Commit-Push to repo and wait for page to rebuild
8. Refresh opendata.scot and check.
9. Done!



