# Appendix 1 - Saving and Handing In

*Where your sketch lives, how to zip it, and how it gets to Canvas.*

---

This part of the book is for you to come back to.  Every lesson ends with the
same job:  zip your sketch folder and upload it to Canvas.  A sketch called
**SketchZipper** does the zipping for you.  It came with SpriteGame, so it's
already on your Mac.  You pick your sketch from its list, click one button, and
the zip lands on your Desktop.  This appendix walks through it one click at a
time.  Part One also shows how to open a lesson's example, which every chapter
from Chapter 2 on asks you to do.

If you only need a reminder, the short version is first.

| Part | What it covers |
|---|---|
| One | **Saving, and opening.**  What a sketch is on the Mac, where Processing keeps it, how to save it so you can find it again, and how to open a lesson's example. |
| Two | **Zipping and handing in.**  Making a zip with SketchZipper, and uploading it to the Assignment. |
| Three | **When something looks wrong.**  The strange things SketchZipper and Processing do, and the fix for each. |
| Four | **The Finder way.**  Zipping your sketch by hand, for a day SketchZipper is missing or stuck, with fixes for when Finder looks wrong. |

## The short version

To hand in a sketch called `HelloBlob`:

1. In Processing, save:  **File → Save**.
2. Open SketchZipper:  **File → Examples**, then **Contributed Libraries →
   SpriteGame**, and double-click **SketchZipper**.
3. Click **▶ Run**.  A window called **Sketch Zipper** opens, with a list of
   your sketches.
4. Click `HelloBlob` in the list, and then click **Save to Zip**.
5. The window says **Saved HelloBlob.zip to your Desktop.**  That zip is the
   one you hand in.
6. On Canvas, open the Assignment, click **Start Assignment**, upload
   `HelloBlob.zip` from your **Desktop**, and click **Submit Assignment**.

---

# Part One - Saving

## A1.1  A sketch is a folder

When you save a sketch called `HelloBlob`, Processing makes a **folder** called
`HelloBlob`, and puts a file called `HelloBlob.pde` inside it.  The `.pde` file
is your code.

From Chapter 2 on, your sketch has more than one tab.  Each tab is its own
`.pde` file, in the same folder:  `HelloBlob.pde` and `MyCharacter.pde` side by
side.  In Bonus A and Bonus B, your pictures and sounds go in a folder called
`data` inside the sketch's folder.

So the folder is the whole sketch.  When you hand it in, you hand in the
folder, and everything in it comes along.

> **Screenshot:**  A sketch folder open in Finder.  `HelloBlob` holds
> `HelloBlob.pde` and `MyCharacter.pde`.
>
> ![](screenshots/a1_SketchFolder.png)

## A1.2  Where it lives:  Documents, then Processing

Processing keeps your sketches together in one folder, called your
**sketchbook**.  On the school's Macs, the sketchbook is the `Processing` folder
inside your `Documents` folder.

So `HelloBlob` lives here:

```
Documents
  Processing
    HelloBlob
      HelloBlob.pde
      MyCharacter.pde
    libraries
```

The `libraries` folder is where SpriteGame is installed.  Leave it alone.
Everything in this book needs it.

## A1.3  Saving the first time:  File → Save As

A brand-new sketch has a made-up name, like `sketch_261101a`, and Processing
keeps it in a temporary place you'd have a hard time finding.  Saving it gives
it a real name and puts it in your sketchbook.  Do it before you type anything.

1. Click **File → Save As**.  A Save box opens.
2. Next to **Save As**, type the sketch's name, like `HelloBlob`.  Use letters
   and numbers, start with a letter, and leave out spaces.
3. Look at **Where**.  It should say `Processing`.
4. Click **Save**.

If **Where** says something else, click it.  A short list of folders opens.
Choose `Processing` if it's there.  If it isn't, the box has a small arrow
button next to the name.  Click the arrow, and the box grows into a full
window, with a sidebar on the left.  Click **Documents** in the sidebar,
double-click `Processing`, and then click **Save**.

