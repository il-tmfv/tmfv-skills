# GitHub commands for `tmfv-pr-comments`

`<n>` is the PR number, `<owner>/<repo>` its repository. Run from the user's checkout. Every command before *Posting* only reads.

## Step 1 — metadata and checkout

```bash
gh pr view <n> --repo <owner>/<repo> --json number,url,title,body,author,state,baseRefName,headRefName,headRefOid,commits,closingIssuesReferences
gh api user --jq .login
git fetch origin <headRefName> <baseRefName>
git rev-parse --abbrev-ref HEAD   # must be <headRefName>
git rev-parse HEAD                # must be <headRefOid>
git status --porcelain
```

## Step 2 — comments

Review summaries and conversation comments:

```bash
gh pr view <n> --repo <owner>/<repo> --json reviews,comments
```

Inline threads with their state — REST has no resolved flag, so use GraphQL. A `__typename` of `Bot` marks a bot; so does a login ending in `[bot]`. Keep the thread `id` (for resolving) and the first comment's `databaseId` (for replying).

```bash
gh api graphql -F owner=<owner> -F repo=<repo> -F n=<n> -f query='
query($owner:String!,$repo:String!,$n:Int!){
  repository(owner:$owner,name:$repo){
    pullRequest(number:$n){
      reviewThreads(first:100){
        nodes{
          id isResolved isOutdated path line originalLine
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

## Posting — step 7 only, after approval

Reply inside an inline thread, with `databaseId` of the thread's first comment:

```bash
gh api repos/<owner>/<repo>/pulls/<n>/comments/<databaseId>/replies --method POST -f body='<reply>'
```

Reply to a review summary or a conversation comment — a conversation comment opening with the quote:

```markdown
> <quoted part of the original>

<link to the original> — <reply>
```

```bash
gh pr comment <n> --repo <owner>/<repo> --body-file reply.md
```

Check that a fix is pushed before its reply goes out:

```bash
git fetch origin <headRefName> && git branch -r --contains <sha> | grep -q "origin/<headRefName>"
```

Resolve a thread, only where the user approved it:

```bash
gh api graphql -F id=<threadId> -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}'
```
