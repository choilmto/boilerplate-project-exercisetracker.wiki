1. Fork repository
* clone on local
* run npm install
* deploy locally via Heroku CLI
2. Deploy to Heroku
* connect GitHub account
* choose settings to automate deployment
3. Setup db on Digital Ocean
* set mongodb URI secret via Heroku CLI
* manually check deployment
4. Setup Eslint, Prettier, and GitHub actions
* setup configs
* run eslint and prettier
5. Change GitHub settings to rebase and merge PRs only
6. Setup testing and debug environment
* when using VSCode, use `Debug Jest Tests` config
7. Create `test` folder
8. Enable branch restrictions on default branch, and more importantly, run `git config branch.[default branch].pushRemote no_push` on local.
9. Install dotenv

Troubleshooting:

**If the build fails on npm post-install** consider changing node version under `engines` in `package.json`

[On future iterations of setting up repos](https://queue.acm.org/detail.cfm?id=3197520), consider:
* changing GitHub settings to rebase and merge PRs only, before the first PR
* add branch restrictions immediately after fork
* deploying locally via Heroku on the node version specified in `package.json` to see if the build breaks
* install dotenv sooner

**To Do**


* organize files and folders
* refactor
* write more tests
* check validation and error handling