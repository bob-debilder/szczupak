# Szczupak Press

Quarto website for https://szczupak.ca.

## Preview

```sh
quarto preview
```

## First publication to GitHub Pages

From the project directory, provided the intended GitHub repository does not
already exist:

```sh
git init -b main
git add .
git commit -m "Build Szczupak Press website"
gh repo create bob-debilder/szczupak --public --source=. --remote=origin --push
quarto publish gh-pages --no-browser
```

If the repository already exists, inspect it before adding a remote or
attempting to push; do not overwrite existing content.

In the GitHub repository's **Settings → Pages**, use the `gh-pages` branch
and its root directory as the published source. Confirm the custom domain is
`szczupak.ca` and enable HTTPS when GitHub makes it available. Configure DNS
at the domain provider to point to GitHub Pages.

For later updates, commit and push the source files, then run
`quarto publish gh-pages --no-browser`.

If Quarto reports a DNS lookup error after successfully deploying the
`gh-pages` branch, inspect GitHub Pages status and DNS separately; the
deployment may already have succeeded.

## Artwork

The approved pike device and publisher's logo are in `images/`. They are
cropped directly from the approved design proof.

The catalogue distinguishes published editions from works in development.

Every newly published Szczupak Press book should carry the approved northern
pike publisher’s device (`images/szczupak-device.png`) on its title page or
imprint, with the device also incorporated into the covers where practical.
Use the approved artwork without substituting a new logo or redrawing it.
