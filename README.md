# PC Advisor

A website that helps students find which part of their PC causes a hardware problem, and what to replace or upgrade.

MYP Design project, unit Computer Fundamentals.

## How it works

1. **Start**: press Begin.
2. **Your PC and its problems**: write your parts in the Part finder as the type, then what it is
   (for example `cpu Ryzen 5 5600, gpu RTX 4070 12 GB, ram 16 GB DDR4, psu 650 W`),
   and pick up to 5 problems from the list.
3. **Answer**: a 3D model of your PC shows the parts to change in red and the parts that are fine in green.
   Each card says whether to replace, upgrade or add a part, and what spec to get
   (for example "700 W or more, 80 Plus Gold"). Press Take apart to see every part on its own.

## Run it

Open `index.html` in a browser. Everything is in that one file; the 3D model uses
[Three.js](https://threejs.org) r128 from a CDN, so the first load needs an internet connection.

## Built with

HTML, CSS, JavaScript and Three.js. An AI assistant (Claude) helped write and fix the code;
this is recorded in the AI Use Record of the project portfolio.
