# Tetris Project Log

## Project reflection

**What Codex built?** — Codex built a website that has a simple Tetris like block falling game.

**Two things you learned** — I learned how to properly write prompts for AI in programming, and I learned the importance of writing a good roadmap/plan to properly direct the AI.

**What did you change?** — I changed the color of one of the blocks from blue to white.

## Chat transcript

**User:** hello codex. I want to create a simple web app that is a game like tetris. Don't code anything yet, and give me an interview on features for this app

**Assistant:** Asked feature discovery questions about game style, controls, and scope.

**User:** classic tetris with keyboard only and one-player arcade mode

**Assistant:** Confirmed classic Tetris, keyboard-only controls, and single-player arcade mode; asked about presentation, game options, scoring, and audio.

**User:** retro, yes pause,restart and next piece. Current runs score and fun sound effects

**Assistant:** Summarized the agreed features and asked which keys should control movement, rotation, dropping, and pause.

**User:** arrow keys, space to drop and p sound great

**Assistant:** Recorded ← / → movement, ↑ rotation, ↓ faster movement, Space drop, and P pause. Confirmed no code had been written.

**User:** write a plan.md file describing all of the plan we jsut made

**Assistant:** Created `plan.md` with the game goal, style, features, controls, and scope.

**User:** now create a roadmap.md file with a roadmap for the program, with 3-4 milestones at which you will stop and have something i can test in a web browser

**Assistant:** Began responding to the request.

**User:** Actually first give me an idea for 3-4 roadmap stopping points in the program where i could test the product in a web browser

**Assistant:** Proposed four browser-testable milestones: playable board; complete core game; pause and restart; polished arcade version.

**User:** Now create a roadmap.md file outlining these 4 stops

**Assistant:** Created `roadmap.md` with the four milestones and browser checks.

**User:** Build milestone 1 from ROADMAP.md. Build only that milestone. When you are done, check it off in ROADMAP.md, tell me how to test it, and stop

**Assistant:** Started checking the project files and roadmap.

**User:** give me a list of things you need to create to finish milestone 1 from roadmap.md

**Assistant:** Listed `index.html`, `style.css`, and `game.js`, plus a roadmap update.

**User:** write the index.html

**Assistant:** The turn was interrupted before the file was created.

**User:** write the index.html file

**Assistant:** The turn was interrupted before the file was created.

**User:** how long would creating the index.html file take?

**Assistant:** Estimated a few minutes.

**User:** Do it now and give me updates periodically, about every minute

**Assistant:** Checked the files and started preparing to create a self-contained page; that turn was interrupted before completion.

**User:** what happened to giving me updates, and why did that take 8 minutes

**Assistant:** Apologized for narrating without completing the work and said it did not know the reason for the delay.

**User:** can you create it then?

**Assistant:** The turn was interrupted before the file was created.

**User:** can you create it then?

**Assistant:** The turn was interrupted before the file was created.

**User:** why aren't you doing anything?

**Assistant:** Explained that the interrupted turns prevented completion, and acknowledged it had not created the file.

**User:** you were taking way too long for a simple html file

**Assistant:** Acknowledged it should have made the file immediately.

**User:** make it immediately wiithout doing anything else

**Assistant:** Announced creation and the turn was interrupted.

**User:** you aren't making it againa

**Assistant:** Created a minimal `index.html` page.

**User:** work until roadmap 1

**Assistant:** Expanded `index.html` into a playable retro board with falling pieces and keyboard controls; checked off Milestone 1 and explained how to test.

**User:** the blocks don't fall to the bottom when space is pressed, instead disappearing and the blocks don't register when they touch the ground

**Assistant:** Fixed hard drop and piece locking so landed pieces stay on the board.

**User:** you can get the piece stuck at the top. fix that

**Assistant:** Changed spawning and top-out behavior so the game displays Game Over when a new piece cannot fit.

**User:** looks good. Add milestone 2

**Assistant:** Added piece locking, row clearing, current-run scoring, next-piece preview, and game-over behavior; checked off Milestone 2.

**User:** change the movement so holding down the arrow buttons will move the piece multiple spots, as well as with holding down. Actually change the rotate button to a and f, rotating both ways. Also make sure the points are different based upon how many lines you clear

**Assistant:** Enabled held-key movement, mapped A/F to opposite rotations, and showed distinct score values for clearing one through four rows.

**User:** make it so moving it to the side accelerates faster, as well as moving it down. also change f to s instead.

**Assistant:** Added progressively faster held movement and changed rotation controls to A/S.

**User:** slow the acceleration down a bit. Make it more of a curve, where it starts slower and speeds up to the current speed

**Assistant:** Changed held movement to begin more slowly and ramp up gradually to the previous maximum speed.

**User:** move up to the next part in my roadmap

**Assistant:** Added P pause/resume and a Restart button; checked off Milestone 3.

**User:** how do you start the game?

**Assistant:** Explained that it starts automatically when `index.html` is opened or refreshed.

**User:** it's not starting

**Assistant:** Inspected the startup code and fixed a JavaScript syntax error that prevented the game from starting.

**User:** move on to the next roadmap stop

**Assistant:** Added synthesized sound effects and a sound toggle; checked off Milestone 4.

**User:** add an animation for line clearq

**Assistant:** Added a flashing sweep animation before completed rows disappear.

**User:** Generate a document for my project log with these three lines included: What Codex built? - Codex built a website that has a simple Tetris like block falling game. Two things you learned - I learned how to properly write prompts for AI in programming, and I learned the importance of writing a good roadmap/plan to properly direct the AI. What did you change? - I changed the color of one of the blocks from blue to white. After the log append the chat and a summary of how you responded to my requests.

## Summary of responses

I interviewed you about the game before coding, captured the agreed features in a plan and four browser-testable roadmap milestones, then built the game incrementally. The implementation added keyboard play, piece locking and row clearing, scoring and next-piece preview, pause and restart, sound effects, and a line-clear animation. I also made corrections after you reported gameplay issues and updated the roadmap as milestones were completed. Some requested iterations took longer than they should have, and I acknowledged that when you called it out.
