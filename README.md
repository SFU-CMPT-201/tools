# CMPT 201 Tools

This repo has the newest versions of two programs used in SFU's CMPT 201:

- **`record`** records your terminal while you work on an assignment.
- **`policy-review`** checks your assignment repo for problems with your recordings before you submit.

Both are already installed in the course container. You don't need to clone this repo or download
anything from it by hand.

## Updating

Update when the course staff ask you to, or if you think you have an old version.

1. If you are recording, enter `exit` to stop. `record` can't be updated during a recording.
2. In the course container, run both commands, so that the two programs match:

   ```bash
   record --update
   policy-review --update
   ```

3. Check the versions:

   ```bash
   record --version
   policy-review --version
   ```

Updating doesn't change your assignments or your saved recordings.

These commands update only these two programs. Other changes to the course container, such as to nvim
or the shell, need a new container. The course staff will tell you if you need one.

## Releases

All versions are on the [releases page](https://github.com/SFU-CMPT-201/tools/releases). The update
commands always install the one marked **Latest**.

Each release has a file for each type of computer: `amd64` for Intel and AMD, and `arm64` for ARM,
such as Macs with Apple silicon. The update commands choose the right one for you.

## Problems?

If an update fails, check your internet connection and try again. If it still fails, ask the course
staff, and include the error message.
