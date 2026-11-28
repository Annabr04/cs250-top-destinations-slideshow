# Top 5 Destinations SlideShow Wireframe - SNHU CS 250

Java Swing application implementing the Top Destinations slideshow wireframe for the SNHU Travel project.

**Last updated:** November 28, 2026

## Features
- CardLayout for one slide at a time
- Large image (800×500) on top
- Description panel below (blue background)
- Previous and Next buttons to cycle through slides
- Numbered destinations (#1 The Grand Canyon through #5)
- Window title: "Top 5 Destinations SlideShow"

## How to Run in Eclipse
1. Create a new Java project.
2. Copy `src/SlideShow.java` into the src folder.
3. Create a `resources` folder on the classpath (or under src).
4. Place the five TestImage*.jpg files in the resources folder.
5. Right-click the project → Run As → Java Application (main class: SlideShow).

## Notes
- This is the official wireframe used for revising Module Four test cases.
- Images are loaded via `getClass().getResource("/resources/TestImageN.jpg")`.
- The sample images from the original assignment are not included in this repository; add them to the resources folder to display the pictures.

## Repository contents
- `src/SlideShow.java` — full source of the slideshow wireframe
