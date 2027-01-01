# A link to a hash does nothing after a preload

Try it: https://rayan-mazouz.github.io/sveltekit-preload-hash/

The minimal template of `sv create`, with a second page and three links.

1. Open the page above, or run `npm install` and `npm run dev` and open the address it prints.
2. Rest the pointer on "a, at one" for a moment, without clicking.
3. Click "a": `/a` opens.
4. Click "a, at one": nothing happens. The address stays `/a` and `page.url.hash` stays empty.

Without step 2, step 4 goes to `/a#one`.
