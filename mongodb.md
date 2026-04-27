# MongoDB

MongoDB is inherently schemaless. There is an argument to be made to use a simple SQL database or Redis.

## Schema

### dmc-items

Collection of items with genre as video game from catalog API

```
_id: str
  title: string
  alternative_title: [string]
  authors: [string]
  edition: [string]
  platform: [string]
  platform_id_guess : int
  ignore : bool
```

`_id` : folio id (id field from catalog api)
`title` : marcfield 245
`alternative_title` : marcfield 246
`authors` : marcfield 710
`edition` : marcfield 250
`platform` : marcfield 753
`callnumber` : marcfield 099
`platform_id_guess` : machine learning estimate on which item from platform-data matches this folio document
`ignore` : optional, this field is set by the admin panel, it indicates if an entry isn't a video game (for example sega keyboard or video game related books) and can hence be ignored in the UI

### enriched-items

```
_id: int
  name: string
  release_date: int
  cover:
    id: int
    image_id: string
  genres: [
    {
      id: int,
      name: string
    }
  ]
  summary: string
  game_type: int
  dmc_entries: [folio_id]
```

`_id` : IGDB ID
`release_date` : unix time release date
`cover` : cover id and image_id to construct image link (https://api-docs.igdb.com/#cover)
`genres` : definitions for genre IDs and names
`summary` : game information summary
`game_type` : id representing game_type (https://api-docs.igdb.com/#game-enums)
`dmc_entries` : folio_id / unique key for entries in dmc-items that belong to the game. We group the same game together for example FIFA 17 for Xbox and FIFA 17 for PlayStation both share the IGDB ID

### platform-data

```
_id : int
  alternative_name: str
  checksum: str
  created_at: int
  generation: int
  platform_logo: int
  platform_type: int
  slug: str
  updated_at: int
  url: str
  versions: [int]
  websites: [int]
  platform_family: int
  abbreviation: str
  summary: str
```

`_id` : unique platform id from IGDB
`alternative_name` : an alternative or common name for the platform (e.g., "PS1" for PlayStation)
`checksum` : unique UUID used for data integrity and versioning within the IGDB API
`created_at` : unix timestamp of when the record was first created in the IGDB database
`generation` : the console generation the platform belongs to (e.g., 4 for 16-bit, 9 for current gen)
`platform_logo` : ID referencing the platform's logo image metadata ([https://api-docs.igdb.com/#platform-logo](https://api-docs.igdb.com/#platform-logo))
`platform_type` : ID representing the category of the platform ([https://api-docs.igdb.com/#platform-enums](https://api-docs.igdb.com/#platform-enums))
`slug` : a human-readable, URL-safe identifier for the platform
`updated_at` : unix timestamp of the last time the record was modified in IGDB
`url` : the direct link to the platform's page on the IGDB website
`versions` : array of IDs referencing specific hardware iterations or revisions ([https://api-docs.igdb.com/#platform-version](https://api-docs.igdb.com/#platform-version))
`websites` : array of IDs referencing official or community websites associated with the platform ([https://api-docs.igdb.com/#platform-website](https://api-docs.igdb.com/#platform-website))
`platform_family` : ID referencing the corporate family the platform belongs to ([https://api-docs.igdb.com/#platform-family](https://api-docs.igdb.com/#platform-family))
`abbreviation` : a shortened version of the platform name (e.g., "N64", "PC")
`summary` : a brief description of the platform's history and technical specifications
