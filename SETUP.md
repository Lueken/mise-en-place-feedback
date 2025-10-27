# mise-en-place-feedback Setup Guide

This guide walks you through setting up the public feedback repository for Mise en Place.

## Step 1: Create the GitHub Repository

1. Go to GitHub and create a **new public repository** named `mise-en-place-feedback`
2. Initialize it with the README.md from this folder
3. Keep it public so users can view and comment on issues

## Step 2: Add Issue Templates

1. Copy the `.github` folder structure to your new repository:
   ```
   mise-en-place-feedback/
   ├── .github/
   │   └── ISSUE_TEMPLATE/
   │       ├── bug_report.yml
   │       └── feature_request.yml
   └── README.md
   ```

2. Commit and push these files to the repository

## Step 3: Create GitHub Labels

Navigate to your repository's Issues → Labels and create the following labels:

**Bug Labels:**
- `bug` (red, #d73a4a) - Something isn't working
- `user-reported` (blue, #0075ca) - Reported by end users
- `priority: critical` (dark red, #b60205) - Critical priority
- `priority: high` (orange, #d93f0b) - High priority
- `priority: medium` (yellow, #fbca04) - Medium priority
- `priority: low` (green, #0e8a16) - Low priority

**Feature Request Labels:**
- `enhancement` (light blue, #a2eeef) - New feature or request
- `user-requested` (blue, #0075ca) - Requested by end users

These labels are automatically applied by the app when users submit feedback.

## Step 4: Create GitHub Personal Access Token

1. Go to GitHub Settings → Developer settings → Personal access tokens → [Tokens (classic)](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Name it: `Mise en Place Public Feedback`
4. Select scope: **`public_repo`** (Access public repositories)
5. Click "Generate token"
6. **Copy the token immediately** (you won't be able to see it again)

## Step 5: Update Your Application Environment

Add these variables to your `.env` file:

```env
# Public repo for user-submitted bug reports and feature requests
GITHUB_PUBLIC_TOKEN=ghp_your_generated_token_here
GITHUB_PUBLIC_REPO=your-username/mise-en-place-feedback
```

Replace:
- `ghp_your_generated_token_here` with your actual token from Step 4
- `your-username` with your GitHub username

## Step 6: Deploy the Updated Code

1. Commit the changes to your main application repository:
   ```bash
   git add config/services.php app/Http/Controllers/BugReportController.php .env.example
   git commit -m "Add public feedback repository for user bug reports and feature requests"
   git push
   ```

2. Update your production environment variables in Railway/your hosting platform:
   - Add `GITHUB_PUBLIC_TOKEN`
   - Add `GITHUB_PUBLIC_REPO`

3. Restart your application to apply the changes

## Step 7: Test the Integration

1. Visit your Mise en Place application
2. Click the "Feedback" button in the bottom-left corner
3. Click "Report Bug" or "Suggest Feature"
4. Fill out the form and submit
5. Check your `mise-en-place-feedback` repository for the new issue

## What Gets Auto-Captured

When users submit feedback through your app, the following information is automatically captured:

**For Bug Reports:**
- Page URL where the bug occurred
- Browser and user agent information
- User name and email (if logged in)
- User ID
- Timestamp
- IP address (for abuse prevention)

**For Feature Requests:**
- Page URL where the request originated
- User name and email (if logged in)
- User ID
- Timestamp

All this information is included in the GitHub issue body, making it easy to follow up with users.

## Repository Structure

```
mise-en-place-feedback/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.yml          # Bug report template
│       └── feature_request.yml     # Feature request template
├── README.md                        # Public-facing repository info
└── SETUP.md                         # This setup guide
```

## Benefits of This Setup

1. **Public Transparency**: Users can see what issues are being tracked
2. **Community Engagement**: Users can upvote and comment on issues
3. **Automatic Context**: All system info is captured automatically
4. **Separation of Concerns**: Public feedback is separate from private development issues
5. **No Access Issues**: Users don't need access to your private repository

## Troubleshooting

### Issues Not Being Created

1. Verify your `GITHUB_PUBLIC_TOKEN` is correct
2. Ensure the token has `public_repo` scope
3. Check that `GITHUB_PUBLIC_REPO` is formatted as `owner/repository`
4. Look at Laravel logs for detailed error messages: `tail -f storage/logs/laravel.log`

### Users Can't See Issues

1. Ensure the repository is **public** (not private)
2. Check repository settings → Visibility

### Labels Not Applied Automatically

Create the labels manually in your repository (see Step 3)

## Need Help?

If you encounter issues, check:
1. Laravel logs: `storage/logs/laravel.log`
2. GitHub API rate limits: https://api.github.com/rate_limit
3. Token permissions: https://github.com/settings/tokens