> **Screenshot:**  The Save box.  The name is `HelloBlob`, and **Where** says
> `Processing`.
>
> ![](screenshots/a1_SaveBox.png)

## A1.4  Saving as you go:  File → Save

After the first time, **File → Save** saves your sketch where it already is.
The keyboard shortcut is **Command-S**:  hold the **Command** key (it has a ⌘
on it), and press **S**.

Save every time something works.  It takes half a second, and then a crash, a
closed laptop, or a dead battery costs you nothing.

**Before a big change, save a copy.**  Use **File → Save As**, and add a number
to the name:  `MyGame2`.  Processing makes a new folder for the copy, and you
keep working in the copy.  The old version is still there, exactly as you left
it.

**To rename a sketch, use Save As.**  Processing needs the folder and the main
`.pde` file inside it to have the same name.  Renaming either one in Finder
breaks that match.  Save As gives both the new name at once.

## A1.5  Opening it again

Three ways, from Processing's menus:

- **File → Open Recent** lists the sketches you opened last.
- **File → Sketchbook** opens a window with every sketch in your sketchbook.
  Double-click one to open it.
- **File → Open** opens a box like Finder.  Click **Documents**, double-click
  `Processing`, double-click your sketch's folder, then double-click the `.pde`
  file with the same name as the folder.

Double-clicking a `.pde` file in Finder opens it in Processing too.

## A1.6  A lesson's example:  File → Examples

Every lesson has an **example**:  its finished code, installed on your Mac along
with SpriteGame.  From Chapter 2 on, each chapter starts by asking you to open
it.  Run it to see where the chapter is headed.  Keep it open while you work,
and when your sketch does something strange, compare the two.

1. In Processing, click **File → Examples**.  A window opens with a list of
   folders.
2. Find **Contributed Libraries** in the list, and click the small arrow next
   to it.  The folder opens, and shows the libraries on your Mac.
3. Open **SpriteGame** the same way, and then **Lessons**.
4. Double-click the lesson you want, like `Lesson03_BringItToLife`.  It opens in
   a new Processing window.
5. Click **▶ Run**.

> **Screenshot:**  The Examples window, open to **Contributed Libraries →
> SpriteGame → Lessons**, with `Lesson03_BringItToLife` highlighted.
>
> ![](screenshots/a1_Examples.png){width=1.9in}

Here is each chapter's example.

| Chapter | Example |
|---|---|
| 1 | `Lesson01_HelloBlob` |
| 2 | `Lesson02_DrawYourCharacter` |
| 3 | `Lesson03_BringItToLife` |
| 4 | `Lesson04_YoureInControl_Mouse` for Option A, and `Lesson04_YoureInControl_Keys` for Option B |
| 5 | `Lesson05_BuildYourWorld` |
| 6 | `Lesson06_Collisions_Day1` for the first meeting, and `Lesson06_Collisions_Day2` for the second |
| 7 | `Lesson07_BuildYourGame` |
| Bonus A | `BonusA_Images`, for reading.  It needs pictures in its `data` folder before it runs. |
| Bonus B | `BonusB_Sounds`, for reading.  It needs the Sound library, and sounds in its `data` folder, before it runs. |
| Bonus C | `BonusC_Animation` |
| Bonus D | `BonusD_Lists` |

**Your work goes in your own sketch.**  The example is for running, reading,
and comparing.  Its character is a plain stand-in, and the sketch you hand in
is the one with your character in it.  So before you type, look at the name on
the window's first tab.  `Lesson03_BringItToLife` is the example.  Your sketch
has the name you gave it.

**To compare,** put the two windows side by side.  Click the same tab in both,
and read the same function, line by line.  The example has more comments than
the chapter does, so look past them to the code.

**To copy a line from the example,** drag across it in the example's window to
highlight it, and click **Edit → Copy**.  Then click in your own sketch where it
goes, and click **Edit → Paste**.  The shortcuts are **Command-C** and
**Command-V**.

