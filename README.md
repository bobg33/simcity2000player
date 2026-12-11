# SimCity 2000 — browser player

Plays the DOS Special Edition of SimCity 2000 from **your own** CD image (`.iso`) using js-dos/DOSBox.
No game files are included. Run:

    python3 serve.py        # downloads the emulator once, then open http://localhost:8086

Add `?autoplay` to the address (e.g. `http://localhost:8086/?autoplay`) to launch the game immediately
using the ISO and options saved in your browser. Browsers only allow sound after a click, so click the game once.

Files: `SimCity 2000.html` (the page), `simcity.css` (styling, same palette as the Projects page), `serve.py`.
These names don't collide with an existing `index.html` / `style.css`, so you can unzip next to your other projects.
To link it from your Projects page, add a card:

    <a class="project-card" href="SimCity 2000.html">
        <h2>SimCity 2000</h2>
        <p>Play SimCity 2000 in your browser with your own ISO. Saves cities as downloads.</p>
    </a>

Where things are saved: the ISO and the installed game (including cities you save or import) live in this browser's
IndexedDB. Inside the game, cities are in C:\SC2000\CITIES. "Delete all data" on the home page removes everything.
