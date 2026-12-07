# How to add an activity

Coloring pages and “do it together” ideas are lists. Games and drawing guides are their own pages, because they need buttons and pictures that move.

## A coloring page

1. Put the PNG or PDF in `printables/`.
2. Open `_data/activities.yml`.
3. Under the right book, add one block inside `pages:`. Copy this and change the words:

```yaml
    - label: Download PNG
      file: /printables/my-page.png
      download: my-page.png
      preview: /printables/my-page.png
      width: 700
      height: 1050
      alt: "What is in the picture."
```

If the file is a PDF, `preview` should be a small picture of that page so families can see it first. The full file is what downloads.

The raccoon costume pages are the group called Raccoon Dress-Up. They are not part of a book.

## A simple activity inside a book pack

Open `_data/books.yml`, find the book, and add:

```yaml
  simple_activity:
    title: Name of the activity
    steps:
      - "First thing to do."
      - "Next thing."
```

## Something a family does together

Open `_data/together.yml` and copy one of the blocks. Give it a title, which book it goes with, the steps, and one or two talk-about questions.

## A new game or drawing guide

Those live as pages under `activities/games/` and `activities/draw/`. Copy an existing page and change it. Keep the game on this website only: no outside scripts, no sign-in, and do not ask for a child’s name.
