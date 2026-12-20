# Install the Ryuga profile

1. Open https://github.com/new while signed in as Ryuga-1701.
2. Create a **public** repository named exactly `Ryuga-1701`. Do not choose a different name.
3. Extract this archive. Upload the contents (not the outer folder) into the repository. Make sure the README.md, assets/ryuga-banner.svg, and .github/workflows/profile.yml paths match exactly. The .github directory may be hidden on your computer.
4. If GitHub's web upload omits the hidden folder, use **Add file → Create new file**, enter `.github/workflows/profile.yml` as the filename, then paste the contents of the workflow file and commit.
5. Go to Actions → Update profile visuals → Run workflow. Select your default branch and click Run workflow. If Actions are disabled, enable them first.
6. After the workflow finishes, the output branch will contain the stats image and contribution snake. Refresh https://github.com/Ryuga-1701. The activity images won't work until the initial workflow succeeds.

The workflow uses the repository's built-in GitHub token; do not create or share a personal token. If your repository policies block pushes to output, check Settings → Actions → General and allow the necessary workflow permissions where available.

The snake uses real contribution data. It does not create fake activity. The stats are public counts fetched daily. Technology badges represent interests, not claimed proficiency. Update the project list as you complete real projects.

The banner and stats layout are original; the snake generator and deployment actions are third-party open-source components. No GitHub credentials are included.
