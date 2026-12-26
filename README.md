istessm.gitHub.io
An official website of Indian society for technical education (ISTE) SSM Polytechnic College Chapter
All updates in ISTE SSM POLYTECHNIC CHAPTER WILL BE AVAILABLE HERE


- `index.html` – home page of the chapter
- `activities/activities.json` – the list of activities shown on the home page
- `images/` – pictures used on the home page
- `connect-2027/` – CONNECT’27 page and brochure
- `students/` – Students’ Chapter page: awards and activities by year
- `convention-2026/` – 37th State Faculty Convention: video, gallery, souvenir

## Adding an activity

1. Upload the picture (if any) to `images/`. Use a short name without spaces, such as `workshop-jan-2027.jpg`.
2. Open `activities/activities.json`, press the pencil (Edit), and paste this just after the first `[`:

```json
  {
    "date": "2027-01-20",
    "title": "Name of the activity",
    "type": "Workshop",
    "text": "One or two sentences about it.",
    "image": "images/workshop-jan-2027.jpg"
  },
```

3. Press **Commit changes**. The page updates in a minute or two.

The date is year-month-day. A future date appears under "Coming up" and moves to "News and activities" by itself afterwards.
A tall poster can be added too, with a `poster` line after `image`.
Leave out the `image` line if there is no picture; then remove the comma at the end of the line before it.

## Gallery
`gallery/photos.json` lists the albums. Each photo is the ID of an image in the chapter's Google Drive; the Drive folder must stay shared as "Anyone with the link". To add an album, add another entry with a title, text and sections.