**If you type in the example by accident,** close its window.  Processing asks
whether to save the changes.  Click **Don't Save**, and the example goes back to
the way it was.

---

# Part Two - Zipping and handing in

## A1.7  What a zip is

A **zip** is one file that holds a whole folder inside it.  Canvas takes one
file per upload, so your sketch folder goes in a zip, and everything in the
folder comes along:  every tab, and the `data` folder from Bonus A and B.

**SketchZipper** makes the zip for you.  It's a Processing sketch, like yours,
and it came with SpriteGame.  It lists the sketches in your sketchbook, and it
puts a zip of the one you pick on your Desktop.

## A1.8  Opening SketchZipper

First, save your own sketch:  **File → Save**.  SketchZipper zips your sketch
as it was when you last saved it.

SketchZipper sits with the examples, so you open it the way you open a lesson's
example in A1.6.

1. In Processing, click **File → Examples**.  A window opens with a list of
   folders.
2. Find **Contributed Libraries** in the list, and click the small arrow next
   to it.  Then open **SpriteGame** the same way.
3. Double-click **SketchZipper**.  It's in the SpriteGame folder itself, near
   the bottom, below the **Lessons** folder.  It opens in a new Processing
   window.
4. Click **▶ Run**.

> **Screenshot:**  Processing's **File** menu, with **Examples...**
> highlighted.
>
> ![](screenshots/a1_ZipperFileExamples.png){width=3.5in}

> **Screenshot:**  The Examples window, open to **Contributed Libraries →
> SpriteGame**, with **SketchZipper** highlighted.
>
> ![](screenshots/a1_ZipperExamples.png){width=1.9in}

> **Screenshot:**  SketchZipper open in Processing, with the pointer on **▶
> Run**.
>
> ![](screenshots/a1_ZipperRun.png){width=3.5in}

> **Check.**  A window called **Sketch Zipper** opens.  It says **Pick a sketch
> to zip**, and lists every sketch in your sketchbook in ABC order.

## A1.9  Saving the zip

1. In the **Sketch Zipper** window, find your sketch in the list.  A long list
   scrolls:  slide two fingers up or down on the trackpad.
2. Click your sketch once.  Its row turns blue, and **Save to Zip** turns
   green.
3. Click **Save to Zip**.

> **Screenshot:**  The Sketch Zipper window, with `HelloBlob` picked and **Save
> to Zip** ready to click.
>
> ![](screenshots/a1_ZipperPick.png){width=3in}

The line along the bottom of the window changes to **Saved HelloBlob.zip to
your Desktop.**  The zip is made, and you can close the Sketch Zipper window.

> **Screenshot:**  The same window after the click.  The bottom line says
> **Saved HelloBlob.zip to your Desktop.**
>
> ![](screenshots/a1_ZipperSaved.png){width=3in}

Your **Desktop** is the picture behind all your windows.  A new file usually
shows up along its right side, starting at the top.

> **Screenshot:**  `HelloBlob.zip` on the Desktop, near the top right corner of
> the screen.
>
> ![](screenshots/a1_ZipperDesktop.png){width=3in}

> **Check.**  The zip's name is your sketch's name, then `.zip`.  A name like
> `HelloBlob (2).zip` means an older zip was already there.  Part Three says
> what to do.

> **Watch out.**  Leave the zip alone once it's made.  Double-clicking a zip
> opens it, and Finder unpacks a copy of your sketch folder onto the Desktop.
> If a `HelloBlob` folder shows up there beside the zip, drag that folder to
> the Trash.  Your real sketch is the one in SketchZipper's list.

## A1.10  A screenshot of your sketch

Some Assignments ask for a picture of your sketch running, too.

1. Run your sketch, so its window is open.
2. Press **Shift-Command-4**.  The pointer turns into a small cross.
3. Drag a box around the sketch window, and let go.

