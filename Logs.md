# Logs

The `run.sh` scripts for all stages of glaucus' source version log both of their `stdout` and `stderr` into separate files `out.log` and `err.log` respectively, which are stored in a numbered folder `n` that represents the current count of the build process.

Although, this method successfully stores the entire output of the build process, it doesn't correctly store the chronological order for the `stderr` messages (this can be solved by using a bashism, but all of glaucus' scripts are written in POSIX shell intended to be ran with dash, and the method for storing the chronological order correctly doesn't work with dash).

The output of the entire build process (with correct chronological order) is also displayed in the current terminal window that's being used to run the `run.sh` script.