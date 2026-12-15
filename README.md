# ultastate-llc.github.io

The public page for Ultastate LLC, served by GitHub Pages at https://ultastate-llc.github.io.

It is a single static page (`index.html`) with no build step. The CRM itself is in the private
repository Ultastate-llc/ULTASTATE and cannot run on GitHub Pages; this page only links to it.

**Connecting the sign-in buttons:** once the CRM is running online, open `index.html`, find
`const CRM_ADDRESS = "";` near the bottom and put the CRM's address between the quotes, for example
`const CRM_ADDRESS = "https://crm.yourcompany.com";`. Until then the buttons say "Sign-in opens soon".