The picture is saved on your Desktop, named `Screenshot` with today's date and
time.  To get the whole window in one click, press **Shift-Command-4**, then the
**Space** bar, and click the window.

## A1.11  Upload it to Canvas

1. On Canvas, open the lesson's **Assignment**.
2. Click **Start Assignment**.
3. Click **Choose File**.  Some Canvas pages call it **Upload File**, or let you
   drag the zip straight onto the page.
4. A window opens that works like Finder.  Click **Desktop** in its sidebar,
   click `HelloBlob.zip`, and click **Open**.
5. If the Assignment asks for a screenshot too, click **Add Another File**, then
   **Choose File**.  Your screenshot is on the Desktop too, so pick it the same
   way.
6. Click **Submit Assignment**.

> **Check.**  Canvas says your work is submitted, and shows the zip's name.

## A1.12  Handing it in again

Every Assignment in this course can be handed in again, as many times as you
like.  A zip is a snapshot:  it holds the sketch the way it was when you made
the zip.  So after you change your sketch, you need a new zip.

1. Save in Processing.
2. Drag the old `HelloBlob.zip` from your Desktop to the Trash.  The new one
   can take the same name.
3. Run SketchZipper, pick your sketch, and click **Save to Zip** again.
4. On the Assignment, click **New Attempt** (some Canvas pages say **Re-submit
   Assignment**), and upload the new zip.

Your teacher sees the newest one.  If you skip step 2, SketchZipper keeps the
old zip and names the new one `HelloBlob (2).zip`.  Hand in the one with the
biggest number:  it's the newest.

---

# Part Three - When something looks wrong

## A1.13  When SketchZipper looks wrong

| What you see | What happened | What to do |
|---|---|---|
| Your sketch is missing from the list | It got saved somewhere other than `Processing`, or it was never saved. | Open it in Processing, and **File → Save As** into `Processing` (A1.3).  Then close the Sketch Zipper window, and click **▶ Run** again. |
| A sketch you just saved is missing from the list | SketchZipper reads the list once, when it starts. | Close the Sketch Zipper window, and click **▶ Run** again. |
| The list is empty, and the bottom line says **No sketches found** | Your sketchbook has no sketches in it yet. | Save your sketch into `Processing` with **File → Save As** (A1.3), and run SketchZipper again. |
| A name like `sketch_261101a` in the list | That's a sketch saved with its made-up name. | Open it in Processing, and give it a real name with **File → Save As**. |
| **Save to Zip** is gray | The button waits until you pick a sketch. | Click your sketch in the list first. |
| `HelloBlob (2).zip` on the Desktop | An older `HelloBlob.zip` was already there, and SketchZipper keeps old zips. | Hand in the one with the biggest number:  it's the newest. |
| A `HelloBlob` folder on the Desktop, beside the zip | You double-clicked the zip, and Finder unpacked it. | Drag the folder on the Desktop to the Trash.  Your real sketch is the one in SketchZipper's list. |
| Your windows cover the Desktop | The zip is there, behind them. | Go straight to Canvas.  In its upload window, click **Desktop** in the sidebar, and the zip is in the list. |
| The bottom line says **Could not create the zip** | Something on the Mac stopped SketchZipper from writing the file. | Show your teacher.  Until it's fixed, Part Four makes the zip by hand. |
| **SpriteGame** has no **SketchZipper** in it | This Mac has an older copy of SpriteGame. | Show your teacher.  Until it's fixed, Part Four makes the zip by hand. |
| You typed in SketchZipper's code by accident | Its code window was in front when you typed. | Close its window, and click **Don't Save**. |

## A1.14  When Processing can't find it

