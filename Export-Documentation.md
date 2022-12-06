## Exporting Documentation

Clicking Export Docs on the top right will export documentation for the current project to Pokeweb/Documentation. You must click Export Calc first if you want location data in your trainer documentation. 

`Pokeweb/calculator_settings.json` contains settings for both the showdown exporter and documentation exporter.

`pokedex.txt` is a list of all pokemon and their learnsets, and evolutions. Any changes differing from vanilla data will also be shown. 

`moves.txt` is a list of all moves differing from their vanilla values

`encounters.txt` is a list of all encounter tables of all encounter files ordered by the highest leveled encounter. Only data from the spring season is shown.

`trainers.txt` is a list of all trainers ordered by their highest leveled pokemon. Pokeweb will attempt to find the trainers in game location but this only works for trainers that trigger with "!". If Pokeweb doesn't know where a trainer is it will assume it is in the same location as the last located trainer. You will have to manually document the locations for custom scripted trainers such as Gym Leaders, certain gym trainers, and certain boss trainers.