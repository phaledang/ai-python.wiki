# Switch to your branch
git checkout your-branch

# Merge the feature branch
git merge feature-branch

# Resolve conflicts using "mine"
git diff --name-only --diff-filter=U | xargs git checkout --ours

# Mark conflicts as resolved
git add .

# Complete the merge
git commit