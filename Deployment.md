## Deployment steps

**Prerequisites:**
- Tests passed ✅
- Changes merged into `master` 🔀

**Steps:**

1. `npm version [<newversion> | major | minor | patch | premajor | preminor | prepatch | prerelease]`
2. `git push`
3. `npm run build && npm publish`
4. Create new release on Github

⚠️ **NOTE:**
Don't forget older versions!
