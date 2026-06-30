🔒 Image Encryption Tool

A simple and interactive Image Encryption Tool built using HTML, CSS, and JavaScript. This project demonstrates basic image encryption by manipulating pixel values using a user-defined numeric key. Users can encrypt, decrypt, reset, and download processed images directly in their web browser.

Note: This project is intended for educational purposes to demonstrate basic image processing and simple encryption concepts. It is not suitable for securing sensitive images.

📖 Overview

This application allows users to:

Upload an image from their device.
Encrypt the image by modifying RGB pixel values with a secret key.
Decrypt the image using the same key.
Reset the image to its original state.
Download the processed image.

All operations are performed locally in the browser using the HTML5 Canvas API, so no images are uploaded to a server.

✨ Features
📂 Upload images from your computer
🖱️ Drag and drop image support
🔐 Encrypt images using a numeric key
🔓 Decrypt encrypted images
🔄 Restore the original image
💾 Download the processed image
🎨 Modern glassmorphism user interface
⚡ Fast browser-based processing
📱 Responsive design
🛠️ Technologies Used
HTML5
CSS3
JavaScript (ES6)
HTML5 Canvas API
📁 Project Structure
Image-Encryption-Tool/
│
├── index.html
└── README.md


💻 How to Use
Open the application.
Upload or drag and drop an image.
Enter an encryption key between 1 and 255.
Click Encrypt to encrypt the image.
Click Decrypt using the same key to recover the original image.
Click Download to save the processed image.
Click Reset to restore the original image.
🧠 How It Works

The application processes every pixel of the uploaded image.

Encryption

For every RGB color channel:

Encrypted Value = (Original Value + Key) mod 256
Decryption
Original Value = (Encrypted Value - Key + 256) mod 256

The alpha (transparency) channel remains unchanged.

📸 Example
Operation	Result
Upload Image	Original image is displayed
Encrypt (Key = 20)	Pixel values are shifted, producing an encrypted image
Decrypt (Key = 20)	Original image is restored
Download	Saves the processed image as PNG
🎯 Applications
Learning basic image processing
Understanding pixel manipulation
Demonstrating simple encryption concepts
Front-end JavaScript practice
Cybersecurity educational projects
⚠️ Limitations
This is not a secure encryption algorithm.
Anyone with the same key can reverse the process.
Intended only for educational and demonstration purposes.
Uses simple pixel value shifting rather than modern cryptographic techniques.
🚀 Future Improvements
XOR-based image encryption
Password-based key generation
AES image encryption support
Multiple encryption algorithms
Batch image processing
Image comparison view
Dark mode
Image quality controls
👨‍💻 Author

Charan Tej

B.Tech – Computer Science & Engineering (Cyber Security)

📄 License

This project is licensed under the MIT License.
