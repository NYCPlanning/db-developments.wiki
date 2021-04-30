# Developments Database (DevDB) 

![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/NYCPlanning/db-developments?label=version)
[![Test - github hosted database](https://github.com/NYCPlanning/db-developments/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/NYCPlanning/db-developments/actions/workflows/test.yml)

The goal of the developments database is to provide a detailed view of both residential and non-residential development that has occured since the 2010 census. The core of the developments data base is a compilation of NYC DOB job and permit information. This data captures changes in units resulting from new buildings, major alterations, and demolitions. Rough timelines of development are captured in the [DOB job status dates](https://www1.nyc.gov/assets/buildings/pdf/bisjobstatus.pdf). To more reliably capture development completion, the database also includes dates associated with certificates of occupancy. Where possible, the database also tracks Housing New York affordable units created as part of each development.

We provide context for each development record by geocoding, then merging the data with various political, geographic, and administrative boundaries. Lot-level zoning and land-use information comes from [PLUTO](/products/pluto).

## Source data

The majority of the data contained in the developments database comes from NYC DOB. These include permit issuance data, job application records, and new certificates of occupancy. Housing New York affordable housing unit information comes from HPD. Administrative and geographic boundary information primarily comes from DCP. Other contextual data comes from [PLUTO](/products/pluto)

## Workflow Diagram

built with [mermaid](https://mermaid-js.github.io/mermaid-live-editor)
[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBkb2Jfam9iYXBwbGljYXRpb25zW2RvYl9qb2JhcHBsaWNhdGlvbnNdXG4gICAgX0lOSVRfZGV2ZGIoX0lOSVRfZGV2ZGIpXG4gICAgSU5JVF9kZXZkYntJTklUX2RldmRifVxuICAgIF9HRU9fZGV2ZGIoX0dFT19kZXZkYilcbiAgICBHRU9fZGV2ZGJbR0VPX2RldmRiXVxuICAgIF9TUEFUSUFMX2RldmRiKF9TUEFUSUFMX2RldmRiKVxuICAgIFNQQVRJQUxfZGV2ZGJbU1BBVElBTF9kZXZkYl1cbiAgICBfT0NDX2RldmRiKF9PQ0NfZGV2ZGIpXG4gICAgT0NDX2RldmRiW09DQ19kZXZkYl1cbiAgICBfVU5JVFNfZGV2ZGIoX1VOSVRTX2RldmRiKVxuICAgIFVOSVRTX2RldmRiW1VOSVRTX2RldmRiXVxuICAgIG9jY19sb29rdXBbT0NDX2xvb2t1cF1cbiAgICBzdGF0dXNfbG9va3VwW1NUQVRVU19sb29rdXBdXG4gICAgQ09fZGV2ZGJbQ09fZGV2ZGJdXG4gICAgU1RBVFVTX1FfZGV2ZGJbU1RBVFVTX1FfZGV2ZGJdXG4gICAgZG9iX3Blcm1pdGlzc3VhbmNlW2RvYl9wZXJtaXRpc3N1YW5jZV1cbiAgICBkb2JfY29mb3NbZG9iX2NvZm9zXVxuICAgIF9NSURfZGV2ZGIoX01JRF9kZXZkYilcbiAgICBNSURfZGV2ZGJ7TUlEX2RldmRifVxuICAgIFNUQVRVU19kZXZkYltTVEFUVVNfZGV2ZGJdXG4gICAgSE5ZX2RldmRiW0hOWV9kZXZkYl1cbiAgICBkb2Jfam9iYXBwbGljYXRpb25zIC0tPiBfSU5JVF9kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPnxnZW9jb2Rpbmd8IF9HRU9fZGV2ZGJcbiAgICBvY2NfbG9va3VwIC0tPiBfT0NDX2RldmRiXG4gICAgc3RhdHVzX2xvb2t1cCAtLT4gX09DQ19kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPiBJTklUX2RldmRiXG4gICAgSU5JVF9kZXZkYiAtLT4gfHJlY29kZSB3aXRoIG9jY19sb29rdXB8IF9PQ0NfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfR0VPX2RldmRiIC0tPiBHRU9fZGV2ZGJcbiAgICBHRU9fZGV2ZGIgLS0-IHxzcGF0aWFsIGpvaW5zfCBfU1BBVElBTF9kZXZkYlxuICAgIF9TUEFUSUFMX2RldmRiIC0tPiBTUEFUSUFMX2RldmRiXG4gICAgU1BBVElBTF9kZXZkYiAtLT4gSU5JVF9kZXZkYlxuICAgIF9PQ0NfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIG9jY19jYXRlZ29yeXwgT0NDX2RldmRiXG4gICAgT0NDX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfVU5JVFNfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIHVuaXRzX25ldHwgVU5JVFNfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBDT19kZXZkYlxuICAgIGRvYl9jb2ZvcyAtLT4gQ09fZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBTVEFUVVNfUV9kZXZkYlxuICAgIGRvYl9wZXJtaXRpc3N1YW5jZSAtLT4gU1RBVFVTX1FfZGV2ZGJcblxuICAgIElOSVRfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBTVEFUVVNfUV9kZXZkYiAtLT4gX01JRF9kZXZkYlxuICAgIENPX2RldmRiIC0tPiBfTUlEX2RldmRiXG4gICAgVU5JVFNfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBPQ0NfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcblxuICAgIF9NSURfZGV2ZGIgLS0-IFNUQVRVU19kZXZkYlxuICAgIFNUQVRVU19kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgX01JRF9kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgTUlEX2RldmRiIC0tPiB8IGZpbmQgaG55IG1hdGNoZXN8IEhOWV9tYXRjaGVzXG4gICAgaHBkX2hueV91bml0c19ieV9idWlsZGluZyAtLT4gfCBmaW5kIGRvYiBtYXRjaGVzfCBITllfbWF0Y2hlc1xuICAgIEhOWV9tYXRjaGVzIC0tPiAgfCBobnlfaWQgKyBhbGxfaG55X3VuaXRzICsgYWZmb3JkYWJsZV91bml0c3xITllfZGV2ZGJcbiAgICBNSURfZGV2ZGIgLS0-ICBITllfZGV2ZGIiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcbiAgICBkb2Jfam9iYXBwbGljYXRpb25zW2RvYl9qb2JhcHBsaWNhdGlvbnNdXG4gICAgX0lOSVRfZGV2ZGIoX0lOSVRfZGV2ZGIpXG4gICAgSU5JVF9kZXZkYntJTklUX2RldmRifVxuICAgIF9HRU9fZGV2ZGIoX0dFT19kZXZkYilcbiAgICBHRU9fZGV2ZGJbR0VPX2RldmRiXVxuICAgIF9TUEFUSUFMX2RldmRiKF9TUEFUSUFMX2RldmRiKVxuICAgIFNQQVRJQUxfZGV2ZGJbU1BBVElBTF9kZXZkYl1cbiAgICBfT0NDX2RldmRiKF9PQ0NfZGV2ZGIpXG4gICAgT0NDX2RldmRiW09DQ19kZXZkYl1cbiAgICBfVU5JVFNfZGV2ZGIoX1VOSVRTX2RldmRiKVxuICAgIFVOSVRTX2RldmRiW1VOSVRTX2RldmRiXVxuICAgIG9jY19sb29rdXBbT0NDX2xvb2t1cF1cbiAgICBzdGF0dXNfbG9va3VwW1NUQVRVU19sb29rdXBdXG4gICAgQ09fZGV2ZGJbQ09fZGV2ZGJdXG4gICAgU1RBVFVTX1FfZGV2ZGJbU1RBVFVTX1FfZGV2ZGJdXG4gICAgZG9iX3Blcm1pdGlzc3VhbmNlW2RvYl9wZXJtaXRpc3N1YW5jZV1cbiAgICBkb2JfY29mb3NbZG9iX2NvZm9zXVxuICAgIF9NSURfZGV2ZGIoX01JRF9kZXZkYilcbiAgICBNSURfZGV2ZGJ7TUlEX2RldmRifVxuICAgIFNUQVRVU19kZXZkYltTVEFUVVNfZGV2ZGJdXG4gICAgSE5ZX2RldmRiW0hOWV9kZXZkYl1cbiAgICBkb2Jfam9iYXBwbGljYXRpb25zIC0tPiBfSU5JVF9kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPnxnZW9jb2Rpbmd8IF9HRU9fZGV2ZGJcbiAgICBvY2NfbG9va3VwIC0tPiBfT0NDX2RldmRiXG4gICAgc3RhdHVzX2xvb2t1cCAtLT4gX09DQ19kZXZkYlxuICAgIF9JTklUX2RldmRiIC0tPiBJTklUX2RldmRiXG4gICAgSU5JVF9kZXZkYiAtLT4gfHJlY29kZSB3aXRoIG9jY19sb29rdXB8IF9PQ0NfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfR0VPX2RldmRiIC0tPiBHRU9fZGV2ZGJcbiAgICBHRU9fZGV2ZGIgLS0-IHxzcGF0aWFsIGpvaW5zfCBfU1BBVElBTF9kZXZkYlxuICAgIF9TUEFUSUFMX2RldmRiIC0tPiBTUEFUSUFMX2RldmRiXG4gICAgU1BBVElBTF9kZXZkYiAtLT4gSU5JVF9kZXZkYlxuICAgIF9PQ0NfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIG9jY19jYXRlZ29yeXwgT0NDX2RldmRiXG4gICAgT0NDX2RldmRiIC0tPiBfVU5JVFNfZGV2ZGJcbiAgICBfVU5JVFNfZGV2ZGIgLS0-IHxjb3JyZWN0aW9ucyArIHVuaXRzX25ldHwgVU5JVFNfZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBDT19kZXZkYlxuICAgIGRvYl9jb2ZvcyAtLT4gQ09fZGV2ZGJcbiAgICBJTklUX2RldmRiIC0tPiBTVEFUVVNfUV9kZXZkYlxuICAgIGRvYl9wZXJtaXRpc3N1YW5jZSAtLT4gU1RBVFVTX1FfZGV2ZGJcblxuICAgIElOSVRfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBTVEFUVVNfUV9kZXZkYiAtLT4gX01JRF9kZXZkYlxuICAgIENPX2RldmRiIC0tPiBfTUlEX2RldmRiXG4gICAgVU5JVFNfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcbiAgICBPQ0NfZGV2ZGIgLS0-IF9NSURfZGV2ZGJcblxuICAgIF9NSURfZGV2ZGIgLS0-IFNUQVRVU19kZXZkYlxuICAgIFNUQVRVU19kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgX01JRF9kZXZkYiAtLT4gTUlEX2RldmRiXG4gICAgTUlEX2RldmRiIC0tPiB8IGZpbmQgaG55IG1hdGNoZXN8IEhOWV9tYXRjaGVzXG4gICAgaHBkX2hueV91bml0c19ieV9idWlsZGluZyAtLT4gfCBmaW5kIGRvYiBtYXRjaGVzfCBITllfbWF0Y2hlc1xuICAgIEhOWV9tYXRjaGVzIC0tPiAgfCBobnlfaWQgKyBhbGxfaG55X3VuaXRzICsgYWZmb3JkYWJsZV91bml0c3xITllfZGV2ZGJcbiAgICBNSURfZGV2ZGIgLS0-ICBITllfZGV2ZGIiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

<details> <summary> Mermaid Markdown </summary>

```mermaid
graph TD
    dob_jobapplications[dob_jobapplications]
    _INIT_devdb(_INIT_devdb)
    INIT_devdb{INIT_devdb}
    _GEO_devdb(_GEO_devdb)
    GEO_devdb[GEO_devdb]
    _SPATIAL_devdb(_SPATIAL_devdb)
    SPATIAL_devdb[SPATIAL_devdb]
    _OCC_devdb(_OCC_devdb)
    OCC_devdb[OCC_devdb]
    _UNITS_devdb(_UNITS_devdb)
    UNITS_devdb[UNITS_devdb]
    occ_lookup[OCC_lookup]
    status_lookup[STATUS_lookup]
    CO_devdb[CO_devdb]
    STATUS_Q_devdb[STATUS_Q_devdb]
    dob_permitissuance[dob_permitissuance]
    dob_cofos[dob_cofos]
    _MID_devdb(_MID_devdb)
    MID_devdb{MID_devdb}
    STATUS_devdb[STATUS_devdb]
    HNY_devdb[HNY_devdb]
    dob_jobapplications --> _INIT_devdb
    _INIT_devdb -->|geocoding| _GEO_devdb
    occ_lookup --> _OCC_devdb
    status_lookup --> _OCC_devdb
    _INIT_devdb --> INIT_devdb
    INIT_devdb --> |recode with occ_lookup| _OCC_devdb
    INIT_devdb --> _UNITS_devdb
    _GEO_devdb --> GEO_devdb
    GEO_devdb --> |spatial joins| _SPATIAL_devdb
    _SPATIAL_devdb --> SPATIAL_devdb
    SPATIAL_devdb --> INIT_devdb
    _OCC_devdb --> |corrections + occ_category| OCC_devdb
    OCC_devdb --> _UNITS_devdb
    _UNITS_devdb --> |corrections + units_net| UNITS_devdb
    INIT_devdb --> CO_devdb
    dob_cofos --> CO_devdb
    INIT_devdb --> STATUS_Q_devdb
    dob_permitissuance --> STATUS_Q_devdb

    INIT_devdb --> _MID_devdb
    STATUS_Q_devdb --> _MID_devdb
    CO_devdb --> _MID_devdb
    UNITS_devdb --> _MID_devdb
    OCC_devdb --> _MID_devdb

    _MID_devdb --> STATUS_devdb
    STATUS_devdb --> MID_devdb
    _MID_devdb --> MID_devdb
    MID_devdb --> | find hny matches| HNY_matches
    hpd_hny_units_by_building --> | find dob matches| HNY_matches
    HNY_matches -->  | hny_id + all_hny_units + affordable_units|HNY_devdb
    MID_devdb -->  HNY_devdb
```
</details>