Holy cow is this thing hard to figure and everything for.

Finally found SDK download link in the manual page (because why have a page for downloading the sdk? What fun is that? Why be user-friendly? Why not just bury the link with all the other links so the user has to hunt it down...)

https://partner.steamgames.com/doc/sdk

Download link is in the middle of the page. Yep, looks like all the other links.

Yes the GUI tools are zipped in the tools folder. Yes, you'll need to continue to unzip folders. Yes despite the GUI tools being made for people can can't follow their awful manual, it still has no directions on how to use it besides the readme.

And yes, they didn't bring up on their own page they have a GUI tool.

Yes, the readme directions say to run the GUI, close it, change the paths, run it again, login in then start uploading.

step 1 - "1. After running the exe, set the SDK ContentBuilder path to the ContentBuilder path in the SDK you are currently targeting. (e.g. C:\dev\steam\sdk\1.40\tools\ContentBuilder)" - what?

set sdk c path to c path in the SDK...... How or what does that mean? ...?

The contentbuilder is already in the sdk\tools\folder ?

... __Maybe they mean Move the content builder folder out of the tools folder and into just the SDK folder__?

Okay onto step 2.

login in. Is there a way to see you have logged in? **No**. Hope you typed it right.

Okay, step 3.

Get APP ID- This is my best guess, use your steam page number, granted your default app number is different.

Okay step 4

Okay. Go to https://partner.steamgames.com/apps/config/

click on Steamworks admin not app admin.

From there click on Depots. You'll need depots to upload each build. Each build gets its own depot.

I created a new depot and called it base. Make sure you hit save, so it saves you made a depot. I made the mistake of not saving earlier, lost my depot.

I think from here you use this depot ID.

So add a new depot ID in the GUI and copy the depot ID you just made.

The last mystery question is what is the build path?

Oh and don't forget to set the SDK path to the content folder, I'd recommend copying and pasting it.











