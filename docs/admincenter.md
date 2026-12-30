# Admin Center {#repositories}

The Admin Center lets you manage settings for all of your personal and organizational repositories.  From this page, you can connect Reviewable to GitHub repos, adjust connection settings, manage your Reviewable subscriptions (for which, please see the [next chapter](subscriptions.md)), and connect a Slack workspace to enable review notifications and sync Slack handles.

![reviewable repositories](images/admincenter_1.png)

Repositories are grouped by owner via the **Organization** dropdown near the top of the page.  If you don't see an organization of which you're a member, ensure that you click **Show all organizations** if it's there.  If the organization is still missing, check whether you need to [request approval for Reviewable](https://help.github.com/articles/requesting-organization-approval-for-oauth-apps/) from your organization owners.

## Security concerns

Reviewable will never store your source code on its servers. Each session will fetch the code directly from GitHub into the browser over a secure HTTPS connection. For transparency, here’s a non-exhaustive list of the kinds of data stored on Reviewable's servers:

* Comments, including drafts.
* Pull request metadata, such as filenames, and commit and file SHAs.
* Basic account data, such as ID, username, and email address.
* The OAuth access token that you authorized (encrypted for extra security).
* Repo permissions and organization memberships.
* Settings for all levels: organization, repository, user, and review.
* Basic subscription information (payment details are stored on Stripe).
* Issue titles, commit messages, and GitHub branch protection settings are cached and flushed regularly.

Access is controlled by a set of standalone security rules that are enforced directly by the database. Access permissions are inherited from GitHub and rechecked every 15 minutes to 2 hours, depending on the permission's power. All data is always transmitted across secure connections.

The access token remains encrypted at rest with a key known only to Reviewable servers, and used only to access GitHub on your behalf. Unless you grant explicit written authorization, Reviewable staff will never use the token to access your repository contents or mutate data.  When debugging an issue tied to your account, we may use it to make harmless read-only metadata requests.

