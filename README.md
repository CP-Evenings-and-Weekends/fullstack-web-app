# Full Stack Web App

A **two-day group project** that puts everything from this week together: containerized Postgres + containerized Flask API + containerized nginx frontend, all deployed to AWS at the end.

<img src="./readme/new.png" width="30%" height="30%">

![flow](./readme/flow.png)

> **Keep it dead simple.**  One database table, one API route, one frontend page.  You only have two days — your goal is **something that works end-to-end**, not something that does a lot.  If you finish early, add features then.

## Picking a topic

Decide on a domain together (literally anything — books, movies, recipes, dad jokes, sports teams, a meme board).  One table, one API endpoint, one page is enough.

## Day-by-day plan

This assignment spans:
- **Wed Aug 12** (today) — get all three containers working **locally**
- **Sat Aug 15** (after the AWS Docker lesson) — **deploy** to AWS

### Wednesday: build it locally

1. Pick a Github repo (one team member's account, or a new org repo).  Add everyone as collaborators.
2. **Database container**: Postgres image, one table, seeded with sample data.
3. **API container**: Flask app, one `GET` route that queries your table.  Use `psycopg2` like Tuesday's lesson.  Test it with Postman.
4. **Frontend container**: nginx serving a static `index.html` + `app.js` + `styles.css` that `fetch`es from the API.  Add `flask_cors` to the API if you get CORS errors.

By the end of Wednesday: `docker compose up` (or three separate `docker run`s) should give you a working app at `http://localhost:<some_port>`.

### Saturday: deploy to AWS

5. Push each image to Docker Hub (or use Amazon ECR).
6. Spin up an EC2 instance (Saturday's lesson covers the specifics).
7. SSH in, install Docker, and run the same containers there.
8. Open security groups so your front-end is reachable on a public URL.

## Things to think about
- **Container networking**: how do the three containers find each other?  By name on a shared Docker network, by IP, by environment variable?
- **CORS**: the browser will block requests from your nginx container to the API container if you don't handle it.  Where do you set the headers — nginx config, Flask?
- **Secrets**: your DB password is in the API right now.  When you deploy, where do you put it?  (Hint: not in the image.)
- **State**: your Postgres container has a volume — what happens to the data when you `docker rm` the container?  When you redeploy to AWS?

## Stretch
- Switch from three independent `docker run` commands to a `docker-compose.yml` that brings everything up with one command.
- Add a second API route (e.g. `GET /<id>`) and a corresponding UI element.
- Add a `POST` route so the frontend can write new records.
- Set up GitHub Actions to rebuild the images on `main` push.

> Stuck? Have a code error? Use the ["4 Before Me"](https://docs.google.com/document/d/1nseOs5oabYBKNHfwJZNAR7GlU0zkZxNagsw63AD7XV0/edit) debugging checklist to help you solve it!
