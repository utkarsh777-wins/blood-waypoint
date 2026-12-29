# Waypoint

Waypoint wraps a command with local checkpoints. It never invokes Git or writes commits. Run it from the root of the workspace you want to capture. Keep the executable outside that tree.

## Build

Tested on Linux with Anomaly Blood `blood 0.0.26 (#9278c48e, store vintage #33f2e756)`.

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
blood check
blood lint
blood test
blood build -o /tmp/waypoint
```

The root package and lockfile pin first-party dependencies. The v0.0.26 terminal runtime needs FFI and Env access. The package declares terminal and ui.tokens directly alongside tui, with terminal authority on its direct edge. verify is test-only. No compiler patches, daemon, custom filesystem adapter, crypto or TLS dependencies are needed. The implementation uses explicit service providers and avoids shorthand constant patterns that bind locals in this release.

## Try it in a scratch directory

```sh
cd "$(mktemp -d)"
export PATH="/tmp:$PATH"
waypoint init
echo original > example.txt
waypoint save -m baseline
waypoint run -- sh -c 'echo changed > example.txt'
waypoint log
waypoint diff 1 3
waypoint ui
waypoint restore 1
cat example.txt
waypoint delete 3
waypoint gc
```

* **Save** prints a monotonic ID. The log marks the current parent with a star, followed by ID, parent (0 for a root), Unix nanoseconds, message, optional argv and exit status. Restoring an older snapshot branches subsequent saves. All branches remain available.
* **Run** passes argv directly and inherits output streams. It records a second snapshot even on nonzero exit and returns the child's status (128 plus signal for signals). Launch errors record 127 and report a wrapper error. A killed wrapper can leave only the before snapshot.
* **Diff** compares file paths, bytes and regular-file mode bits. A, M and D identify additions, modifications and deletions. Text shows one replacement hunk with common prefix and suffix lines removed. Invalid UTF-8 content gets a binary marker. The viewer shows changes relative to each parent. Use h/l for older/newer, j/k for scrolling and q to quit.
* **Restore overwrites unsaved changes**, including removing extra files. Save anything you need first. After a crash, run `waypoint log` before editing to complete recovery.
* **Delete** removes a leaf only. Deleting the current head moves its pointer to the parent without changing files. GC validates every retained snapshot before removing unused blobs and staging remnants.

## Storage and recovery

The checksummed JSON index in `.checkpoints/` holds complete file lists and parent links. Diffs are derived from those lists. Each blob name combines XXH64, CRC32C and length. Save compares bytes before reuse and rejects collisions. These checks detect accidental corruption and provide no authentication. Keep the store private. Command arguments and files can contain secrets. Add `.checkpoints/` to your Git exclusions if needed.

A nonblocking advisory lock serializes commands, including the entire wrapped process and viewer. Save flushes blobs before atomically replacing the index. Restore verifies blobs, stages files on the same filesystem, durably records a pending target, then replaces individual files by rename and flushes directory changes before clearing the intent. Recovery can reconstruct consumed staging files from immutable blobs. A transient error triggers a retry. A reported failure can therefore leave the target installed. Persistent failures require fixing the underlying problem and running Waypoint again.

Atomicity covers individual file publication and the recovered tree. Other programs can see intermediate changes during replay or between a crash and recovery. Use a quiescent workspace on a local filesystem with working rename, locking and fsync. Keep enough free space for a full staged tree. Assume trusted commands, no other writers, no nested mounts and no tampering with the store. This tool provides no sandbox.

The fixed exclusions are entries named `.git` and `.checkpoints` at any depth. Ancestors needed to contain excluded entries survive. Git ignore patterns are not interpreted. Supported trees contain UTF-8 names, directories and regular files. Links and special entries are rejected during scanning. Regular-file permissions are subject to umask. Directory modes, ownership, hard-link relationships, extended attributes and file times are outside the snapshot. Whole files, history and viewer diffs are held in memory. The format targets modest local workspaces.

## Verification

The engine asks for std.sys.Fs, Clock and Process where needed. The CLI provides host services. Tests use SimDisk, SimFs and a fixed clock. Cut sweeps inject failures before and after each mutating edge and simulate power loss across 16 crash seeds. Separate EIO sweeps check the immediate tree, including GC interrupted between unlinks. Additional cases cover corrupt data, nested exclusions and leaf deletion.

The pkg/verify model exhausts a finite abstraction with two checkpoints, one shared blob, two private blobs and a two-file restore. It checks retention and whole-tree outcomes at operation boundaries, including recovery. This proof covers the abstraction only. Tape tests compare actual filesystem operations with a reference map using shrinkable edit/save/restore sequences. Navigation is pure and tested without a TTY.
