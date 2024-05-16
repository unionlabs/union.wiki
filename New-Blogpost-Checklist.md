Whenever submitting a blogpost, please ensure that

- [ ] That the post has a nice cover image, if not yet present ask our designers to make one
- [ ] The post contains all content from the Google Doc
- [ ] The `slug` and `title` are consistent with our other posts. For example if we have 3 posts called `sun-partnership`, `moon-partnership`, `stars-partnership`, then make a 4th post called `ocean-partnership` rather than `ocean-partner` or `partnership-with-ocean`
- [ ] Diagrams in the post itself are `.svg` if feasible, and only fallback to `.png`/`.jpg` if filesize explodes. Don't use other image formats.
- [ ] Cover images render properly when sending a link to the post to someone.
- [ ] `nix fmt` and `nix build .\#checks.aarch64-linux.spellcheck -L` have been ran.
- [ ] If it contains a 3D model, ensure that it renders at (close to) 60fps on your phone