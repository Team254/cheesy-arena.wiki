Since Cheesy Arena uses a color-based overlay for the audience display (chroma or luma key), it's possible that some teams' avatars will include colors that would get replaced by the background video. The solution is to edit each avatar to replace the problematic colors with slightly different ones. For example, Chezy Champs uses a black background in overlays, and so we replace color #000 with #222 in avatars and other images that appear on the audience display.

The Cheesy Arena repo includes a Bash script that can be used to automate this for team avatars.

### Prerequisites for using the script (if not using the Cheesy Arena road case)
* A system that supports Bash scripting (macOS or Linux) - otherwise, Avatars will need to be edited some other way.
* Imagemagick is installed, and the `convert` command is available in the terminal

### Usage instructions
1. Import the team list for the event. This also downloads the avatars from TBA and stores them in the `static/img/avatars/` directory.
1. If planning to use a color other than black as the overlay color, determine which color needs replacing and what replacement color to use, and edit the `fix_avatar_colors_for_overlay` script in the Cheesy Arena repo root accordingly.
1. Run `./fix_avatar_colors_for_overlay`.