Reviewable does need write permissions for your repos.  See the [GitHub authorizations](registration.md#github-authorizations) section for a full explanation.

Because Reviewable is an OAuth app, the [commit statuses](#review-status-in-github-pr) it posts on pull requests cannot be authenticated and could be posted by any user or app with status write permissions under the same context.  This could let someone bypass branch protection settings by faking a "review complete" status.  If this is a concern in your environment, you may wish to exercise discretion in granting such permissions to users or apps, or institute an audit process that checks whether the statuses' author is the same user who connected the repository to Reviewable.

<details>
  <summary>Reviewable listens to all webhooks to make it easy to add new features.  Expand this paragraph to see a list of the webhooks we currently make use of.</summary>

  - `pull_request`: the main event that notifies us of new and updated pull requests so that we can sync the corresponding review.
  - `push`: notifies us of branch pushes so that we can recheck the pull request's mergeability status, trigger publish on push, update [file-based master repository settings](#applying-a-settings-yaml-file-to-multiple-repositories), and run the completion condition for pull requests that enter the merge queue.
  - `issue_comment`, `pull_request_review`, `pull_request_review_comment`, `pull_request_review_thread`: notifies us of comments and reviews that originate on GitHub, so we can sync comment content & status and review approval status.
  - `status`, `check_run`, `workflow_job`: notifies us of updates to checks, so we can list them in the Checks panel and trigger your custom review completion condition.
  - `branch_protection_rule`: notifies us of changes to brach protection rules so that we can more accurately tell you why a pull request doesn't satisfy them in the Checks panel.
  - `repository`: notifies us of newly created repository so that we can [auto-connect](#current-and-future) them if so configured.
  - `issues`: notifies us of updates to issues so we can keep the autocompletion list in sync.
  - `milestone`, `label`, `member`: notifies us of various repository-level changes so that we can proactively update our caches.
  - `organization`, `team`, `membership`: notifies us of various organizational changes so that we can proactively update our caches.
</details>

Under no circumstances will we disclose any of your private information to other parties beyond what's needed to provide our service — please see our [terms of service](https://github.com/Reviewable/Reviewable/blob/master/legal/terms.md) and [privacy policy](https://github.com/Reviewable/Reviewable/blob/master/legal/privacy.md) for the legal details.

If you need more details about our security architecture or have any other concerns we can address, please contact us at [support@reviewable.io](mailto:support@reviewable.io).

## Connecting repositories

The toggle next to each repository name indicates its connection status. While a repo is connected, Reviewable automatically creates a review for any open PR and inserts a link to the review into the PR description on GitHub.

![reviewable repository connection toggles](images/repositories_1.png){width=540}

The toggle's color reflects the state of the connection:

* **Gray (off)** — The repo is disconnected. Reviewable will not automatically create reviews for this repo, but it is possible to initiate a review from the [Reviews dashboard](dashboard.md#open-review).
* **<span class="text-green">Green</span>** — The repo is connected and healthy. Reviewable will automatically create and update reviews for all open PRs and insert a link to the review into the PR description.  (You can customize this latter behavior in the [repo settings](#repo-settings), but must do so _before_ connecting the repo!)
* **<span class="text-red">Red</span>** — The repo was connected, but the connection is now broken. Look for the error message on this page. Though some reviews may be created under this condition, it is necessary to fix the problem to ensure all reviews function properly.

You must have repo admin permissions to connect or disconnect a repo. Connecting to a private organizational repo may cause you to automatically begin the 30-day free trial.

It is entirely safe to connect or disconnect a repo at any time without risk of data loss. After a review is created, it will not be affected by this toggle.

::: tip
If you previously connected repos, but later revoked the authorization for Reviewable, you will need to re-authorize access to maintain the connection. You will see messages at the top of the repo page that prompt you to take action.
:::

::: danger
If a user has connected a repo but later leaves an organization, another admin will need to toggle the repo off and then on again to assume control of the connection.  Reviewable will send a warning email to the original connector if it detects this situation.  To avoid this, **we recommend creating a dedicated "service account" user to assume control over connections.**
:::

Each connected repository will have an "N open reviews" link under it that will take you to a repository-specific [reviews dashboard](dashboard.md).

### Filtering repositories

You can filter repositories by name or connection status in the field above the list.  Text matches any part of a name, or an abbreviation such as `ac` for `app-client`, and the best matches are listed first.  You can also use the predicates `+admin`, `+connected`, `+broken`, `+disconnected`, and `+repo:text` for a literal substring match.  Prefix a predicate with `-` to exclude it, such as `-broken`.  The [query syntax](files.md#filtering-files) is shared with the file and discussion matrices.  You can also combine predicates with commas, such as `+connected,broken`.

The **repositories**, **connected**, **broken**, and **disconnected** links next to the field count the repositories matching the rest of the query.  Clicking one sets the status predicate in the filter, or removes it for **repositories**.  While the list is still loading, the counts end in "+" since more repositories may match.  Connection status isn't available to outside collaborators, so they won't see the counts.

![reviewable repository filter](images/repositories_4.png){width=450}

The filter defaults to `+admin`, which lists only the repositories whose connection you can manage.  Remove it to see every repository.

::: tip
The list shows up to 200 repositories, so refine the filter to find the rest.  If a note says some connected or broken repositories couldn't be matched with GitHub, the counts and status filters may leave those out.
:::

### Connect all current and future repos {#current-and-future}

The **Automatically connect** row above the repository list holds the toggles that connect repos without flipping each one by hand.  When turned on by an organization owner, the **all current and future repos** toggle will connect Reviewable to all current _and future_ repos in this organization and automatically create reviews for those repos. Reviewable will not connect any repos that were previously manually toggled off.

![reviewable automatically connect toggles](images/repositories_2.png){width=450}

::: danger
You may wish to confirm the [settings](#repo-settings) of current repos and designate a [master repository](#applying-a-settings-yaml-file-to-multiple-repositories) for organization-wide settings before you turn on this feature.  By default, Reviewable will insert a link into all open PRs in all repos unless you've changed this setting beforehand.
:::

### Create reviews for your own PRs

Reviewable can create reviews for all PRs that you author across all repos.  These additional toggles can be found by selecting your username in the **Organization** dropdown.  If the **my PRs in any public repo** toggle is on, Reviewable will regularly scan your public PRs and create reviews for them (inserting a link into the PR), covering all of your open source contributions.

![reviewable connecting PRs from repositories](images/repositories_3.png){width=450}

The same applies to private PRs for the **my PRs in any private repo** toggle, which gives you the flexibility to have only a subset of users in a private repo use Reviewable.

::: danger
The **my PRs in any private repo** setting is a legacy feature that may get removed in the future, since it was mainly used to constrain the set of contributors to avoid going over quota, and this can now be specified directly in a [subscription's configuration](subscriptions.md#team-constraints).  It will only work if the relevant repo has an active subscription at the time the PR is created and won't backfill if a subscription is created later.
:::

### Reviews in connected vs unconnected repos

When you connect a repo, you get links to the reviews from all PRs in that repo and immediate updates whenever anything changes in GitHub.

By contrast, Reviewable doesn't get write access to the repo if you individually connect all your own PRs or create ad-hoc reviews via the dashboard. There are some disadvantages to this approach:

* New commits, GitHub comments, labels, and the PR assignee don't immediately sync with the review, but will only synchronize after somebody loads the review. The dashboard will display stale information for such reviews. Comments posted in Reviewable will propagate immediately.
* Assignee and label directives in GitHub and emailed comments won't apply until a user loads the review.
* Review status checks won't post to the PR, since Reviewable isn't subscribed to repo events and unable to make timely updates.
* Reviewable may not be able to reliably detect and apply your branch protection settings in its UI. (The branch protection settings will be enforced by GitHub no matter what, though, so this is safe but potentially confusing.)
* It may not be possible for Reviewable to pin revision commits, so if you use `git rebase` and `git push --force`, some of them may get garbage collected and will no longer be accessible in the review. They'll usually get pinned when the reviewer (with push authority) accesses the review.
* [Publish on push](reviews.md#publish-on-push) will be unavailable.
* `.gitattributes` properties injection into the custom review completion condition may not be available.

Though the differences above may seem minor, it's much more convenient and reliable to connect a repo directly.

::: tip
You may find it impractical to use Reviewable for all PRs, especially for small changes. While every PR from a connected repo will automatically display a button that links it to a Reviewable review, you can simply ignore it and conduct the review in GitHub. Reviewable will close the review when you close the PR.  However, if the PRs are in a private organizational repo, each review will count against your contributor maximum — whether you use it or not.
:::

## Slack integration

Reviewable can send review notifications to a connected Slack workspace via Direct Messages (DMs).  It can also show participants’ Slack handles and profile links in the participants panel. Reviewable will use the Slack profile listed under your GitHub profile's [Social accounts](https://docs.github.com/en/account-and-profile/tutorials/personalize-your-profile#adding-links-to-your-social-accounts).

To connect a Slack workspace to an organization, an organization owner who is also an admin of the Slack workspace must click the **Add to Slack** button in the Admin Center and complete the OAuth setup steps there.

Users in the connected organization can click the [**Slack DM**](accountsettings#review-notifications) toggle in the Account Settings dropdown to turn review notifications on and off.  When turned on, you can choose between having notifications delivered **instantly** or **daily** (batched) at a given time.

::: warning
If *review notifications* aren't available, one or more of the following requirements may not be satisfied:
* Your organization must be connected to a Slack workspace per the instructions above.
* The URL of your Slack profile from that workspace must be added to your [Social accounts](https://docs.github.com/en/account-and-profile/tutorials/personalize-your-profile#adding-links-to-your-social-accounts) in your GitHub profile.
* Slack handles and review notifications can take a while to sync with Reviewable. If you've just set this up, try waiting 15-30 minutes or so, then load a review in the relevant organization and check again.

If *review notifications* still aren't available, please contact us at [support@reviewable.io](mailto:support@reviewable.io).
:::

## Repository settings {#repo-settings}

Reviewable inherits most repository settings from GitHub, but some advanced features require their own configuration.

### Settings configuration strategies

Reviewable repository settings can either be managed from the [Admin Center](https://reviewable.io/admin) or through a configuration file in the `.reviewable` directory at the root of your repo.

#### Accessing repository settings in Reviewable {#accessing-repository-settings-with-the-gui}

From the Admin Center, click on a repository name to access the repository settings page.  This works whether the repo is connected or not.

![reviewable repo settings](images/repositories_6.png)

Click the **Apply** button at the top-right of the page to commit your changes for the repo.  Click the adjacent dropdown button to view a panel for specifying additional repos to apply these settings to (_all_ the settings will be overwritten, not just your current changes).  Click **Cancel** to discard any changes to the settings.

#### Storing repository settings using the `.reviewable` directory {#file-based-settings}

The `.reviewable` directory provides a file-based way to manage review settings within your project.

You can move your settings from the Repository Settings page to the `.reviewable` directory by clicking the **"Store settings in repo?"** link near the top of the repo settings page and following the provided instructions.

::: danger
In order to use the `.reviewable` settings directory, the repository needs to be [connected](#connecting-repositories). Otherwise, the `.reviewable` directory will be ignored.
:::

::: danger
Reviewable reads the contents of the `.reviewable` directory from the repository's default branch; this is your `main` or `master` branch unless changed on GitHub. The contents of other branches don't affect the repository settings until they get merged into the default branch.
:::

The `.reviewable` directory can contain a `settings.yaml` file and/or a [completion condition script](#completion-condition-script) (or more than one in case you're using repository-specific [overrides](#overrides)).

The `settings.yaml` file provides several options used to configure the settings for one or more of your repositories. Settings listed at the top level of this file are used as the default settings for the current repository.

[View an example `settings.yaml` file here](https://github.com/Reviewable/Reviewable/tree/master/examples/settings/settings.yaml).

::: tip
When the `settings.yaml` file is used for a repository, the repository settings page in Reviewable is hidden; a message will be displayed informing you that the settings for that repository are managed via the `settings.yaml` file.
:::

::: danger
If your `settings.yaml` file contains any invalid options, an error message will be displayed in the Admin Center.  Reviewable will continue using the last synced value for any invalid options. If the file itself is invalid, Reviewable will default to the last synced value for all settings and the [completion condition script](#completion-condition) if any. Local settings will override any invalid master settings.
:::

<a id="prototype-repo"></a>
#### Organization-wide settings using a master repository {#applying-a-settings-yaml-file-to-multiple-repositories}

You can designate a master repository to provide settings for all repositories in an organization (this does not include personal repositories).  Its exact behavior depends on how the master repository's settings are managed:

* If the master repository’s settings are [managed via the Admin Center](#accessing-repository-settings-with-the-gui), then those settings are used as a template for newly created repositories in the organization.
* If the master repository uses [file-based settings](#file-based-settings), then those settings apply to all repositories in the organization (with the exception of [overrides](#overrides)), including newly created repositories.

To choose a master repository for an organization, type its name into the **Master repository** field in the **Organization** section of the Admin Center and then click **Apply**.  Reviewable will mark the master repository with a star <i class="master repo icon"/> icon.

::: tip
You may add a local `settings.yaml` file in an individual repository to override settings from the master settings file.
:::

::: tip
This feature is particularly useful if you chose to connect [all current and future repos](#current-and-future).
:::

##### Overrides

In addition to configuring organization-wide settings using [master repositories](#applying-a-settings-yaml-file-to-multiple-repositories), you can define more targeted settings using an override in your master `settings.yaml` file. The overrides block applies specific settings to groups of repositories.

The overrides block has two fields:
* repositories — a list of repository names or fnmatch (glob) patterns.
* settings — the settings to apply to those repositories.

For example, to apply custom defaults to any repository whose name starts with dev or fire, you can add the following override to your master `settings.yaml`:

```yaml
default-review-style: one-per-commit
overrides:
  - repositories:
    - dev*
    - fire*
    settings:
      # All repositories with names that start with `dev` or `fire` will use "combined commits" for the `default-review-style` setting.
      default-review-style: combined-commits
```

Multiple repository groups and settings can be listed in an overrides block:

```yaml
overrides:
  - repositories:
    - dev*
    settings:
      default-review-style: one-per-commit
  - repositories:
    - fire*
    settings:
      default-review-style: combined-commits
```

::: danger
Overrides *replace* entire top-level settings (shallow merge) rather than merging nested fields.
If a setting contains multiple sub-options, you must specify all desired values in the override, as unspecified sub-fields are not inherited.
:::

Overrides in a master repository's `settings.yaml` file take precedence over the defaults defined elsewhere in the same file. An individual repository’s own `settings.yaml` file takes precedence over all master settings, even without using overrides.

Final settings resolve in this order (lowest to highest precedence):

1. Master base settings.
2. Master overrides.
3. Local base settings.
4. Local overrides (rarely used).

##### Finalizing master settings

If you wish to manage all repository settings in one central place without allowing the master settings to be overridden by local settings, you can set `final: true` in the master settings.  This causes any local settings files and completion condition scripts to be ignored.

### Available settings

A list of available settings follows, each describing the available options and how they appear in a `settings.yaml` file.   You can view an [example `settings.yaml` file here](https://github.com/Reviewable/Reviewable/tree/master/examples/settings/settings.yaml).

#### Reviewable badge

Choose *where* and *when* the Reviewable badge (link to the review) is inserted on a GitHub pull request.

::: tip
This setting looks a bit different on the Reviewable repo settings page, though the same logic applies to both. See [contextual help](index.md#help-on-using-reviewable) for an explanation of those options.
:::

```yaml
badge:
  # The default setting for `location` is `description-bottom`.
  location: description-bottom | description-top | comment | none
  # `commenter` is optional, and only available if `location` is `comment`.
  commenter: *
  # `when` is optional, defaults to 'created'.
  when: created | accessed | published | requested
```

`location` controls *where* the Reviewable badge appears on a PR. Options include:
* `description-top` / `description-bottom` — at the top or bottom of the PR's description.  This is convenient since the link will be in a consistent place. However, manual edits to the PR immediately after it's created will race, and might occasionally cause the edits to be lost.
* `comment` — in a new PR comment. Optionally specify who (`commenter`) should be the author of the comment (organization members with access to the repo only). Otherwise, this defaults to the repo connector or review visitor.
* `none` — no badges will be created (private repos only).

`when` controls *when* the badge is inserted.  By default, the badge is added when the review is created. If you have a current Reviewable subscription or trial, you may optionally choose when to show the badge. On the repo settings page, this is controlled via a checkbox and dropdown underneath the badge location setting.  Options include:
* `created` — show the badge once a PR has been created.
* `accessed` — show the badge once a review has been accessed for the first time. *(Appears as "visited" on the repo settings page.)*
* `published` — only show the badge once a review has been published.  *(Appears as "started" on the repo settings page.)*
* `requested` — only show the badge once a review has been requested. This excludes any PR that never left the draft status, since no review is requested for draft PRs.

::: tip
Changes here are retroactive (except that an existing description badge won’t be moved to a comment), but will be applied lazily as reviews are visited.
:::

#### Default review style

Choose the default [review style](files.md#review-style) for all reviews in this repo.  The choice here affects how commits are grouped into revisions, and the suggested sequence of diffs to review.

This setting can be overridden on a particular review by any user with push permissions.

```yaml
# The default setting is `combined-commits`.
default-review-style: combined-commits | one-per-commit
```

#### Default review overlap strategy

Use the current review status of each file to determine how they are presented to a user for review.

```yaml
# The default setting is `user-default`
default-review-overlap-strategy: user-default | unclaimed | unreviewed | personally-unreviewed
```
* `user-default` — leave the review strategy up to the users preference.
* `unclaimed` — skip any file claimed by another team member in an earlier revision.
* `unreviewed` — Review any file that requires attention.
* `personally-unreviewed` — Ensure that you review every file yourself, ignoring other reviewers.

::: tip
These settings can be overridden by anyone, but will only apply to the individual user.
:::

#### Approve button output

Customize the text inserted into discussions by the **Approve** button (aka **LGTM** button), which appears on the general discussion when the conditions are right.  By default it inserts `:lgtm:`, which renders a custom LGTM (Looks Good To Me) emoji.  Some teams customize it to insert a form, or a different approval message. The button always sets the [approval level](reviews.md#approval-levels) to **Approve**.

```yaml
# The `approval-text` option accepts any text.
# The default setting is `:lgtm:`.
approval-text: ":lgtm:" | *
```

#### Discussion dismissal authority {#discussion-participant-dismissers}

This setting controls the permission level required to [dismiss](discussions.md#dismissing-users) participants from a discussion.  By default, anybody with write permissions can do so. You can limit it to only repo admins for a stricter approach.

```yaml
# The default setting is `push`
discussion-dismissal-restriction: push | maintain | admin
```

#### Standalone commit types

*This setting can only be changed using a `settings.yaml` file.*

When a commit doesn't change any files in the pull request (and fulfills some additional criteria) Reviewable will try to add it to an existing revision, even if that revision has been snapshotted.  This helps prevent new "empty" revisions from being created and potentially needing to be reviewed when rebasing or updating the pull request branch.  You'll see a warning message in the Commits file when this happens, but it can still be confusing to observe commits in an existing revision get modified.  If you prefer, you can disable this feature for specific commit types by declaring them as "standalone".

```yaml
# The default setting is an empty list, i.e., no commit types are considered standalone.
standalone-commit-types:
  - rebase
  - merge
```

#### Merge mechanism

*This setting can only be changed using a `settings.yaml` file.*

This setting lets Reviewable know how developers are expected to merge pull requests in the repository, so that we can adapt our UI and backend processes accordingly.

```yaml
merge:
  # The default setting is `github`.
  mechanism: github | label:* | external
```

The options are:
- `github` — GitHub's built-in default merge functionality, whether immediate or via a merge queue.  Reviewable will present the appropriate flavor of merge button.
- `label:NAME` — A special label on the PR triggers a custom merge queue.  Replace `NAME` with the exact name of your label, correctly capitalized.  Reviewable will present a merge button that adds the label and will treat PRs with the label as queued.
- `external` — The merge process is separate and cannot be integrated.  Reviewable will hide the merge button altogether.

::: danger
Any option other than `github` will cause Reviewable to stop checking GitHub's opinion on mergeability.  This means that the mergeability "check" will no longer be shown on the review page, nor the attendant button that lets you update or rebase your head branch.  Furthermore, if you have branch protection configured, Reviewable won't know if any condition outside a small built-in set is preventing the branch from merging.  Finally, mergeability-related flags will not be passed into your [custom review completion condition](#completion-condition).
:::

::: tip
If you have a different merge process that you'd like to integrate with Reviewable, please [get in touch](mailto:support@reviewable.io) and we'll see what we can do!
:::

#### Stacking tools

*This setting can only be changed using a `settings.yaml` file.*

Reviewable recognizes stacks of dependent pull requests made with GitHub's own stacks or with [`spr`](https://github.com/ejoffe/spr) out of the box.  If your team uses another tool that lists the stack in each pull request's description, you can describe that list here.  Reviewable then shows the stack as its own list in the review's pull request panel, above the description, with links between the reviews, and leaves the tool's list out of the description itself.  It also doesn't offer to merge pull requests in such a stack, as it assumes the tool lands them, unless your [merge mechanism](#merge-mechanism) is a label, which hands the merge to whatever acts on it.  The `stacks` setting is a list, so a repository moving from one tool to another can recognize both.  Reviewable tries the definitions in order, followed by the built-in one for `spr`, and the first that claims a description applies, though a stack made with GitHub's own stacks always wins.  Changes to it take effect for each pull request the next time it's synced, at the latest when somebody opens its review.

```yaml
stacks:
  - name: stackable_pr
    description-block:
      start: '<!-- Stacked PR: start -->'
      # Optional; without it, the block runs to the end of the description.
      end: '<!-- Stacked PR: end -->'
    # Optional; a marker that identifies a pull request the tool manages.
    detect: 'Part of a stack created by stackable_pr'
    # The default setting is `link`.
    pr-reference: link | last-ref
    # The default setting is `top-first`.
    order: top-first | bottom-first
    # The default setting is `merge`.
    landing: merge | close | retarget-and-close
    # Required unless `landing` is `merge`.
    merged-notification: 'Landed by stackable_pr'
```

- `name` identifies the tool, and can be anything up to 50 characters that's unique among the repository's definitions.  Wherever Reviewable reports which tool manages a stack, such as to agents, it names this one as `x-` followed by this name.
- `description-block` gives the exact text the tool puts at the `start` and `end` of its list.  The list runs from the last occurrence of the start marker to the first end marker after it.  If your tool always puts its list last, you can leave `end` out, and the list runs to the end of the description.
- `detect` sets a marker that identifies the pull requests the tool manages.  Set it to a line the tool writes into every pull request it manages, or a distinctive part of that line, so that Reviewable recognizes them even when there's no list, such as for a stack of one.  If `detect` is set, a description counts as the tool's only if it contains this marker, and the start marker is used to find the list.  If `detect` isn't set, then any description containing the start marker counts as the tool's.  Reviewable hides the whole line containing the marker from the description it shows in the review, so the marker should sit on its own line.
- `pr-reference` says how the list refers to pull requests:  `link`, the default, for tools that link each one, or `last-ref` for tools that only write `#N` references; see below.
- `order` says which end of the list is the top of the stack.
- `landing` says how the tool lands pull requests:
  - `merge`, the default, when it really merges each one;
  - `close` when it closes the pull requests it lands instead of merging them;
  - `retarget-and-close` when it lands a whole stack by retargeting the top pull request onto the stack's target branch and merging it there, closing the ones below, as `spr` does.  Reviewable doesn't treat that retargeting as a new revision, so the top pull request's review keeps showing only its own changes.
- `merged-notification` is text from the comment the tool posts on each pull request it landed by closing it, which is the only way to tell such a pull request landed.  When a comment containing it appears, Reviewable shows the pull request as merged in its review and in the stack.  It's required unless `landing` is `merge`.

For example, with the definition above, the middle pull request of a three-deep stack might carry this block in its description, with the top of the stack first:

```markdown
<!-- Stacked PR: start -->
- Add the export button: https://github.com/acme/app/pull/12
- Build the export API (this pull request): https://github.com/acme/app/pull/11
- Add the export schema: https://github.com/acme/app/pull/10
<!-- Stacked PR: end -->
```

With `pr-reference: link`, Reviewable takes the links to pull requests in this repository within the list, in the order they appear: GitHub pull request links (`https://github.com/OWNER/REPO/pull/N`) and review links (`https://reviewable.io/reviews/OWNER/REPO/N`), from any host, so that GitHub Enterprise and Reviewable Enterprise links work too.  Everything else in it is ignored, whether layout, titles, other links or `#N` references.

With `pr-reference: last-ref`, Reviewable takes the last `#N` reference on each line of the list instead, as long as it starts the line or follows a space, and skips lines without one.  Titles before the reference and decorations after it are fine, but each pull request needs a line of its own, and its own reference has to come last on it.

Either way, the block yields a stack only if it lists the current pull request and lists no pull request more than once (though the same pull request linked twice in a row counts once).  A list naming only the current pull request makes a stack of one.  When the block doesn't yield a stack, or a configured end marker is missing, Reviewable still treats the pull request as managed by the tool but shows no stack and leaves the description as is.

::: tip
If your stacking tool needs something this setting can't express, please [get in touch](mailto:support@reviewable.io) and we'll see what we can do!
:::

#### Promoted comments {#promote-comments}

*This setting can only be changed using a `settings.yaml` file.*

You can have Reviewable move matching top-level comments into discussions of their own, where people can reply to them, track their dispositions and resolve them like any other discussion.  That way, bots' summaries, coverage reports and checklists don't clog up the review's main discussion.

```yaml
promote-comments:
  - author: cursor[bot]
    # Optional; without it, every top-level comment by the author is promoted.
    match: 'Reviewed by Cursor Bugbot'
    # The default setting is `informing`.
    disposition: informing | discussing | blocking
    # The default setting is `true`.
    combine: true | false
    # Optional; a name for the combined discussion, which rules can share.
    key: bugbot-summary
  - author: github-actions[bot]
    match: '<!-- coverage-report -->'
```

- `author` is the GitHub username of the comments' author, compared case-insensitively.  A name given with the `[bot]` suffix of GitHub apps only matches that app, while one given without it also matches the app of the same name, so `cursor` matches `cursor[bot]` too.
- `match` is a pattern of up to 500 characters that the comment's text has to contain.  It's matched against the comment's raw Markdown, so it can match markers that bots hide in HTML comments.  Matching ignores case, and the pattern can use these wildcards:
  - `*` matches any run of characters, including none, even across lines.
  - `?` matches any single character.
  - `[...]` matches any one of the characters in the brackets.

  The pattern doesn't need to match the whole text, so `Reviewed by Cursor` matches a comment with that phrase anywhere in it.
- `disposition` is the author's disposition in the discussion.  The default, `informing`, lets the discussion resolve without anyone having to act on it, though anyone can escalate it by replying with **Blocking**.  Reviewable sets the disposition when the author first joins the discussion, so later comments don't reset it, and changing `disposition` doesn't affect authors who have already joined.

  ::: warning
  With `blocking`, resolving the discussion usually requires [dismissing](discussions.md#dismissing-users) the bot, which takes the permission level set in [discussion dismissal authority](#discussion-participant-dismissers) (write permissions by default).
  :::

- `combine` puts all the comments a rule promotes on a pull request into one discussion so that a bot posting a new comment on every push doesn't start a new discussion each time.  Each new comment makes the discussion unread again.  Set it to `false` to give each comment a discussion of its own.
- `key` names the combined discussion.  Rules with the same `key` put their comments into the same discussion, and a rule keeps its discussion when you change its `author` or `match`, for example, when the bot changes its output.  It's ignored when `combine` is `false`.

Only top-level comments are promoted, not the bodies of GitHub reviews.  Reviewable tries the rules in order and applies the first one that matches a comment.  A repository can have up to 20 rules.

A promoted comment stays in its discussion even if you later change or remove the rule.  If the comment is edited on GitHub, Reviewable updates it in place.

Reviewable usually splits a top-level comment that quotes Reviewable discussions and posts each reply in the discussion it quotes.  A promoted comment is never split, so the whole comment goes into the promoted discussion.

Rules apply to new comments as they're posted.  Existing comments are promoted the next time Reviewable syncs all of the pull request's comments, at the latest when somebody opens its review.

#### Review status in GitHub PR

This setting determines whether or not to post the current completion status of the review as a commit status on GitHub under the context `code-review/reviewable`.  Choose `accessed` to post only after a review has been visited at least once in Reviewable.

```yaml
github-status:
  # The default setting is `accessed`
  updates: accessed | always | never
  # Optional username used to post the status; default to any repository admin
  creator: *
```

#### Code coverage

You can configure Reviewable to display code coverage information next to diffs by letting it know where to fetch code coverage reports from.

```yaml
coverage:
  # The `url` option allows you to provide a url template for code coverage reports.
  url: *
  headers:
    # Optional, the `Authorization` header for private repos.
    # You can specify other headers as well (either encrypted or in plain text).
    Authorization: encrypted/rsa2:*
```

`url`: The URL template that Reviewable can use to fetch a report for all files at a given commit.  This setting appears as **Report URL template** in the repository settings page.  The template can make use of these variables:

* `{{owner}}` — the repo owner (or organization) username.
* `{{repo}}` — the repo name.
* `{{pr}}` — the pull request number.
* `{{commitSha}}` — the full SHA of the target commit.

`headers`: Optional list of headers to send along with the request.  When using a `settings.yaml` file, you can specify additional headers in plain text or use https://reviewable.io/encrypt to generate encrypted text to use in the file instead.

When using the repository settings page, the **Header** field can be used to send one additional header that is automatically encrypted via https://reviewable.io/encrypt. This is typically used as an `Authorization` header for private repos, though you can specify a different header in this field as well.

::: danger
The URL template will be available to all users with read permissions on this repo, so make sure to put any sensitive secrets in the header instead.
:::

::: tip
If your URL template includes a header, then Reviewable will proxy the request through its servers to keep the header value private. Only a short list of domains are allowed for this proxying. If your URL isn’t on the list, you’ll see an error and will need to [contact us](mailto:support@reviewable.io) to have the domain whitelisted.
:::

::: tip
A quick way to check your code coverage request settings is to try to issue a sample request manually via `curl`.  This will help you verify that your URL template and any authorization headers are correct.
:::

There's a button to let you easily set the report source to [Codecov](https://codecov.io), a popular code coverage report aggregation service.  For private repos, you can generate an API access token under your account settings > Access, and paste it as the value of the `Authorization` header.  If you're using a self-hosted instance of Codecov Enterprise then you'll need to set the URL to something like this instead:  `https://LOCAL_CODECOV_HOSTNAME/api/ghe/{{owner}}/{{repo}}/commits/{{commitSha}}?src=extension`, with `LOCAL_CODECOV_HOSTNAME` replaced by the name of the host where you're running Codecov.

The coverage reports must be in a format that Reviewable understands.  Currently, we only support the Codecov native API format (both v1 and v2) and Codecov's generic [inbound report format](https://docs.codecov.com/docs/codecov-custom-coverage-format).  Additionally, if the report has a top-level `error` string property we'll report that through the UI (and ignore any other data), and render any Markdown-style links it contains.  If you need support for a different format please [let us know](mailto:support@reviewable.io) and we'll consider it, but in general we're biased towards fetching normalized reports from aggregators.

#### Completion condition {#completion-condition-script}

These settings control the [custom completion condition](#completion-condition).

```yaml
completion:
  # Path to the condition script, relative to the settings file; defaults to `completion.js`
  script: completion.js
  # Whether to run the condition on broken reviews too; the default setting is `false`
  handles-broken-reviews: true | false
```

The `settings.yaml` file allows you to specify one or more completion condition files for an individual repository, or any repository listed in the `repositories` object of the master `settings.yaml` file.  Note that the Repository settings page only allows for one completion condition file.  Reviewable will use a file named `completion.js` by default if it exists and no override specifies a different completion file to use.  The top-level `completion-file` key is deprecated in favor of `completion.script`, but settings files that use it keep working.

::: danger
Completion condition files must be stored in `/.reviewable` or a subdirectory.
:::

`handles-broken-reviews` runs the condition on [broken reviews](#broken-reviews) too, instead of always posting an error status.  It can only be set in a `settings.yaml` file.  The opt-in applies only to the script chosen in the same settings block, so a repository that picks its own script in a local `settings.yaml` or an override must set `handles-broken-reviews` there as well.

Below is an example `settings.yaml` file that specifies different completion conditions for repositories listed in the [`overrides`](#overrides) object, and runs the condition on broken reviews for `hubkit` only.

```yaml
overrides:
  - repositories: reviewable-*
    settings:
      completion:
        script: reviewable-completion.js
  - repositories: hubkit
    settings:
      completion:
        script: hubkit-completion.js
        handles-broken-reviews: true
```

## Custom review completion condition {#completion-condition}

Reviewable allows you to write custom code that determines when a review is complete and controls other details of a review's progress.  Typically you'll use this to customize the number of reviewers required, or switch from the GitHub approval system to a more flexible one based on explicit LGTMs.  Other use cases include:

* Preventing review completion for N hours after a PR was created.
* Requiring reviews from specific users based on the labels attached to a PR.
* Preventing merging of PRs that have commits with “WIP” in the title.

### Development environment

The **Review completion condition** section of the repository settings page helps you refine your code in a live evaluation environment.

::: tip
If you would like to test a completion condition independently of a repo, you can use the [completion condition playground](https://reviewable.io/playground). This allows you to test a completion script against any PR or Reviewable review by pasting a URL in the **PR** box on the top-right of the page.
:::


In the **Condition function** panel on the left, you can edit the code that determines when a review is complete and otherwise tweaks low-level review data.  [Simple things](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/ignore_system_files.js) are pretty easy to accomplish but you have the power to implement arbitrarily [complex logic](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/pull_approve.js) if you need to.  You can find [a number of examples](https://github.com/Reviewable/Reviewable/tree/master/examples/conditions) in our repository to get you started.

The condition code will run in an isolated NodeJS 24.x environment, which gets updated regularly.  The environment includes the 4.x `lodash` module available through the customary `_`. You can require other built-in Node modules, though some may be disallowed. Each invocation of your code must return a result within three seconds.

::: tip
`lodash` 4.x became the default on _9/9/2021_.  You can use a [pragma](#pragmas) to control the `lodash` version made available to your code.
:::

For testing, your code will be continuously evaluated against the **Review state** on the right.  It will auto-populate with the current state of some PR in your repo, but you can fill in the state of any PR # via the small box above it, or edit the state manually to your liking.  See the [review state input](#review-state-input) section below for an explanation of the state's properties.

The results of your code will appear in the **Evaluation result** pane at the bottom of the page.  They must follow a specific structure described in the [condition ouput](#condition-output) section below.

![reviewable condition code to determine when a review is complete](images/repositories_8.png)

### Timing a condition

Use the built-in `stopwatch` to record how long parts of your condition take. When you test a condition, the **Evaluation result** shows any timings it recorded, even if it throws an error or times out. Reviewable also records these timings under `userCode` in its server logs. On an enterprise instance, you can ask Reviewable support or your instance admins for an export of recent timing logs for a repository or a specific pull request.

- `stopwatch.split(label)` records the time since the previous split, or since the condition started for the first split. It also groups any forks recorded during that interval and starts a new interval.
- `stopwatch.fork(label)` records elapsed time from the same starting point without starting a new interval. Call it when one of several concurrent operations finishes, then call `split()` after they all finish.

```js
const [policy, approvals] = await Promise.all([
  loadPolicy().then(value => {
    stopwatch.fork('load policy');
    return value;
  }),
  loadApprovals().then(value => {
    stopwatch.fork('load approvals');
    return value;
  })
]);
stopwatch.split('load inputs');

const completed = meetsPolicy(policy, approvals);
stopwatch.split('check policy');
return {completed};
```

The times are in milliseconds. Forks can overlap, so their times can add up to more than the enclosing split. If the condition ends before the next split, Reviewable groups outstanding forks under `_remaining`. Use short, static labels and keep sensitive values out of them. Labels must start with a letter or digit and may contain up to 48 letters, digits, spaces, periods, underscores, or hyphens. Reviewable records up to 50 calls per evaluation and ignores invalid labels.

### Pragmas

You can control certain aspects of completion condition execution with special comments (aka "pragmas").  You can have at most one of each kind of pragma, and each must appear alone on a line with no indentation.

The available pragmas are:
- `// dependencies:` — lists implicit dependencies for your code.  Available values are `lodash3` and `lodash4`.
- `// inputs:` — controls what information is supplied as part of the `review` input (separate multiple values with spaces).  Turning properties on and off has knock-on effects on upstream processing.  If you don't specify an `inputs` pragma, Reviewable will attempt to infer unused inputs by running a regex against the code in search of each input’s property name (the last segment of the flag).

  - `-review.pullRequest.target.headCommitSha` — disables this property and skips invoking the completion condition for each push to the base branch.
  - `-review.pullRequest.target.branchProtected` — disables this property and skips invoking the completion condition when branch protection is turned on or off.
  - `-review.pullRequest.mergeability` — disables this property and skips invoking the completion condition when a PR's mergeability status changes.

### Review state input

The current state of the review is accessible to your code via the `review` variable.  The sample review state below explains the various properties. All timestamp values indicate milliseconds since the epoch, and all lists are ordered chronologically (when appropriate). If you find that you'd like more data please ask and we'll see what we can do.

::: tip
Properties marked with `(*)` have additional notes below the sample review state.
:::

```js
{
  summary: {
    lastRevision: 'r1',             // The key of the last revision
    numUnresolvedDiscussions: 1,    // The number of unresolved discussions
    numFiles: 1,                    // Total number of active files in the review
    numUnreviewedFiles: 1,          // Number of files without a non-author review at latest revision
    numFilesReviewedByAtLeast: [1]  // Number of files reviewed by at least N people (as index)
      // e.g., numFilesReviewedByAtLeast[2] is the number of file reviewed by at least 2 people
    commitsFileReviewed: true
  },
  pullRequest: {
    title: 'Work work work',
    repository: {name: 'Reviewable'},
    number: 44,
    state: 'open',  // one of 'open', 'merged' or 'closed'
    body: 'There is so much work to be done, and this PR does it all.',
    // All users are annotated with a full list of teams they're members of; if the property is
    // undefined then Reviewable wasn't able to fetch this list.  They also have `author: true` if
    // they're the PR author or an agent acting in the author role; the property is otherwise absent.
    author: {
      username: 'pkaminski', teams: ['reviewable/developers'], bot: false, author: true
    },
    coauthors: [
      {username: 'pkaminski-test', teams: ['reviewable/semi-developers'], bot: false, participating: true}
    ],
    creationTimestamp: 1436825000000,  // added recently, it could be missing for older reviews
    draft: false,
    assignees: [
      // A user is participating iff they commented or reviewed a file.
      {username: 'pkaminski-test', participating: true},
      {username: 'mdevs5531', participating: false}
    ],
    requestedReviewers: [  // (*) Reviewers with an outstanding GitHub review request
      {username: 'pkaminski-test', participating: true}
    ],
    requestedTeams: [  // Teams with an outstanding GitHub review request, by bare team slug
      {slug: 'developers'}
    ],
    sanctions: [
      // Lists PR reviews by user along with the latest state (one of 'approved',
      // 'changes_requested', 'commented', or 'dismissed').  Like other user lists it'll also
      // include each user's team memberships.
      {username: 'pkaminski-state', state: 'changes_requested', timestamp: 1436828040000}
    ],
    numCommits: 3,
    target: {
      owner: 'pkaminski', repo: 'sample', branch: 'work',
      branchProtected: true,  // whether GitHub's branch protection is turned on for this branch
      headCommitSha: '3cd017d236fe9174ab22b4a80fefb323dbefb50f'  // may be missing in old reviews
    },
    source: {owner: 'pkaminski', repo: 'sample', branch: 'pkaminski-patch-9'},
    // one of dirty, unknown, blocked, behind, unstable, has_hooks, clean, or draft
    mergeability: 'clean',
    // whether this completion is running on a merge queue commit or on a normal one
    mergeQueueCheck: false,
    checks: {
      Shippable: {
        state: 'failure',
        description: 'Builds failed on Shippable',
        timestamp: 1432363555000
      }
    }
  },
  pendingReviewers: [  // List of proposed pending reviewers computed by Reviewable
    {
      username: 'pkaminski', teams: ['reviewable/developers'], bot: false, author: true,
      reason: 'files to review'
    }
    // If the PR author was added as a last resort, the object will have `fallback: true`
  ],
  deferringReviewers: [ // List of reviewers who are deferring and will be removed from pendingReviewers
  // by default unless your completion condition accesses pendingReviewers or deferringReviewers
    {username: 'cgiroux'}
  ],
  revisions: [  // List of all revisions, in chronological order
    {
      key: 'r1',
      snapshotTimestamp: 1436825047000,  // When this revision was snapshotted (missing if provisional)
      obsolete: false,
      commitSha: '435ae39a89e6992c9ed72fd154bc3c45290d8a97',
      baseCommitSha: '3cd017d236fe9174ab22b4a80fefb323dbefb50f',
      commits: [
        {sha: '435ae39a89e6992c9ed72fd154bc3c45290d8a97', timestamp: 1436825047000, title: 'Fix foo'}
      ]
    }
  ],
  stage: '2. In progress',  // The latest review stage set by the completion condition
  labels: [  // List of all labels applied to the PR
    'Comments only in Reviewable'
  ],
  sentiments: [  // List of sentiments (currently just emojis) extracted from comments
    {username: 'pkaminski', teams: ['reviewable/developers'], bot: false, author: true,
      emojis: ['lgtm', 'shipit'], timestamp: 1449045103897}
  ],
  discussions: [  // List of the discussions in the review (metadata only)
    {
      numMessages: 1,
      resolved: false,  // Whether the overall discussion is resolved
      participants: [
        {
          username: 'pkaminski',
          teams: ['reviewable/developers'],
          bot: false,
          author: true,
          disposition: 'discussing',  // Participant's current disposition
          resolved: true,  // False if this participant is not in favor of resolving and it's their turn to follow up
          read: true,  // False if this participant has unread messages in this discussion
          lastActivityTimestamp: 1436828040000  // Last time user sent a message or changed disposition
        }
      ],
      target: {  // Target file location; the top-level discussion doesn't have a target
        file: 'LICENSE', revision: 'r1', base: false, line: 4
      }
    }
  ],
  files: [  // List of files in the review
    {
      path: 'LICENSE',
      revisions: [  // (*) List of the revisions where this file was changed
        {
          key: 'r1',
          action: 'modified',  // one of 'added', 'modified', 'removed', or 'renamed' (without changes)
          obsolete: false,
          reverted: false,  // true if this revision of the file is the same as base
          baseChangesOnly: false,  // true if all changes can be attributed to the base branch, undefined if not yet known
          reviewers: [  // List of users who marked file as reviewed at this revision
            // `author` is present and true for the PR author and any agent acting in the author
            // role; timestamp is null for legacy or inferred reviews.
            {username: 'somebody', timestamp: 1436828040000}
          ]
        }
      ],
      gitAttributes: {  // All .gitattributes properties from base that apply to this file
        diff: 'false'   // Values are normalized and will always be strings
      },
      designatedReviewers: [  // Designations inferred from CODEOWNERS
        {team: 'reviewable/legal'},
        {builtin: 'anyone'}
      ]
    }
  ],
  systemFiles: [ // System files generated by Reviewable, including commit file
    {
      path: '-- commits',
      revisions: [  // List of the revisions where this file was changed
        {
          key: 'r1',
          action: 'added',  // one of 'added', 'modified', 'removed'
          obsolete: false,
          reverted: false,
          reviewers: [  // List of users who marked file as reviewed at this revision
            {username: 'somebody', timestamp: 1436828040000}
          ]
        }
    }
  ]
}
```

#### `pullRequest.requestedReviewers`

The `pullRequest.requestedReviewers` property is populated from GitHub's [get all requested reviewers](https://docs.github.com/en/rest/pulls/review-requests?apiVersion=2026-03-10#get-all-requested-reviewers-for-a-pull-request) endpoint, so it only includes users with an outstanding GitHub review request.  It is not the same as the reviewers shown in GitHub's PR sidebar, which also includes users who have already submitted a review.

When executing the condition prior to publishing a review, this list won’t include any reviewers that would be newly requested by the [**Sync requested reviewers**](#syncrequestedreviewers) option. Including them would create a dependency cycle, since the condition determines `pendingReviewers`, which drives the sync, which would in turn change `requestedReviewers`.  This only affects the initial PR comment.  After publishing, the condition is re-evaluated with the updated requested reviewers from GitHub to determine the final review status.

#### `files[].revisions`

The `files[].revisions` property requires a bit of additional explanation.  First, renamed file matching and base change detection is performed only in clients, so the condition will get incomplete input data until a user with appropriate permissions visits the review.

Second, the `baseChangesOnly` flag is computed relative to its revision's *prior revision*, which is not necessarily the immediately preceding one.  This becomes important when rebasing multiple commits while using the "review each commit separately" [review style](files.md#review-style), as Reviewable tries to match each "new" commit to the corresponding commit it replaced.  We don't expose the logic in the data structure above, but our algorithm is robust and biased towards needing strong evidence for a match. As a result, false positive `baseChangesOnly` flags should be extremely rare.

### Broken reviews {#broken-reviews}

When Reviewable can't sync a pull request, for example because it has too many files, the review is broken and the GitHub status reports the error.  A repo admin can override the error for the current head commit from the review page.  By default the completion condition doesn't run on broken reviews.

If you turn on the [`completion.handles-broken-reviews`](#completion-condition-script) setting, Reviewable runs your condition on broken reviews too, and posts its result as the GitHub status.  This lets you, for example, pass broken reviews of PRs that merge release branches without a repo admin stepping in.

::: danger
A condition that mishandles broken reviews can leave the Reviewable status in an unexpected state, such as passing PRs that were never reviewed.  Always check `review.error` first, and keep that branch simple.  Missing properties are `undefined`, so code that reads into them, such as `review.summary.numFiles`, throws and the status will show the error.
:::

Since the review's data couldn't be synced, the input only has what Reviewable can get from GitHub, and everything else is missing:

* `pullRequest` has `repository`, `number`, `title`, `state`, `body`, `author`, `creationTimestamp`, `draft`, `assignees`, `requestedReviewers`, `requestedTeams`, `numCommits`, `target` (without `branchProtected`) and `source`.  Users only have a `username`.
* `stage` and `labels` are filled in as usual.
* An extra `error` property describes the problem:

```js
error: {
  message: 'Overly large review (5000 files)',  // The reason the review is broken
  timestamp: 1436825000000,  // When the review broke, if known, otherwise null
  override: {username: 'admin'}  // Only if a repo admin overrode the error for the head commit
}
```

With this setting on and a custom condition in place, an override doesn't force a `success` status by itself; it's up to your condition to honor it.

Only `completed`, `description` and `shortDescription` in the condition's output are used.  The GitHub status is `success` if `completed` is true, and `error` otherwise.  If you don't return a description, the status will show the error message.  Your condition runs when a review breaks, when a repo admin overrides the error, and whenever the pull request is updated (e.g., new commits are pushed or the target branch changes).  Changing the condition or this setting re-evaluates open reviews, including broken ones, though older inactive reviews with missing or failing mergeability may wait until a later reconciliation.  As with other reviews, whether the status gets posted depends on the [review status setting](#review-status-in-github-pr).  Since nobody may ever visit a broken review, you'll probably want to set it to `always`.

```js
if (review.error) {
  if (review.error.override) {
    return {completed: true, description: `Overridden by ${review.error.override.username}`};
  }
  const {source} = review.pullRequest;
  if (source.owner === 'my-org' && source.repo === 'my-repo' &&
      _.startsWith(source.branch, 'release/')) {
    return {completed: true, description: 'Release branch'};
  }
  return {completed: false};
}
// The rest of your condition goes here, or return {} to use the defaults.
return {};
```

Branch names are local to a repository, so check the source repository as well, or a fork could create a matching branch.  You'll also want to restrict who can push to your release branches.

### Condition output

Your completion condition code must return an object containing any of the following properties.  Any missing properties (at the top level) will be filled in using the built-in [default condition](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/default.js).  This means that you can safely return, e.g., just the `disableGitHubApprovals` flag and the rest will be defaulted for you.

If your condition code is asynchronous, you can return a promise or just `await` whatever you're blocking on.  You can also use a callback style where you don't return any value synchronously and instead call `done({...})` with your return value once it's ready, or `fail(new Error('...'))` to signal an error.

#### `completed`
A boolean indicating whether the review is complete or not.

#### `description`
A string describing the current status of the review, such as `2 of 5 files reviewed, 4 unresolved discussions`.

#### `descriptionIsMarkdown`
A boolean indicating that `description` should be rendered as Markdown in Reviewable's Checks panel.  The raw description will still be used for older clients and any plain text contexts, so consider also returning `shortDescription` if your Markdown description is long or contains formatting that would not read well in GitHub's status checks.

#### `shortDescription`
A string of no more than 50 characters describing the current status of the review, used for GitHub status checks.  If not provided, Reviewable will automatically truncate the `description` instead.

#### `stage`
A short string describing the "stage" in some process that this review has reached so far.  This value will be saved and returned to the completion condition when it next executes, so it can be used to store a bit of state.  It's not currently surfaced in the UI but may be in the future, in which case it's likely that values will be sorted alphabetically - so you may want to number your stages.  If no value is returned by the condition, Reviewable will automatically assign one of `1. Preparing`, `2. In progress`, or `3. Completed`.

#### `pendingReviewers`
An array of objects with a `username` property, like `[{username: 'pkaminski'}]`, listing the users whose attention is needed to advance the review (displayed as "waiting on" <i class="icon waiting on"></i>&nbsp; in the UI).  Each object may also include a `reason` string, like `{username: 'pkaminski', reason: 'files to review'}`, which will be shown in the participants panel popup as `waiting on: files to review`.

The contents of this list will be automatically formatted and appended to the `shortDescription`.  You can either compute this value from scratch, or crib from the `review.pendingReviewers` input value, which contains Reviewable's guess as to who the pending reviewers should be.  If you compute your own `pendingReviewers` from scratch, Reviewable will remove any users who are [deferring](reviews.md#deferring-a-review) from the list of `pendingReviewers` unless your code accesses `review.deferringReviewers`.

You can read a description of the [default pending reviewers logic](reviews.md#waiting-on) and take a look at the [code](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/pending_reviewers.js) that computes the default value.

#### `pendingTeams`
An array of objects with a `slug` property, like `[{slug: 'security'}]`, listing the teams whose attention is needed to advance the review.  They're displayed as "waiting on" <i class="icon waiting on"></i>&nbsp; in the UI along with any pending reviewers, and appended to the `shortDescription`.  The teams must belong to the organization that owns the repository, and a qualified slug such as `{slug: 'org/security'}` works too.

This only affects Reviewable, so it won't request a review from the teams on GitHub or notify their members unless you also set [`syncRequestedTeams`](#syncrequestedteams).  Without it, the review won't be added to the dashboards of team members who aren't otherwise involved in the pull request.  The [webhook](#webhook) payload doesn't include pending teams.

#### `lgtms`
An array of objects with a `username` property listing the users who have LGTM'd (Looks Good To Me) the review, like `[{username: 'pkaminski'}]`.  Users on this list will be treated as review participants and display an LGTM emoji where appropriate.  This lets you override the default semantics that would otherwise be applied on the client (based on comment emojis, equivalent to [this condition example](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/lgtm.js)) but does _not_ impact review completion.

#### `files`
An array of objects that looks like `{path: 'full/path/to/file', group: 'Some Group', revisions: [key: 'r1', reviewed: true]}`.  (You can augment the `review.files` structure with additional properties and return the whole thing here.)
  - To [group files in the file matrix](files.md#file-list), set an optional `group` property on each file with any name you'd like; all files with the same `group` value will be arranged into a group with that name.  Prefix the name with `^` to prevent autogrouping (the prefix is hidden).  Files with no group set will belong to the default, unnamed group.  Groups will be sorted alphabetically, so you can force a specific arbitrary order by starting each group name with a digit.
  - To mark files as vendored, set an optional `vendored` property to `true` on any such file.  These files will default to a special Vendored group, won't participate in file rename matching, and won't display a diff by default.  Reviewable has hardcoded path-based heuristics for vendored files, which you can override by setting `vendored` to `false` on any files you'd like to exempt.
  - To override whether a file has been reviewed at a revision, set a `reviewed` boolean property there.  By default, a file revision is considered reviewed if it was marked so by at least one user whose reviewer record doesn't have `author: true`.  Author marks can be counted or required instead by setting appropriate `designatedReviewers` and applying the [`apply_designated_reviewers.js`](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/apply_designated_reviewers.js) example.
  - If you just want author marks to count towards completion, you can use the following minimal snippet.  Note that this will not affect how pending reviewers are computed:

    ```js
    const files = review.files.concat(review.systemFiles);

    for (const file of files) {
      for (const revision of file.revisions) {
        revision.reviewed = revision.reviewers.length > 0;
      }
    }

    return {files};
    ```

  - To [designate specific people for review](files.md#file-review-state), set a `designatedReviewers` property on the file as detailed below.

::: tip
If you want to set these properties for system files (such as the [Commits file](files.md#revision-commits)), you'll need to add them to your `files` array explicitly as they're part of `review.systemFiles` rather than `review.files`.
:::

##### Designated reviewers
`designatedReviewers` is a list of individuals and teams who have been requested to review a given file.  They are grouped into "scopes", which you can use to indicate the focus of the requested review (e.g., "security"), hint at multiplicity requirements (e.g., "one lead or two devs"), or provide any other context for a group of designations that you'd like.  There's an implicit and unnamed default scope; you can mix named scopes with the default one but this can result in confusing UX so it's best avoided.

The per-file `designatedReviewers` property should be an array of any of the following:
  - A specific user identified by their username: `{username: 'pkaminski'}`.
  - A team identified by their team slug: `{team: 'reviewable/security-team'}`.
  - A special marker to indicate that anyone is welcome to review the file: `{builtin: 'anyone'}`.  This marker cannot be scoped, but it's fine to mix with scoped designations as it gets special treatment in the UI.  Leaving it out won't prevent undesignated users from reviewing the file, but rather only make it clear that their review isn't needed.
  - A special marker to indicate that a given scope has been fulfilled and no further reviewers are needed for it: `{builtin: 'fulfilled', scope: 'security'}`.  If used without a `scope` it indicates that the default scope (which includes `{builtin: 'anyone'}`) is fulfilled.  It differs from just removing designations targeting that scope altogether as the scope will still be used to group reviewers and indicate that its review requirements have been fulfilled.

Unless otherwise stated, each entry in the array can be modified with any combination of the following:
  - A `scope` property to group it into the given scope, e.g., `{username: 'pkaminski', scope: 'security'}`.  A given user or team can be added to multiple scopes (though you'll need one entry per scope), in which case a single review will count against all such scopes at once.  A scope can have any number of designations.
  - An `omitBaseChanges` flag to indicate that this designatee's reviews should carry over any file revisions affected only by base changes, e.g., `{username: 'pkaminski', omitBaseChanges: true}`.
  - An `includeAuthor` flag on a team or `{builtin: 'anyone'}` designation to allow a pull request author's self-review to satisfy it.  It defaults to `false`; an explicit username designation always accepts that user's review even if they are the author.  Author agents are treated like the pull request author when evaluating this flag.  Since the flag modifies an individual designation, the same team can allow author reviews in one scope but reject them in another.

An author's optional self-review carries over base-only changes when every user, team, and `{builtin: 'anyone'}` designation for the file has `omitBaseChanges: true`. Designations in fulfilled scopes still count; `{builtin: 'fulfilled'}` markers themselves do not. With no actual designations, optional self-review does not omit base changes. This affects personal self-review progress and automatic diff bounds without requiring self-review or making the author a normal reviewer. Authors designated as reviewers follow their designations instead.

::: danger
The contents of `designatedReviewers` control [file review state](files#file-review-state) guidance and optional self-review progress, but will _not_ determine whether a file counts as reviewed toward completion.  You'll need to do that yourself, though you can crib from a [sample script](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/apply_designated_reviewers.js) that matches designated reviewers against actual file reviewers to determine whether each revision of a file has been reviewed, and which scopes have been fulfilled.
:::

Here's an example of a `designatedReviewers` property:

```js
file.designatedReviewers = [
  // fahhem to review at the latest revision
  {username: 'fahhem'},
  // pkaminski to review at the latest revision as well, though reviews at earlier
  // revisions will be accepted if all later revisions are `baseChangesOnly: true`
  {username: 'pkaminski', omitBaseChanges: true},
  // also need a review from security-team, focused on security
  {team: 'reviewable/security-team', scope: 'security'},
  // the author can satisfy a readability review if they're a member of developers
  {team: 'reviewable/developers', scope: 'readability', includeAuthor: true},
  // and anyone else is welcome to review as well!
  {builtin: 'anyone'}
];
```

If `designatedReviewers` is not set, then it will fall back to inferred defaults.  If `CODEOWNERS` designations apply to a file, those are used; otherwise, it defaults to `{builtin: 'anyone'}`.

Reviewable also automatically creates additional scopes for designations inferred from `CODEOWNERS` (`code owners`), unsolicited reviewers when `{builtin: 'anyone'}` is missing (`unsolicited`), and the author of the pull request if they mark a file as self-reviewed (`author`).

To allow an author mark to satisfy the normal reviewer requirement, use
`[{builtin: 'anyone', includeAuthor: true}]`.  To require both a normal review and a self-review by
the pull request author, use
`[{builtin: 'anyone'}, {username: review.pullRequest.author.username, scope: 'self-review'}]`.
Since the latter designation names the primary author explicitly, an author agent's mark won't
satisfy the `self-review` scope.
The [`apply_designated_reviewers.js`](https://github.com/Reviewable/Reviewable/blob/master/examples/conditions/apply_designated_reviewers.js)
example can apply these requirements to file review state and pending reviewers.

::: tip
If you have a `CODEOWNERS` file in the repository, the `review.files` input structure will include precomputed `designatedReviewers` derived from the code owners. You can leave these as-is, tweak them (e.g., by removing `{builtin: 'anyone'}` from the array), or overwrite them altogether.

When `designatedReviewers` is inferred from `CODEOWNERS`, `{builtin: 'anyone'}` is only included (in addition to the actual code owners) if code owners are not required by branch protection settings.
:::


#### `refreshTimestamp`
A timestamp in milliseconds since the epoch for when the completion condition should be re-evaluated.  Useful if some of your logic depends on the current time.  You can obtain the current time in a compatible format via `Date.getTime()`.  If you try to schedule a refresh less than 5 minutes from now it'll get clamped to 5 minutes, but on-demand refreshes (e.g., triggered by a review visit) will always fire immediately.  Any subsequent executions of the condition will override previous `refreshTimestamp`s.

#### `webhook`
A URL string that Reviewable will send review status update notifications to.  You can hook this up directly to a Slack webhook or, through something like [Zapier](https://zapier.com/) or [Make](https://www.make.com/), to most any other communication tool.

After a short debouncing delay, Reviewable will `POST` a notification when the review status description, reviewers being waited on, recipients with unread comments, pull request labels, review stage, or requested teams change. Draft transitions, closing, or merging the pull request change the status description and can also trigger a notification. A new revision alone does not trigger a notification. The JSON payload looks like this:
```js
{
  // for Slack, this is Slack's Markdown flavor. See https://www.markdownguide.org/tools/slack/ for details.
  "text": "<https://reviewable.io/reviews/reviewable/demo/1|*Demo code review (shared)*>  [Reviewable/demo #1]\nReview in progress: 1 of 4 files reviewed, 2 unresolved discussions\nWaiting on: *pkaminski*",
  // for other Markdown-based applications using more standard Markdown
  "markdown": "[Demo code review (shared)](https://reviewable.io/reviews/reviewable/demo/1)  \\[Reviewable/demo #1\\]\nReview in progress: 1 of 4 files reviewed, 2 unresolved discussions\nWaiting on: **pkaminski**",
  // for text-based applications
  "plainText": "Demo code review (shared)   [Reviewable/demo #1]\nReview in progress: 1 of 4 files reviewed, 2 unresolved discussions\nWaiting on: pkaminski",
  // for HTML-based applications
  "html": "<b><a href=\"https://reviewable.io/reviews/reviewable/demo/1\">Demo code review (shared)</a></b> &emsp; [Reviewable/demo #1]<br>Review in progress: 1 of 4 files reviewed, 2 unresolved discussions<br>Waiting on: <b>pkaminski</b>",
  // for email gateways
  "subject": "Demo code review (shared) [Reviewable/demo #1]",
  "key": "reviewable/demo/1",  // you can use this identifier for threading

  // The following is meant for other workflows that separate the subject from the body, such as email-like applications:
  "htmlBody": "<a href=\"https://reviewable.io/reviews/reviewable/demo/1\">Review in progress</a>: 1 of 4 files reviewed, 2 unresolved discussions<br>Waiting on: <b>pkaminski</b>",
  "body": {
    "text": "<https://reviewable.io/reviews/reviewable/demo/1|*Review in progress: 1 of 4 files reviewed, 2 unresolved discussions*>\nWaiting on: *pkaminski*",
    "plainText": "Review in progress: 1 of 4 files reviewed, 2 unresolved discussions\nWaiting on: pkaminski",
    "html": "<a href=\"https://reviewable.io/reviews/Reviewable/demo/1\">Review in progress</a>: 1 of 4 files reviewed, 2 unresolved discussions\n<br>Waiting on: <b>pkaminski</b>",
    "markdown": "[Review in progress](https://reviewable.io/reviews/Reviewable/demo/1): 1 of 4 files reviewed, 2 unresolved discussions  \nWaiting on: **pkaminski**"
  },
  // And now the ultimate in customizability:
  // For if you want to build your own string, or interconnect with another system,
  // or really anything else!
  "data": {
    "pullRequest": {
      "title": "Demo code review (shared)",
      "owner": "Reviewable",
      "repository": "demo",
      "number": 1,
      "state": "open",
      "draft": false,
      "labels": ["bug"],
      "requestedTeams": ["maintainers"],
      // Only present if the pull request is part of a stack.  Lists the stack's pull requests
      // from the top down; `position` counts from the bottom.  A change to the stack alone
      // doesn't trigger the webhook.
      "stack": {"source": "github", "pullRequests": [3, 2, 1], "position": 1, "size": 3}
    },
    "review": {
      "url": "https://reviewable.io/reviews/Reviewable/demo/1",
      "completed": false,
      "lastRevision": "r1",
      "status": "Review in progress: 1 of 4 files reviewed, 2 unresolved discussions",
      "shortStatus": "1 of 4 files reviewed, 2 unresolved discussions", // optional
      "stage": "Review"
    },
    "usernames": {
      "author": "pkaminski",
      "waitingOn": ["pkaminski"],
      "commentsFor": []
    }
  },
}
```

If delivery fails after retries or encounters a permanent error, an error will be displayed to repository admins on the corresponding review page.  (The error message returned by your server will technically be accessible to anyone with pull permissions on the repo, but the webhook URL itself will never be disclosed.)

::: tip
Archived reviews will not generally update their state even if relevant events occur, and hence will not trigger the webhook.
:::

#### `disableGitHubApprovals`
A boolean that, if true, will disable the “Approve” and “Request changes” [publish options](reviews.md#approval-levels) in Reviewable.  This can be useful to prevent confusion if your condition uses some other values (e.g., LGTMs) to determine review completion instead of traditional "approvals".  Users will still be able to publish approving and blocking reviews directly via GitHub.

::: danger
Reviewable intentionally does not publish GitHub approvals when `disableGitHubApprovals` is set to `true`. This means that CODEOWNERS and other GitHub rules that require an explicit "approval" cannot be satisfied by Reviewable, even if a custom completion condition considers the Reviewable review to be complete.
:::

#### `syncRequestedReviewers`
A boolean that, if true, will synchronize GitHub requested reviewers from `pendingReviewers`.  (You should only set it if the repository is connected to Reviewable.)  This affects only GitHub requested reviewers, not Reviewable's own review state or dashboard, but can help surface the pull request and improve integration with other tools.  When set to `true`, the server will automatically update requested reviewers whenever `pendingReviewers` changes (including when the PR is first created) using any repo admin account.  The client will also force enable (`true`) or disable (`false`) the [**Sync requested reviewers**](reviews.md#sync-requested-reviewers) option when publishing via Reviewable.  Users can still manually request and unrequest reviewers, for example, by using [reviewer comment directives](discussions.md#inline-directives).

#### `syncRequestedTeams`
A boolean that, if true, will synchronize GitHub requested teams from [`pendingTeams`](#pendingteams), just like `syncRequestedReviewers` does for `pendingReviewers`.  (You should only set it if the repository is connected to Reviewable.)  Whenever the condition runs, the server requests a review from any pending teams that don't have an outstanding request, and unrequests the ones that are no longer pending.  Teams that were never pending are left alone, so users can still manually request reviews from other teams.  Requesting a review from a team will usually notify its members, depending on the team's settings on GitHub.

::: danger
If GitHub is configured to replace a requested team with some of its members then the team will no longer have an outstanding request and Reviewable will request it again, over and over.  Don't set this flag if your teams use GitHub's automatic review assignment, unless your condition stops listing the team as pending once its members have been requested.
:::

#### `requestedTeams`
::: warning
Deprecated: use [`pendingTeams`](#pendingteams) with [`syncRequestedTeams`](#syncrequestedteams) instead.  This list is ignored if `syncRequestedTeams` is true.
:::

A list of teams whose review should be requested for this PR.  The elements of the list are in the same format as `review.pullRequest.requestedTeams`, i.e. `{slug: 'team-slug'}`.  A slug qualified with the PR's own organization, such as `{slug: 'org/team-slug'}`, works too.  Reviewable compares the list with the PR's currently requested teams and requests or unrequests the difference on GitHub, so the PR ends up with exactly the teams given here.

Requested teams don't appear in the "waiting on" part of the review status description unless you also list them in [`pendingTeams`](#pendingteams).  The [webhook](#webhook) payload lists them in `pullRequest.requestedTeams`, as bare slugs.

::: danger
Whenever this output changes the PR's requested teams, the change triggers the completion condition again.  If your condition computes a different list on every run, for example by flip-flopping between two teams or by fighting manual requests made on GitHub, it will loop.  Make sure that the list your condition returns is stable once it has been applied.
:::

#### `disableBranchUpdates`
A boolean that, if true, will disable the ability to merge the target (base) branch into the source (head) branch in Reviewable's UI.  This is to avoid misclicks in workflows where developers are expected to rebase rather than merge.  (It's not possible to trigger a rebase through Reviewable's UI unfortunately.)

#### `mergeStyle`
One of `'merge'`, `'squash'` or `'rebase'`.  If set, Reviewable forces the merge style for a PR _in Reviewable only_.  (Does not affect merging via the GitHub UI or API.)  If this conflicts with GitHub's permitted merge styles then it's ignored.

#### `defaultMergeCommitMessage`
A string that will be used as the default commit message when merging a pull request from Reviewable in the normal (Merge) mode.  The user can edit it before merging as usual.

#### `defaultSquashCommitMessage`
A string that will be used as the default commit message when merging a pull request from Reviewable in Squash mode.  The user can edit it before merging as usual.

#### `debug`
Any data structure you'd like to be able to inspect when debugging your condition.  It'll be displayed in the **Evaluation result** pane but otherwise ignored.
