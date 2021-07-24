We've created a simple system so you can easily attach your media sources to the virtual set


## Setting up Displays, Logo, Background and Speaker

* Please make sure that you've added your sources into the OBS Studio and moved them into the **"Your sources"** folder like it was shown at the [Adding your sources](https://github.com/alsergkir/VirTV_OBS/wiki/Adding-your-sources) page of this wiki
* In the OBS **Scenes** list open a scene with the name of a virtual set source that you want to set up (Display, Logo, Background or Speaker)

![source_scenes](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/source_scenes.png)

* In the OBS **Sources** list double click on the source that has **"(Link your source here)"** in its name

![link_display](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/link_display.png)

![link_logo](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/link_logo.png)

![link_background](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/link_background.png)

![link_speaker](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/link_speaker.png)

* In the opened window click on the dropdown list called **"Source"**, then find and click on the desirable media source

	*Take a note that in the Sources dropdown list you'll see a list of all sources that exist in your current OBS Scene collection. We advise to name your media sources starting with a number or a capital letter - that'll ensure that your media sources appear at the top of the list!*

* Press **"OK"**

![source_setup](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/source_setup.gif)

After you've linked your source to the appropriate scene it'll automatically adjust its size to fit the proper aspect ratio - you don't need to do anything else here


## Additional Speaker setup

First, in your Speaker setup scene click on the folder that has **"(Remove chromakey, color correct and crop your speaker here)"** in its name (or simply click on the speaker in the preview window) - you'll see a red box appear around your speaker

![folder_speaker](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/folder_speaker.png)

Sometimes it's required to crop your speaker video if the green screen doesn't cover the whole frame of the video:

* Hold the **"ALT"** button on your keyboard, then click and drag the red boxes at the edges of your speaker video to perform cropping

	*Remember, if you accidentally do something wrong, for example, move your actor away or crop them wrong, you can always revert it by clicking **"Edit > Undo"** or by pressing **"CTRL + Z"** on your keyboard*

![speaker_crop](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/speaker_crop.gif)

Since our Speaker is an actor filmed on a green screen, we'll want to remove the green screen and optionally adjust their colors to better fit the virtual set. We've already prepared these filters so you can quickly activate and adjust them:

* Press the ![filters_button](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/filters_button.gif) button to open the list of filters availabe for your speaker
* Press the ![eye_button](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/eye_button.gif) icon next to the **"Chroma Key"** and **"Color Correction"** filters to turn them on

![speaker_filters](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/speaker_filters.gif)

* Adjust settings for each filter to remove the green screen and color correct your video until you reach the desired result
* Press **"OK"**


## Positioning Speaker in the Virtual Set

Because every speaker video is different, it's usually required to adjust the position of the speaker at every scene:

* Choose the scene where you want to adjust the position of the speaker
* Click on the on the ![speaker_move_source](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/speaker_move_source.png) source (or simply click on the speaker in the preview window) - you'll see a red box appear around your speaker
* Click and drag the red boxes at the edges of your speaker to change their size
* Click and drag the speaker to move them into a desired position

![speaker_move](https://github.com/alsergkir/VirTV_OBS/blob/main/wiki_images/setting-up-sources/speaker_move.gif)