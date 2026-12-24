# Code review files

This chapter explains in detail how to manage and review files in Reviewable.  The file matrix provides an overview of the files in the pull request, while each file panel shows most of that same information at the top of the panel alongside that file's diffs and line-specific discussions.

![reviewable file matrix](images/filematrix_0.png){width=550px}

![reviewable file panel](images/filepanel_0.png){width=550px}

::: tip
There's a lot of different icons and colors shown in Reviewable, so be sure to use [Contextual Help](index.md#help-on-using-reviewable) (hover over any element in Reviewable and press `h`) to see a description of it mid-review.
:::

## File matrix

The file matrix displays a history matrix showing all files and revisions. Here, you can:

- View a summary of the PR's change history for each file.
- Set diff bounds for any and all files.
- Mark files as reviewed.
- View the latest review state of each file.
- Jump to a file's diff.
- See delta stats for a diff and all diffs.

### Filtering files

Use **Filter files** in the file matrix to quickly find files by path, group, or review state.  Results update live as files and their review status change.

![reviewable filtering files](images/filtering_files.gif)

::: tip
Press `/` to focus the file filter and select its contents. If the sidebar is collapsed, the shortcut opens the file matrix overlay.  The shortcut is also available as `filterFiles()` in [custom key bindings](accountsettings.md#custom-key-bindings), and may need to be added manually to a custom bindings file: `["/", "Filter files", "filterFiles()"]`.
:::

Typing a text term highlights the best visible match.  Use ↑ and ↓ to move through visible rows in matrix order, even for a query made up entirely of predicates.  Press Enter to open the highlighted file and close the overlay. Clearing the query or moving the mouse over the matrix clears the highlight.  Additionally, you can use the `shift+x` shortcut to mark all matching files as reviewed from the keyboard.

The [query syntax](discussions.md#filtering-discussions) is shared with the discussion matrix. Matching is case-insensitive. Spaces combine terms with AND, and quotes keep a phrase or predicate value together. Prefix a predicate with `+` to require it or `-` to exclude it. A positive comma list matches any predicate, such as `+group:Tests,group:Docs`. A negative comma list excludes files matching *all* listed predicates. Each item in a comma list needs its full predicate: `+group:Tests,group:Docs`, not `+group:Tests,Docs`.

Unquoted text matches substrings and abbreviations in file paths. For example, `ker` matches
`Dockerfile`, and `frr` matches `file-revisions-row.vue`. Abbreviations can start or skip ahead at
word boundaries and slashes. Use quotes for a contiguous phrase, or `+path:` to match a literal path fragment.

| Predicate | Matches |
| --- | --- |
| `path:text` | Paths containing the text |
| `group:text` | Group names containing the text |
| `needs:me` | Files that need your review |
| `designated:<subject>[/scope]` | Files designated directly for `me`, a username, a short team slug, or `anyone` |
| `for:<subject>[/scope]` | Direct designations for the subject, plus team and `anyone` designations a user can fulfill |
| `reviewed` | Files sufficiently reviewed at the latest revision using published marks |
| `diffed` | Files currently shown as panels in the review flow, with non-italic names in the matrix |
| `virtual` | Virtual files, such as Commits |
| `draft` | Files with your pending review marks |

For example, enter `+path:src/parser/` and use the header's mark-all button to review that directory. Use `+diffed` to work with the files currently shown in the flow, or `+needs:me -virtual` to find non-virtual files that need your review. Use separate negative terms such as `-group:Tests -group:Docs` to exclude files matching either group name.

Use `+for:me` to find files you're [designated to review](admincenter.md#designated-reviewers),
even after you've reviewed them.  For non-authors this includes files with no designated
reviewers, since those default to `anyone`.  Use `+needs:me` for files that still need your
review.  Use `+designated:me` for files that name you directly.  Bare names can match both a
username and a short team slug in the repository's organization.  In `+for`, a team slug also
matches designations for its ancestor teams.

To match designations in one scope, add the scope after a slash, such as `+for:me/"code owners"`
for the **code owners** scope.  Everything after the first slash is the scope, which has to match
in full.  Put quotes around a scope that contains spaces.

The file count, group summaries, header review state chip, and statistics reflect the matching files. While filtered, counts include the unfiltered total, such as **2/4 files**. Group counts use that group's total. Header revision selection, marking all files or a group reviewed, and opening files in tabs or your editor apply only to matching files, including matches inside collapsed groups. Undo reverses the original mark-all operation even if those files have since disappeared from the filter. Filtering leaves the review flow and saved group expansion state unchanged.

Incomplete or invalid queries get a red outline while the last valid query remains active. Open the dropdown by clicking <i class="dropdown icon" role="img" aria-label="the caret"/>, then click **Set as your default** to save the query for the current role. The reviewer default covers all reviews you did not author. A trailing checkmark indicates that the current query matches your default. Discussion matrix defaults are independent. The <i class="close icon"/> clears the current query. Click **Clear your default** in the dropdown afterward to remove the saved default for the current role.

### File list

The file matrix lists all the files in the pull request.  They're organized hierarchically, with files listed before subdirectories at every level.

![reviewable file matrix](images/filematrix_8.png){width=550px}

Hover over a nested directory path to see the full path.  Obsolete files that once had changes but now have no differences with the target branch are automatically placed in the ↺ **Reverted** group. Select it to reveal the hidden files, or choose **ungroup** to return them to the main file list.

Click the file path to move directly to the diff for that file. Hold down `⌘`, `Ctrl`, `Alt` or `⇧` key (or combinations thereof) when clicking to open the file diff in a new browser tab, on GitHub, or [in your editor](accountsettings#external-editor-line-link-template).  To open every file at once, do the same on the "N files" indicator in the matrix header.

::: tip
File paths in italics indicate that the file is currently omitted from the file contents area because there's nothing interesting to see in it at the current diff bounds, but clicking will force it to appear.
:::

At the far left of each row is the [file review state](#file-review-state) chip.  Click it for full details about who has reviewed the file and whether anyone still needs to review it.  The chip in the matrix header sums up all files in the same way.  To reduce visual noise, chips for fully reviewed files are dimmed in the file matrix until you hover over them or open their dropdown.

![reviewable file matrix review state chip](images/filematrix_2.png){width=520}

To the right of the chip is a button to [mark the file as reviewed](#mark-reviewed).  The header has a corresponding button to mark all files as reviewed (if certain conditions hold — otherwise, a tooltip will tell you why it's disabled), with an option to undo the action immediately afterwards.

![reviewable file matrix mark reviewed](images/filematrix_1.png){width=520px}

To the right of the file path you can optionally see reviewer avatars that provide a quick overview of a file's reviewers. The avatars get progressively more faded out as a user's review becomes less recent.  You can hover over an avatar for details, or click on it to show the diff between that user's last reviewed revision (for each file) and the latest revision.

![reviewable file matrix user avatars](images/filematrix_3.png){width=520px}

Off the right side of the matrix are delta stats for the current diffs, showing lines <span class="text-orange">changed</span>, <span class="text-green">added</span>, and <span class="text-red">deleted</span>.  If a file is binary or isn't currently diffed, no delta stats will be shown.  The total of all displayed delta stats is displayed overhead, inline with the column header.  Other information you may find here includes [code coverage](admincenter#code-coverage) statistics and a dropdown <i class="grey commit icon"/> with a list of commits included in the current diff bounds.

The elements above can be turned on or off via a small menu icon <i class="icon matrix columns ui bare icon button dropdown-target"/> to the right of the file matrix.  You can also force all elements to appear "all in overlay" when the file matrix is opened in full-screen overlay mode.  If the matrix is wider than the available space, you can scroll it left and right to see all the revisions and these stats.

![reviewable file matrix options](images/filematrix_4.png){width=620}

To enter full-screen mode, click the <i class="maximize icon"></i> icon in the sidebar on the **Files** tab or click the <i class="files icon"></i> File matrix icon when the sidebar is collapsed.

Files can also be grouped, like for the **Tests** group in the File matrix screenshot above.  You can use this to reorder the file list somewhat (groups are listed alphabetically), and to enable marking a subset of files as reviewed with one click.  Reviewable will automatically group some files for you, such as files that were only renamed, that appear in a vendored directory, or that were reverted back out of the pull request.  See the section on [custom review completion conditions](admincenter.md#condition-output) for instructions on how to make custom file groups in your repository.

### Column headings

Each column in the matrix represents a single revision of each of the files in the review. Each revision consists of one or more commits.  The headings vary in style to indicate the different kinds of revisions.

![reviewable file matrix column headings](images/filematrix_5.png){width=520}

Label | Meaning
:----:|---------
r1    | An immutable revision (even if the branch is rebased).
_r1_  | A provisional revision whose commits may still change.
<s>r1</s> | Outdated revision, no longer part of the pull request due to being force-pushed out.  Retained so you can still diff against it.
<i class="cell reviewed icon"/> | A (virtual) last revision that you marked as reviewed for each file, defaulting to ⊥.  You can click it to set the diff bounds to be between the last reviewed revision and the latest revision for each file, or drag-select to any other revision of your choice.
<i class="cell participants on icon"/> | A (virtual) last revision that anyone marked as reviewed for each file, defaulting to ⊥.  You can click it to set the diff bounds to be between the last revision reviewed by anyone and the latest revision for each file, or drag-select to any other revision of your choice.
⊥     | This is the base version for a file in the target branch of the PR. The exact commit may depend on the right diff bound if the pull request has been rebased.

You can also drag the column headers (⊥, r1, r2, r3...) to bulk-select diff bounds across all files.  This sets the diff bounds for every file as close as possible to the new range. Many reviewers prefer this method over adjusting each file individually because it lets you view one coherent set of diffs at a time.

### Revision cells

A file's evolution over the course of the pull request is summarized in both the file matrix and the individual file panels by a row of revision cells.  Each cell represents one revision, with the leftmost ⊥ cell being a virtual base revision that changes to match the right diff bound.

The parentheses in a row are the current left and right diff bounds for the file. To adjust the diff bounds, click on one desired revision bound and drag to the other one.  You can also just click on a revision to adjust the nearest bound.

![revision cells demo](images/revision_cells.gif){width=640}

### Revision markers

Colors and icons in the revision cells summarize what happened in the pull request at each revision, as well as the latest review marks.

![reviewable file matrix cells](images/filematrix_6.png){width=500}

State | Meaning
:----:|---------
<span class="revision kept"></span> | File kept unchanged, or not in the PR.
<span class="revision added"></span> | File created.
<span class="revision modified"></span> | File modified.
<span class="revision removed"></span> | File deleted.
<span class="revision kept"><span class="prior action modified"></span></span> | The inner swatch shows the file's action against the matched prior [rebased](#rebasing) revision, while the outer swatch shows its action against the immediately preceding revision.
<i class="cell renamed icon"></i> | File renamed.
<i class="cell reverted icon"></i> | File reverted to base.
… | Some revisions are hidden to fit the available space. Click it to open the full file matrix, or hover over it to show the current diff bounds.
<i class="cell reviewed icon"></i> | Last revision reviewed by you.
<i class="cell reviewed icon green"></i> | Last revision reviewed by you (draft).
<span class="self-review disc"></span> | Last revision self-reviewed by you.
<span class="self-review disc green"></span> | Last revision self-reviewed by you (draft).

### Base change states

A revision cell can also flag that a file picked up a change from the *base* branch at that revision — independently of whatever else was pushed to the PR — since Reviewable only computes this once a merge, rebase, or similar actually lands a base commit into a revision.

![reviewable file matrix base change states](images/filematrix_7.png){width=520}

State | Meaning
:----:|---------
<span class="base changes mixed">⊥</span> | **Base updated and modified in revision.** The revision picked up a change from the base branch *and* contains further hand-authored edits to the file beyond what that merge or rebase brought in.
<span class="base changes only">⊥</span> | **Base changes only.** The revision picked up a change from the base branch and the file has no further edits beyond what that merge or rebase brought in.
<span class="base changes missing">⊥</span> | **Base changes not reflected in revision.** The base branch changed, but this revision's file content didn't change to reflect it — the file is stale relative to base.

### Mark as reviewed {#mark-reviewed}

One of Reviewable's core features is the ability to track the reviewed state of each file, at each revision, for each reviewer.  This helps you easily remember — and indicate to others — where you left off in the review, and lets you focus on subsequent changes.  Marking a file as reviewed doesn't necessarily mean you think it's ready to merge, but rather that you've reviewed that revision and added your comments.

![reviewable file matrix mark reviewed](images/filematrix_1.png){width=520px}

The small button to the left of the file path indicates your current reviewed state for the file at the right diff bound and lets you change it.  Typically, as a reviewer, the button will be red to indicate that you need to review this diff, and will turn green when clicked to indicate that you've marked the file as reviewed. There are other less common states as well:

Color | Meaning
:----:|---------
<i class="opaque circular inverted red unreviewed icon"></i> | Not yet reviewed at or after the right diff bound. Click to mark the file as reviewed.
<span class="relative"><span class="red pupil"></span><i class="circular unreviewed icon"></i></span> | Not covered by your self-review at the right diff bound. Click to mark the file as self-reviewed. Self-review marks don't typically count toward review completion.
<i class="opaque circular inverted green reviewed icon"></i> | Reviewed by you at the right diff-bound. Click to immediately rescind your review marking.
<span class="relative"><span class="green pupil"></span><i class="circular reviewed icon"></i></span> | Self-reviewed by you (the PR author) at the right diff bound. Click to immediately rescind your self-review marking.
<i class="opaque circular red-rim unreviewed icon"></i> | Not covered by a review or self-review at the right diff bound. Click to mark as reviewed, but marking is not advised because some unreviewed changes are not shown in the current diff or the review is <a href="reviews.md#deferring-a-review">deferred</a>.
<i class="opaque circular green-rim unreviewed icon"></i> | Already covered by a review or self-review. Click to mark as reviewed or self-reviewed, but it's probably redundant.

An earlier self-review also covers subsequent base-only changes when every reviewer designation for the file permits omitting base changes, including designations in fulfilled scopes. See [reviewer designations](admincenter.md#designated-reviewers) for the policy details.

Review marks remain in a draft state and are only visible to you until [published](reviews.md#publish).  Recissions are publicized immediately however.

### File review state

While the review button above indicates your personal state for the file at the current right diff bound, the square "review chip" icon <i class="red designation anyone icon"/> shows the file's overall state at the latest revision.  The two may not always agree: for example, a file may need your overall review but not at your current diff bounds, or a file may have been sufficiently reviewed but you set your [review overlap strategy](reviews#file-review-type) to personally review all files.

![reviewable file matrix review state chip](images/filematrix_2.png){width=520}

The various possible states are:

State | Meaning
:----:|---------
<i class="red designation you icon"/>&nbsp;| Your review of this file has been requested, either directly or due to team membership, and you have not yet reviewed it at the latest revision.
<i class="red designation anyone icon"/>&nbsp;| Anyone is welcome to review this file, including you.
<i class="designation anyone icon"/>&nbsp;| Anyone is welcome to review this file, but you've either already done so or are not a reviewer.
<i class="green designation anyone icon"/>&nbsp;| Anyone will be welcome to review this file after you've published your review.
<i class="designation others icon"/>&nbsp;| Specific other people have been requested to review this file, but you either already did so or your review was not requested.
<i class="green designation others icon"/>&nbsp;| Specific other people will still need to review this file after you've published your review.
<i class="designation done icon"/>&nbsp;| The file has been sufficiently reviewed.
<i class="green designation done icon"/>&nbsp;| The file will be sufficiently reviewed once you've published your review.

Clicking on the state icon <i class="red designation anyone icon"/> will reveal all the details about a file's current review state:  who needs to review it and why, who has already reviewed it, and (when relevant) who reviewed it at revisions prior to the latest one.

![reviewable file matrix review state chip details](images/filematrix_9.png){width=520}

By default, Reviewable can only tell who has reviewed a file and infer some basic information about who should review it from a `CODEOWNERS` file, if present.  To unlock the full power of this feature — including indicating the scope (e.g., "security" or "accessibility") of each requested review, when a scope has been satisfied, or whether only specific people's reviews are needed — you'll need to [create designated reviewers](admincenter.md#designated-reviewers) in the custom review completion condition.

## Diff controls

Where the file matrix gives you fine-grained control over the diff bounds, the diffs panel allows you to tweak the diffs that Reviewable automatically selects for you and make other coarse-grained adjustments.

![reviewable diff controls](images/diffs_1.png){width=600}

At the top of the panel you'll find an informational description of your current diff bounds.

### Show default diffs to review

The large purple **Show Diffs to Review** button (exact wording varies) will set the diff bounds on all the files to the next range that Reviewable thinks you need to examine. By default, when you first load the review page, this button has in essence already been clicked for you — that is, the initial diffs will be what Reviewable thinks you should be looking at, not necessarily the ones that you were looking at on your last visit.  <more>If you're a reviewer in a **combined commits** style review (commits panel > revision mapping > "combine commits for review"), this will be the range between the last reviewed revision (for each file) and the latest revision. If you're using **review each commit** style, this will be the range between the last fully reviewed commit and the next one. If you're the **PR author**, this will be the range between the last self-reviewed revision and the latest revision, or the provisional revisions, or diffs that best showcase any unresolved discussions, depending on the situation.</more>

For optional self-review, a file is skipped when the [self-review policy](#mark-reviewed) already covers all subsequent changes. If non-base changes still need self-review, the diff starts at your actual last self-review mark, including any intervening base changes.

Authors can review designated files and self-review other files in the same review.  With **Revision mapping** set to [**Review each commit separately**](#review-style) and [initial diff bounds](#preferences) set to **Automatic**, Reviewable opens the review at the earliest commit with unreviewed changes across all files, including files left to self-review.  Once you've marked that commit's files, click **Next diffs to review**, or **Next** in the status bar or sidebar, to move on to the following commit.

Next to the button is a **file selection** dropdown with three **review overlap strategy** options. This setting changes which file diffs are suggested for the user to review when there are multiple participating reviewers. Changing this option in any review will implicitly set the default for any future reviews.

- **Skip files claimed by others** suggests files that have been previously reviewed by you, or that nobody has reviewed yet. Select this if you want to divide work by skipping files already reviewed by someone at an earlier version.
- **Review any unreviewed files** suggests files to review if they have not been reviewed by anyone at the current revision. Select this if you want to combine efforts and review any file that needs reviewing.
- **Review all files personally** suggests files you have not personally reviewed. Select this if you want to ensure that you review every file yourself, ignoring other reviewers.

::: tip
Regardless of which option you select you will still be able to manually diff and review any file you want.
:::

### Show other diffs

Next you'll find a row of buttons that let you set other frequently used diff bounds.

![reviewable diff controls](images/diffs_2.png){width=450}

- **All changes** will show the full diffs between the base and the latest revision for each file.  This will show you exactly the full deltas that will be applied if the PR is merged.
- **Unreviewed by...** will show the changes that have not yet been reviewed by a specific person (either you or another reviewer), or that have not yet been reviewed by anyone at all.  (If a reviewer doesn't show up in this list then they haven't marked any files as reviewed yet.)

### Preferences

Click the bottom of the diffs panel <i class="visual tweaks icon"/> to expand your diff-related preferences. These settings are personal to you and apply across all organizations and repositories.

![reviewable diff controls](images/diffs_3.png){width=620}

The **initial diff bounds** dropdown allows you to select the diff bounds that will be applied automatically when you load a review page from among the options available for manual use above.  In essence, you'll be telling Reviewable which button to automatically click for you when a review loads.  The selection for when you're a reviewer vs a pull request author are tracked separately.

**Max diffs displayed** lets you customize when a review will switch into [single file mode](#single-file-mode).  You might want to set this higher if you have a powerful machine and don't mind trading off page loading time against faster access once it's loaded.  Conversely, you may want to set it lower if you find that reviews with many files are having a noticeable impact on performance.  Set it to `1` to force all reviews into single file mode.

The **diff layout** and **line length** options replicate the more compact [diff layout](#diff-layout) controls available on every file panel.


## Virtual commits file {#revision-commits}

Each revision in a review is an automatic, unmodifiable capture of one or more commits.  The mapping between commits and revisions is shown in a synthetic **Commits file**.  This virtual file is kept up-to-date automatically by Reviewable and will always be listed first in the files list.  It behaves just like a normal file in that it will be diffed against the selected revision and supports discussions, however it *will not* impact your repository or pull request in anyway — it's solely used by Reviewable for presenting and reviewing commit messages.

![reviewable commit matrix](images/commit_matrix.png){width=500}

![reviewable commit review](images/commit_review_1.png){width=580}


::: tip
While the commit file is virtual, it still needs to be marked as reviewed as much (or as little) as normal files.  It's included in review file [counters](reviews.md#counters), but not counted in review status messages unless it's the only unreviewed file.  It's also handled separately from normal files when evaluating a custom review completion condition; see [custom completion condition](admincenter.md#custom-review-completion-condition) for details.
:::

This special file also provides additional controls over the mapping between revisions and commits.

![reviewable commit controls](images/commit_controls.png){width=540}

### Review style

The **Revision mapping** dropdown lets you choose the style of this review, affecting how commits are grouped into revisions and the suggested sequence of diffs to review.

![reviewable review style](images/summary_2.png){width=290}

There are two review styles to choose from. Changing the review style will require a few seconds to a minute or so to restructure the provisional revisions in the review.

* **Combine commits for review** — review commits that are grouped together according to the time at which they were pushed and a few other factors. Keep in mind that some commits might not be accessible for diffing.
* **Review each commit separately** — a revision is created for each commit, even if a successive commit wrote over previous changes. We recommend choosing this review style only if the commits have been carefully organized. Keep in mind that there are some built-in limits on how many revisions can be created together. This means that commits may get aggregated if those limits are exceeded.  Please contact support to discuss raising the limits for your repos if you feel this would be useful.

If you're a repository administrator, you can also set the default review style for the repository via repository settings.

::: warning
Snapshotted revisions won’t get restructured, so you may encounter surprising results if you switch the review style after beginning the review.  An exception to this is when a revision was snapshotted only because somebody other than the PR author viewed it - in which case it appears snapshotted but is OK for restructuring. The purpose of this is to enable a reviewer to switch the review style, since just loading the page will show the diff and snapshot the revisions.
:::

### Compacting revisions

Since revisions are immutable, long running reviews can end up with a lot of them, which impacts the performance and usability of the review.  You can have Reviewable reduce the number of revisions for all participants by clicking the <i class="compact icon"/> **Compact revisions** button if you have write access to the repository.  This will attempt to eliminate and combine redundant revisions but the process is slightly lossy:

* Discussions may be reassigned to an equivalent revision, and you may no longer be able to display the original diff context.
* Code blocks may be reassigned to an equivalent revision.
* Only the latest review mark from every reviewer is guaranteed to be retained.
* Matched prior revisions may be removed for rebased or merged revisions, making diffs less useful.

Access to the review will be blocked until the process completes (typically within 10 to 15 seconds).  Revisions that are kept will retain their old numbers, which means that revision numbers may no longer be sequential.

::: danger
If something goes dreadfully wrong, you can ask admin staff to recover the original review from a backup automatically snapshotted at the start, though this will discard any changes made in the meantime.
:::


## File contents

Below the [top-level discussions](discussions.md) you'll find the file contents. Each file in the review has its own diff panel.

### File header

The file path and name are shown at the top of each file diff panel.

![reviewable file diffs](images/filediffs_1.png)

If the file paths are too long some may be collapsed in places with a &hellip;; hover over the path or swipe to expand and see the full path.  You can click on the path to activate a dropdown menu with relevant actions, such as opening the file in your editor, copying the file path, or starting a new file-level discussion.

The header holds a [review state chip](#file-review-state), the standard [mark as reviewed](#mark-reviewed) button, and [revision cells](#revision-cells) for adjusting diff bounds.

To the right of the cells you'll see the delta stats for the current diff, showing lines <span class="text-orange">changed</span>, <span class="text-green">added</span>, and <span class="text-red">deleted</span>.

If you've set up a [code coverage](admincenter.md#code-coverage) feed then you may see an umbrella in the header with a coverage percentage, and a dropdown menu that has further details.  The diffs will then also show coverage bars; you can [customize the colors](tips#code-coverage-bars) if desired.

::: tip
Any special messages will appear immediately underneath the header.  These include notices of renamed files, explanations for why a diff isn't showing, etc.
:::

![reviewable file diff rename message](images/filediffrename_1.png){width=560}

Reviewable matches a renamed file by its contents, so it may miss a rename if the same revision also changes the file a lot.  It also only matches files over 1 MiB or binary files if their contents didn't change, and in a revision that adds and removes many similar files it may leave some of them unmatched.  To make sure a big rename is recognized, rename the files in a commit of their own, push it and have its revision snapshotted, for example by marking a file as reviewed, and only then push further changes.

### File diff

In the file diff panel, you’ll see the differences between the two revisions of the file set as the diff bounds. Removed lines are highlighted in red, and added lines in green.  You can [adjust the contrast](accountsettings.md#adjust-contrast) as well as [replace line colors](accountsettings.md#accessibility) in the account settings panel.

Most languages also get automatic syntax highlighting.  If your file isn't getting highlighted, please [open an issue](https://github.com/reviewable/reviewable/issues) so that we can add the right file extension mapping.  If the language is not one of the 190+ that have syntax highlighting in [highlight.js](https://highlightjs.org/), you'll need to open an issue with that project or contribute a language definition module yourself.

![reviewable fill diffs panel](images/filediffs_3.png)

In the gutter (either beside or between the diffs) you may see any of the following markers that indicate some otherwise invisible property of the adjoining line(s):

 Marker | Meaning
:------:|--------
  `⊥`   | This line only has changes in the base branch, between the base commits corresponding to the current diff bounds.
  `␣`   | This line only has whitespace changes.
 <code><i class="resolved discussion icon"/></code> | There are one or more resolved discussions on this line.  Click to reveal.

::: tip
Reviewable only supports text file diffs at this time.  For images and other file types you'll need to go view the diff on GitHub — a convenient link will usually be provided.  You will still be able to post comments against such files but they won't be attached to a specific line.
:::

If a file requires your review, you'll see a tab at the bottom of the diff to [mark the file as reviewed](#mark-reviewed) and automatically advanced to the next file to review.

### Diff layout

As you decrease the width of the browser window, the diff panels will convert from a side-by-side view to a unified view and vice-versa. Also, the code will automatically be wrapped at a reasonable, round number of columns proportional to the window width.  (Lines that are wrapped get a thick vertical bar on the left side.)

You can override this behavior by clicking the small caret <i class="large dropdown icon"/> in the top right corner of every file diff panel. More diff layout options are available in the [diffs panel preferences](#preferences).

![reviewable fill diffs width control](images/filediffs_16.png)

In the bottom field, you can enter the number of columns where lines should wrap in the diff view. If you do, Reviewable will _always_ use this margin and show a side-by-side diff only if your window is wide enough.  Click **Auto** to revert line wrapping control back to Reviewable. Finally, in either state, you can toggle on **Single** to force a unified diff view even if the window is wide enough to fit two columns.

::: tip
All of these settings are personal but global across all files, PRs, and repos.
:::

### Collapsed sections

Reviewable will automatically collapse sections of the diff with no meaningful changes and no discussions.  You can selectively expand these collapsed sections in a number of ways:

![reviewable fill diffs expanding collapsing](images/filediffs_10.png)

1. You can click the small **Expand** tabs on the right to manually reveal more context above or below the collapsed section, a few lines at a time.

2. If you see a small, light-colored declaration immediately below the collapsed section, this indicates the nearest syntactic unit that the code below is a part of — e.g., a function or a class.  You can click this signature to expand the diff to show all of the syntactic unit.

![reviewable syntactic unit expansion](images/syntactic_unit_expansion.png){width=580}

3. In the collapsed section gap, you will see some subset of the following line counts.  Clicking on any of these collapsed line categories will expand only those lines (plus a bit of context around them).

* **No changes** — lines with no changes at all between your current diff bounds.
* **Whitespace changes** — this is the count of lines in which only the whitespace has changed (marked with a `␣` when expanded).
* **Base commit changes** — are lines in which only the base branch has changed, likely not due to work on this pull request (marked with a `⊥` when expanded)
* **Resolved discussion** — are lines with resolved discussions attached (marked with a <code><i class="resolved discussion icon"/></code> when expanded).

4. Click the **Collapsed** drop-down to view options for expanding everything — either for **this file** or **all files**.  The toggle button selects whether to **collapse whitespace changes** in all files in this review.  The setting will also be your default for new reviews.

![reviewable fill diffs collapsed drop down](images/filediffs_17.png){width=370}

::: tip
The only way to collapse expanded diff lines back down is to change the diff bounds.
:::

## Line-specific discussions {#line-discussion}

Click any line in a diff — even one that already has a discussion or isn’t part of a change — to start a new discussion.

![reviewable fill diffs begin a new discussion](images/filediffs_12.png){width=580}

This new discussion will also appear in the diffs of other revisions, at the nearest corresponding line. It won’t disappear until that discussion is resolved or withdrawn, even if the underlying file changes drastically.  Click the small purple dog-ear button in the top-right corner to switch the diff to the exact one on which the comment was made.

::: danger
If the dog-ear is red, this indicates that the current context may be inaccurate because of significant changes that have been made since the time the comment was made in the original revision. Click the red button to see the discussion in its original context.
:::

![reviewable fill diffs switch to original revision](images/filediffs_13.png){width=640}

Next to the dog-ear is the line number for this discussion, relative to the file contents in the current diff. Click it to copy the discussion link or line path, or to open the file in your editor or on GitHub

::: tip
You can [customize the line link](accountsettings.md#line-link-template) to open your favorite editor on the given line instead.
:::

For lots more information on discussions, please see the [next chapter](discussions.md).

### Code Snippets, Quoting Code, and Making Code Suggestions

It's easy to add new code, quote existing code, or suggest changes that display as a diff — all directly within your comment. The simplest way to add a code snippet is to click  the <i class="icon create codeblock"/>&nbsp; button in the actions menu and typing your code in the code block.

![reviewable insert codeblock](images/add_codeblock.png){width=600}

::: tip
You can add as many code blocks as you want to your comment!
:::

You can also insert existing code from the diffs into your code block. There are a couple of ways to get the code into the code block at your disposal.

#### Before making a comment
Select the line or lines of code before adding a comment. After making a selection, you can use the command palette to insert a comment at the last selected line, with a code block that includes your selection.

![reviewable insert code using command palette](images/command_palette.png){width=480}

#### Adding code to an existing comment

If you have already started writing a comment, you can click the <i class="icon create codeblock"/>&nbsp;button in the actions menu and an empty code block will appear. The way to insert existing code at this point is to use the 'select diff lines' button that appears inside the code block. This will bring up a pair of text selection pinchers that allow you to indicate the lines you want to insert. Once you have made your selection, hit the 'accept selection' button to add the code to your code block.

![reviewable code suggestions](images/code_suggestions.png){width=610}
::: tip
Double click the 'select diff lines' button to quickly grab the current, single line of code from inside an existing comment.
:::

Code in the code block remains a quote until you edit it. Once a change is made, the code block becomes a suggestion. Then, in preview mode, you can view the diff or hide it by clicking the toggle in the code block header.

![reviewable codeblock preview diff](images/codeblock_preview_diffs.png){width=470}

## Diff customization

You can customize which files are diffed and how the diffs are displayed at the repository level.

### Generated files

Reviewable will automatically detect many kinds of generated files and hide the diff by default. If you'd like to add a new common pattern (based either on the filename or the contents of the file), don't hesitate to let us know. If your generated files are specific to your project, you have two options:

* You can tweak your build to insert the exact text `GENERATED FILE DO NOT EDIT` as a comment on a line by itself into the generated file. There can be up to 4 additional characters on the line before and after the marker text. We have this restriction so that Reviewable doesn't accidentally consider your build script itself to be generated!
* You can use `.gitattributes` files checked into your repo to control diffing — see below.

### Diff suppression and file type

Reviewable respects the diff settings in your `.gitattributes` files to the best of its ability. For example, to disable diffs for any files in the vendor directory and use PHP highlighting for all .phpt files, you could insert a `.gitattributes` file in the root of your repo, like this:

```
    /vendor/** -diff
    *.phpt diff=php
```

For details on the syntax, see the [gitattributes reference doc](https://git-scm.com/docs/gitattributes).

## Special states

The way diffs are displayed is subject to some special states, on both file-by-file and whole-review bases.

### Diff-suppressing states

There are many situations in which a diff won't be produced for a given file — either to ensure good performance, or because it isn't sensible to do so. Some examples include:

* Files that appear to be binary or minified.
* Diffs that are too big or were taking too long to compute.
* Files with too many lines.
* Files with custom diffs specified in `.gitattributes` that Reviewable cannot respect.

In such cases, the file will appear with a message explaining why the diff is missing. Typically, there will also be a button such as **Try Again** or **View on GitHub** by which you can override or bypass the condition.

::: danger
Be careful if you’re trying to use `⌘-f` or `ctrl-f` to find something in the diffs when some files are not shown.
:::

::: tip
If diffs that make sense to be shown were omitted for some reason, you'll see a toast message that explains what happened and lets you override the decision.  (See screenshot below.)
:::

### Single file mode

Reviewable automatically enters a single file mode to preserve performance when the number of visible files exceeds a threshold (configurable in the [diffs panel preferences](#preferences)). In this mode, only one file will appear at a time. You'll also see a summary explanation in a toast notification, together with a button which you can click to force all files to appear anyway until you leave the page.

![reviewable fill diffs some diffs not shown](images/filediffs_11.png){width=420}

Single-file mode is similar — but not identical — to the mode that you enter when you `⌘`, `Ctrl`, or `⇧` click a file open into a separate tab.

This toast also appears if any diffs are throttled or large diffs are hidden. In these cases, the page stays in multi-file mode, and the toast message explains why.

## Support for specific workflows

Reviewable has extra built-in support for some specific development workflows.

### Rebasing

Reviewable gracefully supports rebasing and force-pushing to your branch PR in the middle of a review.  Previous revisions are preserved and marked as obsolete (with a strikethrough), even if the commits they’re composed of have disappeared during the rebase.  You’ll still be able to diff against those revisions, and changes between the old and new base will automatically collapse in the diff so as to avoid distraction from deltas that don’t relate to this PR.

::: tip
To avoid garbage collection, Reviewable pins these commits in your repo using special refs under `refs/reviewable` — as long as the repository is connected.
:::

Reviewable also uses heuristics to match rebased commits to their ancestors using commit messages.  When successful, this enables Reviewable to suggest minimum-delta revision pairs for diffing in the “review each commit” style even if you reordered the commits.  Arcs (curved connector lines) that link blocks of revisions above the file matrix show a high-level overview of this mapping.  (We don’t show matches between individual revisions because that can quickly lead to an unreadable diagram.)

By design, Reviewable doesn't track files that haven't deviated from their base form &mdash; including files that have been modified back to their original state.  When applying heuristics, Reviewable may intentionally "force" a revision when it otherwise wouldn't to ensure you don't miss a critical diff.  When applicable, revision cells in both the [file matrix](#file-matrix) and [file header](#file-header) will also have a unique styling.

Symbol | Meaning
:----: |---------
![reviewable prior action](images/filematrix_10.png){width=200} | <strong>Inner Disc Color</strong>: File action against matched prior rebased revision. <br/> <strong>Outer Background Color</strong>: File action against immediately preceding revision. <br/> In this example, <i>r6</i> is not modified compared to <i>r4</i>, but is modified compared to <i>r5</i>.
<br/>

### Forked repos tracking upstream changes

Some advanced workflows require overwriting the target branch of a PR with the head branch when it's ready to merge. This is necessary, for example, if you're maintaining a fork and rebasing from the upstream master. In such cases, both GitHub and Reviewable will choose the wrong base commit to compare files, and display not only all of the upstream changes—but also all the extra changes made in your fork over time.

To get the diff that you want, add a `Merge manually by overwriting target` label **(exact spelling!)** to your PR. This will cause Reviewable to compare files against the current head of the target branch. Now, you'll see upstream changes and any conflicts you resolved during the rebase, while leaving out modifications in your fork that survived unscathed.

::: tip
For best results, add the label to the PR when you first create it.
:::
