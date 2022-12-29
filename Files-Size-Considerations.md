## Reducing File Size 
HandBrake (https://handbrake.fr/) is free and can downscale videos to reduce size. 

## Upload to Youtube 
Upload the videos to YouTube and provide a link to it there with the same HTML, just swap out the video URL

## LocalHost Playback for Repository file
Works fine once pushed, but localhost doesn't have the playback, why?
 Maybe the path needs a "/" added before the "assets" part?

## File Size Rule of Thumb
Generally images are the largest files that get uploaded, and "hero images" are the largest images that a site generally needs. A general target you can shoot for is **1600 x 500 pixels for desktop,** and **800 x 1,200 pixels for mobile** (more vertical on mobile), and then making adjustments from there

**ALL VIDEOS** should be **under 100 MB** or the commit sync will NOT go through. You will need to [remove last commit](https://github.com/LiveLoveLind/LiveLoveLind.github.io/wiki/Editing-Commits#resources-on-last-commit-removal) if this happens. 