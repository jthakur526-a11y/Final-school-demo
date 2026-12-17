HILARIOUS CHILDREN ACADEMY - WEBSITE CODE
=========================================

index.html   -> the whole website (HTML + CSS + JavaScript in one readable file)
assets/      -> photos, logo and the drone video used by the page

HOW TO USE
1. Keep index.html and the assets folder together.
2. Upload both to any web host (Netlify, Vercel, GitHub Pages, cPanel...). 
   Use a real web address (http/https): the background song is a YouTube embed
   and YouTube does not play from a file opened straight from your computer.
3. To test locally, open a terminal in this folder and run:  python3 -m http.server 8000
   then visit http://localhost:8000

WHERE TO EDIT (search for these words in index.html)
- Phone / email .............. "tel:+977" and "mailto:" (footer)
- Gallery photos ............. id="gallery"   (each photo is one <button class="it" data-title data-desc>)
- Stacked photo story ........ id="moments"   (each photo is one <article class="mp">; add or remove articles freely)
- Teachers section ........... id="teachers"
- Founder story .............. id="founder"
- Song ....................... search "H7R6xe-rTnc" (the YouTube video ID)
- Colours .................... :root { --navy --blue --gold --soft }
- Social media links ......... footer, column "Connect" (add <a href> icons)

NOTE: replace assets with new files of the same name to swap a photo.
