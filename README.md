# *What is Threatmixer?*

Threatmixer is a webpage which allows the user to play with and mix the various threat themes from the game Rain World. I was heavily inspired by Incredibox, a game where you take various sound elements and mash them together to make your own music. Thinking about how fun it was to experiment with different sound combinations in Incredibox, I thought about how cool it'd be if you could mix and match the layers of a threat theme at will, sparking the idea for this project.

# *Terms of Use*

As an open source project, users are free to use Threatmixer however they may please, whether that is by creating and sharing custom mixes or editing code and creating forks on the github repository. If you make something using this webpage and are to upload it to another service (particularly youtube), all that I ask is that you state that you've made that piece of media using Threatmixer, and that you provide a direct link to the webpage where it is easily visible to the general audience of your content (i.e. in the video description or a pinned comment). 

Example:
"*I made this cool mix using Threatmixer! Here's the link so you could check it out yourself:*
*(link)*"

If you wish to use any pixel art on the page for whatever purpose, please contact me or Isadragon directly to ask for permission.

# *Community*

If you want to see development logs, share mixes, or just hang out with other fans of Threatmixer, join our [Discord server!](https://discord.gg/BCU2UbMRBc)

# *Changelog*

Version 2.14.0
- Relocated show & hide all buttons
- New JSON property: "defaultMasterVolume"
    - Defines the starting volume for a threat theme. Accepts ints 0-300.
- Added a button tip for the selection screen back button
- Added DAYPAD layer to The Wall threat theme (ETT)
- Handful of bugfixes
    - Fixed a typo in the volume reset button
    - Fixed incorrect coloring issues in the music screen settings for some songs
    - Corrected JSON info for Stained Conduit and Heat Ducts (Rot's Renditions)

Version 2.14.1
- Added songs from Layer Shuffle: Session 5
- Replaced the backgrounds for the sessions 1 and 4 songs

Version 2.14.2
- Marginal memory usage improvements
    - Region buttons now hide their css formatting when off-screen
    - Layer objects are now properly "discarded" from memory (I think)
- Several spelling corrections and credits tweaks