Automated tool to open issues and pull requests based on the following:

- Number of lines changed in a pull request
- Check for one or more lifecycle badges
- Closing issues that are stale
- Closing pull requests that are stale
- Checking for a compliance file, and compliance status
- Checking for a license file
- Request for topic of ministry code
- Request for words matter topic

Uses [probot](https://www.npmjs.com/package/probot) to listen to webhooks. Two approaches to use data, can either persist data directly through the repomountie app, or use repomountie for linting and creating github issues, pr's and comments and query via the github API for total metrics in a separate app.