Field Notes - Week 9

This week I built an interactive CD collection. Each album is an object in an array with a title, artist, year, and cover image, and I used a for...of loop with document.createElement() to generate the covers instead of hardcoding them in HTML. Clicking a cover updates a separate info panel above the rack.

What users thought was possible before acting

The page says “Select a CD” as a heading, but maybe I'll add more indicators to make it obvious what the user should do. Most people were able to figure out that each one was clickable.

The biggest failure i think is that nothing marks which CD is currently selected. Once you click, the info panel changes, but the rack itself looks identical, so there’s no mark of the selection. 

Next

Add a selected state so the rack reflects the click, move the listener to the whole case, and eventually make it look like physical cases rather than a flat grid.