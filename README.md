# Minimal Navidrome Web Player

A simple, black-and-white music player web page for [Navidrome](https://www.navidrome.org/). Built to be super lightweight so it runs on old iPhones and Androids, as well as any modern phone or computer.

<p align="center">
  <img src="screenshot.png" alt="Navidrome Web Player screenshot" width="440">
</p>

## Features

- Shuffles and plays your **Liked Songs** from Navidrome
- Shows the cover art for the current song
- Saves your shuffle and current song in the URL (`?seed=...&song=...`) so you can bookmark or share where you left off
- **Reshuffle** button to generate a new shuffle anytime
- Switch between multiple servers (e.g. home `.local` and public URL) from a dropdown
- Optional simple password screen (`APP_PASSWORD`)

## Setup

1. **Download this project**

   Download the ZIP from GitHub, or clone it:

   ```bash
   git clone https://github.com/sashavrg/ios9-navidrome-web-player.git
   cd ios9-navidrome-web-player
   ```

2. **Create `config.js`**

   Copy `config.example.js`, rename it to `config.js`, and open it in any text editor:

   ```javascript
   var CONFIG = {
       SERVERS: [
           { title: 'Home', url: 'http://my-server.local:4533' },
           { title: 'Public', url: 'https://music.example.com' }
       ],
       USERNAME: 'your-username',
       PASSWORD: 'your-password',
       CLIENT_NAME: 'iPodPlayer',
       APP_PASSWORD: 'pass'
   };
   ```

   Leave `APP_PASSWORD` empty (`''`) if you don't want a password prompt.

3. **Run it**

   - **Docker (recommended)**:

     ```bash
     docker compose up -d --build
     ```

     Open `http://localhost:4480` (or `http://<your-computer-ip>:4480` on your phone).

   - **Without Docker**:

     ```bash
     python3 -m http.server 8080
     ```

     Open `http://<your-computer-ip>:8080` in your browser.

## Contributing

Contributions are welcome — please open an issue or pull request for bug fixes, improvements, or device compatibility updates.

## License

[MIT](LICENSE) (originally by sasha vergolini)

*Not affiliated with Navidrome or Apple Inc.*
