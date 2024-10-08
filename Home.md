# Initialization

Depending if you're using HMAC signing with your server:
`comlink = SwgohComlink.new('mycomlinkserver.com')`
`comlink = SwgohComlink.new('mycomlinkserver.com', {secret_key: 'mysecretkey, access_key: 'myaccesskey'})`

You can then call `comlink.xyz(a, b)` to access the relevant data. See below for available endpoints and their params.

For additional information, cross reference the [endpoint documentation for Comlink here](https://github.com/swgoh-utils/swgoh-comlink/wiki/Getting-Started#endpoints).

# List of Endpoints

## .enums

`comlink.enums`

No parameters

## .localization

`comlink.localization(id, unzip, enums)`

* id: required - string
* unzip: optional - bool - defaults to false
* enums: optional - bool - defaults to false

## .metadata

`comlink.metadata(client_specs, enums)`

* client_specs: required - hash
  * platform: optional - string
  * bundle_id: optional - string
  * external_version: optional - string
  * internal_version: optional - string
  * region_string: optional - string
* enums: optional - bool - defaults to false

## .data

`comlink.data(version, include_pve_units, request_segment, enums)`

* version: required - string
* include_pve_units: optional - string - defaults to true
* request_segment: optional - int - defaults to 0
* enums: optional - bool - defaults to false

## .player

`comlink.player(player_id, enums)`

* player_id: required - string - can be either ally code or player id
* enums: optional - bool - defaults to false

## .player_arena

`comlink.player_arena(player_id, enums)`

* player_id: required - string - can be either ally code or player id
* enums: optional - bool - defaults to false

## .guild

`comlink.guild(guild_id, include_recent_guild_activity, enums)`

* guild_id: required - string
  * Can be found in the swgoh.gg url for the guild. ex, everything after /g/ here: https://swgoh.gg/g/bQq8wOSnQwSwk16NHgvwVQ
* include_recent_guild_activity: optional - bool - defaults to false
* enums: optional - bool - defaults to false

## .get_guilds

`comlink.get_guilds(filter_type, count, name = nil, search_criteria = {}, enums = false)`

* filter_type: required - int
* start_index: 
* count: 
* name: required if no search_criteria - string
* search_criteria



