# 2026-12-08: Break-Fix Drill

## Completed
- Fixed 4 broken scenarios without notes (snapshot taken first)
- File permissions: `chmod 000` -> `644`
- Deleted home for `sara`: recreated from `/etc/skel`, `chown`, `chmod 700`, `restorecon`
- Nginx 403: restored read permission on the real file behind a symlink, verified 200 OK
- `/srv/team`: restored group `devs`, mode `2770` (SGID)

## Issues
- `chmod 622` was wrong; correct mode was `644`
- `apt` failed: AlmaLinux uses `dnf`
- `chmod` had no visible effect on a symlink; used `readlink -f`

## Takeaways
- Service running does not mean site works; check `error.log`
- 403 = permission, 404 = missing file, 502 = backend down
- A user and their home directory are separate things

## Weak Topics
- Numeric chmod modes, SELinux `restorecon`

## Next
- Week 2

## Proof
![break-fix terminal](../notes/screenshots/week1_day7_terminal_session.png)
