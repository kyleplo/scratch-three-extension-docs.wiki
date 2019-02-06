First, follow the instructions on <https://github.com/LLK/scratch-gui/wiki/Getting-Started> to run Scratch locally. If you are on Windows, use Cygwin.

Next `cd` to the scratch-vm repo, and run `npm link`.

Then `cd` to scratch-gui, and run `npm link scratch-vm`

In scratch-vm, go to `src/extensions`. You can put your extension files here.

In scratch-gui, go to `src/lib/libraries/extensions/index.jsx` (older versions of scratch-vm will have it called `index.js`). This is where you add extensions to the GUI.