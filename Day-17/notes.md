# Day 17 — File Forensics 🔍🎄

## Introduction

Day 17 of Advent of Cyber 2026 focused on **Digital Forensics**, particularly file analysis, file recovery, metadata investigation, and hidden data extraction.

During this challenge, I explored how attackers can manipulate files to hide information and how forensic investigators can recover that information by examining the underlying file structure.

A file that refuses to open is not necessarily useless or permanently damaged. It may have been deliberately modified to prevent ordinary applications from recognising it. Similarly, an ordinary-looking photograph may contain metadata that reveals where and when it was taken, or even another file hidden inside it.

The investigation introduced several Linux command-line tools that help uncover information that is not immediately visible.

---

## 1. Understanding File Signatures (Magic Bytes)

The first part of the challenge introduced **magic bytes**, also known as file signatures.

A file extension such as `.jpg`, `.png`, or `.pdf` is simply a label. It does not guarantee that the file actually contains that type of data.

Computers and forensic tools can identify file formats by examining specific bytes at the beginning of a file. These bytes are called magic bytes because they act as identifiers for different file formats.

Some common file signatures include:

| File Type | Magic Bytes (Hex) | Readable Marker |
|---|---|---|
| JPEG | `FF D8 FF` | JFIF / Exif |
| PNG | `89 50 4E 47` | PNG |
| PDF | `25 50 44 46` | %PDF |
| ZIP | `50 4B 03 04` | PK |

Attackers can deliberately modify these bytes to make a file unrecognisable to ordinary applications, even when most of its contents remain intact.

### Tools used

**a) `file`**

The `file` command examines a file's contents and attempts to identify its actual format.

Example:

```bash
file suspect_file
```

If the command returns:

```text
suspect_file: data
```

It means the system cannot identify the file using its available signatures.

**b) `xxd`**

The `xxd` command displays the contents of a file in hexadecimal format, making it possible to inspect individual bytes.

Example:

```bash
xxd suspect_file | head -2
```

This displays the first two lines of the hexadecimal output.

**c) `hexedit`**

`hexedit` is a hexadecimal editor that allows investigators to modify individual bytes within a file.

Example:

```bash
hexedit suspect_file
```

In the practical example, the first byte of a PDF signature had been replaced with `00`.

The original PDF signature was:

```text
25 50 44 46
```

After identifying the surviving bytes, the missing byte was restored to `25`.

The file was then checked again:

```bash
file suspect_file
```

The system successfully identified it as a PDF document.

**Important lesson:** When investigating corrupted files, examine the surviving bytes and readable markers before attempting to repair the file. In a real investigation, preserve the original evidence and perform repairs on a working copy.

---

## 2. Metadata and EXIF Analysis

The second section focused on metadata.

Metadata is simply **data about data**. It provides additional information about a file beyond its visible contents.

For photographs, this information is commonly stored using EXIF (Exchangeable Image File Format).

Depending on the device and its settings, EXIF metadata can contain:

- Date and time the photograph was originally captured.
- Camera or phone model.
- Image dimensions.
- GPS coordinates.
- Camera settings.

This information can be useful during forensic investigations because it may help establish timelines and identify the possible location where an image was captured.

### Tool used: `exiftool`

`exiftool` is a command-line utility used to read and analyse metadata stored in different file formats.

To display all available metadata:

```bash
exiftool seized_photo.jpg
```

However, displaying every metadata field can produce a lot of information.

To retrieve only the original capture date and GPS position:

```bash
exiftool -DateTimeOriginal -GPSPosition seized_photo.jpg
```

To display GPS coordinates in decimal format:

```bash
exiftool -c "%.6f" -GPSPosition seized_photo.jpg
```

### Understanding GPS coordinates

GPS coordinates may initially appear in degrees, minutes, and seconds.

For example:

```text
40.689200 N, 74.044500 W
```

To use these coordinates in most online mapping services, they should be written in decimal format as:

```text
40.689200, -74.044500
```

The negative sign represents a western longitude. Southern latitudes also require a negative sign.

These coordinates can then be pasted into Google Maps to identify the location.

**Important lesson:** Metadata can reveal information that may not be visible in the photograph itself. However, EXIF information should be treated as evidence to investigate, not automatically as proof, because metadata can be modified or removed.

---

## 3. Discovering Hidden Information Using `strings`

The third section introduced another forensic technique: searching for readable text inside files.

Files contain bytes, and some of those bytes may represent readable characters.

Attackers can exploit this by embedding messages, filenames, or other information inside seemingly ordinary files.

