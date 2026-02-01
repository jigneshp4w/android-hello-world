# GitHub Actions with Claude Integration

This directory contains GitHub Actions workflows for automated builds and AI-powered code reviews using Claude.

## Workflows

### 1. `android-build.yml`
Main CI/CD workflow that:
- ✅ Builds the Android app (debug APK)
- ✅ Runs unit tests
- ✅ Uploads build artifacts
- ✅ Performs Claude-powered code review on pull requests

## Setup Instructions

### Required Secrets

To enable Claude code reviews, you need to add your Anthropic API key as a GitHub secret:

1. **Get an Anthropic API Key**
   - Visit https://console.anthropic.com/
   - Sign up or log in
   - Navigate to API Keys section
   - Create a new API key

2. **Add Secret to GitHub Repository**
   - Go to your GitHub repository
   - Navigate to **Settings** → **Secrets and variables** → **Actions**
   - Click **New repository secret**
   - Name: `ANTHROPIC_API_KEY`
   - Value: Your Anthropic API key
   - Click **Add secret**

### Workflow Triggers

The workflows are triggered on:
- **Push** to `main` branch → Full build and test
- **Pull Request** to `main` branch → Build, test, and Claude review

### What Claude Reviews

Claude analyzes code changes in pull requests and provides:
- ✅ Code quality assessment
- ✅ Potential bugs or issues
- ✅ Security concerns
- ✅ Performance considerations
- ✅ Android best practices
- ✅ Memory leak detection
- ✅ Lifecycle management issues

### Viewing Results

**Build Results:**
- Check the **Actions** tab in your GitHub repository
- Build artifacts (APK, test results) are uploaded and available for download

**Claude Review:**
- Review results are uploaded as artifacts
- Download `claude-review` artifact to see the full analysis
- Reviews are generated only for pull requests with Kotlin, Java, or XML changes

## Customization

### Modify Review Scope

Edit `.github/workflows/android-build.yml` to change which files Claude reviews:

```yaml
# Current: Reviews .kt, .java, .xml files
CHANGED_FILES=$(git diff --name-only origin/${{ github.base_ref }}...HEAD | grep -E '\.(kt|java|xml)$' | tr '\n' ' ' || echo "")
```

### Change Claude Model

Update the model in the workflow:

```json
{
  "model": "claude-sonnet-4-5-20250929"  // Change to opus-4-5 for more detailed reviews
}
```

### Add PR Comments (Optional)

To post Claude reviews as PR comments, you need to:
1. Enable write permissions for `GITHUB_TOKEN`
2. Add this step to the workflow:

```yaml
- name: Comment PR with Review
  uses: actions/github-script@v7
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    script: |
      const fs = require('fs');
      const review = fs.readFileSync('review.md', 'utf8');
      github.rest.issues.createComment({
        issue_number: context.issue.number,
        owner: context.repo.owner,
        repo: context.repo.repo,
        body: review
      });
```

## Cost Considerations

Claude API calls are metered:
- Code reviews run only on pull requests
- Costs depend on the size of changed files
- Typical review: ~1,000-10,000 tokens (~$0.003-$0.03 per review with Sonnet)

## Troubleshooting

### Workflow Fails: "ANTHROPIC_API_KEY not found"
- Ensure you've added the secret in repository settings
- Secret name must be exactly `ANTHROPIC_API_KEY`

### Claude Review Not Running
- Reviews only run on pull requests
- Only triggers if Kotlin, Java, or XML files changed
- Check Actions tab for detailed error logs

### Build Fails
- Ensure your Android project builds locally with `./gradlew assembleDebug`
- Check that `gradlew` has execute permissions
- Review build logs in Actions tab

## Resources

- [Anthropic API Documentation](https://docs.anthropic.com/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Claude Models Overview](https://docs.anthropic.com/en/docs/models-overview)
