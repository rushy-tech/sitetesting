name: Ping-Pong Bot
on:
  issue_comment:
    types: [created]

permissions:
  issues: write

jobs:
  reply:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/github-script@v6
        with:
          script: |
            const body = context.payload.comment.body || '';
            if (body.toLowerCase().includes('ping')) {
              const issue_number = context.payload.issue.number;
              await github.rest.issues.createComment({
                owner: context.repo.owner,
                repo: context.repo.repo,
                issue_number,
                body: 'pong'
              });
            }

      