### Tool used: `strings`

The `strings` command scans a file and extracts sequences of readable characters.

Example:

```bash
strings captured_image.jpg
```

The output may contain information such as:

```text
JFIF
Exif
secret_note.txt
REDACTED SECRET NOTE
```

Not every line is necessarily useful. Some output may be part of the image's internal structure.

However, discovering a filename such as `secret_note.txt` inside an image can be an important clue that another file may have been embedded within it.

**Important lesson:** Readable text inside a file can reveal clues about hidden content, even when the file appears to be an ordinary image.

---

## 4. Detecting Embedded Files Using Binwalk

Finding a suspicious filename with `strings` is only the beginning. The next step is to determine whether another file is actually embedded inside the image.

This is where `binwalk` becomes useful.

### Tool used: `binwalk`

`binwalk` is a firmware and file-analysis utility that searches through binary data for recognised file signatures and embedded content.

To scan an image:

```bash
binwalk captured_image.jpg
```

Example output:

```text
DECIMAL       HEXADECIMAL     DESCRIPTION
------------------------------------------------
0             0x0             JPEG image data, JFIF standard 1.01
12            0xC             TIFF image data, little-endian
54321         0xD431          Zip archive data, name: secret_note.txt
```

The output identifies different structures found inside the file.

Understanding the results:

- The first entry identifies the JPEG image.
- The TIFF entry is part of the image's internal metadata structure.
- The ZIP archive entry indicates that another archive has been embedded inside the image.

The decimal and hexadecimal values indicate where the identified structures begin within the file.

One important distinction is that the hidden archive is a ZIP file, even though the file contained inside it is named `secret_note.txt`.

---

## 5. Extracting Hidden Files Using Unzip

After identifying the embedded ZIP archive, the next step is to extract its contents.

### Tool used: `unzip`

For an unprotected archive:

```bash
unzip captured_image.jpg
```

The extraction may produce a warning similar to:

```text
warning: extra bytes at beginning or within zipfile
(attempting to process anyway)
```

This warning occurs because the image data exists before or around the embedded ZIP archive.

It does not necessarily mean the extraction has failed.

If the archive is password-protected, the password must be supplied to extract its contents.

The syntax demonstrated in the challenge was:

```bash
unzip -P thepassword file.jpg
```

The password is supplied using the `-P` option.

A password-protected archive can also provide investigators with another lead: the password may be hidden elsewhere in the available evidence.

**Important lesson:** Files can contain other files without making that information immediately obvious to someone viewing them normally.

---

## 6. Summary of Tools and Commands

Throughout Day 17, I explored several tools commonly useful in file and digital forensic investigations.

| Tool | Purpose | Example |
|---|---|---|
| `file` | Identifies actual file formats | `file suspect_file` |
| `xxd` | Displays file contents in hexadecimal | `xxd suspect_file` |
| `hexedit` | Examines and modifies individual bytes | `hexedit suspect_file` |
| `exiftool` | Extracts file metadata | `exiftool photo.jpg` |
| `strings` | Extracts readable text from files | `strings photo.jpg` |
| `binwalk` | Detects embedded files and signatures | `binwalk photo.jpg` |
| `unzip` | Extracts ZIP archive contents | `unzip file.jpg` |

---

## 7. Key Takeaways

Day 17 helped me understand that investigating a suspicious file requires looking beyond its visible appearance.

My main takeaways were:

1. **File extensions can be misleading:** The actual file format can be determined by inspecting its magic bytes.
2. **Corrupted files may be recoverable:** Damaging a file signature does not necessarily destroy the data inside the file.
3. **Hexadecimal analysis is valuable:** Tools such as `xxd` and `hexedit` help investigators inspect and repair file structures.
4. **Metadata provides forensic clues:** EXIF information can reveal timestamps, device details, and geographical information.
5. **Readable text can expose hidden information:** `strings` helps identify suspicious messages and filenames embedded in files.
6. **Files can contain other files:** `binwalk` helps identify embedded archives and other file structures.
7. **Extraction reveals additional evidence:** `unzip` can recover files concealed inside another file.

## 8. Conclusion

Day 17 was a practical introduction to file forensics and the importance of examining the underlying structure of digital evidence.

I learned how to approach corrupted files, inspect hexadecimal data, retrieve metadata, identify suspicious text, and detect embedded archives.

One of my biggest takeaways was that a file should never be judged by its name or appearance alone. Information that seems hidden or inaccessible may still be recoverable through proper forensic analysis.

This challenge strengthened my
