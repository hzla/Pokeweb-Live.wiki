# Step 1

After installing Pokeweb, obtain a hg/ss rom you wish to edit, and rename it to `spa_rom.nds` and put it in the root folder of Pokeweb.

# Step 2

copy paste this into the `.env` file in the pokeweb folder

````
KEY=REPLACE_THIS_WITH_ANY_LONG_STRING_YOU_WANT
MODE=offline
EDIT_MODE=spas
````

# Step 3

run `rackup config` to start pokeweb and navigate to localhost:9292 
Click `Extract spas from spa_rom.nds` on the top right.
Wait a few seconds as your .spa files are being extracted and parsed

# Step 4

You will be redirected to /spas/1
You can edit other spas by changing the url
