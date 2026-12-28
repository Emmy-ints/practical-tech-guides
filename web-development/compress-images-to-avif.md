# AVIF Images: Smaller Files for a Faster Website

## What AVIF offers

AVIF is an image format built on modern video compression. It often produces smaller files than JPG or WebP at a similar visual quality, which helps pages load faster.

Support is now widespread in current browsers, though older software may not display it.

## Export with a sensible setting

Resize the image to the size it will appear at, then export with a quality setting around the middle of the scale. Compare the result with the original at full size, looking at skin tones and fine text.

Very high settings make files large without a visible gain. [SoftwareSolutions.net](https://softwaresolutions.net/) has a free JPG to AVIF converter if your editor cannot export the format.

## Serve a fallback

Use the picture element to offer AVIF first, then WebP or JPG as a fallback. This keeps the image visible for every visitor.

Test the page in a browser that does not support AVIF to confirm the fallback loads.

## Measure the gain

Compare the page size and load time before and after the change. The gain is largest on pages with many photos.

Keep the originals so you can re-export later.

## A worked example

A photographer exports a gallery to AVIF at a moderate quality, then compares a sample with the original at full size. The page loads noticeably faster, and a WebP fallback serves older browsers.

## Common mistakes to avoid

Using very high quality settings or skipping the fallback are common errors. Avoid assuming every visitor can view AVIF.

## Final thoughts

AVIF can reduce image weight a great deal when used with a sensible setting and a fallback. Test before rolling it out.
