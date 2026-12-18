# Linkup

Linkup is a real-time chat app, like a mini social app. You sign up, set up a short profile, find people who share your interests, send them a friend request, and chat once they accept.

## How it works

1. **Sign up or log in** with email and password, or with Google.
2. **Onboarding** (first login only): 4 quick steps to add your photo, username, hobbies, favourite movie and song, and a short bio.
3. **Discover**: browse other users, search by name or hobby, and see how many interests you have in common.
4. **Friend requests**: send, accept or decline.
5. **Chat**: message your friends in real time, no refresh needed.

## Tech stack

- **Frontend:** plain HTML, CSS and JavaScript (no frameworks)
- **UI design:** Google Stitch
- **Backend:** [Supabase](https://supabase.com) for auth, the Postgres database and realtime messages
- **Hosting:** GitHub Pages or Vercel

## Run it locally

1. Clone the repo:
   ```bash
   git clone https://github.com/srm-insider/Linkup.git
   cd Linkup
   ```
2. Open the folder in VS Code and start it with the **Live Server** extension (right-click `index.html` → *Open with Live Server*).

Google login does not work from a `file://` page, so always use Live Server or the deployed site.

## Folder structure

```
Linkup/
├── index.html        # Landing page
├── pages/            # auth, onboarding, discover, requests, chat, profile
├── css/              # global.css (shared) + one CSS file per page
├── js/               # supabase.js, guard.js (shared) + one JS file per page
├── components/       # navbar.js, footer.js
├── database/         # schema.sql (tables + security policies)
└── assets/           # logo, icons, images
```

## Contributing

- Create a branch named after your task, for example `T4-landing-page`.
- Open a Pull Request into `dev`, with screenshots for UI work. Never push to `main` or `dev` directly.
- Edit only your own files. Ask in the group before changing a shared file.
- Use the colours, fonts and classes from `css/global.css`.
- Never commit the Supabase `service_role` key or any password.
