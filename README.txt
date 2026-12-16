EYOSI ADVENTURES V11 — merged from your V10 and approved prelaunch master.
Deploy index.html, studio.html, cloud-config.js, and assets/ together. Replace cloud-config.js with your previously configured file (publishable key only). Never include a secret/service-role key. The waitlist and store links in EYOSI_LAUNCH (index.html) are intentionally blank until verified. Target date is December 28, 2026, Pacific time. The new coast is a stylized illustration, not a photograph.

THE EYOSI ADVENTURES — ORIGINAL 3D-STYLE WEBSITE
==================================================

WHAT IS IN THIS FOLDER
index.html        Original interactive public story-world website
studio.html       Original PRIVATE publishing dashboard, preserved from prior cloud-connected package
cloud-config.js   Supabase browser configuration (publishable key placeholder)
assets/*.svg      Five original procedural vector scenes used for animated worlds

TO PREVIEW
Open index.html in a browser. All scene assets are local. Fonts may require internet.
The website has an interactive entrance, book carousel, and chapter selectors.
Keyboard: left/right arrow keys on book carousel; Enter on books; all controls use buttons.

TO GO LIVE
Deploy the ENTIRE folder to static hosting (Vercel, Netlify, etc.), not only index.html.
Keep studio.html + cloud-config.js in the same root.
To activate your cloud-connected private studio, edit cloud-config.js locally to add your own
sb_publishable_... key. Do NOT put sb_secret_ or service_role keys in any website file.
Supabase authentication and database access must be tested before relying on the live site.

SECURITY/RIGHTS
The public story website is accessible to everyone. The author studio uses Supabase email-password
sign-in and RLS, but you should still test it before publishing private information.
Site interactions are original implementations inspired by common immersive-web techniques,
not replicas of proprietary sites or their original assets.
No official illustrator-approved character art is included. Eyosi and his two friends are represented
by story descriptions while final character designs are pending.
Book Two and Book Three details are concepts, not finalized manuscript content.

CHANGE THE STORY
The JavaScript 'worlds' array near the bottom of index.html contains book names,
descriptions, chapter names and scene references. Text can be edited there.

BOOK CANON
Book 1: NYC basement -> first trip Enchanted Forest -> second trip underwater.
         Eyosi and two friends (one girl and one boy).
Book 2: Cycladic Islands, Syros/Tinos/Naxos; Thessaloniki possible history layer.
Book 3: Kamakura, Japan.

Book One target: December 28, 2026 (not confirmed). Other release dates: Coming Soon.

NEW: Three visual directions (Starlit Amethyst, Golden Storybook, Luminous Ocean). Theme selector inside index.html stores browser preference. Rich backgrounds are original generated artworks. The Syros chapter uses a personal photo supplied by the author; obtain publication approval before launching public site.
This is a working prototype, not an independently audited production app. Supabase requires local publishable-key configuration and live auth verification.

About the Author uses assets/author-portrait.webp, the supplied individual portrait. The supplied family photograph remains on Book Two only. Confirm permission to publish photographs.

Author photo update: the Syros family photograph appears only in Book Two details. The homepage author section now uses the supplied individual portrait, cropped only to remove screenshot interface elements.

PRELAUNCH SETTINGS
Edit the EYOSI_LAUNCH object near the end of index.html. Set targetDate and dateLabel, paste a verified HTTPS hosted parent/guardian waitlist form link into waitlistUrl, and a verified retailer link into purchaseUrl when available. Set contactEmail only after creating and verifying the mailbox. No signup data is collected by this prototype. The countdown is configured in code, not the private Studio.

Portrait regression fix: both the standalone preview and deployable index use the approved uncropped responsive portrait layout. The standalone preview is generated from index.html with embedded assets.
