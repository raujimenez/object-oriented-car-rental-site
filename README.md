# Rental vehicle management system

A C++17 / gtkmm 3 desktop app for managing a small vehicle rental business: add vehicles, add renters, rent and return vehicles, and list current vehicles and renters.

![Main window](make_toolbar.png)

The help dialog (Help menu) explains each action:

![Help dialog](license_attributions_evidence.png)

`git.png` is a screenshot of the project's git history from the course submission.

## Layout

- `vehicle.*`, `renter.*`, `rental_site.*` - model (no GUI dependencies)
- `view.*` - text rendering of the model
- `controller.*`, `main_window.*`, `dialog.*`, `main.cpp` - gtkmm GUI
- `test_*.cpp` - console tests for the model and view
- `UML.xmi` - class diagram

## Dependencies

- A C++17 compiler (g++ or clang++) and `make`
- gtkmm 3.0 development files and `pkg-config` (GUI only):
  - Debian/Ubuntu: `sudo apt install build-essential libgtkmm-3.0-dev pkg-config`
  - Fedora: `sudo dnf install gcc-c++ gtkmm30-devel`
  - macOS: `brew install gtkmm3 pkg-config`

## Build and run

```
make          # builds ./main (needs gtkmm)
./main
```

## Tests

```
make test
```

Builds and runs `test_vehicle`, `test_rental_site` and `test_view`. These do not need gtkmm. Each test writes its output to `errors_*.txt` (stderr), so inspect those files to review results. `make clean` removes build products.
