# SpriteGame

**A Processing library for teaching Object-Oriented Programming through game development.**

SpriteGame gives beginner programmers a concrete, visual context for learning the core ideas of OOP — classes, objects, inheritance, encapsulation, and polymorphism — by building sprite-based games in [Processing](https://processing.org).  It is designed around an **Objects First** curriculum philosophy: students encounter and use objects from their very first lesson, and extend the library's own classes to create their own sprites long before they understand every detail of how the machinery works.

---

## Table of Contents

- [Philosophy](#philosophy)
- [The Textbook and Course Materials](#the-textbook-and-course-materials)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Class Reference](#class-reference)
- [Writing Your Own Sprite](#writing-your-own-sprite)
- [Included Examples](#included-examples)
- [Building from Source](#building-from-source)
- [Credits](#credits)
- [License](#license)

---

## Philosophy

### Objects First

The traditional approach to teaching programming starts with variables, then control flow, then functions, and finally — weeks or months later — objects.  By the time students reach OOP the syntax feels abstract and the motivation is unclear.

**Objects First** inverts this.  Students write code that creates and talks to objects on day one.  They observe the behavior before they understand the implementation.  Curiosity about *how* it works is the bridge to reading and writing class definitions themselves.

SpriteGame is designed to support this progression:

| Stage | What the student does | OOP concept encountered |
|---|---|---|
| **1 — Use** | Create `Blob` and `Block` objects, call `move()` and `drawSprite()` | Objects, method calls, constructors |
| **2 — Observe** | See that different objects share behavior but look different | Polymorphism in practice |
| **3 — Extend** | Write `class MySprite extends Sprite` in a `.pde` file | Inheritance, `super()`, overriding |
| **4 — Design** | Add new fields and methods to their subclass | Encapsulation, abstraction |
| **5 — Compose** | Build a `CompoundSprite` from multiple parts | Composition vs. inheritance |

The library intentionally keeps its own source code readable and well-documented so that students who are ready to look under the hood can do so without being overwhelmed.

---

## The Textbook and Course Materials

The library comes with a full middle-school course:  a textbook, a starter sketch for every lesson, and the prompts for an AI helper called Sparky.

### The textbook

***Objects First with Processing*** takes a student who has never seen a line of code from a single `Blob` on the screen to a finished game with their own character.  It has a prologue, seven chapters, four bonus chapters, and three appendices.

- **[Download the whole book (PDF)](https://github.com/mstrperson/Processing-Sprite/raw/master/lessons/chapters/build/book/Book_Draft.pdf)**
- [Download the whole book (Word)](https://github.com/mstrperson/Processing-Sprite/raw/master/lessons/chapters/build/book/Book_Draft.docx)

Each chapter is also a PDF of its own, in [lessons/chapters/build/pdf/](lessons/chapters/build/pdf/):

| | Chapter | Starter sketch |
|---|---|---|
| | [Prologue — How This Book Works](lessons/chapters/build/pdf/Prologue.pdf) | |
| **Unit 1** | [Chapter 1 — Hello, Blob!](lessons/chapters/build/pdf/Chapter01.pdf) | `Lesson01_HelloBlob` |
| | [Chapter 2 — Draw Your Character](lessons/chapters/build/pdf/Chapter02.pdf) | `Lesson02_DrawYourCharacter` |
| | [Chapter 3 — Bring It to Life](lessons/chapters/build/pdf/Chapter03.pdf) | `Lesson03_BringItToLife` |
| | [Chapter 4 — You're in Control](lessons/chapters/build/pdf/Chapter04.pdf) | `Lesson04_YoureInControl_Mouse`, `Lesson04_YoureInControl_Keys` |
| **Unit 2** | [Chapter 5 — Build Your World](lessons/chapters/build/pdf/Chapter05.pdf) | `Lesson05_BuildYourWorld` |
| | Chapter 6 — Collisions:  [Meeting 1](lessons/chapters/build/pdf/Chapter06_Meeting1.pdf), [Meeting 2](lessons/chapters/build/pdf/Chapter06_Meeting2.pdf) | `Lesson06_Collisions_Day1`, `Lesson06_Collisions_Day2` |
| | Chapter 7 — Build Your Game:  [Meeting 1](lessons/chapters/build/pdf/Chapter07_Meeting1.pdf), [Meeting 2](lessons/chapters/build/pdf/Chapter07_Meeting2.pdf), [Meeting 3](lessons/chapters/build/pdf/Chapter07_Meeting3.pdf) | `Lesson07_BuildYourGame` |
| **Bonus** | [Bonus A — Images](lessons/chapters/build/pdf/BonusA.pdf) | `BonusA_Images` |
| | [Bonus B — Sounds](lessons/chapters/build/pdf/BonusB.pdf) | `BonusB_Sounds` |
| | [Bonus C — Animate Your Character](lessons/chapters/build/pdf/BonusC.pdf) | `BonusC_Animation` |
| | [Bonus D — Lists and Loops](lessons/chapters/build/pdf/BonusD.pdf) | `BonusD_Lists` |
| **Appendices** | [Appendix 1 — Saving and Handing In](lessons/chapters/build/pdf/Appendix1.pdf) | `SketchZipper` |
| | [Appendix 2 — The SpriteGame Library](lessons/chapters/build/pdf/Appendix2.pdf) | |
| | [Appendix 3 — The Sparky Prompts](lessons/chapters/build/pdf/Appendix3.pdf) | |

The starter sketches install with the library.  In Processing, they're under **File → Examples → Contributed Libraries → SpriteGame → Lessons**.

The chapters are written in Markdown in [lessons/chapters/](lessons/chapters/), and [lessons/chapters/PROCESS.md](lessons/chapters/PROCESS.md) explains how the book is built.

### The Sparky prompts

**Sparky** is the AI helper students open from each lesson.  There's one Sparky per lesson, one for saving and handing in work, and one for the whole course.  The prompts are written for [Flint](https://www.flintk12.com), and they're plain text, so they can be pasted into any AI tutoring platform.

- **[The catalog of Sparky prompts](lessons/flint/README.md)** lists every helper and the lesson it belongs to.
- [lessons/flint/helpers/](lessons/flint/helpers/) holds the finished prompts, ready to paste.
- [lessons/flint/src/sparky_rules.md](lessons/flint/src/sparky_rules.md) holds the rules every Sparky follows.
- [Appendix 3 of the book](lessons/chapters/build/pdf/Appendix3.pdf) prints every prompt, with the goals and the student feedback behind the rules.

### For Canvas

[lessons/canvas_import/](lessons/canvas_import/) has the course as Canvas pages, assignments, and rubrics.  Start with its [README](lessons/canvas_import/README.md).

---

## Requirements

- [Processing 4](https://processing.org/download) (4.0 or later)
- Java 17 (bundled with Processing 4 — no separate install needed)

---

## Installation

1. Download [SpriteGame.zip](https://github.com/mstrperson/Processing-Sprite/raw/master/releases/download/latest/SpriteGame.zip) (version 1.0.3).
2. Unzip it, and copy the `SpriteGame` folder into your Processing libraries directory:
   - **Windows:** `Documents\Processing\libraries\`
   - **macOS:** `~/Documents/Processing/libraries/`
   - **Linux:** `~/sketchbook/libraries/`
3. Restart Processing, if you have it running.
4. Verify the install: **Sketch → Import Library → SpriteGame** should appear in the menu.

---

## Quick Start

Add the import at the top of your sketch, create some sprites, and call `move()` and `drawSprite()` inside `draw()`:

```java
import coxprogramming.processing.sprites.*;

ArrayList<Blob> blobs;

void setup() {
  fullScreen();
  blobs = new ArrayList<Blob>();

  for (int i = 0; i < 10; i++) {
    blobs.add(new Blob(this,
      random(width), random(height),  // position
      random(10, 30),                 // radius
      random(-5, 5), random(-5, 5),  // velocity
      color(random(255), random(255), random(255))
    ));
  }
}

void draw() {
  background(255);
  for (Blob blob : blobs) {
    blob.move();
    blob.drawSprite();
  }
}
```

Every sprite automatically wraps around the screen edges when `move()` is called — no boundary-checking code required.  To make sprites bounce or stop at the edges instead, see [`ScreenBehavior`](#screenbehavior).

---

## Class Reference

### Class Hierarchy

```
Sprite  (abstract)
├── Blob
│   └── Block
├── ImageSprite
└── CompoundSprite
    └── AnimatedSprite

Vector2D        — 2D vector math
ScreenBehavior  — what sprites do at the screen edges
Event           — event / listener system
```

The full Javadoc is in [reference/](reference/), and it's included in the download.  After installing, open `reference/index.html` inside the `SpriteGame` library folder.

---

### `Sprite` *(abstract)*

The base class for everything in the library.  A `Sprite` knows its position (`pos`) and velocity (`vel`) as [`Vector2D`](#vector2d) objects, knows how to move itself, and declares `drawSprite()` as abstract — meaning every concrete subclass **must** decide how it looks.

**Key methods**

| Method | Description |
|---|---|
| `move()` | Advances position by velocity, then applies the current [`ScreenBehavior`](#screenbehavior) (wrapping by default) |
| `moveTo(x, y)` | Teleports to a new position |
| `setVelocity(dx, dy)` | Sets the velocity |
| `getPosition()` | Returns current position as `Vector2D` |
| `getVelocity()` | Returns current velocity as `Vector2D` |
| `followMouse()` | Moves toward the mouse at the current speed |
| `follow(Sprite)` | Points the velocity at another sprite, keeping the current speed; call before `move()` |
| `keyboardControl()` | Maps arrow keys to velocity; call from `keyPressed()` |
| `distanceTo(Sprite)` | Returns pixel distance to another sprite |
| `drawSprite()` | **Abstract** — subclasses must implement this |

Every constructor requires `this` as the first argument so the sprite can access the sketch's drawing functions and screen dimensions:

```java
Blob b = new Blob(this, 200, 300, 25, color(255, 0, 0));
```

---

### `Blob`

A circular sprite with a radius and a fill color.  The most common building block for quick prototypes.

```java
// Stationary blob
Blob dot = new Blob(this, 100, 200, 30, color(0, 120, 255));

// Moving blob
Blob ball = new Blob(this, 100, 200, 30, 3, -2, color(255, 80, 0));

// Collision detection
if (ball.collidesWith(dot)) {
  // circles are touching
}
```

---

### `Block`

A rectangular sprite.  Extends `Blob` so it has the same movement methods, but `drawSprite()` draws a rectangle instead of a circle.  The position marks the **top-left corner** of the rectangle.

`collidesWith()` uses the rectangle as the hitbox.  Two Blocks collide when their rectangles overlap, and a Block and a Blob collide when the circle touches the rectangle.  It works in either direction:  `wall.collidesWith(ball)` and `ball.collidesWith(wall)` give the same answer.

```java
Block wall = new Block(this, 0, 300, width, 20, color(80));

if (ball.collidesWith(wall)) {
  // the circle is touching the rectangle
}
```

---

### `ImageSprite`

A sprite that displays a picture file instead of a drawn shape.  Place the image in your sketch's `data/` folder.  By default, the image is drawn 100 × 100 pixels and centered on the sprite's position.  You can also set a custom display size and rotate the image in radians.

```java
ImageSprite hero = new ImageSprite(this, 200, 300, "hero.png");
ImageSprite boss = new ImageSprite(this, 400, 300, "boss.png", 180, 120);

boss.setRotation(PI / 4); // turn to 45 degrees
boss.rotate(0.03);        // add a little more rotation each frame
```

---

### `CompoundSprite`

A container that groups multiple sprites so they move together as one unit.  Children can still have their own independent velocity on top of the group velocity — useful for animated characters made of several parts.

```java
Blob body = new Blob(this, 200, 300, 40, color(30, 100, 200));
Blob head = new Blob(this, 200, 250, 20, color(255, 220, 180));

CompoundSprite player = new CompoundSprite(this, 200, 300)
    .addSprite(body)
    .addSprite(head);

// The whole character walks right
player.setVelocity(3, 0);

// In draw():
player.move();
player.drawSprite();
```

`addSprite()` and `removeSprite()` return `this` for builder-style chaining.

---

### `AnimatedSprite`

A `CompoundSprite` that uses its child sprites as animation frames and draws
one frame at a time.  `frameRate` means game frames per animation frame: a
value of `8` holds each animation frame for 8 calls to `drawSprite()`.

```java
AnimatedSprite cloud = AnimatedSprite.FromSprite(frame0)
    .AddFrameSprite(frame1)
    .AddFrameSprite(frame2)
    .setFrameRate(8);

cloud.setVelocity(1, 0);

// In draw():
cloud.move();
cloud.drawSprite();
```

Use `getFrameNumber()`, `setFrameNumber(n)`, `getFrameRate()`, and
`setFrameRate(n)` to inspect or control the animation.

---

### `Vector2D`

A 2D vector class used internally by `Sprite` for position and velocity.  Also available directly for students who want to do their own vector math.

```java
Vector2D a = new Vector2D(3, 4);
Vector2D b = Vector2D.FromPolar(5, PI / 4); // from magnitude + angle

float speed   = a.mag();           // length of the vector
Vector2D dir  = a.unitVector();    // same direction, length = 1
Vector2D sum  = a.add(b);
Vector2D diff = a.subtract(b);
Vector2D rot  = a.rotate(PI / 6); // rotate 30 degrees
```

**Static factory methods**

| Method | Description |
|---|---|
| `Vector2D.FromXY(x, y)` | Creates a vector from rectangular coordinates |
| `Vector2D.FromPolar(r, theta)` | Creates a vector from magnitude and angle (radians) |

---

### `ScreenBehavior`

Controls what every sprite does when it reaches the edge of the screen.  Set it once in `setup()`, and every sprite obeys it when `move()` is called.

```java
void setup() {
  fullScreen();
  Sprite.screenBehavior = ScreenBehavior.BouncyWalls;
}
```

| Value | What sprites do at an edge |
|---|---|
| `Wrapping` | Leave one edge and come back on the opposite side (the default) |
| `HardWalls` | Stop, with velocity zeroed on that axis |
| `BouncyWalls` | Bounce, by reversing velocity on that axis |
| `NoWalls` | Keep going off-screen |

---

### `Event`

A reflection-based event and listener system for connecting game events to response functions without tight coupling.  Useful once students are comfortable with OOP and want to explore the Observer pattern.

```java
// Declare an event that passes no arguments
Event onCoinCollected = new Event();

// Attach a listener (the method must exist on the object)
onCoinCollected.bind(scoreBoard, "incrementScore");

// Fire the event when something happens
onCoinCollected.trigger();

// Detach when no longer needed
onCoinCollected.unbind(scoreBoard, "incrementScore");
```

---

## Writing Your Own Sprite

The most important feature of SpriteGame is that it is designed to be **extended**.  Students create their own sprite types by writing a class that `extends Sprite` directly in a `.pde` file alongside their sketch.

The only requirement is implementing `drawSprite()`.  Everything else — position, velocity, `move()`, `followMouse()`, `keyboardControl()` — is inherited automatically.

```java
// In MySketch/Asteroid.pde
class Asteroid extends Sprite {

  float radius;
  float rotationAngle;
  float rotationSpeed;

  Asteroid(PApplet p, float x, float y, float r) {
    super(p, x, y, random(-3, 3), random(-3, 3));
    radius        = r;
    rotationAngle = 0;
    rotationSpeed = random(-0.05, 0.05);
  }

  void drawSprite() {
    rotationAngle += rotationSpeed;

    parent.pushMatrix();
    parent.translate(pos.x, pos.y);
    parent.rotate(rotationAngle);
    parent.fill(160, 140, 120);
    parent.stroke(100);
    parent.beginShape();
    for (int i = 0; i < 8; i++) {
      float angle = parent.TWO_PI / 8 * i;
      float r     = radius * parent.random(0.8, 1.2);
      parent.vertex(parent.cos(angle) * r, parent.sin(angle) * r);
    }
    parent.endShape(CLOSE);
    parent.popMatrix();
  }
}
```

A few things to note when writing sprite subclasses in `.pde` files:

- Pass `this` as the first constructor argument so the sprite can reach the sketch's drawing functions through the `parent` field.
- Call all Processing drawing functions as `parent.fill(...)`, `parent.ellipse(...)`, etc., because inside a class that extends `Sprite` (not `PApplet`) they need the explicit reference.
- Processing constants like `CLOSE`, `TWO_PI`, and `CENTER` are available directly in `.pde` inner classes, or as `PApplet.TWO_PI` etc. if needed.

---

## Included Examples

Open any example via **File → Examples → Contributed Libraries → SpriteGame**.

### BasicDemo

Ten randomly colored `Blob` objects bounce around a full-screen window and wrap at the edges.  The simplest possible introduction to the library.

**Concepts:** `Blob`, `ArrayList`, `move()`, `drawSprite()`

---

### SceneExample

A sky-and-ground scene with a drifting sun, animated clouds, and placeholder trees.  `Cloud` and `Sun` are complete working sprites; `Tree` is a commented shell for students to fill in.

**Concepts:** Extending `Sprite`, `drawSprite()` implementation, draw-order layering, the `size` scaling pattern

The `Tree` class is intentionally left incomplete — drawing the tree is the student's assignment.

---

### AnimatedSceneExample

A variation on `SceneExample` that uses `AnimatedSprite` for drifting clouds
and a shimmering sun.  Each cloud animation is built from several `CloudFrame`
sprites with slightly different shapes and grey values; the sun animation uses
several `SunFrame` sprites with changing ray lengths.

**Concepts:** `AnimatedSprite`, sprite frames, frame rate, builder-style
animation setup, grouped movement

---

### AsteroidsGame

A playable Asteroids-style arcade game with a rotating ship, thrust, bullets,
splitting asteroids, scoring, lives, waves, invincibility after respawn, and
restart after game over.

**Concepts:** Custom `Sprite` subclasses, `Vector2D` velocity math, sprite
lists, collision checks, game state, and screen wrapping

---

### CalculatorExample

A fully functional four-function calculator where each key is a `Button` sprite wired to a lambda via `onClicked()`.

**Concepts:** Strategy pattern, lambda expressions, `Action` functional interface, builder-style chaining, the Observer pattern

```java
// Each button is told what to do via a lambda.
// The button itself never knows what digitPressed() or opPressed() do.
new Button(this, x, y, 75, 75, "7", grey, white)
    .onClicked(() -> digitPressed("7"));

new Button(this, x, y, 75, 75, "+", orange, white)
    .onClicked(() -> opPressed("+"));
```

---

### FireworksScene

A night city skyline with twinkling stars and fireworks.  Stars are `Blob`s, and buildings are `Block`s with lit windows.  Rockets rise until gravity stops them, then burst into a ring of sparks that fall and fade.

**Concepts:** Extending `Blob` and `Block`, `ScreenBehavior.NoWalls`, gravity, adding to and removing from an `ArrayList` while the sketch runs

---

### FractalExample

A self-similar orbital fractal built from nested `CompoundSprite`s, with `Blob`s at the leaf tips.  Each level spins the opposite way from the one above it, and a fading overlay leaves motion trails.  Press **+** or **-** to change the depth.

**Concepts:** Recursion, extending `CompoundSprite`, composition, nested motion

---

### Lessons

The starter sketches for the [textbook](#the-textbook-and-course-materials), one per lesson (`Lesson01_HelloBlob` through `Lesson07_BuildYourGame`) and one per bonus chapter (`BonusA_Images` through `BonusD_Lists`).  Each one is the starting point for that chapter's work.

---

### SketchZipper

A utility for turning in work.  It lists the sketches in the student's
Processing sketchbook; the student picks one and clicks **Save to Zip**, and a
`.zip` of the whole sketch folder is saved to the Desktop, ready to upload to
Canvas.  It doesn't use the SpriteGame library.

**Concepts:** `java.io.File`, `java.util.zip`, recursion over folders,
`thread()` for background work, a hand-drawn list and button

---

## Building from Source

The build script looks for Processing's bundled Java compiler and `core.jar`
automatically on macOS, Linux, and Windows Bash environments such as Git Bash,
MSYS2, Cygwin, or WSL.

```bash
# From the repository root
bash build.sh
```

Output: `library/SpriteGame.jar`

If Processing is installed in an unusual location, pass explicit paths:

```bash
PROCESSING_HOME="/path/to/Processing" bash build.sh
CORE_JAR="/path/to/core.jar" JAVAC="/path/to/javac" bash build.sh
```

The script compiles all sources in `src/coxprogramming/processing/sprites/`
against Processing's `core.jar` and packages the result. Native Windows
PowerShell cannot run `.sh` files directly; use Git Bash or WSL.

### Deploying to your sketchbook

After building, `deploy.sh` installs the library directly into your local
Processing sketchbook so Processing can load it immediately — no manual copying
required.  `build.sh` calls `deploy.sh` automatically, so a single
`bash build.sh` both compiles and deploys.

You can also run it on its own after a successful build:

```bash
bash deploy.sh
```

The script resolves the sketchbook location by platform:

| Platform | Default sketchbook path |
|---|---|
| macOS | `~/Documents/Processing` |
| Linux | `~/sketchbook` (falls back to `~/Documents/Processing`) |
| Windows (Git Bash / MSYS2 / Cygwin) | `%USERPROFILE%\Documents\Processing` |

If your sketchbook is in a non-standard location, override it:

```bash
PROCESSING_SKETCHBOOK="/path/to/sketchbook" bash deploy.sh
```

**Note:** if Processing has the library open when you deploy, the copy may
fail.  Close Processing first, then re-run `bash deploy.sh`.  The compiled JAR
is always available at `library/SpriteGame.jar` regardless.

### Packaging a release

Three steps turn a build into the download:

```bash
bash build.sh      # compiles library/SpriteGame.jar
bash javadoc.sh    # generates the Javadoc in reference/
bash package.sh    # writes the release files
```

On Windows, `package.ps1` does the same job as `package.sh`:

```powershell
powershell -ExecutionPolicy Bypass -File package.ps1
```

The release files go to `releases/download/latest/`:  `SpriteGame.zip`, `SpriteGame.pdex` (the same archive, for installing from the Processing IDE), and `SpriteGame.txt` (a copy of `library.properties`).  Commit and push `releases/` to publish the update.

---

## Credits

- Library design and implementation — **Jason Cox**, Winsor School
- `Event` class — originally by **Stephcraft**, adapted for this library
- Built for [Processing 4](https://processing.org)

---

## License

SpriteGame, the textbook, and the course materials are licensed under [CC BY-NC-SA 4.0](LICENSE) (Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International).  You may share and adapt them for non-commercial use, with credit, as long as what you make carries the same license.

*If you use SpriteGame in your classroom, the author would love to hear about it.*
