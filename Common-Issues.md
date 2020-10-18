### Autoscend is broken and I run it for the same account on two computers
Mafia tracks a lot of stuff for us (quest completion, which IOTMs are available, how many times you’ve used limited-use items today, and so much more). So you should only use it on one computer, if you want to use it on multiple computers you should shut down mafia on computer A, then copy the entire mafia directory to computer B, then run it on computer B. reverse the procedure to return to computer A. You need to do this every time you move from one computer to another.

### I’m in Dark Gyffte and it keeps removing all my skills! What the heck?
Mafia uses an internal property to store how many permanent DG "skill points" you’ve obtained (20 permanent bonus HP per skill point).

Skill points = (# of softcore DG runs) + 2*(# of hardcore DG runs) + pay to win points if you got any. Note that it caps at 23 and cannot go above it

Your recorded skill point value might be wrong. use gCLI command `get darkGyfftePoints` and compare it to how many Dark Gyffte runs you’ve completed. If it’s way lower, fix it with the gCLI command `set darkGyfftePoints=11`. replace 11 with the number of skillpoints you should have.

### The program aborts when I try to run it. Invalid syntax or something
You might be running the wrong script. There are a bunch of files in `/autoascend/` folder that are path-specific and not real scripts. Those files contain functions that get imported into the real autoscend script, and as such are not designed to actually be ran directly.
Files such as `auto_batpath.ash` and auto_sneakypete.ash`. You do not want to run these! You want to run autoscend.ash , no matter what challenge path you’re in. I promise. It’ll be fine.

### It’s getting stuck in an infinite loop
You need to disable the kingdom of loathing (not mafia. Kingdom of loathing itself) setting for zone level warnings: In “options” check Disable "This area might be too tough for you" warnings

If this still happens after doing the above, report it as a bug