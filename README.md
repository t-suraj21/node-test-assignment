# 🎯 Node Test Assignment

This is a user interface for running a simulated bot. It runs, but it's buggy. Your task is to debug it, and present a solution!

## The File to Edit

assignment.js

## The Task

Five documented bugs sit at the top of the file. Find them. Fix them. Tag each one with a comment:

// FIXED: issue #1

Minimum **2** fixed bugs. But more is better!

## Run It

Clone first: git clone https://github.com/veablicerBiz/node-test-assignment.git
cd into cloned repo

npm run start

**OR**

npm install
node assignment.js

Arrow keys navigate, Enter selects, Q quits.

## What Matters In This Assignment?

- Can you read buggy code and spot the issues?
- Do you understand how Node handles keyboard input?
- Are your fixes minimal and clean?

## Rules

- Touch only assignment.js
- Don't restructure the app
- Fix bugs, don't add features
- Submit the corrected file

## Expected Time

15 to 30 minutes.

**Future candidates on a position will be strictly evaluated on the quality of task done, good luck!**

## Resolved Issues

Here is the list of the five resolved issues and the reasons why the changes were made:

1. Arrow keys skipping and wrap-around issues (Issue #1)
 What changed : Consolidated the up/down arrow key handlers into a single menu handler that checks `MENUS[activeView].length` instead of using hardcoded lengths (5, 4, 10).
 
 Why : Dynamic checks help avoid off-by-one errors and incorrect wrapping when menu arrays are modified. Removing the keypress throttle (Issue #4) also makes sure arrow key inputs are not missed.

2. Enter key doing nothing (Issue #2)
 What changed : Unified the Enter key check to look for both `'return'` and `'enter'` key names, and added a call to `engine.start()` when entering the `VIEWS.RUNNING` screen.
 
 Why : Some operating systems and terminals handle Enter key events differently. Also, without starting the engine, the trading bot simulation does not boot.

3. Menu highlight resetting (Issue #3)
 What changed : Removed code that set `cursor.main = 0` when going back to the main menu from subviews (STRATEGY, SETTINGS, HELP, ABOUT).
 
 Why : This change keeps the user's cursor position in the main menu when returning from sub-screens, allowing for smoother navigation.

4. Input lag and key dropping (Issue #4)
 What changed : Took out the `pressCount` counter and the `lastPressTime` throttle check from the keypress event callback.
 
 Why : The original code caused keypresses 4, 5, and 6 to be dropped and throttled inputs within 150ms of one another, making fast menu navigation feel laggy or unresponsive.

5. Exit failures and hanging (Issue #5)
 What changed : Added direct handling for `Ctrl+C` in raw terminal mode and created a centralized `exitApp()` helper that stops the engine, disables stdin raw mode (`setRawMode(false)`), pauses stdin, and exits the process.

 Why: Terminal raw mode blocks the standard system `SIGINT` signal for `Ctrl+C`. Leaving the terminal in raw mode after exiting can mess up the user's shell layout and keep Node handles active.