# BoardSift

**[Add to Chrome — Free](https://chromewebstore.google.com/detail/boardsift/pmdbmhcccmpdaklhaibigngghnlmnkai)** · [Website](https://kongguibin.github.io/boardsift/) · [Pricing](https://kongguibin.github.io/boardsift/#pricing) · [Privacy Policy](https://kongguibin.github.io/boardsift/#privacy) · Support: boardsift.support@gmail.com

An educational study assistant. It captures online lecture slides and presentations from HTML5 videos (course players, webinars, web videos), processes them entirely in your browser, and saves a PDF with a timestamped contents page.

## Install
1. Install [BoardSift from the Chrome Web Store](https://chromewebstore.google.com/detail/boardsift/pmdbmhcccmpdaklhaibigngghnlmnkai)
2. On a page with a video, click the BoardSift toolbar icon to show the panel; click again to hide it. Hiding does not stop a scan; moving to another page does

BoardSift runs only on tabs where you click its icon. After a full page load, click the icon again.

## How the video is chosen
A playing, visible video wins; otherwise the largest visible one. Open shadow DOM and same-origin iframes are searched. A player embedded from another domain cannot be read in place: the panel offers to open it in its own tab.

## Limits
- Copy-protected (DRM) and cross-origin restricted videos cannot be read; the panel says so
- Live streams are not supported
- Timestamps are clickable only when the page address supports a time position; otherwise they are plain text such as `[04:15]`
- Only capture material you are permitted to copy for personal study

## Tips
- Choose a high video quality before scanning; page resolution equals the decoded video resolution
- Keep the tab visible while scanning (background tabs are throttled)
- Use "Select area" to exclude a presenter camera or tickers; "Clear all" after changing the area
- "Slide change threshold" defaults to 20%: lower it to 15% if pages are missed, raise it if you get extras

## Development
```
npm install
npm run typecheck
npm test
npm run build
```
To try a local build, open `chrome://extensions`, turn on Developer mode, click "Load unpacked" and select the `dist/` folder.

## Layout
| File | Contents |
|---|---|
| `manifest.json` | MV3 configuration |
| `src/algorithms/imageMetrics.ts` | Grayscale, 8x8 MAD, pHash |
| `src/engine/` | Seek queue, scan state machine, slide detection, IndexedDB |
| `src/content/videoFinder.ts` | Finds the main video on any page |
| `src/content/pageContext.ts` | Per-page frame grouping and timestamp links |
| `src/content/overlayUI.ts` | Floating panel, area selection, thumbnails |
| `src/content/pdfExport.ts` | PDF contents, bookmarks, timestamps |
| `src/license/licenseManager.ts` | Polar.sh license activation |
| `src/license/freeQuota.ts` | Free plan: 1 export per lecture |
| `src/background/serviceWorker.ts` | On-demand injection, storage, licensing |
| `src/background/storeHandler.ts` | Frame storage requests and free plan locks |

## Licensing (Polar.sh)
- Free: 1 free PDF export per lecture (up to 10 pages). A lecture is identified by its page address. After the free export, that lecture's captured pages can't be deleted or cleared, and can't be exported again without Pro. Pro: $9.99 one-time, unlimited exports and all pages
- `CHECKOUT_URL` and `POLAR_ORG_ID` are at the top of `src/license/licenseManager.ts`
- In Polar, the license key benefit needs an activation limit of 3
- Only the license key, organization ID and a device label are sent to `api.polar.sh`; video frames never leave the browser
- Chrome Web Store: zip the *contents* of `dist/` so that `manifest.json` is at the root. Listing text is in `STORE_LISTING.md`
