# Contributing to CareerTrack AI

Use a separate branch and a pull request for each new change. `main` is the production branch.

## Start a change

Begin with a clean working tree. Update `main`, then create a branch with a name describing the change:

```powershell
git switch main
git pull --ff-only origin main
git switch -c codex/improve-application-search
```

Make one focused change. Review `git diff` and stage only the intended files. Keep `.env.local`, credentials and personal workspace data out of commits.

## Validate and submit

For application changes, run the existing checks before submitting:

```powershell
npm.cmd test
npm.cmd run build
```

For documentation-only changes, check the text, links and `git diff --check`. Record the checks actually performed in the pull request.

Commit the staged files and push the branch:

```powershell
git commit -m "Describe the change"
git push -u origin HEAD
```

In the repository's **Pull requests** tab, choose **New pull request**. Select `main` as the base and your topic branch as the compare branch. Review the diff, explain the change and its validation, then create a draft pull request while work is in progress. Mark it ready for review when complete.

## Review and merge

Share the pull request URL with your teacher or teammate. They can inspect the **Commits**, **Checks** and **Files changed** tabs and leave feedback. Push follow-up commits to the same branch to update the pull request.

Merge after the requested review and relevant checks are complete. Since `main` is the production branch, confirm the Vercel deployment and live site after merging.

Existing commits pushed directly to `main` remain in the commit history. New pull requests document new proposed changes; they do not create a past review record for those earlier commits.
