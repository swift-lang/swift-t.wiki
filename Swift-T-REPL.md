See [this](https://github.com/swift-lang/swift-t/issues/62) issue for current progress on the REPL feature.

## Summary
The goal is to incorporate interactive features into the Swift/T language and environment, so users could interactively run Swift code and monitor its progress, making it easier to learn Swift and prototype Swift code.

## Main features into the shell-like environment
* Monitoring commands
  * overview status including active servers and workers.
  * status of running tasks (like `ps`)
  * view all data members and inspect them while tasks are running in the background.
* To run and evaluate multiple Swift/T code snippets.