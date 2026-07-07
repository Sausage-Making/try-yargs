# DO NOT USE YARGS - AMATEURISH CODE!!!

**Unbelievable for a long standing and widespread program, but true:**
  * For "bun xy.js" not "xy.js", but "bun.exe" is returned as program name - not only the calculation done by the internal "hideBin" to distinguish runtime environment and executed script is arbitrary and error prone, also the hardwired assumption that unknown binaries have to be ".exe" files is a very big red stop sign for trusting a package
