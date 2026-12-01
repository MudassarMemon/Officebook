# Officebook

Officebook is a Facebook-style social network themed around the characters of *The Office*.

**Live demo:** [https://officebook-1.onrender.com/](https://officebook-1.onrender.com/)

Click **Demo User** on the login page. That signs in as `demo@demo.com` (password `password`), the account created in `db/seeds.rb`. The Render service is on the free plan, so the first request after the app has been idle can take about a minute.

## Stack

- Ruby 3.1.7 and Rails 7.0 (`Gemfile`, `.ruby-version`)
- PostgreSQL
- React 18, Redux, and React Router 5 (`frontend/package.json`)
- Node 16.20.1 (root `package.json` `engines` field)
- AWS S3 for uploads, through Active Storage (`config/storage.yml`, the `aws-sdk-s3` gem)
- Render web service (`render.yaml`)

API JSON is rendered with Jbuilder views in `app/views/api`.

## Features

### Authentication

Sign up, log in, log out, and the Demo User button. Signup rejects birthdays that make the account younger than 13 (`User#verify_age`).

![User authentication](storage/chrome_vb94ZF6CvS.gif)

```ruby
def generate_unique_session_token
  loop do
    session_token = SecureRandom.urlsafe_base64
    return session_token unless User.exists?(session_token: session_token)
  end
end
```

### Posts

Posts have text and an optional photo. The author can edit a post. The author, or the owner of the profile the post is on, can delete it.

![Creating a post](storage/chrome_Mkpye07gLa.gif)

```jsx
<div className="create-profile-post">
  <Link to={`/users/${sessionUser?.id}`}>
    <img id="userIcon" alt="userLogo" src={sessionUser?.avatarUrl}></img>
  </Link>

  <button
    onClick={() => {
      setShowCreateModal(true);
    }}
  >
    {user && sessionUser && user.id === sessionUser.id
      ? "What's on your mind?"
      : `Write something to ${user.firstName}...`}
  </button>

  {showCreateModal && (
    <Modal onClose={() => setShowCreateModal(false)}>
      <PostForm onClose={() => setShowCreateModal(false)} user={user} />
    </Modal>
  )}
</div>
```

### Also in the app

- Comments on posts (create, edit, delete) and likes on posts and comments.
- Friend requests: send, accept, and remove. Accepted friends appear on the home feed and on a profile's friends tab.
- Profiles with an avatar, a cover photo, an intro (bio, workplace, school, current city, hometown, name pronunciation), and a photos tab of images attached to posts.
- User search by first or last name, limited to 8 results (`Api::UsersController#search`).
- Logged-out visitors see the splash page. An unknown path while logged in renders a not-found page.

## How a few pieces fit together

Login rotates a session token. `User#generate_unique_session_token` keeps drawing `SecureRandom.urlsafe_base64` values until it finds one no user already has, and `ApplicationController#login!` stores that token in the `_facespace_session` cookie. The API enables Rails forgery protection. Every response sets an `X-CSRF-Token` header, and the frontend `csrfFetch` helper (`frontend/src/store/csrf.js`) sends it on any request that is not a GET. When the body is `FormData` (a photo upload), the helper does not set `Content-Type`, so the browser can attach the multipart boundary.

A post has both an `author_id` and a `feed_id`, so a post written on someone else's profile stays on that profile. Likes use a polymorphic `likeable` association on posts and comments. Avatars, cover photos, and post photos are Active Storage attachments. Development uses the `amazon_dev` S3 service and production uses `amazon_prod`. Both services read the AWS keys and bucket names from Rails credentials.

## Local setup

Ruby 3.1.7, Node 16.20.1, and PostgreSQL. Local development uses the database `Facespace_development`. The test database is `Facespace_test` (`config/database.yml`).

```sh
bundle install
bin/rails db:create db:migrate db:seed
bin/rails server
```

Puma listens on port 5000 unless `PORT` is set (`config/puma.rb`).

```sh
cd frontend
npm install
npm start
```

The React dev server runs on port 3000 and proxies API requests to `http://localhost:5000` (`frontend/package.json`).

`bin/setup` installs gems and runs `bin/rails db:prepare`. On Rails 7.0.8 that task creates a missing database, then loads `db/schema.rb` or migrates, and it runs `db/seeds.rb` only when it had to create the database. The commands above are the first-time path: they create `Facespace_development`, apply the migrations, and load the demo data once.

`db/seeds.rb` downloads images from the public bucket `facespace-fs-seeds` and attaches them with Active Storage, so the machine needs network access and the Rails master key (below) before seeding.

### Environment variables

Names only. Do not commit values, and do not commit `config/master.key`.

| Name | Role |
| --- | --- |
| `RAILS_MASTER_KEY` | Decrypts `config/credentials.yml.enc`. Active Storage expects the credential keys `aws.access_key_id`, `aws.secret_access_key`, `aws.region`, `aws.dev.bucket`, and `aws.prod.bucket`. |
| `DATABASE_URL` | Production Postgres URL (`config/database.yml`, `render.yaml`). Local development does not read it. |
| `RAILS_ENV` | Set to `production` on Render. |
| `RAILS_SERVE_STATIC_FILES` | When set, production serves the built frontend from `public/`. |
| `PORT` | Puma's port. Defaults to 5000. Render sets `10000`. |

`bin/render-build.sh` is the production build: `bundle install`, then `npm install` and `npm run build` in `frontend/` (that script writes the build to `../public`), then `bundle exec rake db:migrate`.