| What you see | What happened | What to do |
|---|---|---|
| A folder with a name like `sketch_261101a` | That's a sketch saved with its made-up name. | Open it in Processing, and use **File → Save As** to give it one. |
| Processing says the `.pde` file has to be inside a folder with the same name | The folder or the file got renamed in Finder. | Let Processing fix it if it offers, then use **File → Save As** from now on to rename. |
| Two sketches with the same name, and you don't know which one is open | A copy got made somewhere else, maybe on the Desktop or in Downloads. | In Processing, **Sketch → Show Sketch Folder** shows where the open one is.  SketchZipper zips the one in `Processing`.  If the open one is somewhere else, **File → Save As** into `Processing` with a number on the name, like `HelloBlob2`, and zip that one. |
| Your sketch isn't in `Processing` at all | It got saved somewhere else. | Open it with **File → Open Recent**, then **File → Save As** into `Processing`. |
| **File → Examples** has no **SpriteGame** under **Contributed Libraries** | SpriteGame isn't installed for your account on this Mac. | Show your teacher.  Every chapter needs SpriteGame, so it's the first thing to fix. |
| You did today's work in the example's window | The window's first tab has the example's name, like `Lesson03_BringItToLife`. | Keep the window open.  **File → Save As**, with your own name, into `Processing`.  Now it's a sketch of yours. |

If none of these match, there's a Sparky for this:  the **Saving and Handing In
Your Work** page on Canvas has a button for it.  Tell it what your screen
shows, and it walks you through the fix one step at a time.  If it's still
stuck after two tries, show your teacher.

---

# Part Four - The Finder way

Finder is the long way around.  SketchZipper is how you hand in, and this part
is for a day it's missing or stuck.  It makes the same zip by hand, in an app
called **Finder**.  The zip lands somewhere else, too:  next to your sketch
folder, inside `Processing`.  A1.19 says how to find it from Canvas.

## A1.15  Finder

**Finder** is the Mac's app for your files and folders.  Its icon is the blue
and white smiling face at the left end of the Dock, the row of icons along the
bottom of the screen.  Click it, and a Finder window opens.

While Finder is the app you're using, the menu bar across the top of the screen
says **Finder** next to the Apple, and its menus (**File**, **Edit**, **View**,
**Go**) are Finder's.  Every Finder fix in this appendix starts in one of those
menus.

## A1.16  The shortcut from Processing:  Sketch → Show Sketch Folder

The surest way to find your sketch is to ask Processing, because it always
knows where its own sketch is.

With your sketch open in Processing, click **Sketch → Show Sketch Folder**.
The shortcut is **Command-K**.  A Finder window opens inside your sketch's
folder.  You see `HelloBlob.pde`, and your other tabs.

## A1.17  Going up one level

To zip the sketch, you need the folder itself, and right now you're inside it.
So step out:  in Finder, click **Go → Enclosing Folder**.  The shortcut is
**Command-Up Arrow**.

Now the window shows the inside of your `Processing` folder, and `HelloBlob` is
one of the folders in the list.

**Turn on the path bar** while you're here.  Click **View → Show Path Bar**.  A
thin bar appears along the bottom of the window, and it shows where you are.
It starts with **Macintosh HD**, then **Users** and your own name, and ends
with `Documents › Processing › HelloBlob`.  Double-click any folder in that bar
to jump straight to it.  You only turn it on once:  every Finder window after that
has it.

> **Screenshot:**  A Finder window with the path bar along the bottom.  It ends
> with `Documents › Processing`.
>
> ![](screenshots/a1_PathBar.png)

## A1.18  Getting there from Finder alone

When Processing isn't open, start in Finder:

1. Click **Go → Documents**.
2. Double-click `Processing`.
3. Your sketches are the folders in the list.

## A1.19  Compress the folder

On a Mac, making a zip by hand is called **Compress**.  It takes a
right-click.  On a Mac, *right-click* means hold down the **Control** key and
click.  On a trackpad, you can also click with two fingers.

1. In Processing, **File → Save**.  A zip holds the sketch as it was when you
   last saved it.
2. **Sketch → Show Sketch Folder**.
3. In Finder, **Go → Enclosing Folder**.  Find your sketch's folder in the
   list.
