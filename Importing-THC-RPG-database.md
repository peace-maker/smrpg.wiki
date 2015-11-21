# Importing THC RPG database

If you've run THC RPG beforehand and want to keep the level and experience of your players, you can import them using the smrpg_import_thcrpg plugin.

That plugin adds one admin command, which requires the root flag in sourcemod to run:
**sm_importrpgdb [minlevel]**

It will import the level and experience of all players which are on at least level _minlevel_ from the old database to SM:RPG. The credits will be set to the amount of credits the player would have at this level. **All bought upgrades are reset!** SM:RPG offers different upgrades. Players get a chance to choose their upgrades again including the new and changed upgrades to adopt to SM:RPG properly.

## Important
You should configure SM:RPG correctly before importing the database.
Check your _smrpg_credits_start_ and _smrpg_credits_inc_ settings in the plugin.smrpg.cfg. The players get their credits set according to these convars.
Your SM:RPG **database has to be empty** to be able to import the THC RPG database.

It's recommended to remove the smrpg_import_thcrpg plugin after using it.