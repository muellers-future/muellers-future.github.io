# Mueller’s Future

An independent, resident-led community information resource documenting Mueller’s redevelopment transition, the proposed TIRZ No. 16 closure, public testimony, and long-term community needs.

The project aims to support transparency, accountability, and informed public participation through careful attribution to original records.

**Website:** https://muellers-future.github.io/ (once GitHub Pages is enabled)

**Editorial status:** Initial draft, based on public records and testimony reviewed through December 25, 2026. Review and correct before publishing or sharing widely. Proposed allocations are not approved expenditures.

## Website
- [Overview](index.html)
- [Background and facts](background.html)
- [Public testimony](testimony.html)
- [Take action](action.html)
- [Sources and updates](sources.html)

## Development

The HTML and CSS are the editable source. No framework, dependencies, database, build step, or API keys are required. To preview locally from the repository root:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000/. The video loads from YouTube only on request; timestamp links work independently of the embed.

## Publishing

In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/(root)`, and save. GitHub Pages publishes the static files. The empty `.nojekyll` file disables Jekyll processing. Do not enable Pages until the editorial review is complete.

## Contributing

Factual corrections, original records, relevant public testimony and practical improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The public issue tracker and pull requests provide a transparent record of proposed changes; maintainers review changes before publication.

This project is independent of the City of Austin, Mueller POA, PIAC and the developer. It does not represent those organizations or claim to speak for all Mueller residents.

## Licensing

No project-wide license has been selected. Linked third-party materials retain their original rights. Do not upload personal records, private communications, or copyrighted material without authorization.
