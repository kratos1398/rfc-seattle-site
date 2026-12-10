# rfcseattle.com

The website for Run for Chinatown Seattle, a community running group that meets
in the Chinatown-International District. This repo is just the pages: plain HTML,
one stylesheet, a few images. No build step, no framework.

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `styles.css` | All the styling |
| `img/` | Logo, photos, QR code |
| `privacy.html` | Privacy note linked from the footer |
| `thanks.html`, `confirmed.html`, `expired.html` | Pages the email signup sends people to |
| `404.html` | Not-found page |

The signup form posts to a small API that is not in this repo. Leave the form's
`action` and field names as they are and it will keep working.

## Making a change

1. Fork this repo (button at the top right).
2. Edit the file in your fork. For small text changes GitHub's pencil icon works
   fine; for anything bigger, clone it and open `index.html` in a browser to see
   your change.
3. Open a pull request back to this repo. Say in a sentence what you changed.
4. An automatic check confirms the HTML is well formed and that every image and
   link points at a real file. An organizer looks it over, maybe asks for a tweak,
   and merges.
5. Merging publishes it. The live site updates within about a minute.

## Things to keep in mind

- Keep the tone human. The site is for neighbors, not customers.
- Keep the page fast and simple. Avoid adding scripts, fonts or libraries.
- Photos: compress to a reasonable size (under ~300 KB) and credit the
  photographer if it isn't ours.
- Don't put personal emails or phone numbers on the site. Use crew@rfcseattle.com.
- Don't change `action` or `name` attributes in the signup form.

## Questions

Email crew@rfcseattle.com or find us on Instagram at @rfc.seattle.
