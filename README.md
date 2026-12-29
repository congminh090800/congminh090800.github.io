# congminh090800.github.io

The root of the GitHub Pages address. Crawlers read `robots.txt` only here, so it names the sitemaps of
[practice-note-site](https://github.com/congminh090800/practice-note-site), which holds the real site, and of
[silent-dungeon-site](https://github.com/congminh090800/silent-dungeon-site), the pages of the game.
The `google….html` file verifies the address in Search Console: keep it. So does the `msvalidate.01` tag in
`index.html` for Bing Webmaster Tools.

`sitemap.xml` is practice-note-site's `sitemap-features.xml` plus this page. When feature pages are added there,
copy it again:

```bash
sed 's#^<url><loc>https://congminh090800.github.io/practice-note-site/</loc>#<url><loc>https://congminh090800.github.io/</loc></url>\n&#' ../practice-note-site/sitemap-features.xml > sitemap.xml
```

`app-ads.txt` says that the ads in the owner's games are sold by their AdMob account. AdMob and advertisers read it only
here, at the root of the developer website that the store page names.
