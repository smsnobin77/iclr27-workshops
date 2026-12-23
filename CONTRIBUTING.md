# Contributing

Thanks for helping keep this list useful. Every workshop lives in one list, `W`, near the bottom of [`index.html`](index.html), one workshop per line. You do not need to change anything else on the page.

## Add a workshop

1. Open [`index.html`](index.html) and click the pencil icon. GitHub will fork the repo for you.
2. Find the line `const W=[` and copy an existing line in that list. Keep the comma at the end of each line and none after the last one.
3. Edit the four values (see [Fields](#fields)).
4. Open a pull request with a link to the page where you found the details (the workshop website or its OpenReview page).

Example line:

```js
["AIF","AI Forgetting: The Intentional and Unintentional Sides of Knowledge Evolution","https://ai-forgetting.github.io","2027-02-01"],
```

## Fields

Each line has four values, in this order:

| # | What to put | Example |
|---|---|---|
| 1 | Abbreviation, or `""` if the workshop has none | `"AIF"` |
| 2 | Full workshop name, without "ICLR 2027 Workshop on" | `"AI Forgetting: The Intentional and Unintentional Sides of Knowledge Evolution"` |
| 3 | Workshop website (`https://`). If there is none, use its OpenReview page | `"https://ai-forgetting.github.io"` |
| 4 | Paper submission deadline as `YYYY-MM-DD` (AoE), or `""` if not announced | `"2027-02-01"` |

The page groups workshops by deadline, sorts them by abbreviation, and counts the days left on its own. A workshop with `""` as its deadline shows as **TBA**.

## Fix or update a workshop

Edit its line and say why in the pull request (for example, "deadline extended to Feb 8 per the workshop website").

Use the main paper deadline. If a workshop has an abstract deadline or extra tracks with different dates, mention them in the pull request.

## Remove a workshop

Delete its line and say why in the pull request (for example, "workshop withdrawn from ICLR 2027").

## Check locally (optional)

Open `index.html` in a browser. If the list does not appear, check for a missing comma or quote in the line you changed.

## Source

The list starts from the [ICLR 2027 workshops on OpenReview](https://openreview.net/group?id=ICLR.cc/2027/Workshop), with deadlines checked against each workshop's website.
