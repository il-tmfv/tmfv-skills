# GitHub commands for `tmfv-review-pr`

`<n>` is the PR number, `<owner>/<repo>` its repository. Run from the main checkout unless the step says the worktree. Every command before *Posting* only reads.

## Step 1 — metadata

```bash
gh pr view <n> --repo <owner>/<repo> --json number,url,title,body,author,state,isDraft,baseRefName,headRefName,headRefOid,isCrossRepository,commits,files,closingIssuesReferences,statusCheckRollup
gh pr checks <n> --repo <owner>/<repo> --json name,bucket --jq '.[] | "\(.bucket)\t\(.name)"'
gh api user --jq .login
```

## Step 2 — worktree

```bash
git fetch origin "pull/<n>/head" "<base>"
git worktree add --detach "${TMPDIR:-/tmp}/pr-<n>" <headRefOid>
```

`pull/<n>/head` also works for a PR from a fork. Cleanup: `git worktree remove "${TMPDIR:-/tmp}/pr-<n>"`.

## Step 3 — existing review

Review summaries and conversation comments:

```bash
gh pr view <n> --repo <owner>/<repo> --json reviews,comments
```

Inline threads with their state — REST has no resolved flag, so use GraphQL. A `__typename` of `Bot` marks a bot; so does a login ending in `[bot]`.

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F n=<n> -f query='
query($owner:String!,$repo:String!,$n:Int!){
  repository(owner:$owner,name:$repo){
    pullRequest(number:$n){
      reviewThreads(first:100){
        nodes{
          isResolved isOutdated path line originalLine
          resolvedBy{login}
          comments(first:50){
            nodes{databaseId url createdAt body diffHunk author{login __typename}}
          }
        }
      }
    }
  }
}'
```

Over 100 threads or 50 comments per thread: page with `pageInfo{hasNextPage endCursor}` and `after:`.

## Posting — step 8 only, after approval

One review with inline comments and the event (`COMMENT`, `REQUEST_CHANGES` or `APPROVE`), from a JSON file:

```json
{
  "commit_id": "<headRefOid>",
  "event": "COMMENT",
  "body": "<summary text>",
  "comments": [
    {"path": "app/x.rb", "line": 42, "side": "RIGHT", "body": "<comment>"},
    {"path": "app/y.rb", "start_line": 10, "line": 14, "side": "RIGHT", "body": "<multi-line comment>"}
  ]
}
```

```bash
gh api repos/<owner>/<repo>/pulls/<n>/reviews --method POST --input review.json
```

`line` is a line number in the head version of the file and must sit inside a diff hunk; a comment on a line outside the diff goes into the summary body instead. A suggestion block in a comment body:

````markdown
```suggestion
replacement lines
```
````

Reply to an existing thread, with `databaseId` of its first comment:

```bash
gh api repos/<owner>/<repo>/pulls/<n>/comments/<databaseId>/replies --method POST -f body='<reply>'
```
