We want every `// TODO` comment to have an associated GitHub issue, but creating an issue can kill your flow while coding. That's why we've created the `tdc` CLI as part of your `devShell`.

It works as follows:

1. Imagine you're here in your editor, and want to insert a TODO:
<img width="919" alt="Screenshot 2023-09-07 at 21 30 53" src="https://github.com/unionlabs/union/assets/4728062/8fb8ff6f-b997-4335-bd2e-5743e0545337">

2. Use your editors command to execute a command and insert the output. (for example, in Helix, this is done by pressing `!` in normal mode). Then type `tdc "Your issue title"`:
<img width="750" alt="Screenshot 2023-09-07 at 21 31 26" src="https://github.com/unionlabs/union/assets/4728062/0414b9f3-7dd2-47fb-9fe6-6abf939df4f9">

3. `tdc` will create the issue for you, and create a comment in the format of `TODO(org/repo#issue): issue title`. This way it is easy to search the codebase for the line of code that inspired the issues' creation.

<img width="937" alt="Screenshot 2023-09-07 at 21 31 41" src="https://github.com/unionlabs/union/assets/4728062/be2bee2b-7ac4-419b-af3a-35f9af1d86f9">

4. The issue will be created with your specified title, you as an assignee, and a special `todo comment` label. 
<img width="1014" alt="Screenshot 2023-09-07 at 21 32 48" src="https://github.com/unionlabs/union/assets/4728062/ebdfc534-123a-49c0-9757-46e7654c4de5">

5. Enjoy staying in the flow without interruptions!
