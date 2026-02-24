# PhotoFork

PhotoFork is a lightweight and fast image editor written in C using GTK3.  
It is designed to be simple, efficient, and compatible with older Windows systems (minimum: Windows 7).

---

## ✨ Features

- Open and save images (PNG, JPG, BMP)
- Basic editing tools
- Zoom and image navigation
- Image transformations (rotate, flip, resize)
- Simple filters (grayscale, brightness, contrast)
- Lightweight and portable
- Windows 7 compatible

---

## 🎯 Goals

PhotoFork aims to:

- Stay lightweight and fast
- Provide essential image editing tools
- Avoid unnecessary bloat
- Remain compatible with older systems
- Be fully open source under the MIT License

---

## 🛠 Built With

- C
- GTK3
- GdkPixbuf
- MinGW / MinGW-w64

---

## 💻 System Requirements

Minimum:
- Windows 7
- 32-bit or 64-bit processor
- GTK3 runtime libraries

Recommended:
- Windows 10 or newer
- 4 GB RAM or more

---

## 🚀 Building From Source

### Install Dependencies (MSYS2)

```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-gtk3
```

### Compile

```bash
gcc photo_fork.c -o PhotoFork.exe `pkg-config --cflags --libs gtk+-3.0`
```

Make sure you are using the MinGW shell when compiling.

---

## 📦 Distribution

PhotoFork can be distributed as:

- Portable version (EXE + required DLLs)
- Windows installer (Inno Setup / NSIS)

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository  
2. Create a feature branch  
3. Commit your changes  
4. Open a Pull Request  

---

## 📄 License

This project is licensed under the MIT License.  
See the LICENSE file for details.
