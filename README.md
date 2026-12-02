# Screenbomb

The two public pages Apple requires for Screenbomb, an iPhone app. GitHub
Pages serves them from the `gh-pages` branch, which is kept the same as
`main`. Push both at once: `git push origin main main:gh-pages`.

- `index.html`: the support page, https://rbechtold69.github.io/screenbomb/.
  Since Nov 30, 2026 it opens with a short clip of the app and a link to
  the App Store, with the help below.
- `clip.mp4`, `clip.jpg`: that clip and the still shown before it plays.
- `share.jpg`: the picture shown when the page's address is shared.
- `privacy.html`: the privacy policy, https://rbechtold69.github.io/screenbomb/privacy.html
- `press.html`: a press kit for writers and video makers, with the facts,
  the clip and four iPhone Duo screenshots (`press/`). Added Dec 2, 2026.

The App Store page links to both, and the app links to the privacy policy,
so these addresses must keep working. The app itself lives in a separate
private repository.

The text follows the App Store page: if the app changes what it does, change
these pages to match.
