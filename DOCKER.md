# Run Keep Walking Shoes Shop with Docker

The container serves the app (nginx). Your data stays in Firebase, so the Firebase setup and rules from README.md are still required.

## Start
    docker compose up -d --build
Open http://localhost:8080

## Update after changing files
    docker compose up -d --build

## Stop
    docker compose down

## Without compose
    docker build -t keep-walking-shoes .
    docker run -d --name keep-walking-shoes -p 8080:80 --restart unless-stopped keep-walking-shoes

## Important
- **Installing on a phone needs HTTPS.** The "Install app" option and offline mode only work on https:// addresses or on localhost. http://192.168.x.x will open the app but cannot install it.
  Put the container behind an HTTPS proxy (Caddy, Nginx Proxy Manager or a Cloudflare Tunnel) on a real domain.
- **Authorise the address in Firebase:** Authentication > Settings > Authorized domains > add your domain (localhost is already allowed).
- GitHub Pages already gives free HTTPS, so use Docker only if you want to host the app yourself.
