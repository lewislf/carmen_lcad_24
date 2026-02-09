# Installing Carmen LCAD on Ubuntu 24.04 (Noble)

This guide focuses on **Ubuntu 24.04** and highlights what changed since older guides. It also includes
practical workarounds for deprecated packages and a quick validation checklist.

## 1) Base system setup

```bash
sudo apt update
sudo apt install -y git gimp meld vim curl ca-certificates build-essential pkg-config
```

Clone the repositories:

```bash
git clone https://github.com/LCAD-UFES/carmen_lcad.git
git clone https://github.com/LCAD-UFES/MAE.git
```

Set the environment variable used by the build scripts:

```bash
export CARMEN_HOME="$PWD/carmen_lcad"
```

## 2) Core dependencies (Ubuntu 24.04 packages)

Install the modern equivalents of the 16.04 dependencies:

```bash
sudo apt install -y \
  cmake byacc flex doxygen tcsh \
  libxmu-dev libxi-dev freeglut3-dev \
  libjpeg-dev libpng-dev libtiff-dev \
  libavcodec-dev libavformat-dev libswscale-dev \
  libgstreamer-plugins-base1.0-dev \
  libcurl4-openssl-dev libusb-1.0-0-dev libudev-dev \
  libgsl-dev libfftw3-dev libespeak-dev \
  libgtk2.0-dev libgtkmm-2.4-dev libglademm-2.4-dev \
  libdc1394-dev libgtkglext1-dev
```

> **Why these?** Ubuntu 24.04 replaces several older package names (for example, `libcurl3` is
> replaced by `libcurl4-openssl-dev`, `python-dev` becomes `python3-dev`, and `libdc1394-22-dev`
> becomes `libdc1394-dev`).

## 3) Handling deprecated GTK2/GTKGL dependencies

Some visual modules still rely on legacy GTK2/GTKGL packages. When `apt` cannot find them:

1. **Prefer the Ubuntu package first** (many GTK2-related packages still live in `universe`):
   ```bash
   sudo add-apt-repository universe
   sudo apt update
   sudo apt install -y libgtk2.0-dev libgtkglext1-dev libglade2-dev
   ```

2. **If a package is missing**, build from source and install to `/usr/local`:
   ```bash
   # Example for gtkglext (if missing)
   wget https://download.gnome.org/sources/gtkglext/1.2/gtkglext-1.2.0.tar.gz
   tar -xzf gtkglext-1.2.0.tar.gz
   cd gtkglext-1.2.0
   ./configure --prefix=/usr/local
   make -j"$(nproc)"
   sudo make install
   ```

3. **Point pkg-config to /usr/local** when building Carmen modules:
   ```bash
   export PKG_CONFIG_PATH="/usr/local/lib/pkgconfig:${PKG_CONFIG_PATH}"
   ```

This avoids mixing packages from other Ubuntu releases while keeping legacy libraries isolated.

## 4) OpenCV on Ubuntu 24.04

Ubuntu 24.04 ships OpenCV 4.x. Carmen’s Makefiles still call `pkg-config --libs opencv` (no `4`).
Create a compatibility symlink so `pkg-config` resolves correctly and install Python bindings:

```bash
sudo apt install -y libopencv-dev python3-opencv
sudo ln -sf /usr/lib/x86_64-linux-gnu/pkgconfig/opencv4.pc \
  /usr/lib/x86_64-linux-gnu/pkgconfig/opencv.pc
```

## 5) Python setup (default venv)

Use system Python 3.12 with a virtual environment. To access `python3-opencv` from the venv,
either enable system site packages or install `opencv-python` via pip:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install --upgrade pip wheel
```

Install the requirements for a specific module when needed, for example:

```bash
python -m pip install -r sharedlib/inplace_abn/inplace_requirements.txt
```

## 6) Python setup (fastest option: uv)

`uv` is typically faster than Poetry for resolving and installing dependencies.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.cargo/env"
uv --version
```

If a dependency does not support Python 3.12, install and use Python 3.10 or 3.11:

```bash
uv python install 3.11
uv venv .venv --python 3.11
source .venv/bin/activate
uv pip install -r sharedlib/inplace_abn/inplace_requirements.txt
```

## 7) Build and validate

Build the core modules (expect longer build times on first compile):

```bash
export CARMEN_HOME="$PWD"
cd "$CARMEN_HOME"
./bin/make_all
```

### Validation checklist

Run these in both environments (default venv + uv) once dependencies are installed:

```bash
# Confirm OpenCV is discoverable
pkg-config --libs opencv

# Confirm that a small Python import works
python - <<'PY'
import cv2
print("OpenCV:", cv2.__version__)
PY
```

If `pkg-config` or the Python import fails, revisit sections 3–6 and ensure the correct
packages and virtual environment are active.
