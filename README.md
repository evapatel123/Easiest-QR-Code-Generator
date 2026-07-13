# Easiest QR Code Generator

The absolute easiest way to turn **ANY** link or text into a high-quality QR code using Python. This project is lightweight, simple to use, and runs perfectly inside Jupyter Notebooks, Google Colab, or standard Python scripts. Literally just takes 5 minutes or less to code, run and understand!

---

## 🚀 Features
* **Zero Hassle:** Generates a QR code in seconds with minimal code.
* **Universal:** Works with any URL, social media link, or plain text.
* **Notebook Friendly:** Automatically displays the generated QR code directly inside your Jupyter/Colab notebook environment.

---

## 🛠️ Prerequisites & Installation

Before running the script, make sure you have the required library installed. Open your terminal or a notebook cell and run:

```bash
pip install qrcode[pil]
```
---

## Run the python code on VS Code

To make this QR code generator using vs code and python, the following code is recommended:
import qrcode
```
url = input("Enter the URL: ").strip()
file_path = "qrcode.png"

qr = qrcode.QRCode()
qr.add_data(url)

img = qr.make_image()
img.save(file_path)

print("QR Code was generated successfully!")

# Opens the image automatically on your computer
img.show()
```

Before doing that make sure you run the following command on your terminal:
```
pip install qrcode[pil]
```
