🚀 ZeMosaic – Quick Start Guide
Welcome to ZeMosaic! This guide will help you get started with your first mosaic processing in just a few steps.
![image](https://github.com/user-attachments/assets/40867a02-6d37-4052-999d-f289b41c4022)

🌐 Language
Select your preferred language from the dropdown menu in the top-left corner of the application.

![image](https://github.com/user-attachments/assets/782cb1e2-5355-4a74-b43e-3efff078ba6b)


📁 Folders
Input Folder (Raws)
Click "Browse..." and select the main folder containing all your raw FITS images. Subfolders are supported.

Output Folder
Click "Browse Output Folder" and select a folder where the final mosaic and temporary files will be saved.

![image](https://github.com/user-attachments/assets/cbe531ff-7fe5-4422-b07a-172a7de20665)


🔭 ASTAP Configuration
ASTAP Executable Path
Click "Browse & Save" and locate the astap.exe file (or the ASTAP binary on your system).
➜ This path will be saved for future sessions.

![image](https://github.com/user-attachments/assets/acbbc717-113a-4ecd-9ef3-3e75514e4961)


ASTAP Data Directory (G17/H17)
Click "Browse & Save Data Dir" and select the folder containing ASTAP’s star databases (e.g., G17, H17).
➜ This path will also be saved.

🧠 Both paths are mandatory for astrometric solving to work correctly.


🧩 Mosaic & ASTAP Parameters
For a first test, the default settings are usually a good starting point:

Search Radius: 3.0

Downsample: 2

Sensitivity: 100

Clustering Threshold: 0.5

![image](https://github.com/user-attachments/assets/0ac17c49-991c-404d-9a3b-3c9b33c23553)


🧱 Stacking Options (Master Tiles)
![image](https://github.com/user-attachments/assets/53289536-28f8-4d82-837c-3da6eceb0b6d)

⚙️ Performance Options
Processing Threads:
Leave at 0 to automatically detect the optimal number of threads.
(Advanced users can manually enter a number.)

![image](https://github.com/user-attachments/assets/8959c0e8-27cb-4ece-a4f9-8cc9d2e7ec9e)


🧬 Final Assembly Options
Assembly Method:

Reproject & Coadd → High memory, best quality

Incremental → More memory-efficient for large tile sets

![image](https://github.com/user-attachments/assets/2005ecac-e900-4ba5-b099-57f306816cee)


▶️ Start Processing
Click "Start Hierarchical Mosaic"

Be patient: processing time depends on the number of images and your machine’s performance.

Watch the progress and logs in the lower section of the window.

✅ Result
Once finished, you will find:

The final mosaic (.FITS)

A PNG preview image

The .FITS file will require histogram stretching using astronomy software to reveal its details.

🎉 Happy mosaicking!