# MantOS AutoFrame

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![Pillow](https://img.shields.io/badge/Pillow-Imaging-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

A Tkinter + Pillow batch image compositor that fits every image inside a folder into exact target canvas dimensions without cropping by centering it onto a custom hex background color.

![MantOS AutoFrame Preview](screenshots/preview.png)

---

## Why This Project?

E-commerce marketplaces and web galleries require uniform image dimensions (`WxH`), while blind resizing stretches or crops product edges.

* Scales images proportionally using Lanczos resampling and centers them cleanly onto an exact target canvas filled with your chosen hex background color.
* Outputs standardized `.png` files into a separate destination folder without altering originals.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Aspect-Ratio-Safe Fitting | Uses `Image.thumbnail` (`Image.LANCZOS`) so photos never stretch or lose proportions. | Complete |
| Centered Canvas Padding | Creates a custom target `WxH` RGB canvas using any hex background color (`#RRGGBB`) and centers each image. | Complete |
| Batch Folder Processing | Processes PNG, JPG, JPEG, WEBP, and BMP files into clean PNG outputs with total count reporting. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Input/output folder pickers, size/color inputs, and Help window |
| Image Engine | `Pillow` (`Image`, `ImageTk`) | Lanczos proportional scaling, canvas compositing, PNG export, and app icon |

---

## Project Structure

```text
MantOS AutoFrame/
├── MantOS_AutoFrame.py                    # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - AutoFrame Setup.exe       # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/AutoFrame.git
   cd AutoFrame
   ```
2. Install required Python packages:
   ```bash
   pip install pillow
   ```
3. Run the application:
   ```bash
   python MantOS_AutoFrame.py
   ```
4. Optional (Windows): Install via `MantOS - AutoFrame Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
