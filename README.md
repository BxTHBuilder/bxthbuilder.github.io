# BxTH Black Box planner

A to-scale seating and stage planner for the Bronx Theater High School black box. Students drag platforms, risers and chairs onto the floor plan, and the tool checks that everything fits.

It is one file, `index.html`. There is nothing to install or build.

## What it does

- Draws the room to scale from hand measurements: 54'-1" wide, 35'-0" deep
- Adds single platforms (4 chairs), 2-platform risers (12 chairs), 3-platform risers (16 chairs), chairs and bare stage platforms
- Stops at 14 platforms, the number the school owns
- Warns when a piece crosses a wall or column, or sits within 3 ft of a door
- Includes starter layouts, a tape measure, undo, a printable picture, and layout codes for sharing

Layouts are saved in each person's own browser. Nothing is sent to a server. To move a layout to another device or hand it in, use **Share**.

The door warning is a planning aid. It is not a fire code check.

## Publish it with GitHub Pages

1. Put `index.html` and `README.md` in the top level of a public repository.
2. Open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute or two, the site is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Change it

Everything is in the script near the bottom of `index.html`. All sizes are in inches.

| To change | Edit |
| --- | --- |
| Number of platforms owned | `STOCK` |
| Piece sizes and chair counts | `K` |
| Starter layouts | `PRE` |
| Walls and columns | `WALL`, `FREE`, `INNER`, and the drawing in `room` |
| Doors | `DOORS`, and the drawing in `room` |

## Still to confirm

- Front-to-back depth of the 3-platform riser, with the floor row in place. It is drawn at 130".
- Front-to-back depth of the 2-platform riser, with the floor row in place. It is drawn at 108".
