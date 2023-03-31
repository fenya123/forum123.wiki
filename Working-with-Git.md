### Rebase flow
We are using "Rebase flow" to work with git. It means that any feature branch will be merge only after rebasing on the last version of `develop`. And after all "work in progress" commits is squashed into one commit with a descriptive commit message.



### Branch naming convention:
Each feature branch must have an associated ticket, which contains detailed description of things we need to do. So every branch name should match following pattern:

`<ticket_number>-<ticket_title>`

Here `<ticket_number>` is just a number of associated ticket. And `<ticket_title>` is a title of associated ticket with all words in lower case separated by dashes (`-`) without any special symbols like caveats, brackets, colons etc.
For example: 
- ticket: `42: Add "Sign Up" button`
- branch: `42-add-sign-up-button`



### About rebasing:
You can work within your feature branch any way you want. Feel free to add any commits with any commit messages you are comfortable with. You can rebase it (interactively too) and force push it. This is a place where you can work and feel comfortable.

After you've finished your work:
1. Pull last version of `develop`.
2. Rebase your feature branch onto `develop`.
3. Resolve conflicts (if any).
4. Force push your feature branch.
5. Create a PR.
6. Add changes after review.

The next steps is for reviewer. After PR has been approved:
1. Squash all commits into one.
2. Add descriptive message to it.
3. Merge into `develop` using Git (not GitHub).
4. Remove old feature branch.


### About commit message
Since we squash all commits into one, we need to provide a descriptive commit message.

- First line is a ticket number, colon, whitespace, and ticket title copied as is.
- Second line is empty.
- Third line and below is the ticket description copied as is in Markdown format.
  But if markdown has some heading in it - lines with one/more leading hashtags (`### Heading`) - then we have to remove these hashtags, otherwise these lines will be ignored by git because hashtags means a comment line for git.
- Last line is empty.

For example:
```
11: Add login page

After we've added registration functionality (issue https://github.com/EugeneTurkin/forum123/issues/9),
we can go further and add login page without functionality.

In the scope of this task we need to add login page and logout button.

Steps to do:

    - add html template with login form in it (form fields should be: `username`, `password`)
    - add flask route for login page `/login` which renders this form
    - add "Sign In" button to the header of the base template (which will redirect to `/login`)
```