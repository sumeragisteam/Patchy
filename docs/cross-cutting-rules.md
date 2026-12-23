# Cross-cutting implementation rules

- Runtime assets are shared copy-once CMake targets that executables join through the `patchy_copy_*` helpers; never add per-target POST_BUILD copies into the shared output folder ([code-organization.md](code-organization.md)).
- Session data must outlive canvas event delivery: preserve MainWindow's canvas-detach and session-close destruction orders; references into `SmartObjectStore` do not survive `add_embedded` ([code-organization.md](code-organization.md)).
- Every submenu action under the menubar gets `QAction::NoRole`: a submenu merged into the macOS app menu crashes (issue 29; [platform.md](platform.md)).
- Read modifier state folded from the current event, not `QApplication::keyboardModifiers()` ([ui-conventions.md](ui-conventions.md)). New non-modal dialogs use `run_non_modal_dialog`; closing-sensitive dialogs funnel through `done()` ([ui-conventions-dialogs.md](ui-conventions-dialogs.md)).
- Never rely on a destructor for anything the user could lose: the bounded post-`app.exec()` worker wait can end the process without them. Startup, quit, host lookups, Qt's automatic quit: [code-organization.md](code-organization.md#app-lifecycle-startup-and-quit).
- A drag whose move does more than move an overlay must coalesce its moves (Wayland sends each motion): `coalescing_drag_active` (canvas) or `coalesce_widget_drag_moves` (widgets), every point kept if it needs its path, a queued-moves test ([rule](interactive-previews-drag-coalescing.md#rule-for-new-drags)).
- Bash heredocs rewrite backslash escapes (write a file and run it); Windows Python text mode writes CRLF (use `newline=''`).

