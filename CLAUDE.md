## Gentoo packaging

Changes are deployed to the system niri install via a Portage user patch.
The patch is based on the `offscreen-frame-throttle-rate-v26.04` branch,
which is rebased onto the `v26.04` tag to match `gui-wm/niri-26.04`.

After any changes to this branch, regenerate the patch and rebuild.
**Important:** Check the number of commits on the branch (`git log --oneline v26.04..HEAD | wc -l`) and use the correct `-N` value in format-patch.

```bash
git -C ~/Projects/Code/niri format-patch -6 offscreen-frame-throttle-rate-v26.04 --stdout | sudo tee /etc/portage/patches/gui-wm/niri/disable-offscreen-frame-throttle.patch
sudo emerge -1 gui-wm/niri
```

The patch file lives at `/etc/portage/patches/gui-wm/niri/disable-offscreen-frame-throttle.patch`.
