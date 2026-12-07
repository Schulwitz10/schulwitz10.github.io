# How to add a book or a coloring page

You do not need to know how to code. The words on the site live in two lists. GitHub turns those lists into the pages.

- Books: `_data/books.yml`
- Coloring pages: `_data/activities.yml`
- Cover pictures: `assets/covers/`
- New coloring files: `printables/`

Only type a link, ISBN, or price that you already have. If you do not have it, leave that line out. The public pages simply skip anything that is not filled in.

A book stays off the site while `visible: false` is in its block and `published: false` is in its file in `_books`. *Reach One!* is set up that way. When you have a real cover and description, delete `visible: false`, open `_books/reach-one.md`, and delete the `published: false` line.

## Add a book

1. Put the cover picture in the folder `assets/covers`. A JPG about 800 pixels wide is plenty. Name it with simple words, like `my-new-book.jpg`.

2. Open `_data/books.yml`. Copy the block below and paste it at the top of the list (the first book is the one that shows as New on the home page, if you set `featured: true`). Change the words. The `slug` is the web address. Use lowercase words and dashes, with no spaces.

3. Make a tiny file so the book gets its own page. In the folder `_books`, copy any existing file (they are almost empty) and rename the copy so it matches the slug. Example: if the slug is `my-new-book`, the file must be named `_books/my-new-book.md`. The file only needs these two lines:

```
---
---
```

4. Save everything and upload it to GitHub (or ask someone to commit it). The home page, the Books page, the book’s own page, and the read-along page all update from that one list.

### Book template

Paste this under the other books in `_data/books.yml` and fill in what you know.

```yaml
- slug: my-new-book
  title: My New Book
  featured: true          # only one book should say true. That book is the big one on the home page.
  badge: New              # or delete this line
  card: blush             # color of the card: blush, sky, meadow, night, or peach
  format: Picture book
  # age: "4–8"            # delete the # and the space only when you know the ages
  description: "One or two sentences for Google and for sharing the link."
  summary: "The short story of the book, shown at the top of its page."
  card_blurb: "One sentence on the book card."
  about:
    - "A longer paragraph. You can add more lines that start with a dash."
  gift: "Who it is a good gift for. Delete this line if you do not want it."
  cover: /assets/covers/my-new-book.jpg
  cover_alt: "Describe the cover in one sentence, for someone who cannot see it."
  cover_width: 800
  cover_height: 800
  editions:
    - format: Paperback
      schema_format: Paperback
      price: "$0.00"       # delete price, isbn, or url if you do not have them
      isbn: "000-0-0000-0000-0"
      store: Amazon
      url: https://www.amazon.com/dp/XXXXXXXXXX
  # retailer_note: "Paperback and hardcover are both on the Amazon page."  # only if that helps a parent
  read_together:
    - "One thing to do while you read the book aloud."
  read_along:
    intro: "One sentence about the book."
    before:
      - "A question to ask before you open the book."
    during:
      - "Something to notice while you read."
    after:
      - "A question or a drawing idea for after the story."
  activity_placeholder: "A coloring page has not been added yet."
```

To stop a book being the featured New book, delete the line `featured: true` (and change `badge` if you want).

## Add a coloring page

1. Put the PNG or PDF in the folder `printables`. Example: `printables/my-page.png`.

2. Open `_data/activities.yml`. Find the book’s section (the line `title:`). Under `pages:`, add one block. If the book has `pages: []`, replace the `[]` with the block below.

3. Save and upload. The Activities page and the book page pick it up. You do not make a new web page for a coloring sheet.

### Coloring-page template

```yaml
    - label: Download PNG
      file: /printables/my-page.png
      download: my-page.png
      preview: /printables/my-page.png
      width: 700
      height: 1050
      alt: "Say what is in the picture."
```

For a PDF, `file` is the PDF and `preview` is a PNG picture of that page, so people can see it before they download.

`file` and `preview` start with a slash. `alt` is a short description of the drawing.

To add coloring pages for a brand-new book, copy a whole section (from the dash before `id:` through `pages:`) and change the names. Set `book:` to the same slug you used in the book list. Set `id:` to a short name with no spaces. That name is also the link on the read-along page, so if the book has `anchor:` in the book list, use that same word as `id:`.
