# Rolling back Chrono-Weave

The working prototype from before the UI/visual overhaul (6 Dec 2026) is saved on the
`backup/v1-prototype` branch. Gameplay is identical in both versions; only the look,
HUD, menus and loading screens changed.

## Fastest: Vercel (no code)
1. Open the project on vercel.com → **Deployments**.
2. Find the deployment from before the overhaul (commit "Add Chrono-Weave game, Vercel config and README").
3. Click **⋯ → Instant Rollback** (or **Promote to Production**). The live link switches back in seconds.

## Permanent: restore the file on GitHub
- On github.com, switch to the `backup/v1-prototype` branch, open `index.html`, copy it,
  then edit `index.html` on `main`, paste, and commit. Vercel redeploys automatically.

## Command line
```
git fetch origin backup/v1-prototype
git checkout origin/backup/v1-prototype -- index.html
git commit -m "Restore v1 prototype"
git push origin main
```

To return to the new version later, revert that restore commit (`git revert <commit>`).
