Fork sync did not publish town/patched.
main was not pushed. Backup tags are not moved.

cherry-pick of 746443969258121122ef25c8886f02c4ec0062a2 conflicted. town/patched was not moved.
Unmerged paths:
crates/tsrs_compiler/src/file_include.rs
crates/tsrs_compiler/tests/integration/main.rs
Auto-merging crates/tsrs_compiler/src/file_include.rs
CONFLICT (content): Merge conflict in crates/tsrs_compiler/src/file_include.rs
Auto-merging crates/tsrs_compiler/src/lib.rs
Auto-merging crates/tsrs_compiler/tests/integration/main.rs
CONFLICT (content): Merge conflict in crates/tsrs_compiler/tests/integration/main.rs

error: could not apply 74644396... compiler: expose the kind and the referencing file of include reasons
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"

Do not merge this pull request. It only records the failure. docs/FORK.md describes the stack and the token.
