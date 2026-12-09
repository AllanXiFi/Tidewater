TIDEWATER - your own copy of the game

WHAT'S IN THIS FOLDER
  index.html             the game
  manifest.webmanifest   tells phones it's an app (name, icon, full screen)
  sw.js                  lets it open without internet after the first visit
  *.png                  app icons

PUT IT ONLINE (free, about 2 minutes, easiest from a computer)
  1. Unzip this file so you have a folder called "tidewater".
  2. Go to https://app.netlify.com/drop
  3. Drag the "tidewater" folder onto the page.
  4. Netlify gives you a link ending in .netlify.app. Sign up (free) and
     "claim" the site so the link stays up, and rename it if you like
     (Site configuration > Change site name), e.g. tidewater-allan.netlify.app

ADD IT TO YOUR iPHONE / iPAD
  1. Open your link in Safari.
  2. Tap Share > Add to Home Screen. Keep "Open as Web App" on. Tap Add.
  3. Open Tidewater from its icon: no address bar, full screen.

PLAY WITH FRIENDS
  - Everyone opens the same link (or adds it to their Home Screen).
  - Host: title screen > Play with friends > enter your name > Host a game.
    Read out the 5-letter room code.
  - Friends: Play with friends > name > type the code > Join.
  - Host chooses whether computer players fill empty seats, then Start.
  - Needs internet. Players connect directly to the host's device, using a
    free connection service (PeerJS) only to find each other.
  - If someone drops out, a computer player covers their seat; they rejoin
    with the same code and the same name.
  - Keep the host's screen on: if the host closes the app, the game ends.

UPDATING
  When you get a new index.html, replace it in the folder, change the
  VERSION line at the top of sw.js (e.g. tidewater-v2), and drag the folder
  onto your site's Deploys page in Netlify again.
