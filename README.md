# Wenqi Zhao

I study Financial Technology at the University of Hong Kong. I build backend services and tools for studying. A question I keep coming back to is what happens when two requests arrive at once or a job runs twice.

## Backend and systems

**[CampusNote](https://github.com/Michael-wzl/CampusNote) · Node.js, Express, MySQL**  
I built publishing and commenting features for a campus forum. Each commenter gets a stable alias within a post. I wrote tests for [20 simultaneous first comments](https://github.com/Michael-wzl/CampusNote/blob/e30f213975f45c9a044cba9dcb6c4c3ff2be01b6/modules/content/tests/writes.test.js#L494-L511) and [what happens when a comment fails after an alias has been assigned](https://github.com/Michael-wzl/CampusNote/blob/e30f213975f45c9a044cba9dcb6c4c3ff2be01b6/modules/content/tests/boundaries.test.js#L94-L112).

**[Generals.ai](https://github.com/Michael-wzl/Generals.ai) · C++**  
On a four-person team, I worked on the [admin thread](https://github.com/Michael-wzl/Generals.ai/tree/main/src/admin). It reads player and AI actions from separate queues, updates the shared game state and schedules work for the renderer.

## AI tools for studying

I use AI agents to interpret course material and Python to check things I can measure, from file conflicts to page layout. Both tools below include examples or tests you can run locally.

**[HKU course archive](https://github.com/Catherine135/hku-course-archive-todo-skill) · Python**  
I built a workflow for tracking new course files and deadlines across Moodle and email. A local lock coordinates overlapping archive runs. The [offline tests](https://github.com/Catherine135/hku-course-archive-todo-skill/blob/main/tests/test_archive_lock.py) cover competing writers and stale lock holders.

**[Cheat Sheet Maker](https://github.com/Catherine135/cheatsheet-maker-skill) · Python, WordprocessingML**  
I built a Codex skill that turns structured notes into editable Word reference sheets and checks the layout. The [one-page example](https://github.com/Catherine135/cheatsheet-maker-skill/blob/main/examples/style-demo.pdf) includes 17 editable symbols in the [Word version](https://github.com/Catherine135/cheatsheet-maker-skill/blob/main/examples/style-demo.docx).
