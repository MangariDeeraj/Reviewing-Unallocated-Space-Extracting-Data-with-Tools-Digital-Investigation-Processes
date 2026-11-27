# Reviewing-Unallocated-Space-Extracting-Data-with-Tools-Digital-Investigation-Processes
## NAME: Mangari Deeraj
## REG NO: 212223100031

## AIM:
To review unallocated space in a disk image, extract data using forensic tools, and understand the digital investigation process.
## REQUIREMENTS
- Autopsy or FTK Imager
- Sleuth Kit (TSK)
- Hex Editor (e.g., HxD)
- Operating System: Windows 10/11 or Linux (Kali preferred)
## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Disk Image / Physical Drive] --> B[Load into Autopsy or Sleuth Kit]
    B --> C[Identify Unallocated Space]
    C --> D[Scan for Data Signatures]
    D --> E[Carve and Recover Files]
    E --> F[Analyze Recovered Data]
    F --> G[Document Findings in Report]
```
## DESIGN STEPS:
### Step 1 (Acquire Evidence Image):
- Obtain the disk image in ```.dd``` or ```.E01``` format from a trusted forensic acquisition process.
- Verify hash values (MD5/SHA256) to maintain integrity.

### Step 2(Load Image into Forensic Tool):
- Open Autopsy or FTK Imager.
- Create a new case and add the evidence image.

### Step 3(Locate Unallocated Space):
- Navigate to the partition structure view.
- Identify sectors not assigned to any partition (unallocated).
### Step 4(Analyze & Carve Data):
- Use built-in data carving tools to search for file signatures (JPEG, DOCX, PDF, etc.).
- Preview carved files for relevance.
  
## PROGRAM:
| Step | Action                     | Tool Used                   | Output                       |
| ---- | -------------------------- | --------------------------- | ---------------------------- |
| 1    | Load disk image            | Autopsy / FTK Imager        | Partition & unallocated view |
| 2    | Identify unallocated space | Autopsy File System View    | Sector ranges                |
| 3    | Data carving               | Autopsy Data Carving Module | Recovered files              |
| 4    | Export evidence            | Autopsy Export Option       | File copies for analysis     |


## OUTPUT:
Unallocated Space Analysis and Extracted Data Report

<img width="669" height="389" alt="image" src="https://github.com/user-attachments/assets/19fc3f04-2351-4836-98a3-e112f507d8b2" />
<img width="1707" height="908" alt="image" src="https://github.com/user-attachments/assets/0c38beaa-5b1f-4610-9eb7-e7b69839c111" />
<img width="1004" height="600" alt="image" src="https://github.com/user-attachments/assets/146dd568-565a-4e82-ad88-ec5402ca09fd" />
<img width="1072" height="683" alt="image" src="https://github.com/user-attachments/assets/4333698f-632e-46ea-a1fa-c42d4fa3aac9" />
<img width="1078" height="676" alt="image" src="https://github.com/user-attachments/assets/bd9f98e4-14d8-4700-9197-13336cbef641" />
<img width="1696" height="862" alt="image" src="https://github.com/user-attachments/assets/06cb77dd-8980-498a-95af-87cea645870e" />
<img width="1707" height="910" alt="image" src="https://github.com/user-attachments/assets/52e446ee-34df-4580-9907-cf2e91089fa1" />
<img width="1726" height="892" alt="image" src="https://github.com/user-attachments/assets/e9d8d81a-eb1d-4a76-946d-d6475a245996" />
<img width="1477" height="886" alt="image" src="https://github.com/user-attachments/assets/5bc1274a-125c-42bd-97d7-9decb7050085" />


## RESULT:
The unallocated space was successfully analyzed, data was extracted, and the digital investigation process was followed effectively.

