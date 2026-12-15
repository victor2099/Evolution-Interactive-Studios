# Evolution Interactive Studios

Welcome to the official web repository for **Evolution Interactive Studios**. This Single Page Application (SPA) serves as the digital home and portfolio for our game development studio. 

Our website is designed to connect players with our immersive worlds. It exists to showcase our expanding roster of games—ranging from deep, multi-level narrative adventures to experimental mechanics—and to keep our community informed with the latest developer updates, design documents, and studio news. Built entirely with vanilla HTML, CSS, and JavaScript, the site prioritizes a lightweight, fast, and seamless browsing experience.

## Key Features

1. **Dynamic Portfolio Showcase:** A responsive, interactive gallery displaying our current and upcoming titles, including deep-dives into our flagship narrative-driven projects like *Awakening*.
2. **Seamless SPA Architecture:** Smooth, instantaneous navigation across different sections (Home, Games, About Us, Contact) without traditional page reloads.
3. **Integrated Media & Vision Engines:** Built-in support for displaying game trailers, environmental concept art, and audio showcases.
4. **Devlog & News Feed:** A dedicated space highlighting our game design updates, level progression roadmaps, and studio announcements.
5. **Community Connection Portal:** Streamlined link for player feedback, press inquiries, and collaborative opportunities.

## Installation

Getting the project up and running locally is straightforward since it relies on native web technologies without heavy build tools.

Open your terminal and run the following commands:

```bash
# Clone the repository
git clone https://github.com/victor2099/evolution-interactive-studios.git

# Navigate into the project directory
cd evolution-interactive-studios
```
You can use Live Server to see the application live

## Usage
The SPA is designed to be easily extensible. To add a new game to the studio's portfolio, you can simply update the containers in the Homepage html file.

## Search indexing

The production deployment serves the site at `https://evolution-interactive-studios.vercel.app/app/`.
The root-level `robots.txt` allows crawling and points to `sitemap.xml`, which lists that homepage.
The About, Games, Connect, Privacy Policy, Terms, and Careers sections are client-side content on the
same page, not separate crawlable URLs. Update `sitemap.xml` if the site gains independently
accessible pages or its production URL changes.

## License
This project is licensed under the MIT License. See the LICENSE file for details.

