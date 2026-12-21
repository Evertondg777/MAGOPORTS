# Build on Windows x64

Install Visual Studio C++ build tools, Windows SDK with DXC, Rust via rustup, Node.js 24 and pnpm 10. Use a clean checkout. The workspace pins Rust 1.98.1. Run from the repository root in PowerShell.

~~~powershell
cargo test --locked -p larp-overlay
cargo build --release --locked -p larp --bin vodka -j 5
cd launcher
pnpm install --frozen-lockfile --ignore-scripts
node --test tests/*.test.mjs
pnpm build
cd src-tauri
$env:CARGO_PROFILE_DEV_DEBUG=0
cargo build --locked
Copy-Item target/debug/larp-launcher.exe MagoPorts.exe
~~~

The core output is target/release/vodka.exe relative to the repository root. Keep the previous core intact. Give the new core a distinct name and select its path in the launcher. See UPSTREAM.md for runtime dependencies. The source package alone does not include a ready-to-play installation.

For the optional Ryzen build and overlay preview commands, see MAGOPORTS.txt. Only use znver3 on compatible hardware.
