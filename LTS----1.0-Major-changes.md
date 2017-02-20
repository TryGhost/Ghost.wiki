## Configuration

* one file per env, rather than multiple envs in a single file
* style from .js file to .json file
* defaults are baked in, no more auto-created file
* env variables and arguments are supported instead
* new option? should be enumerated

## Databases

* Posgres support dropped
* MySQL default for production

## Data Migrations

* new cli-based migration system
* DB migrations no longer happen on boot

## Data model

* utf8 by default
* new invites table, users & invites are separate
* field lengths are different

## Content is mobiledoc

* content is now stored as mobiledoc, instead of markdown

## Ghost as npm module

* not sure if this works anymore? There are probably new considerations here / documentation will need changing.

## Themes

* theme API changes are documented here: http://themes.ghost.org/docs/changelog#ghost-10-planned