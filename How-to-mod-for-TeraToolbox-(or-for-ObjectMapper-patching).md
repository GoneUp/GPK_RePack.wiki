# How to mod for TeraToolbox
So, modding in x64 ages changed quite a bit and is more complicated than in old 32-bit days.

There are different ways to actually mod the game, all with pro and cons. I will write a Guide to the different methods and the general structure of x64 GPKs later. 

The method we use for Toolbox is to to basically use the "orginal" GPK as a kind of container base, copy actual data you want to mod from the Composite GPK (where the data resides now), delete all unchanged entries and let Toolbox do the heavy lifting of including the GPK in the game. Internally the redirect entries in the PkgMapper/ObjectMapper file are patched to not point to the export in the composite GPK. 

Okay, guide time for a simple texture.

## Step 1 
Find the orginal GPK/export you want to modify. In my case this is S1UI_SelectServer.gpk in S1Game\CookedPC\Art_Data\Packages\S1UI. Open it the normal way. 

## Step 2:
Open the corresponding Composite GPK over Menu -> Comopsite GPK -> Load/Show Mapping.

## Step 3
Find the export containg the object you want to modify. In my case want to modify the export SelectServer_I4C, which contains the Tera logo on the login screen. 

## Step 4
Copy it in 

## Step 5:
Save a rebuild here as a backup

## Step 6
Minimize

## Step 7
Done, test it.


