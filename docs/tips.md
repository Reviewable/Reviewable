# Tips and Tricks

## Articles

Here are some articles and blog posts on code reviews that we found worth reading:
- [How to Make Your Code Reviewer Fall in Love with You](https://mtlynch.io/code-review-love/)
- [How to use Reviewable's Publish on Push feature](https://www.reviewable.io/blog/publish-on-next-push-is-finally-here/)
- [Getting the most out of the sidebar](https://www.reviewable.io/blog/introducing-the-long-awaited-sidebar/)
- [Reviewable MCP server & agent workflows](https://www.reviewable.io/blog/we-built-an-mcp-server/)

Check out the [Reviewable Blog](https://www.reviewable.io/blog/) for more walkthroughs, configuration guides, changelogs, and best practices.

## Videos
Here's [a walkthrough](https://www.youtube.com/watch?v=w3cgXBD7ErQ) of a real code review where we kibbitz and offer tips on using Reviewable.  We also have a [collection](https://www.youtube.com/channel/UCosLEhkOCx39oEPS9gaF0Gw/) of tips in screencast format if that's what you prefer.

## Visual tweaks

To keep things clean and simple, Reviewable doesn't expose many UI customization settings in the UI.  Besides the [visual tweaks](accountsettings.md#visual-tweaks) section in the [account settings](accountsettings.md#account-settings) dropdown, you can also inject a [custom stylesheet](accountsettings.md#custom-stylesheet) to override styling on a wide range of elements.  Below are some commonly requested examples.

::: tip
The examples below are sourced from https://experiments.reviewable.io, which can generate a stylesheet for selected UI tweaks that you can copy or reference by URL.
:::

### Hide self-review markers

Choose **Hide self-review markers** in [UI experiments](https://experiments.reviewable.io), then paste the generated URL into [Custom stylesheet URL](accountsettings.md#custom-stylesheet). This hides self-review <span class="ui grey file-counter label">dots<span class="self-review disc"></span></span> in review buttons, revision cells, and sidebar/dashboard file counters without changing self-review behavior.

### Line numbers

Reviewable doesn't show line numbers in the diff for a number of reasons &mdash; there's a long discussion in [issue #147](https://github.com/Reviewable/Reviewable/issues/147).  The snippet below overrides this.  It's not perfect but it should work in the vast majority of cases:

<<< @/tweaks.css#show-line-numbers{css}

If you don't need to tweak these styles, just paste `https://gist.githack.com/pkaminski/4fd7c7b9014856de32bb43f84a396772/raw/line_numbers.css` into the custom stylesheet field.

::: danger
**Be careful** though: by changing the layout in this way, Reviewable won't be able to automatically pick a diff width that fits your window so you'll need to [control it manually](files.md#diff-layout).
:::

### Diff line background

When in side-by-side diff mode, Reviewable doesn't highlight the whole line &mdash; just the deltas.  If you'd prefer the full line to also be highlighted like in unified diff mode, you can use these styles:

<<< @/tweaks.css#highlight-whole-diff-line{css}

Or just use this link:  `https://rawgit.com/pkaminski/2922da3d58f76a8ed7bf/raw/highlight_lines_in_two_columns.css`.

### Code Coverage Bars

If you have Reviewable set up to [show code coverage bars](admincenter.md#code-coverage) in your diffs, you can customize the bar colors by setting these css properties in your customization stylesheet:

<<< @/tweaks.css#code-coverage-default{css}

A darker example:

<<< @/tweaks.css#code-coverage-darker{css}

### Victory bunny

Don't like the merge bunny?  Turn it off like this:

<<< @/tweaks.css#no-merge-bunny{css}

### Removing wavy lines on collapsed regions

Want to turn the wavy lines off to simplify how collapsed diff regions look? This snippet will do the trick:

<<< @/tweaks.css#no-collapsed-region-wavy-lines{css}

You can also use this link: `https://rawcdn.githack.com/earlAchromatic/reviewable-custom-styles/6e35f21b6fa3d3978a4ae5f8ba0f23e2d5d6a475/no-wave.css`

### Watermarks

You can make the watermarks that show up in the background of the pull request panel and some comments more prominent.  For example, to make the draft pull request watermark easier to spot:

<<< @/tweaks.css#prominent-draft-pull-request-watermark{css}

The available watermark classes are:
```
.pull.request.draft.watermark
.pull.request.queued.watermark
.pull.request.merged.watermark
.pull.request.closed.watermark
.draft.comment.watermark
```

### Accessibility

If you have accessibility needs and don't see a tweak here that helps, please reach out to us at [support@reviewable.io](mailto:support@reviewable.io).

## Reviewing stacks of dependent changes

If you're struggling to manage and review a long chain or stack of dependent GitHub pull requests, especially when one rebase forces updates across many PRs, there are two strategies worth trying:

**Review each commit separately.**  Put the whole sequence of commits in one pull request, then switch the [review style](files.md#review-style) to **Review each commit separately**.  Reviewable will map each commit to its own revision, allowing for more granular reviews.  GitHub still treats it as a single pull request, merging all commits at once when the review is complete.

**Stacked PRs with `spr`.**  You can use a tool like [`spr`](https://github.com/ejoffe/spr) to manage your commit stack.  It creates one PR per commit and keeps the stack up-to-date as commits are amended, deleted, or inserted.  It also adds a stack map of the dependency order to the PR description.  Reviewable detects the use of `spr` and adapts its UI to make stacked reviews more convenient by including links to relevant reviews in the top review discussion and properly updating review states to reflect the stack's merge status.

::: tip
Other tools that list the stack in each pull request's description can be configured with the [stacking tools](admincenter.md#stacking-tools) setting.
:::

## Skipping vendored dependencies

Depending on your package manager, you may sometimes need to commit dependency source code into your repository but don't necessarily want to review updates to those hundreds or thousands of files every time you update.  Reviewable automatically identifies and groups many vendored files, and offers a few helpful features for this situation, from least to most invasive:

1. [Suppress diffs](files.md#diff-suppression-and-file-type) for vendored files via `.gitattributes`.
2. Use a custom review completion condition to [identify files as vendored](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/identify_vendored_files.js) in the file matrix, which will allow you to mark them all as reviewed with one click.
3. Use a custom review completion condition to preemptively [treat all such files as reviewed](admincenter.md#files).  This is the nuclear option and should work by itself, or you can combine it with the previous options for more flexibility.

## Testing completion conditions

If you would like to test a completion condition independently of a repo, you can use the [completion condition playground](https://reviewable.io/playground).  This allows you to test a completion script against any PR or Reviewable review by entering a GitHub PR URL, a Reviewable review URL, or a shortcut in the form `owner/repo#pr` in the **PR** box on the top-right of the page.  Once the review state loads, you can edit it to test different variations of the review.

This is the same playground found in the [**repository settings**](admincenter.md#repo-settings) page in the Admin center.

## Ignore comments by bots

When a user posts a comment (whether via Reviewable or GiHub), we automatically snapshot all revisions to ensure that the comment's context is preserved.  This can get messy if, for example, you push many commits before asking for a review and a bot (such as a CI bot) is posting comments as you go, resulting in dozens of snapshotted revisions by the time you invite a reviewer.

To avoid this situation, Reviewable attempts to detect whether a comment was posted by a bot and avoids snapshotting revisions in that case.  We detect bots by checking whether the username ends with `[bot]` (for GitHub app bots) or `-bot`, or the display name ends with `(bot)`.  Changing a bot's username can be tricky, but it should be easy to append `(bot)` to its name since that oughtn't be referenced anywhere.

## Easy local revision checkout

### TLDR

```sh
git fetch origin refs/reviewable/pr756/r6
git checkout FETCH_HEAD
```

### Explanation

Reviewable stores references to commits associated with each revision on Github.
This has a handy side effect of making it easy to checkout a local copy of any revision from any Reviewable pull request.

This can be done in two steps.

1. Get a reference to the pull request or revision of interest.
2. Checkout or make use of that reference.

#### 1. Get the revision reference

If your prId were `756` and your desired revision were `6` as in the image above, you would store revision reference in `.git/FETCH_HEAD` constant using:

```sh
git fetch origin refs/reviewable/pr756/r6
```

Note that the format of the reviewable refs as shown above is `refs/reviewable/pr${prId}/r${revisionId}` .

The ids `prId` and `revisionId` are available by inspection on the reviewable.io. review page:

![crop from review page showing prId of 756 and revisionId of 6](images/tips_1_prId.png)

::: tip
You can also explore the references using the git client, by typing a reference name partially, as in `git fetch origin refs/reviewable/`, and then use tab completion to get your options.
:::

#### 2. Use the revision reference

After saving the FETCH_HEAD reference as described above, you can use it as you see fit.

For example, check out the revision code using:

```sh
git checkout FETCH_HEAD
```

or glance at the log using:

```sh
git log -n 1 --oneline FETCH_HEAD
```

## Set diff bounds via the review URL

You can set specific diff bounds when opening a review.  This can be useful when you want reviewers to see all changes across all revisions regardless of prior reviews (for example, during a final review).

Add `#rMM..rNN` to the end of a review URL to apply those diff bounds across all files on load. For example:
```text
https://reviewable.io/reviews/org/repo/123#r3..r5
```

You can also use the special tokens `base` and `last`. For example, `#base..last` forces a full diff, regardless of the reviewer’s personal preferences.

::: tip
When diff bounds are specified in the URL, Reviewable temporarily shows all files, regardless of the file's [review state](files.md#file-review-state) or the user's [review strategy](files.md#show-default-diffs-to-review), ensuring the requested diffs are fully visible.  If diff bounds are manually changed, any files that were previously hidden are hidden again, reverting the view to its normal state.
:::

## Open Reviewable from a GitHub PR

You can create a browser bookmarklet to open the Reviewable review for the GitHub pull request you're currently viewing.  Simply create a new bookmark, then edit its URL to be one of the following:

Open Reviewable in the current tab:
```js
javascript:(function(){ window.location.href = window.location.href.replace('github.com', 'reviewable.io/reviews'); })();
```

Open Reviewable in a new tab:

```js
javascript:(function(){ window.open(window.location.href.replace('github.com', 'reviewable.io/reviews'), '_blank'); })();
```
