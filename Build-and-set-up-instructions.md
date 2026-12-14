Setup the Repo
Windows Preliminary
* Open powershell and run wsl --install
* If using VSCode/Cursor, ensure that you connect to wsl instance, otherwise just open wsl terminal

MacOS Preliminary
* Install homebrew if you don't have it by running /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Setup
1. Navigate to wherever you want to store the repo and run git clone git@github.com:UTDallasEPICS/Center-for-Children-and-Families-Attendance-Tracker.git play-with-me
2. Navigate into repo
3. Install node with curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash && \. "$HOME/.nvm/nvm.sh" && nvm install 26
4. Verify node version with node -v, should be version 26
5. Install pnpm, if on macos run brew install pnpm, everyone else use curl -fsSL https://get.pnpm.io/install.sh | sh -
6. Create a .env file and copy the secrets from the secrets channel in the discord server
7. Install all dependencies by running pnpm install
8. Setup up Prisma, our database ORM by running these commands pnpm prisma generate, pnpm prisma migrate dev
9. If on VSCode/Cursor install the official Vue extension
10. That's it you're done and ready to begin development