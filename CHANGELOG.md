# Changelog

All notable changes to this project will be documented in this file.

This project adheres to [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and follows [Semantic Versioning](https://semver.org/).

## [0.1.3] - 2026-12-22

### Build system 🛠️

- Raise the minor version for a breaking change before 1.0 (#22)
- Update pin-project-lite to 0.2.19 (#28)

### CI/CD ⚙️

- Move shared workflows to v2.1 (#17)
- Open the release PR as the organisation's ci app (#19)
- Move to the shared workflows v3.2 (#24)
- Build, tag and release through the shared workflows v4.1.0 (#29)

### Fixed 🐛

- Update rust crate clap to 4.6.8 (#18)
- Update rust crate clap to 4.6.9 (#23)
- Update rust crate clap to 4.6.10 (#25)
- Update non-major (#26)
- Update rust crate tokio to 1.55.0 (#27)

### Miscellaneous 🧹

- Update svaroglab/.github action to v3 (#20)

## [0.1.2] - 2026-11-11

### Build system 🛠️

- Track the lockfile and check it with cargo-deny (#14)

### Documentation 📚

- Give the cost of a process per request instead of a closed wsl issue

### Miscellaneous 🧹

- Update svaroglab/.github action to v2 (#15)

### Tests ✅

- Give the exit-status test a server that exits on the transport's end

## [0.1.1] - 2026-11-05

### Fixed 🐛

- End streams closed after an empty write and parse log filters alike on both sides

## [0.1.0] - 2026-10-31

### Added ✨

- Share the client and server sides of a wsl relay

### Changed 🔧

- Name the steps of closing the link and of forwarding a server line
- Share the yamux and logging setup, and split the mux drivers

### Fixed 🐛

- Report the server's exit status when its pipes close first

### Miscellaneous 🧹

- Initialize the repository
