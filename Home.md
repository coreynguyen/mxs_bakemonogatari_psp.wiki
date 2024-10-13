# Bakemonogatari PSP Model Importer Wiki

Welcome to the **Bakemonogatari PSP Model Importer** wiki! This documentation provides in-depth technical details about the model file formats used in the PSP game *Bakemonogatari Portable*, including how to extract and interpret `.amo` and `.amt` files. Additionally, it acknowledges existing tools and scripts that complement this importer.

## Table of Contents

- [Overview](#overview)
- [File Extraction](#file-extraction)
  - [CRI Ware CPK Files](#cri-ware-cpk-files)
  - [Using QuickBMS](#using-quickbms)
- [File Formats](#file-formats)
  - [AMO File Structure](#amo-file-structure)
  - [AMG File Structure](#amg-file-structure)
  - [VertexGroup and Vertex Structures](#vertexgroup-and-vertex-structures)
- [BMS Scripts](#bms-scripts)
  - [AMO to AMG Splitter](#amo-to-amg-splitter)
  - [SubAMG to .3ds Converter](#subamg-to-3ds-converter)
  - [Custom AMO to AMG Script](#custom-amo-to-amg-script)
- [Additional Tools](#additional-tools)
  - [Python Import Scripts](#python-import-scripts)
- [References](#references)
- [Acknowledgments](#acknowledgments)

---

## Overview

The *Bakemonogatari Portable* game for PSP utilizes proprietary file formats to store 3D model data. Specifically, `.amo` files contain mesh data, while `.amt` files store texture information. These files are packaged within CRI Ware's CPK archives. This wiki provides detailed information on extracting and interpreting these files to import models into Autodesk 3ds Max using the provided MaxScript.

---

## File Extraction

### CRI Ware CPK Files

The game's assets, including `.amo` and `.amt` files, are stored within CRI Ware CPK archives. There are typically three CPK files associated with the game:


- `INSDIRrom.cpk`
- `USRDIRromrom.cpk`
- `USRDIRromexrom.cpk`

**Note:** Extracting these files correctly is crucial for accessing the model data.

### Using QuickBMS

**QuickBMS** is a versatile tool used to extract files from various archive formats, including CRI Ware CPK. To extract `.amo` and `.amt` files:

1. **Download QuickBMS** from [aluigi's website](https://aluigi.altervista.org/quickbms.htm).
2. **Obtain the CPK Extraction Script:**

   - Download the `cpk.bms` script from [here](https://aluigi.altervista.org/bms/cpk.bms).

3. **Extraction Steps:**

   - **Run QuickBMS:**
     - Launch QuickBMS and select the `cpk.bms` script.
   
   - **Select CPK Archive:**
     - Choose the desired CPK file (e.g., `USRDIRromrom.cpk`).
   
   - **Choose Output Directory:**
     - Specify a folder where the extracted files will be saved.
   
   - **Extract Files:**
     - QuickBMS will unpack the CPK archive, extracting files like `_NULL_` which contain `.amo` and `.amt` data.

4. **Handling Extracted Files:**
   
   - The extraction process may result in files named `_NULL_`. These are containers for `.amo` and `.amt` data.

   - **Rename Files Accordingly:**

     - Manually rename these files with `.amo` or `.amt` extensions based on their content.

     - Alternatively, use scripts to automate the renaming process.


---



## File Formats

Understanding the structure of `.amo` and `.amt` files is essential for accurate model importing. Below are detailed descriptions of these file formats.

### AMO File Structure

The `.amo` file begins with the identifier `#AMO` followed by various headers and data sections.

| **Relative Position** | **Data Type** | **Size (Bytes)** | **Variable Name** | **Description**                           |
|-----------------------|---------------|-------------------|--------------------|-------------------------------------------|
| 0x00                  | Char[4]       | 4                 | `idstring`         | File identifier, should be `#AMO`         |
| 0x04                  | Int           | 4                 | `unknown001`       | Offset to another offset table            |
| 0x08                  | Int           | 4                 | `unknown002`       | Padding or reserved                       |
| 0x0C                  | Int           | 4                 | `unknown003`       | Padding or reserved                       |
| 0x10                  | Int           | 4                 | `numEntries`       | Number of entries                          |
| 0x14                  | Int           | 4                 | `offset`           | Offset to the entries                      |
| 0x18                  | Int           | 4                 | `count`            | Count related to entries                   |
| 0x1C                  | Int           | 4                 | `unknown007`       | Similar to `unknown001`                    |
| 0x20                  | Int           | 4                 | `unknown008`       | Possibly a count or flag                   |
| ...                   | ...           | ...               | ...                | ...                                       |



**Note:** The exact meaning of some fields is inferred and may require further analysis.



### AMG File Structure



Within the `.amo` file, there are multiple `.amg` sections, each starting with the identifier `#AMG`.



| **Relative Position** | **Data Type** | **Size (Bytes)** | **Variable Name** | **Description**                                 |
|-----------------------|---------------|-------------------|--------------------|-------------------------------------------------|
| 0x00                  | Char[4]       | 4                 | `idstring`         | Section identifier, should be `#AMG`            |
| 0x04                  | Int           | 4                 | `amg01`            | Typically `0x20`, possibly an offset            |
| 0x08                  | Int           | 4                 | `amg02`            | Typically `0x01`, possibly a version            |
| 0x0C                  | Int           | 4                 | `amg03`            | Padding or reserved                             |
| 0x10                  | Int           | 4                 | `amg04`            | Count relating to repeating matrices or bones    |
| 0x14                  | Int           | 4                 | `amg05`            | Offset to name table or additional data          |
| 0x18                  | Int           | 4                 | `amg06`            | Count related to objects or sections            |
| 0x1C                  | Int           | 4                 | `amg07`            | Offset to name table if not zero                |
| ...                   | ...           | ...               | ...                | ...                                             |


### VertexGroup and Vertex Structures



Vertices and their associated data are stored within `VertexGroup` structures, which contain multiple `Vertex` entries.



#### VertexGroup Structure



| **Relative Position** | **Data Type** | **Size (Bytes)** | **Variable Name** | **Description**                       |
|-----------------------|---------------|-------------------|--------------------|---------------------------------------|
| 0x00                  | Int           | 4                 | `field1`           | Unknown                               |
| 0x04                  | Int           | 4                 | `field2`           | Unknown                               |
| 0x08                  | Int           | 4                 | `field3`           | Unknown                               |
| 0x0C                  | Short         | 2                 | `numVerts`         | Number of vertices in the group       |
| 0x0E                  | Short         | 2                 | `unknown`          | Unknown                               |
| ...                   | ...           | ...               | ...                | ...                                   |


#### Vertex Structure



Each `Vertex` consists of 8 floats (32 bytes), representing UV coordinates, normals, and vertex positions.



| **Relative Position** | **Data Type** | **Size (Bytes)** | **Variable Name** | **Description**           |
|-----------------------|---------------|-------------------|--------------------|---------------------------|
| 0x00                  | Float         | 4                 | `U`                | U texture coordinate      |
| 0x04                  | Float         | 4                 | `V`                | V texture coordinate      |
| 0x08                  | Float         | 4                 | `NX`               | Normal X component        |
| 0x0C                  | Float         | 4                 | `NY`               | Normal Y component        |
| 0x10                  | Float         | 4                 | `NZ`               | Normal Z component        |
| 0x14                  | Float         | 4                 | `VX`               | Vertex X position         |
| 0x18                  | Float         | 4                 | `VY`               | Vertex Y position         |
| 0x1C                  | Float         | 4                 | `VZ`               | Vertex Z position         |
| ...                   | ...           | ...               | ...                | ...                       |


**Example:**



| **Data**                             | **Description**        |
|--------------------------------------|------------------------|
| `6C 14 23 3F FC 17 8B 3E`             | UV Coordinates (U, V)  |
| `00 00 00 00 35 2F 86 BE 49 0D 77 3F` | Normals (NX, NY, NZ)   |
| `50 59 86 3E D0 90 37 3F 12 DB 2B 3F` | Vertex Positions (VX, VY, VZ) |


---



## BMS Scripts



Several **BMS (Binary Modeling Script)** scripts are utilized to process `.amo` and `.amg` files. Below are the scripts discussed in the topic dump, along with their purposes and usage instructions.



### AMO to AMG Splitter



This script separates the AMG chunks from an AMO file, making it easier to analyze and convert them.



```bms
#Bakemonogatari PSP .amo splitter

idstring "#AMO"
goto 24
get MESHES long
goto 48
for i = 0 < MESHES
  get offset1 long
  get offset2 long
  math size = offset2
  math size -= offset1
  string NAME p= "mesh%03d.amg" i
  log NAME OFFSET1 SIZE
next i
```



**Usage:**

1. Open QuickBMS.
2. Select this BMS script.
3. Choose the `.amo` file to process.
4. The script will generate separate `.amg` files named `meshXXX.amg`.

### SubAMG to .3ds Converter

Converts sub-AMG files into `.3ds` format for compatibility with 3D modeling software.

```bms
# QuickBMS script to convert subAMG files into .3ds

<... BMS script content ...>
```

**Usage:**

1. Place the `blank.3ds` template in the same folder as the sub-AMG files.
2. Run QuickBMS with the provided script and the `-w` parameter.
3. Follow prompts to generate `.3ds` files.

### Custom AMO to AMG Script

A custom script to handle different AMG types that may not be compatible with other scripts.

```bms
# Custom AMO to AMG script

<... BMS script content ...>
```

**Usage:**

1. Use this script if the standard splitter does not work with certain AMG files.
2. Follow the same extraction steps as above to generate compatible `.amg` files.

---

## Additional Tools

### Python Import Scripts

In addition to the MaxScript provided in this repository, there are Python-based import scripts available that offer alternative workflows and extended unctionalities.

- **fmt_BakemonogatariPSP_amo.py by finale00**

  - **Repository:** [fmt_BakemonogatariPSP_amo.py](https://github.com/RoadTrain/noesis-plugins-fficial/blob/master/finale00/fmt_BakemonogatariPSP_amo.py)
  - **Description:** A Python script designed to parse `.amo` files and extract vertex and index data, facilitating the creation of 3D models in various formats.
  - **Usage:** Suitable for users who prefer Python-based tools or require integration with Noesis for model viewing and conversion.
  - **chrrox's Contributions**
  - **Repository:** [chrrox's Scripts](https://github.com/chrrox)
  - **Description:** Additional scripts and tools that complement the model importing process, providing further insights and functionalities.

---

## References

- **Original Forum Discussion:**
  
  [Bakemonogatari PSP amo/amt Topic](https://example.com/forum-topic-link)

  - **QuickBMS and Scripts:**
  - [QuickBMS Official Site](https://aluigi.altervista.org/quickbms.htm)
  - [cpk.bms Script](https://aluigi.altervista.org/bms/cpk.bms)

- **Noesis Plugins:**
  
  [Noesis Plugins Repository](https://github.com/RoadTrain/noesis-plugins-official)

- **Community Contributions:**
  
  - [finale00's Contributions](https://github.com/finale00)
  - [chrrox's Contributions](https://github.com/chrrox)

---


## Acknowledgments

- **Community Members:**
  
  Special thanks to forum contributors like [finale00](https://github.com/finale00), [epopoe](https://example.com/user/epopoe), and [FurryFan](https://example.com/user/FurryFan) for their invaluable research, scripts, and discussions on the Bakemonogatari model formats.

- **Tool Developers:**
  
  Gratitude to the developers of **QuickBMS**, **Noesis**, and **Autodesk 3ds Max** for providing the tools necessary to extract, analyze, and import game models.

- **Open-Source Community:**
  
  Appreciation for the open-source community's efforts in reverse-engineering and sharing knowledge about proprietary game formats.

---

*For further technical details, troubleshooting, or to contribute to this project, please visit the [GitHub Repository](https://github.com/yourusername/bakemonogatari-psp-importer).*
