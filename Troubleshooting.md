# Troubleshooting

- [The commands "bundle install" or "pip install ndspy" are not working.](#the-commands-bundle-install-or-pip-install-ndspy-are-not-working)
- [I see "Errno::ENOENT at /headers" in red after trying to load my rom. ](#i-see-errnoenoent-at-headers-in-red-after-trying-to-load-my-rom)
- [The icons on pokemon editors don't do anything.](##the-icons-on-pokemon-editors-dont-do-anything)
- [I clicked on an editor in the navbar and I get an error.](#i-clicked-on-an-editor-in-the-navbar-and-i-get-an-error)
- [My rom loaded, but some of the editors are giving errors.](#my-rom-loaded-but-some-of-the-editors-are-giving-errors)
- [My issue wasn't addressed above](#my-issue-wasnt-addressed-above)


## The commands "bundle install" or "pip install ndspy" are not working.

Make sure you have ruby and python installed correctly. There are installers included with the main repo for windows. You can click those to run them individually and then try the above commands again. 


## I see "Errno::ENOENT at /headers" in red after trying to load my rom. 

Make sure your rom name doesn't contain spaces or special characters. "Black2.nds" is okay. "Black (2).nds" is not okay. Also make sure the commands "bundle install" and "pip3 install ndspy" ran without errors.

## The icons on pokemon editors don't do anything.

Make sure you are using an American/English rom. Also, if you've added or deleted data from the arm9 of the rom using another editor, pokeweb might not load it properly. 


## I clicked on an editor in the navbar and I get an error

If you just loaded a rom, you will have to wait a few seconds before the editor will load properly. Try refreshing the page.

## My rom loaded, but some of the editors are giving errors.

Go to your terminal/powershell, do a search (cntrl + f) for "codecs.charmap". If you find it, it means you will have to use another version of pokeweb. Go back to https://github.com/hzla/Pokeweb and click on "main" on the top right. Then click on "stable-notexteditor" to switch to that branch. Then you can redownload the zip file and follow the steps to run. You can skip "bundle install" and "pip install ndspy" if you have already run those commands successfully. 


## My issue wasn't addressed above

Go to your terminal or powershell/cmd where you have Pokeweb running. Copy paste the contents of the entire window (cntrl + a to select all). And send the contents of window to hzla#2906 on discord. Also include what version you are rom hacking (BW or BW2) and your operating system (mac or windows). 





