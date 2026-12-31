# Designer portfolio: website with its own admin panel

**English** · [Українська](README.uk.md)

A portfolio site for a graphic and web designer, built for a family member. She is not a developer, so she had to be able
to add work, change the text and restyle the whole site herself, without touching code or asking me.

> The site is live and in use, but the content is private, so the code is not public. The site screenshots
> are taken from production with personal details hidden: the name, photo and contacts are replaced with placeholders.
> The works are real. The admin panel is not reachable from the internet, so its screenshot is from a local copy with demo data.

![Home page](docs/screens/site-desktop.png)

## The site

- A short intro with name, bio, photo and links (email, Behance, Instagram, LinkedIn, Telegram). Empty links are simply hidden.
- Two showcase columns, each tied to a category of work. A click opens a full-screen slider with the title, description and a counter.
- Eight categories of work: websites, banners, business cards, social media, logos, print and others.
- Works on screens down to a 390 px phone.

![The same page on a phone](docs/screens/site-phone.png)

A project opens in a full-screen slider with a counter and arrow-key navigation.

![Project slider](docs/screens/site-slider.png)

## The admin panel

Five sections: projects, showcase, profile, appearance, security.

![Admin: projects](docs/screens/admin-projects.png)

- Add a work with a title, description and image; drag and drop to change the order in the slider; move a work to another category.
- Showcase columns: title, description, cover photo, text alignment and style.
- Profile: name, bio, photo with adjustable corner radius, contacts.
- **Appearance:** five ready themes (dark, light, blue, rose, forest), custom colours for accent, background, cards and text,
  a choice of heading and body fonts, and a live preview before saving.

## How it is built

- One small Flask application, server-rendered Jinja templates, SQLite for settings and projects. Two Python dependencies.
- Uploaded images are validated, converted to JPEG and scaled down to 1300 px, so a full-size camera photo
  does not end up on the page as is. Upload limit is 20 MB.
- Docker with a 256 MB memory limit, the port bound to localhost only. The public site goes out through a Cloudflare Tunnel.
- **The admin panel is not reachable from the internet.** Any `/admin` request that came through the tunnel gets a 404;
  the owner opens it over a private VPN. The login also has a rate limit: 5 wrong attempts block the address for 5 minutes.
- Content (database and images) lives in a volume outside the image and goes into the weekly server backup.
  Restoring the site is clone, `.env`, unpack the backup, `docker compose up`.

## Stack

Python · Flask · Jinja2 · SQLite · Pillow · JavaScript · Docker · Cloudflare Tunnel

## My role

All of it. I worked out what the owner needs to change herself, then built the admin panel, layout and themes, deployed it on my home server,
set up backups and keep supporting it.
