# Code review

In Reviewable, each code review corresponds to a GitHub pull request. To initiate a code review, create a pull request as usual and then open the corresponding review. You can do this by following the link that Reviewable adds to the top of the PR conversation (shown below) or by selecting the pull request from your Reviewable dashboard.

![reviewable review link](images/reviewable_link.png){width=230}

In general, Reviewable keeps data synchronized between the review and its pull request for all compatible features, such as assignees, comments, and approvals.  However, some features are unique to Reviewable (such as file [review marks](files#mark-reviewed) or [discussion dispositions](discussions#dispositions-and-resolution)). Other Reviewable features cannot be mapped effectively due to GitHub API limitations, such as line comments that often become top level comments.  Consequently, we don’t recommend mixing use of Reviewable and GitHub reviews on the same pull request as the experience will prove frustrating on both sides.

::: tip
Reviewable can't operate directly on raw commits, since it doesn't actually clone your repo. It depends heavily on GitHub APIs that are only available for pull requests.
:::

This chapter provides an overview of the review page, but the core features of reviewing files and managing review discussions are addressed separately in subsequent chapters.

## User roles

Throughout this guide, we'll often refer to users by the role they play in a review.  Reviewable automatically assigns one of four roles to every review participant:

* **Author**: the creator of the pull request, or an agent acting on their behalf. Authors can mark files for self-review without becoming reviewers.
* **Reviewer**: anybody that is not an author or mentionee.
* **Mentionee**: someone other than the author that was @-mentioned in a discussion (except the main top-level one).  Note that a mentionee will become a reviewer if they start a new discussion or mark a file as reviewed.
* **Lurker**: someone who has viewed the review but hasn't left a comment, isn't the author, wasn't requested as a reviewer, and wasn't @-mentioned in any discussion.

Author self-review marks are [visually distinct](files#mark-reviewed) from normal review marks and don't count towards review completion by default. Repository admins can use a [custom completion condition](admincenter.md#completion-condition) to count or require them instead. To start self-reviewing, mark any file as reviewed. Your first mark, even an unpublished draft, makes **Next** include files needing self-review; discussions are always included as usual. If the completion condition designates you as a reviewer, file navigation and attention are enabled immediately, without a prior mark.

## Publishing your review {#publish}

As you work through a review using the tools at your disposal, Reviewable will automatically save your changes as drafts, but they won't be visible to others. To publish all drafts and other buffered state changes (including review marks, dispositions, and acknowledgements), click the **Publish** button on the top right of the page or in the conclusion panel at the bottom of the page. This action will reveal all of these to other authorized Reviewable users, and also post a single, combined message to the PR on GitHub.

Alternatively, you can publish individual drafts by clicking the <i class="send icon"></i> icon at the bottom-right of the draft panel. Note that other people will receive one notification for each message sent this way, so it’s usually better to write a bunch of drafts and publish them all at once. To temporarily keep a draft from being published, switch its [disposition](discussions.md#change-disposition) to **<i class="pondering disposition icon"></i>&nbsp;Pondering**.

::: tip
If the pull request has [auto-merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request) turned on and publishing your review _might_ trigger it, the publish button will show a <i class="automerge icon"></i> icon and you'll need to click and hold to publish just like with the merge button.
:::

::: tip
If you'd like to suppress the posting of messages to Github, e.g. because you want to separate the Reviewable review from the GitHub review process, you can do so on a PR-by-PR basis. Just add the `Comments only in Reviewable` label (exact spelling!) to the PR and both batch published and single-send comments will be kept solely in Reviewable.
:::

::: danger
Some Reviewable inline comments won't appear as inline comments in GitHub and vice-versa, because the GitHub model for comment placement is poor and trying to conform to it would invalidate many of the best features in Reviewable. See [issue #437](https://github.com/Reviewable/Reviewable/issues/437#issuecomment-2440580002) for details.
:::

### Approval levels

You can click the <i class="configure icon"></i> icon next to the **Publish** button on the top right of the page or the **<i class="configure icon"></i>&nbsp;Publish options** on the conclusion panel to change approval levels.

![reviewable set the approval level](images/publish_1.png){width=628px}

Like for GitHub reviews, there are three different approval levels you can choose from when publishing:

* **Comment** — Submit general feedback without explicit approval.
* **Approve** — Submit feedback and an explicit "approval" for merging these changes (useful for approval-based GitHub rules like CODEOWNERS).
* **Request changes** — Submit feedback that must be addressed before merging.

Reviewable will select a default approval level for you according to your review marks and the disposition of any comments you’re sending. You can override this level in the Publish dropdown menu for the review that you are about to publish (your selection is not “sticky” for subsequent publications). This approval level will be visible to others, and may affect the review completion requirements for both GitHub and Reviewable.

::: tip
You may only change the approval level if you have write permissions to the repository and are not the author of the PR.  As a repository admin you can also disable the **Approve** and **Request changes** for everyone via the [custom review completion condition](admincenter.md#completion-condition) if they are apt to mess up your team's workflow.
:::

::: danger
If you choose **Comment**, any previous **Approve** or **Request changes** will remain in effect; you cannot rescind your vote, only change it.
:::

### Requested reviewers synchronization {#sync-requested-reviewers}

Reviewable maintains its own list of people whose action is needed on a review (as shown on the [dashboard](dashboard.md#review-state) and in the [participants panel](#participants)), independent of GitHub's requested reviewers list.  You can choose to automatically synchronize GitHub's requested reviewers with Reviewable's waited-on participants after you publish by checking the **Sync requested reviewers** box under **<i class="configure icon"></i>&nbsp;Publish options**.  Doing so will request reviews from people Reviewable is waiting on, and cancel GitHub review requests for people whose action is no longer needed.  The sync affects only GitHub requested reviewers; it doesn't change Reviewable's own review state or dashboard.  The option shows you what changes it will make in GitHub, and reviewer [inline directives](discussions.md#inline-directives) such as `+reviewer:@username` and `-reviewer:@username` take priority over synced changes.

::: danger
It's not possible to request a review from the pull request's author in GitHub, nor from people who aren't collaborators on the repo, even if the user in question is one of Reviewable's waited-on participants.  Also, only users with push permissions on the repo can request reviewers.
:::

::: tip
Keeping requested reviewers up-to-date (rather than just requesting the initial review) can improve integration with other tools.
:::

Repository admins can customize the list of waited-on participants and, if desired, override the **Sync requested reviewers** checkbox in a [custom review completion condition](admincenter.md#completion-condition).  For example, you may wish to remove other users from the list if the PR author is on it, or turn this option on for everyone to maintain a consistent workflow.

### Publish on Push

By default, except in the scenarios listed below, when a pull request's author submits their drafts (including comments, dispositions, and review marks), Reviewable schedules the drafts to be published next time the author pushes a new revision to the pull request's source branch. That is if a push is happening within 30 minutes, otherwise the publication gets cancelled but don't worry the drafts won't be deleted but just remain unpublished until the author triggers another publication.

You can opt-out of this feature, and have your drafts always published as soon as you submit them as a pull request author by unchecking the **Publish only after you push a new commit** box. This setting persists globally for the logged in user.

If *Publish only after you push a new commit* isn't available, it could be due to one of the following reasons:

1. **You're not the author of the pull request.** Reviewers will always have their drafts published instantly on submission.
2. **The repository isn't connected.** The repository needs to be connected for Reviewable to detect when new code is pushed.
3. **The pull request has already been merged or closed.** *Publish on Push* is only available for open pull requests.
4. **There are no review comments yet.** *Publish on Push* is only available when there are already comments to address, not counting comments by passive bots or by the author themselves. A bot is considered passive if it didn't author any commits and its participation is limited to the top discussion thread.

### Conclusion

For your convenience, Reviewable provides a conclusion panel at the bottom of the page so you don't have to scroll back up to the <i class="discussions icon"></i>&nbsp;**Top level discussions** panel to leave a final comment.

![conclusion](images/review_summary.png)

::: tip
The conclusion doesn't show up if the review was forced into [single file mode](files#single-file-mode) due to too many files showing.  You can still pop it up by clicking on <i class="drafts icon"></i> in the sidebar.
:::

The draft has an LGTM button that you can use to approve the pull request.  (See the [repository settings](admincenter.md#approve-button-output) for information on how to customize this button.)

To see a preview of how your published message will appear on GitHub, click **Preview Publish** under the Review summary text field. You can click on any of your comments in this preview to navigate to the corresponding draft in the review.

Below the publish button there may appear <span class="red label">red</span> counters of files to review and discussion to reply.  You can click the mark reviewed button to mark these files as reviewed and the discussions as read, though that might not absolve you of the need to reply to them.  If you publish your review with files or discussions outstanding they'll automatically be [deferred](#deferring-a-review). For authors, this notice and its **Mark all read** action apply only to discussions.

### Deferring a review

When you publish and you have files left to review or discussions left to reply (red counters), the review will be automatically deferred for you: the red counters will turn grey with a <span class="ui deferred label">red stripe</span> and the review will not be awaiting your action. This lets you post a partial review — perhaps requesting some larger design changes or putting off reviewing test cases — and visibly hand off responsibility for taking the next action.  These counters are visible in the [review sidebar](#counters) as well as on the [reviews dashboard](dashboard#review-state) as seen bellow.

![reviewable deferral dashboard](images/deferring_dashboard.png)

![reviewable deferral changes](images/deferring_changes.png)

A reviewer's deferral lasts until either a new revision is pushed or a new comment is posted. When this happens, the review will be reactivated for you with all counters going back to being red (including for files or discussions you had deferred), and the review awaiting your action once more.

As a reviewer, you can continue manipulating a review as usual while it's deferred, except that Reviewable won't suggest the next set of diffs to review. If you wish, you can reactivate a deferred review manually by marking a file as reviewed or via the dropdown menu in the participants panel.

Authors who aren't designated as reviewers only defer discussions when publishing, never files. New revisions and self-review marks leave their discussion deferrals intact; new comments or manual reactivation can end them. Unfinished self-review remains available while discussions are deferred. Authors designated as reviewers follow the normal reviewer behavior above, including file deferrals.

![reviewable deferral changes](images/deferral_cancel.png){width=350}

::: tip
Sending an individual comment (via its dedicated send button) doesn't affect deferrals either way: it will neither defer a review, nor cause a deferred review to become active again.
:::

## Merging a pull request {#merge}

When a review is complete, you can merge the pull request directly from within Reviewable given sufficient permissions. For larger reviews, you may see a victory graphic appear near the **Merge** button on the top right of the page in celebration of a job well done.

![merge victory graphic](images/merge_2.png){width=311px}

A review is considered complete when the first defined condition of the following is true:

1. You've defined a [custom review completion condition](admincenter.md#completion-condition) and it has returned a verdict with `completed: true` (irrespective of any other per-file or per-discussion flags).

1. You've turned on branch protection for the target branch in this repo in GitHub, and GitHub says that a merge is permitted.

1. Otherwise, a review is considered complete when GitHub reports that merging the branch won't cause any conflicts, all files have been marked reviewed at the most recent revision by at least one person who isn't acting as the pull request author, and all discussions have been resolved.  (In this case, the sidebar will show a green Checks donut, a grey Changes revision, and grey zero counters in the remaining boxes.)

To merge the pull request, click and hold the button for a couple seconds until the arming indicator fills with yellow and starts pulsing, then release.  This procedure is in place to reduce the chances of accidentally merging a pull request without requiring a separate confirmation.

You can set merge options and edit the merge commit message by clicking **<i class="configure icon"></i>&nbsp;Merge options**:

![merge options](images/merge_1.png){width=500px}

Here you can select between the usual GitHub merge styles (normal/full, squash, and rebase), and whether Reviewable should automatically delete the source branch for you if the merge is successful.  Your selections are automatically persisted for this review, and the selections you made last will be applied to any new reviews.  A [custom review completion condition](admincenter.md#condition-output) can force the merge style to use.

::: tip
When using the rebase merge style, Reviewable will indicate if the merge will be a fast-forward by adding a small annotation under the style radio button.
:::

If you've selected the full or squash merge styles, you can edit the automatically generated merge commit message as well, or generate your own default in your [custom review completion condition](admincenter.md#condition-output).

### Letting GitHub merge it when it's ready {#auto-merge}

When a pull request can't merge yet, for example because required checks or reviews are still pending, the merge button can hand the merge to GitHub's [auto-merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request) instead. GitHub then merges the pull request itself once all of its requirements are met. The button reads **<i class="automerge icon"></i>&nbsp;Merge when ready**.  Hold it to arm it and release, just like a regular merge.

The repository needs GitHub's [Allow auto-merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-auto-merge-for-pull-requests-in-your-repository) setting turned on for this to work. Reviewable needs it even on a branch with a merge queue, where GitHub's own merge box doesn't.

Reviewable offers the handover only when GitHub will accept it. Reviewable doesn't offer one for a pull request that's a draft, that already has an auto-merge set, or that's ready to merge now. Merge conflicts are no obstacle: GitHub takes the handover and waits for them to be resolved along with everything else.

Reviewable sends the merge style to GitHub when you press the button, along with the merge commit message where the style has one, and GitHub keeps those exact values. GitHub ignores later edits, including changes to the pull request description that the message is built from. To make changes after handing the merge over, cancel the auto-merge, make your changes, and hand it over again.

While GitHub holds the pull request, the merge button becomes **<i class="automerge cancel icon"></i>&nbsp;Cancel auto-merge**, which requires push permission like any other merge action, and the pull request panel shows what GitHub is waiting for and which merge style it will use.

For a pull request in one of GitHub's [stacks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/working-with-stacked-pull-requests), the handover covers this pull request and the ones below it, and canceling cancels the auto-merge for all of them. GitHub records the auto-merge only on the pull request you handed over from, so the pull requests below it don't show the auto-merge. To cancel, open the pull request you handed over from.

Some things Reviewable does when it merges have no equivalent in GitHub's auto-merge, so they don't apply to a handover:

- **No revision pin.** A merge from Reviewable lands only the revision you reviewed, so new commits can't slip in unnoticed. An auto-merge lands whatever the branch holds when GitHub's requirements are met.
- **No admin override.** Auto-merge waits for the branch protections rather than bypassing them.
- **No branch deletion from Reviewable.** The repository's [*Automatically delete head branches*](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches) setting decides whether the source branch is deleted. While the handover is offered or pending, Reviewable's [merge options](#merge) show whether the branch will be deleted under *Branch disposition after merge*, but you can't change that choice.
- **Merge queues merge their own way.** If the target branch has a merge queue, GitHub adds the pull request to the queue once its requirements are met. The queue then merges using its own configured style and commit message, so Reviewable doesn't send yours. While the handover is offered or pending, the queueing strategy is fixed to **Append**. If you saved a choice to jump or bypass the queue, Reviewable keeps it for the next time you queue the merge directly from Reviewable, though jumping is never available for a pull request in one of GitHub's [stacks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/working-with-stacked-pull-requests), handover or not: GitHub takes a stack into the queue whole, with no way to ask for the front of it.

::: tip
Review completion holds an auto-merge back only where Reviewable's [commit status](admincenter.md#review-status-in-github-pr) `code-review/reviewable` is a required check on the target branch in GitHub. Without it, GitHub merges as soon as its own requirements are met, regardless of what the review says.
:::

## Status bar and sidebar {#review-toolbar}

The review page has two persistent navigation areas: a status bar across the top, and a sidebar on the right.

![reviewable top toolbar right](images/top_and_sidebar.png){width=500}

On the top-left of the status bar you'll find the bunny icon.  Click it to display the standard Reviewable header with shortcuts to **Reviews**, **Admin Center**, **Support**, your GitHub username/avatar for accessing the [**Account Settings**](accountsettings#account-settings) dropdown, and a **sign out** button.

![reviewable top toolbar shortcut menu](images/toptoolbar_shortcuts.png)

At the top right of the status bar you'll always see a **Publish** or **Merge** button, depending on the review's state. When there are items needing your attention, a **Next** <i class="forward icon"></i> button takes you to the next one; authors' files are included once they [start self-reviewing or are designated as reviewers](#user-roles). Note that if you have drafts pending, you'll always see the **Publish** button even if the pull request is otherwise mergeable.

The sidebar holds the core review indicators and shortcuts to the corresponding panels.  By default it sits on the right side of the page, but you can resize it by dragging or double-clicking its edge.  You can also click the <i class="pivot icon"></i> icon in the bottom-right corner of the page to toggle between vertical and horizontal modes.  In horizontal mode, click the <i class="sidebar icon"></i> icon to minimize it entirely.  The last size, placement and collapsed state of the sidebar are remembered _across reviews_ and separately for different screen sizes, so Reviewable can automatically keep separate sidebar preferences for screens of different sizes, including different monitors and mobile devices.

![reviewable disposition demo](images/sidebar.gif)

::: tip
If you spend a lot of time in large reviews or have limited screen space, it's often worth setting up [custom key bindings](accountsettings#custom-key-bindings) for a few of the sidebar commands.  Being able to expand or rotate the sidebar without moving the mouse can make navigation between files and reviews much easier.
:::

We'll now look at the sidebar items from top to bottom.

### Information panels <i class="pull request icon"></i> <i class="participants icon"></i> <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACQAAAAjCAYAAAD8BaggAAAACXBIWXMAABJ0AAASdAHeZh94AAAAB3RJTUUH6QkeFTkn8Sr7fQAAAThJREFUWIXVmMsVgyAQRQdOKksDNmAHLu3AfbpIAzRgBxZjBWST50Hi4AwKmrvLj7m8kfEY472nO/HI+VE79qtdvJ8vQ0TknFveb5rGFBeKRUJCmfi1Rk4klBKRADmJWFLoqEiMc87vSdlaMiBubcymUCkZkJL6ESotAzgptmVXsRKqlQ4Rf+KWU1ZLJhRBTQzWlVAuWAyFUhcsvpPavMG9TJNQuCOOeFLP80zdNBARbdbBmlYrI+WbhkEq3TR4TiZE3TJJOoGUerO3OfYQVwlp0snlNgmB/xaqMTyLJpQz29RCpVOyRPrTI5HKFc9uGVewHXuvlTnt5lqifUtCNYaehMvnUByETX1YW4ZoI6GrW7fZshpSXA32GioplVrb7P0dc+bRlmxyVwgcFZMmLhYCZz8MHBYqzQeJRaobgpr7tgAAAABJRU5ErkJggg==" alt="" class="icon-img"> {#information-panels}

The first three items link to the corresponding panels: <i class="pull request icon"></i> [pull request details](#pull-request-details), <i class="participants icon"></i> [participants](#participants), and <img src="/images/donut_chart_icon.png" alt="Donut chart icon" class="icon-img"> [checks](#checks).  The pull request item's icon reflects the current state (draft, open, merged or closed) and will additionally have a "merged" or "closed" stamp next to it if the pull request is no longer open.  The participants icon will show a red pointing hand next to it if the review is waiting on you.  The checks item donut chart conveniently summarizes the current state of status checks on the pull request.  Clicking any of these items will scroll you to the corresponding panel, or open it in full-screen mode if it has been collapsed.

### Diffs <i class="diff icon"></i> {#diffs}

This sidebar item summarizes the changes you're currently looking at and links to the [diff controls](files#diff-controls) panel.  When the sidebar is docked, the revision label indicates the revision that is the current right diff bound for all files (<span class="grey label">r3</span> for example), or `r??` if it's a mix.  When the sidebar is expanded, both diff bounds are displayed.  A <i class="no diffs icon"></i> icon is displayed when there are no changes to show.  If the label is <span class="red label">red</span>, then you have reviewed all files in your current diff but there are more unreviewed revisions that remain. Click to open the diff controls panel, then click **Show Unreviewed Diffs** or adjust the diff bounds manually yourself.

### Counters <span class="grey label header">1</span> <span class="red label header">2</span> <span class='grey label deferred header'>3</span> {#counters}

Some of the sidebar items have counters next to them. <span class="red label">Red</span> counters indicate that you must address the given number of items to advance the review.  <span class="grey label">Grey</span> counters indicate that other participants must address the given number of items, but you're in the clear. Grey counters with a <span class='grey label deferred'>red stripe</span> indicate that you've [deferred](#deferring-a-review) reviewing files or responding to conversations until others have acted, but otherwise work just like the <span class='grey label'>grey</span> ones.

Authors designated as reviewers by the completion condition get a normal review counter for
that work. Other authors see a grey counter of shared unreviewed files. A
<span class="ui grey file-counter label">red&nbsp;dot<span class="self-review disc"></span></span>
can appear on either counter when the author has files left to self-review. It clears when the
author finishes self-reviewing or all files are sufficiently reviewed. You can
[hide self-review markers](tips.md#hide-self-review-markers).

::: tip
The counters take into account your unsent drafts, so somebody else may see different numbers on the same review.
:::

### File matrix <i class="files icon"></i> {#file-matrix}

The file matrix displays a history matrix showing all files and revisions.  When the sidebar is docked, clicking the <i class="files icon"></i> icon opens it in full-screen mode.  When the sidebar is expanded, the same view is available in the **Files** tab, and you can click the <i class="maximize icon"></i> icon next to the tab name to open it in full-screen mode.  If the matrix is wider than the available space, you can scroll it left and right (`shift+scroll`) or open it in full-screen to see all the revisions and the delta stats off to the right.

The **files counter** displays the number of files that remain to be reviewed at the current diff bounds, either <span class="red label">by you</span> or <span class="grey label">by others</span>. Click the <i class="forward icon"></i> icon to cycle between these files (default keyboard shortcut: `n`).  You're free to disregard these suggestions, of course, but if you find yourself doing so often then you may want to check the [review style settings](files#review-style) in the commits file, change your [review overlap strategy](files#show-default-diffs-to-review), or customize your [review completion condition](admincenter.md#completion-condition), which also controls the per-file reviewed state.

::: tip
If you can’t get things to work the way you want, have a look at [issue #404](https://github.com/Reviewable/Reviewable/issues/404) for a more thorough exploration of “to review” semantics and suggestions for alternative command bindings.
:::

### Discussion matrix <i class="discussions icon"></i> {#discussions}

The discussion matrix shows the review's discussions grouped by **To reply**, **Unresolved**, and **Resolved**.  Each entry shows the initial comment of the discussion, or a locally generated summary with no double-quote icon.

![discussion matrix](images/discussion_matrix_1.png){width=600}

::: tip
Discussion summaries can only be generated by browsers that support built-in AI such as [Chrome](https://developer.chrome.com/docs/ai/built-in). Once generated, they are shown to all reviewers regardless of browser support.
:::

The number of comments in a discussion is shown on the top-left corner next to the avatar of the first commenter.  A green drafts icon <i class="green drafts icon "></i> indicates you have a draft pending in the discussion.  The discussion participants and their current dispositions are shown on the right, making it easy to triage a busy review without losing your place.

When the sidebar is docked, clicking the <i class="discussions icon"></i> icon opens the discussion matrix in full-screen mode.  When the sidebar is expanded, the same view is available in the **Discussions** tab, and you can click the <i class="maximize icon"></i> icon next to the tab name to open it in full-screen mode.

The **discussions counter** displays the number of discussions that are waiting for your <span class="red label">reply</span> or that are <span class="grey label">unresolved</span>.  Click the <i class="forward icon"></i> icon underneath the item to cycle between these discussions (default keyboard shortcuts: `j` for next unreplied, `⇧J` for next unresolved).

::: tip
The main review discussion <i class= "main discussion icon"/> is always considered resolved.
:::

### Drafts <i class="drafts icon"></i> {#drafts}
The drafts counter displays the total number of drafts you have pending, including those with a <i class="pondering disposition icon"></i> pondering disposition. It also turns red if you have any buffered state changes such as review marks, disposition changes, or acknowledgements. Hovering over the counter shows the number of drafts *excluding* those with a pondering disposition, along with a breakdown of buffered state changes. Click on the draft icon <i class="drafts icon"></i> to go to the conclusion panel, or click the <i class="forward icon"></i> icon underneath to cycle through your draft discussions. You can publish all of your drafts and other buffered changes by clicking the Publish button.

## Pull request details <i class="pull request icon"></i> {#pull-request-details}

The pull request panel appears at the very top of the review page. It shows key information about the pull request:

![reviewable pull request panel](images/pull_request_1.png)

The top section shows the pull request's author (that you can hover over for details), the pull request's title, and the _repository and pull request number_ which link to the pull request page on GitHub.

Next comes a line with some technical details about the pull request:
- The _number of commits and revisions_, which links to the [virtual commits file](files#revision-commits) for full details.  Each revision is an automatic, unmodifiable capture of one or more commits.  If there are tentative _provisional revisions_ that may still change up to the point at which someone begins reviewing it they'll be counted separately.  (The intent behind provisional revisions is to permit the PR author to self-review the changes and push fixes without polluting the revision list.)
- The _source (head) branch name_, which links to the corresponding branch on GitHub.  You can click the adjacent copy button to copy the source branch name, e.g., to check it out locally.
- The _target (base) branch name_, which links to the corresponding branch on GitHub.  You can click the adjacent edit button to change the target branch for the pull request, if you have the necessary permissions.
- A timestamp noting the date and time when the Pull Request was opened. Hover over this to see the full date, time, and timezone.

::: tip
If the pull request is in a [draft state](https://github.blog/news-insights/product-news/introducing-draft-pull-requests/), then the pull request panel name will display "DRAFT" next to it, and its sidebar icon will change to a red pencil.  You can change the status to "Ready for review" at the bottom of the Pull request panel.
:::

Below that you'll see lines listing the _labels_ and _milestone_ for the pull request, if any.  Unlike on GitHub, you cannot edit these directly; instead, you'll need to use [_directives_](discussions#inline-directives) such as `+label` or `-reviewer:@username`.  You can add these directives to any comment, but the pull request panel includes a field (indicated by the <i class="command icon"/>&nbsp;icon) that lets you do so on the spot. The contents of this field will be automatically appended to your main review comment. You can also send and apply it independently using the adjacent <i class="basic send icon"></i> button.

::: tip
You can enter anything into the command field, not just directives.  This can be particularly useful for sending `/` bot commands as many bots don't correctly parse commands embedded in published reviews.
:::

Lastly, you’ll see the pull request’s description. If it’s long, it becomes collapsible using the arrow to the left of the field. The same applies to the pull request details and labels section above.

## Participants <i class="participants icon"></i> {#participants}

The participants panel lets you quickly track the status of each individual that is involved in the review. Every information cell has contextual help with more details on its contents.

You can sort participants by each category using the <i class="icon sort"></i>&nbsp;button.  You can copy all usernames, or a subset of sorted usernames, by clicking the <i class="icon clone"></i>&nbsp;button. If [Slack integration](admincenter#slack-integration) has been configured, you can switch between showing/copying GitHub usernames and Slack handles using the <i class="github icon"></i>&nbsp;GitHub and <i class="slack icon"></i>&nbsp;Slack icons respectively.  Clicking a username will reveal GitHub and Slack organization links.

![reviewable review participants panel](images/participants_panel_1.png){width=600}

For each participant the following information is provided:

Icon | Participant is:
:----:|---------
<i class="icon waiting on"></i>&nbsp;| is **responsible for the next step** of this review.
<i class="icon waiting on circular no data"></i>&nbsp;| is **not being waited on** in the review.
<i class="icon sanction approved"></i>&nbsp;| has **approved the pull request**.
<i class="icon sanction blocked"></i>&nbsp;| has **requested changes** to the pull request.
<img src="./images/lgtm.png" style="max-width: 3em;"/> | says 'Everything **looks good to me**!'
<i class="icon disposition blocking"></i>&nbsp;| is **blocking a discussion** in the review.
<i class="icon participant status circular no data"></i>&nbsp;| has **no approval-related status**.
<i class="icon author"></i>&nbsp;| is an **author of the pull request**.
<i class="icon reviewer"></i>&nbsp;| is a **reviewer**.
<i class="icon review requested"></i>&nbsp;| is a **requested reviewer** active in the review.
<i class="icon review requested inactive"></i>&nbsp;| is a **requested reviewer** not yet active in the review.
<i class="icon mentionee"></i>&nbsp;| has only been **@-mentioned** in a discussion.
<i class="icon passive"></i>&nbsp;| is **not directly participating** in the review.
<i class="icon assignee left"></i>&nbsp;<i class="icon assignee right"></i>&nbsp;| is **assigned to this pull request**.
<i class="icon commit"></i>&nbsp;|  has either **authored or submitted a commit** in this pull request.
<i class="icon commit circular no data"></i>&nbsp;| was **not involved with commits** in this pull request.
<i class="icon active circular no data"></i>&nbsp;| is **not yet active in the review**.
<i class="icon drafts"></i>&nbsp;| has **pending comments drafted** that are not yet published.
<i class="icon drafts circular no data"></i>&nbsp;| has **no pending drafts**.
<i class="icon comments circular no data"></i>&nbsp;| is **not engaged in any discussions**.

::: tip
If a name is _crossed out_ then that user is not a collaborator on the repository and doesn't have access to the review.
:::

### Waiting on

Reviewable keeps track of which participants are needed to move a review forward and marks them as "waiting on" with a <i class="icon waiting on"></i>&nbsp;pointing hand.  The list is roughly the union of the following:
- All participants involved in unresolved discussions that are [unreplied](discussions.md#unreplied-discussions) for them.
- All participants who most recently marked as reviewed a file that is not reviewed at the latest revision.
- All requested reviewers, or if none then all assigned users, or if none and there are files with no previous reviewers or discussions with no participants besides the pull request's author then all reviewers.

However, if a user deferred by publishing a review when some files or discussions were still unreviewed or unreplied, then they'll be removed from consideration for the waited-on list until the review's state changes.  Finally, if all files and discussions in the review have been engaged with but the list of waited-on users is still empty, Reviewable will default to the pull request's author.  (This happens most often when a review has been completed and the pull request is ready to merge.)

You can see the algorithm above written out as code [here](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/pending_reviewers.js) and [customize it](admincenter.md#pendingreviewers) to better fit your workflow.

### Actions

Each participant has a menu of actions:

![participant action menu](images/participants_panel_2.png){width=250px}

The specifics contents of the menu depend on the participant's status and your permissions, but may include:
- A link to the user's GitHub profile.
- **Dismiss from all discussions**, which will dismiss the participant from all unresolved discussions they are engaged in. You can undo this action until you publish.

## Checks <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACQAAAAjCAYAAAD8BaggAAAACXBIWXMAABJ0AAASdAHeZh94AAAAB3RJTUUH6QkeFTkn8Sr7fQAAAThJREFUWIXVmMsVgyAQRQdOKksDNmAHLu3AfbpIAzRgBxZjBWST50Hi4AwKmrvLj7m8kfEY472nO/HI+VE79qtdvJ8vQ0TknFveb5rGFBeKRUJCmfi1Rk4klBKRADmJWFLoqEiMc87vSdlaMiBubcymUCkZkJL6ESotAzgptmVXsRKqlQ4Rf+KWU1ZLJhRBTQzWlVAuWAyFUhcsvpPavMG9TJNQuCOOeFLP80zdNBARbdbBmlYrI+WbhkEq3TR4TiZE3TJJOoGUerO3OfYQVwlp0snlNgmB/xaqMTyLJpQz29RCpVOyRPrTI5HKFc9uGVewHXuvlTnt5lqifUtCNYaehMvnUByETX1YW4ZoI6GrW7fZshpSXA32GioplVrb7P0dc+bRlmxyVwgcFZMmLhYCZz8MHBYqzQeJRaobgpr7tgAAAABJRU5ErkJggg==" alt="" class="icon-img"> {#checks}

The checks panel tracks the current condition of GitHub's CI commit statuses and checks, mergeability, and review completion.

The donut chart icon in the header summarizes the relative proportion of <span class="green label">successful</span>, <span class="grey label">pending</span>, and <span class="orange label">optional</span> or <span class="red label">required</span> error / failure states.

The checks are grouped into required, optional and successful sections (with the latter being collapsed by default) and sorted alphabetically within each section:

![reviewable checks](images/checks_1.png)

The state icons have the following meanings:

| Icon | Meaning |
| ---- | ------- |
| <i class="status check success icon"></i> | Check successful |
| <i class="status check pending icon"></i> | Check pending |
| <i class="status check missing icon"></i> | Required check missing |
| <i class="status check inprogress icon"></i> | Work in progress, action required to advance |
| <i class="status check failure icon"></i> | Check failed |
| <i class="status check error icon"></i> | There was an error running the check |

Two checks have special actions associated with them:
- If your pull request branch is behind the target branch, you can **merge** the target branch into your pull request or **rebase** onto the target branch using the button, next to the mergeability status.  (Repository administrators can disable this feature in a custom [review completion condition](admincenter.md#condition-output), if desired.)
- If you are a repository administrator and are not using [file-based repository settings](admincenter.md#file-based-settings),the **customize** button will take you to the [custom review completion condition](admincenter.md#completion-condition) editor in the repository's settings.

## Keyboard shortcuts

There are a number of keyboard shortcuts available to power your way through a review. Type `?` to display a popup that lists the current bindings, or `/` to [filter files](files.md#filtering-files). Learn how to modify the available commands and the corresponding keyboard shortcuts in the [Custom key bindings](accountsettings.md#custom-key-bindings) section.

![reviewable keyboard shortcuts](images/keyboard_shortcuts.png)
