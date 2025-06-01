⚠️ Important Warnings: Resource Usage (RAM and Disk)
ZeMosaic is a powerful tool designed to process large numbers of images. However, some stages of the pipeline can be particularly resource-intensive, especially in terms of RAM and disk space. Understanding these limitations is essential for a smooth experience.

🧠 RAM Usage (Memory)
📌 Key Factors
Number of source images per master tile group (Phase 3)
→ All preprocessed images in a group are loaded into memory for alignment and stacking.

Example:

Seestar S50 (24 MB per image, float32) × 100 images = 2–4 GB of RAM per thread, including data, weight masks, and intermediate arrays.

✅ Recommendation: Limit the number of threads used in Phase 3 using the “Processing Threads” option in the GUI. (Phase 3 uses a reduced number of threads internally).
An option to automatically cap the number of images per master tile is planned.

🧩 Final Assembly Methods (Phase 5)
🔹 Reproject & Coadd (recommended for quality)
Requires loading many tiles simultaneously for background adjustment via match_background.

Example: 180 tiles = ~15 GB of RAM (with 2 threads).

⚠️ For very large mosaics: prepare for 32–64 GB of RAM, or even more.

🔹 Incremental Mode (low memory usage)
Processes tiles sequentially using in-memory accumulators.

Example:

5000×4000 pixels (3 channels) → ~1 GB

20000×20000 pixels → ~50 GB

✅ Recommendation:
Use this mode if you have limited RAM or many tiles.
Transitions between tiles may be slightly more visible.

⚙️ Number of Processing Threads
The more parallel threads you use (especially in Phases 1 and 3), the higher the total RAM usage.

💡 General RAM Tips
Monitor your system's memory usage, especially on your first large run.

If you get “Out of Memory” errors or your system becomes unresponsive:

Reduce the number of threads in the GUI settings.

Close other memory-hungry apps.

32 GB is a good baseline, and 64 GB or more may be necessary for large Reproject & Coadd runs.

💾 Disk Usage
📁 Temporary Storage Locations
Preprocessed Image Cache (.zemosaic_img_cache/)
→ .npy files (uncompressed float32 arrays)

Example:

1000 Seestar S50 images ≈ 24 GB

10,000 images ≈ 240 GB

Intermediate Master Tiles (zemosaic_temp_master_tiles/)
→ Saved as .fits (float32)

Example:

180 master tiles × 24 MB = ~4.3 GB

✅ Disk Space Recommendations
Make sure the disk containing your output folder has enough free space.

Temporary folders are cleaned up automatically after a successful run.
If the process is interrupted, you may need to delete them manually.

🐞 Reporting a Bug or Problem
🔍 Check the Logs
GUI Log: Shown in the ZeMosaic application.

File zemosaic_worker.log:
→ Located next to zemosaic_worker.py
→ Contains detailed debug and error traces (very useful).

📬 Create a GitHub Issue
Go to the [project’s GitHub Issues page](https://github.com/tinystork/zemosaic/issues)

Click on “New Issue”

Describe:

ZeMosaic version used

Your OS

Actions performed

Main parameters you configured

Expected vs actual behavior

Attach:

The full zemosaic_worker.log file
(you can use triple backticks ``` or upload it)

A screenshot of the GUI with visible parameters

A preview of the result image (if applicable)

A small reproducible dataset (if possible)

The more info you provide, the faster and more accurately we can identify and resolve issues. Thank you for helping improve ZeMosaic!