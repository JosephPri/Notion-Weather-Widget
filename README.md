# Notion Weather Widget
Restyles [anthonytedja](https://github.com/anthonytedja/notion)'s original weather widget to seamlessly fit into notion callout blocks and better match notion's font. Works in both light and dark mode!
<p align="center">
  <a href="https://josephpri.github.io/Notion-Weather-Widget">
    <img src="docs/dark.png" alt="First image" width="45%" />
  </a>
  <a href="https://josephpri.github.io/Notion-Weather-Widget">
    <img src="docs/light.png" alt="Second image" width="45%" />
  </a>
</p>

## Features
- Matching styling for notion callout blocks
- Matching styling for notion font
- Supported for mobile/desktop app and webpage
- Dynamically sets light/dark mode

## Adding to Notion
1. To setup in notion, type `/embed` then hit enter. 
2. paste the link `https://josephpri.github.io/Notion-Weather-Widget`, then hit enter

> Note: Use system settings for appearance on desktop to match the theme style.
> ![Setup Demo](docs/settings.png)

## Changing the Location
The hosted link shows Vancouver. To use your own city:
1. Fork this repo and enable GitHub Pages (**Settings → Pages**, deploy from `main`).
2. On [weatherwidget.io](https://weatherwidget.io), pick your city and copy the `href` link from the generated code.
3. In `index.html`, replace the `href` with your link and change `data-label_1="Vancouver"` to your city's name.
4. Embed `https://<your-username>.github.io/Notion-Weather-Widget` in Notion.

## Features
- Matching styling for notion callout blocks
- Matching styling for notion font
- Supported for mobile/desktop app and webpage
- Dynamically sets light/dark mode

## Built With
- Visual Studio Code
