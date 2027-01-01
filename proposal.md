# Dot Bookstore: Website Overhaul Proposal

Author: Mahmoud Adel · Group 1 · 1 January 2027

## 1. Today’s site

The old site is a set of hand-edited pages with a book list. It has no search, no ordering and no way to ask for a restock alert. The three most important problems from the client’s audit are:

- **Slow on phones:** Performance 38, LCP 7.8 s, caused largely by a 2.4 MB hero photo.
- **Hard to use for some visitors:** Accessibility 72, with light grey text and covers with no alt text.
- **Not secure:** the page loads over `http://`.

## 2. Lighthouse audit

Audit of my live lab page (Mobile, 1 January 2027): <https://mahmoudaddell.github.io/dot-bookstore-page/>

| Category | Score | Top finding (element or file) | Fix |
|---|---|---|---|
| Performance | 100 | `style.css` blocks the first render (LCP is still 1.0 s). | Optional: move this small stylesheet into a `<style>` element. |
| Accessibility | 100 | No failed automated checks. | Keep it that way and also test manually with a keyboard. |
| Best Practices | 96 | Console error: `/favicon.ico` returns 404. | Add an icon file and link it with `<link rel="icon">` in `index.html`. |
| SEO | 90 | `index.html` has no meta description. | Add `<meta name="description">` inside `<head>`. |

![Lighthouse scores](images/lighthouse-before.png)

## 3. Goals

- Lighthouse Mobile Performance of 90 or more, with LCP of 2.5 s or less, on the home and catalogue pages.
- Accessibility of 95 or more, with alt text on every book cover and text contrast of at least 4.5:1.
- A customer can search by title or author and see results in under 2 seconds on a 4G connection.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| Home and About | Static | Content rarely changes and loads fast. |
| Catalogue with search | Full-stack | Books and stock change often, so they belong in a database. |
| Notify me form | Full-stack | Requests must be validated and saved. |

Online ordering is a later addition, after these are stable.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript, hosted on GitHub Pages.
- **API:** Node.js with Express and TypeScript, on a separate host because GitHub Pages serves only static files.
- **Database:** PostgreSQL.
- **Quality:** Git, GitHub pull requests, Postman for API tests and Lighthouse for page audits.

## 6. Plan

1. **Phase 1:** mobile-friendly, accessible Home and About pages over HTTPS, with compressed images and meta descriptions.
2. **Phase 2:** database, API and searchable catalogue.
3. **Phase 3:** Notify me form connected to the catalogue and saved through the API.

## 7. How we work

- `main` is always deployable and nobody pushes to it directly.
- Each task gets a short branch, such as `feature/catalogue-search`.
- Each pull request needs one approval from another developer.
- The author fixes review comments and merges after approval.

## 8. Risks

| Risk | What we would do |
|---|---|
| The book data is outdated or inconsistent. | Clean it before import and give one person ownership of stock updates. |
| The Notify me form collects spam or exposes contact details. | Validate on the server, limit request rates, use HTTPS and restrict database access. |

## Part A answers

### 1. Static site or full-stack app?

A static site sends ready-made HTML and CSS, while a full-stack app uses a front end, an API and a database to handle changing data. The About page fits a static site because its content rarely changes. The catalogue fits a full-stack app because customers need search and current stock. The Notify me form also needs an API and a database so each request can be checked and saved.

### 2. Three most important problems

The 7.8 s LCP hurts phone users, who may leave before seeing the content, so we would resize and compress the 2.4 MB hero photo. Light grey text and missing alt text hurt people with low vision and screen reader users, so we would darken the text and describe each cover. Loading over `http://` puts visitors at risk of having traffic read or changed, so we would enable HTTPS and redirect all HTTP requests to it.

### 3. Build order and teamwork

First, the team would rebuild the static pages and fix speed, accessibility and HTTPS, because these help visitors soonest. Second, it would build the database, API and catalogue, which provide the book data. Third, it would add the Notify me form, which depends on knowing which book is out of stock. Developers work on separate branches, open pull requests and get one review before merging into `main`. They update their branches from `main` often and resolve conflicts before merging, so nobody’s work is overwritten.
