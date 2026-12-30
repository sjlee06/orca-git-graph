# Git Graph for Orca

Browse commits in Orca's sidebar and select one to see the files it changed. I built Git Graph because I liked the compact sidebar in [Git Graph for Herdr](https://github.com/rabeeh-ta/herdr-git-graph/tree/v0.3.3) and wanted to review files and local changes in Orca's own tabs.

![Git Graph sidebar showing branches and tags in the sample Trail Notes repository, with four changed files and their line counts below the selected merge commit.](docs/git-graph.png)

## Install

You need the Orca desktop app (1.4.327 or later) and local Git. To install from GitHub with the `orca` CLI, run:

```sh
orca plugin install sjlee06/orca-git-graph
```

Once the plugin is listed in the community marketplace, search for **Git Graph by sjlee06** in **Settings → Plugins** and select **Install**.

Review the `workspace:read` and `workspace:write` permissions before approving: Git Graph runs a trusted Node.js worker with your account's access to the machine. With the CLI, rerun the command Orca prints only if you trust the code.

## Browse commits

Open a local Git workspace, select **Git Graph** in the right sidebar, and click a commit to see its changed files.

Under **Project**, **Follow focus** tracks the active workspace by default. Select a registered local worktree to keep its graph visible as you switch workspaces.

- **Commit or comparison:** Click a filename to open the current working-tree file in Orca. Click **±** for the historical diff in Git Graph. If the current file is missing, the filename opens that diff instead.
- **Uncommitted changes:** Click a filename for Orca's Diff tab or **↗** for the editor. If Orca can't open the diff, Git Graph shows it in the sidebar.

Opening an Orca tab for another worktree switches to that workspace and keeps your chat open.

**Refresh Git history** rereads local commits and changes. **Fetch** runs `git fetch` on demand and refreshes the graph on success. Fetch can update remote-tracking refs and tags without changing your working files.

## License

The layout and `src/lanes.mjs` come from Git Graph for Herdr v0.3.3 by Rabeeh T A. See the [MIT license](LICENSE) for the original 2026 copyright notice.
