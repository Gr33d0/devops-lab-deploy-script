# Submission

Fork URL: https://github.com/Gr33d0/devops-lab-deploy-script

## Files to commit

- [ ] `deploy.sh`: your deployment script, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Walk through your script step by step. Which part guarantees the site never serves a half-copied release, and why does swapping a symlink do that?

**Your answer:**
After setting up strict error handling, helper functions, and a cleanup trap, the script runs six steps:
- it validates the version exists in incoming/ (Block 1)
- records the active current version as previous (Block 2)
- copies the new version into a temporary folder and renames it into releases/ (Block 3)
- updates the current symlink and restarts the app (Block 4)
- runs a health check and rolls back to previous if it fails (Block 5)
- deletes old releases beyond KEEP except the active one (Block 6) 

The site never serves a half-copied release because block 3 copies everything to a .tmp directory first and moves into place only after cp -r finishes.
Swapping the current symlink via ln -sfn and mv -T in switch_to guarantees that the current path changes its target in a single instant, 
without ever disappearing in between or pointing to an intermediate state. 

### Q2. Paste what your script printed when it deployed the broken version v1.2.0. How did it detect the problem and what exactly did it do to recover?

**Your answer:**
user@DESKTOP-CO0SNBA:~/devops-lab-deploy-script$ ./deploy.sh v1.2.0
14:36:37 deploy v1.2.0 (previous: v1.0.0)
14:36:37 switching current -> v1.2.0
14:36:49 health check FAILED for v1.2.0; rolling back

Block 5 runs the healthy function make a request to curl http://127.0.0.1:8090/healthz and check if gets an http error and if takes more than 2 seconds. If its not healthy changes to the previous version. 

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

== The script ==
PASS  deploy.sh exists and is executable
PASS  valid bash syntax
PASS  uses strict mode (set -euo pipefail)
PASS  uses a trap for cleanup
PASS  has a usage message
== Bad input ==
PASS  no arguments: usage and exit code 2
PASS  unknown version: exit code 2, nothing deployed
== First deploys ==
Terminated
PASS  v1.0.0 deploys (exit 0)
PASS  current points at releases/v1.0.0
PASS  the app answers with version 1.0.0
PASS  v1.1.0 deploys (exit 0) and is live
== The broken release ==
PASS  v1.2.0 is unhealthy: the script exits non-zero
PASS  ...and rolled back: current is still v1.1.0
PASS  ...and the site is up and serving 1.1.0
PASS  ...and the output says what happened (rollback)
== Repeat, prune, log ==
PASS  deploying the current version again is harmless (exit 0)
PASS  v1.5.0 is live after three more deploys
PASS  at most 3 release directories are kept
PASS  no temp or half-copied directories are left behind
PASS  the current release was never pruned
PASS  deploy.log has timestamped lines for every step

ALL CHECKS PASSED (21/21)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  /home/user/deploy-lab is gone
PASS  the app is stopped (nothing listens on 8090)
PASS  no 'python3 app.py' process is left

TEARDOWN VERIFIED (3/3)
