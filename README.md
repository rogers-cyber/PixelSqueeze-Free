# PixelSqueeze Free v2.0.0 – Production Edition

Compress Images Without Quality Loss

✔ Drag & Drop | Batch Processing  
✔ Preserve Folder Structure  
✔ JPG / PNG / WEBP / HEIC  
✔ Pause & Resume  
✔ Skip Existing Files  
✔ Live Speed, ETA, Counters  
✔ Auto-Open Output Folder  
✔ Logging & Crash Safety  

---

## 🚀 Overview

PixelSqueeze Free is a professional-grade desktop image compression tool built with Python. It allows you to batch compress images efficiently while preserving visual quality.

Designed for speed, simplicity, and reliability, it supports parallel processing, smart recompression, and real-time progress tracking.

---

## ✨ Features

- Drag & Drop support (requires optional dependency)
- Batch processing with multi-threading
- Preserve folder structure
- Multiple formats:
  - Input: JPG, PNG, BMP, GIF, TIFF, WEBP, HEIC
  - Output: JPG, PNG, WEBP
- Smart recompression detection
- Skip existing files
- Pause & Resume
- Live stats:
  - Speed (files/sec)
  - ETA
  - Done / Skipped / Failed counters
- Size saved analytics
- Auto open output folder
- Crash-safe logging

---

## 📦 Requirements

Install dependencies:

pip install pillow ttkbootstrap

Optional:

pip install tkinterdnd2 pillow-heif

---

## 🖥️ How to Run

python main.py

---

## 🧭 Usage Guide

1. Launch the app  
2. Add images:
   - Click ➕ Files
   - Click 📂 Folder
   - Or drag & drop files  
3. Select output format (JPG / PNG / WEBP)  
4. Adjust quality & image limit  
5. Choose output folder  
6. Click ▶ Start  

---

## ⚙️ Options Explained

- Quality → Compression level (1–100)  
- Max Images → Free version limit (max 50)  
- Preserve Folder Structure → Keeps original directory layout  
- Skip Existing → Avoid overwriting processed files  
- Auto Open Output Folder → Opens folder after completion  

---

## 🧠 Smart Compression Logic

- Converts images efficiently using Pillow  
- Avoids recompression if output is larger than input  
- Skips files intelligently when needed  

---

## 📊 Logging

Logs are stored at:

~/.pixelsqueezefree/pixelsqueezefree.log

- Rotating logs (max 1MB per file)  
- Keeps last 3 backups  
- Records errors and processing issues  

---

## ⚡ Performance

- Uses ThreadPoolExecutor for parallel processing  
- Thread count auto-adjusts based on CPU cores  
- Real-time speed and ETA calculation  

---

## 📁 Output Behavior

- Maintains folder structure (optional)  
- Automatically creates missing directories  
- Opens output folder after processing (optional)  

---

## 🛑 Limitations (Free Version)

- Maximum 50 images per batch  
- For higher limits, upgrade to Pro version  

---

## 🛠️ Built With

- Python 3  
- Tkinter + ttkbootstrap (UI)  
- Pillow (image processing)  
- Threading (parallel execution)  

---

## 📢 Credits

Developed by Mate Technologies  
https://matetools.gumroad.com  

---

## 📄 License

Free for personal and commercial use.  
Do not redistribute without permission.  

---

## 💡 Notes

- HEIC support requires pillow-heif  
- Drag & Drop requires tkinterdnd2  
- Works on Windows, macOS, and Linux  

---

## ❤️ Support

If you find this useful, consider supporting development via Gumroad.



## 📷 Preview

*(Add screenshots here in your repo for better presentation)*