4. Click the folder **once**, so it's the only thing highlighted.
5. Right-click the folder:  hold **Control** and click it, or click it with two
   fingers on the trackpad.  A menu opens.
6. Choose **Compress "HelloBlob"**, with your sketch's name in the quotes.
7. A new file called `HelloBlob.zip` appears next to the folder.

> **Check.**  The zip's name is your sketch's name, then `.zip`.  If it's
> called `Archive.zip`, `HelloBlob.pde.zip`, or `HelloBlob 2.zip`, something
> went a little wrong.  A1.21 says what, and how to fix it.

> **Screenshot:**  The right-click menu on the `HelloBlob` folder, with
> **Compress "HelloBlob"** highlighted.
>
> ![](screenshots/a1_Compress.png)

> **Watch out.**  Leave the zip alone once it's made.  Double-clicking a zip
> opens it, and Finder unpacks a second copy of your folder and names it
> `HelloBlob 2`.  If that happens, drag `HelloBlob 2`, the one with the 2, to
> the Trash.  Then you can't end up working in the wrong copy.

**To upload this zip,** follow A1.11, with one change at step 4:  click
**Documents** in the sidebar, double-click `Processing`, and click
`HelloBlob.zip`.  **To hand it in again,** drag the old zip in `Processing` to
the Trash first, and compress the folder again.

## A1.20  When Finder looks wrong

A Finder window remembers how it was last left, and sometimes it was left
strange.  Find what you see in the left column.  Every fix starts in Finder's
menus, so click a Finder window first.

| What you see | What to do |
|---|---|
| No Finder window anywhere | Click the Finder face in the Dock.  If that only brings Finder to the front, click **File → New Finder Window**. |
| The window says **Recents**, and your folder isn't there | **Recents** shows files you used lately, and leaves folders out.  Click **Go → Documents**, then double-click `Processing`. |
| No sidebar down the left side | **View → Show Sidebar**. |
| **Documents** is missing from the sidebar | **Go → Documents** gets you there now.  To put it back in the sidebar, click **Finder → Settings**, then **Sidebar**, and tick **Documents**. |
| **Documents** is in the sidebar under **iCloud** | That's still your Documents folder.  Your Mac keeps a copy in iCloud.  Click it as usual. |
| No buttons or search box across the top of the window | **View → Show Toolbar**. |
| You can't tell which folder you're in | **View → Show Path Bar**, and read the bar along the bottom. |
| Big icons scattered around the window | **View → as List**.  A list puts everything in order, by name. |
| You see `HelloBlob.pde`, and no `HelloBlob` folder | You're inside the folder.  **Go → Enclosing Folder**. |
| The window says **Searching "This Mac"** | A search is running.  Click the small **x** in the search box, or click **Documents** in the sidebar. |
| The window fills the whole screen, and the menu bar is gone | Move the pointer to the very top of the screen, and the menu bar slides down.  Click **View → Exit Full Screen**. |
| The right-click menu has no **Compress** | You clicked the empty space, beside the folder.  Click right on the folder's name or its icon. |

## A1.21  When the zip comes out wrong

| What you got | What happened | What to do |
|---|---|---|
| `Archive.zip` | More than one thing was highlighted when you compressed. | Drag `Archive.zip` to the Trash.  Click just the one folder, and compress again. |
| `HelloBlob.pde.zip` | You compressed the file inside the folder, and left the folder behind. | Drag it to the Trash.  **Go → Enclosing Folder**, and compress the folder. |
| `HelloBlob 2.zip` | An older `HelloBlob.zip` was already there. | Drag both zips to the Trash, and compress again.  Or hand in the one with the 2:  it's the newest. |
| `Processing.zip`, and it's huge | You compressed your whole sketchbook, `libraries` and all. | Drag it to the Trash.  Double-click `Processing`, and compress just your sketch's folder. |
| A new folder, `HelloBlob 2` | You double-clicked the zip, and Finder unpacked it. | Drag `HelloBlob 2` to the Trash.  Your real sketch is the one without the 2. |
