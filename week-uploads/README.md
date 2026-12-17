# Week uploads

Drop weekly learning here to build the **course (Learn)** and **exam/quiz** for that subject.

## How to use

1. In the Ali app, choose **Arabic**, **Social Studies**, or **Math** — or open **Parent**.
2. Tap **Upload this week’s learning**.
3. Pick a PDF, photo, or Word file whose name includes the week (e.g. `Week_4.pdf`, `Newsletter_number_10.pdf`).
4. When asked, choose **this `week-uploads` folder** (once). The file is saved under `inbox/`.
5. The app shows **Uploaded**. When the course is built, it shows **Course complete**.

## Status (`status.json`)

| phase | App shows |
| --- | --- |
| `uploaded` | Uploaded · {Subject} Week N |
| `ready` / `complete` | Course complete · {Subject} Week N |

## What gets built

| Subject | Course | Exam / quiz |
| --- | --- | --- |
| Arabic | Learn cards (English → Arabic) | Quiz Easy + Quiz Medium |
| Social Studies | Lessons | Quiz banks (Easy1/2 · Medium · Hard) |
| Math | Practice content matching the sheet | Mission / practice round |

## Files

- `inbox/` — uploaded source files (PDF / images / Word)
- `status.json` — build progress (`phase`, `progress`, `message`)

## Arabic weeks

Add `AR_WEEK_CATALOG[week]` with **highlighted vocabulary only**, plus a Week card on the Arabic hub (Learn · Quiz Easy · Quiz Medium).

## Quiz images (Social Studies Week 9+)

For each new SS week, extract **1–2** maps/photos from the PDF into `assets/ss/`, register them in `SS_FIGURE_IMAGES`, and attach `figure` + `figureCaption` to a couple of **existing** quiz bank variants. Do **not** add a whole extra set of image-only banks.
