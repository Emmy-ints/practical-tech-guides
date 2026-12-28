# Schema Markup Explained: Helping Search Engines Read Your Pages

## What schema markup does

Schema markup is extra code that describes the content of a page in a standard vocabulary. It tells search engines whether a page is an article, a product, a recipe or a set of questions and answers.

Markup does not guarantee a special result in search, but it can make the meaning of a page clearer to the systems that read it.

## Choose a type that matches the page

Use Article for news and blog posts, Product for items you sell and LocalBusiness for a business with a physical address. HowTo and FAQPage are still valid types, but Google no longer shows special results for them. Pick the type that describes the page as a reader sees it.

Do not add markup for information that is not visible on the page. Markup that describes hidden or inflated details can be ignored or lead to a penalty.

## Write a simple JSON-LD block

JSON-LD is the most common format. Place a script tag with the type application/ld+json inside the page head, then add the fields for the chosen type, such as name, description and url.

Keep the values identical to the visible text. A mismatch between the markup and the page is one of the most common errors. If you do not want to write the code by hand, [SoftwareSolutions.net](https://softwaresolutions.net/) has a free schema markup generator.

## Test before you publish

Run the page through a structured data testing tool. Fix every error, and review the warnings to decide which ones matter for your page. Re-test after each change.

Check the page on a live address after publishing, because some content systems alter the head section.

## A worked example

A recipe site adds a structured data block describing a recipe's ingredients and cooking time. The block matches the visible recipe card exactly, and the testing tool reports no errors before publishing.

## Common mistakes to avoid

Adding markup for content that is not on the page, or leaving required fields empty, causes warnings. Do not copy a block from another site without checking every value.

## Final thoughts

Schema markup is most useful when it describes real visible content accurately. Test each page and keep the markup updated when the content changes.
