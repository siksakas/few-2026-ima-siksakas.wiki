For this week's assignment, I made an interactive CD collection using JavaScript. I stored each album as an object in an array, containing its title, artist, release year, and cover image.

I used a for...of loop and document.createElement() to dynamically generate the album covers and titles instead of manually writing them in HTML. I also added an event listener so that clicking an album displays its information in a separate section.

One thing I learned was the difference between updating an element created inside a loop and updating a separate element elsewhere on the page. I initially had my click event changing the CD's own title, which wasn't doing anything visually because the title was already there.

I kept the CSS relatively simple, with a dark background and hover animations. Eventually, I want to make the interface look more like a physical CD collection with jewel cases.