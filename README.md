# EPN Certificates Automation 🎓

An automated Python tool for generating research participation certificates at EPN (Escuela Politécnica Nacional). This system extracts project data from the institutional portal, processes participant matrices, and generates professionally formatted Word documents.

## 🌟 Features

- **Automated Web Scraping**: Extracts detailed project information from the EPN research portal using Selenium
- **Excel Processing**: Reads and processes participant matrices from multiple Excel files
- **Data Merging**: Intelligently combines project data with participant information
- **Certificate Generation**: Creates two types of formatted Word certificates:
  - External Research Projects (Registro)
  - Internal Research Projects (Certificado)
- **Multi-Role Support**: Handles Directors, Co-Directors, Collaborators, and External Collaborators
- **Smart Date Handling**: Manages participation periods, including role changes and transitions
- **Batch Processing**: Processes multiple project codes in a single execution

## 📋 Prerequisites

### Required Software
- **Python 3.8+**
- **Google Chrome** (latest version)
- **Visual Studio Code** with Jupyter extension
- **Microsoft Word** template file (`Formato Registro.docx`)

### Python Dependencies
```bash
pandas
openpyxl
python-docx
selenium
webdriver-manager
xlrd
dateutil
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/majoduan/epn-certificates-automation.git
   cd epn-certificates-automation
   ```

2. **Install dependencies** (first time only)
   - Open `Generador Certificados.ipynb` in VS Code
   - Uncomment the installation lines in Cell 2:
     ```python
     %pip install pandas openpyxl python-docx
     %pip install --upgrade pandas
     %pip install xlrd
     %pip install webdriver-manager
     ```
   - Run the cell

3. **Install Google Chrome**
   - Download from [google.com/chrome](https://www.google.com/chrome/)
   - The script automatically detects Chrome installation

## 📁 Project Structure

```
certificados/
├── Generador Certificados.ipynb    # Main notebook
├── Formato Registro.docx            # Word template
├── Matriz Participantes/            # Input folder for Excel files
│   └── [your-matrix.xlsx]           # Participant data
├── proyectos_filtrados.xlsx         # Generated: scraped project data
├── Matriz Definitiva.xlsx           # Generated: merged data
├── Certificado_Externos.docx        # Generated: external projects certificates
└── Certificado_Investigacion.docx   # Generated: internal projects certificates
```

## 🎯 Usage

### Step 1: Prepare Input Data
1. Place your participant Excel file(s) in the `Matriz Participantes/` folder
2. The Excel file should contain columns:
   - CEDULA, RECURSO, G, TIPO PROYECTO, CÓDIGO, TITULO DEL PROYECTO
   - ROL, Dpto., Líneas Investigación, Estado PROYECTO
   - F. INICIO, F. FIN, F. FIN REAL, F. Vinculación, F. Desvinculación
   - MEMO DE SOLICITUD DE INCORPORACIÓN

### Step 2: Configure Credentials
In Cell 4, update the login credentials:
```python
USERNAME = "your.email@epn.edu.ec"
PASSWORD = "your_password"
```

### Step 3: Run the Notebook
1. Open `Generador Certificados.ipynb` in VS Code
2. Click **"Run All"** or execute cells sequentially:
   - **Cell 1**: Instructions (Markdown)
   - **Cell 2**: Install dependencies (first time only)
   - **Cell 3**: Extract project codes from Excel
   - **Cell 4**: Scrape project data from EPN portal
   - **Cell 5**: Merge data and create master matrix
   - **Cell 6**: Generate Word certificates

### Step 4: Review Output
The system generates:
- `proyectos_filtrados.xlsx`: Scraped project details
- `Matriz Definitiva.xlsx`: Combined participant and project data
- `Certificado_Externos.docx`: Certificates for external projects
- `Certificado_Investigacion.docx`: Certificates for internal projects

## ⚙️ How It Works

### 1. Code Extraction (Cell 3)
- Scans all Excel files in `Matriz Participantes/`
- Extracts unique project codes from the first column
- Removes duplicates and stores codes for processing

### 2. Web Scraping (Cell 4)
- Launches Chrome browser with Selenium
- Logs into EPN research portal (`sii.epn.edu.ec/DocenteEPN`)
- Selects "UNIDAD INVESTIGACION 2" role
- Navigates to "Registro Proyectos"
- For each project code:
  - Applies filter to find the project
  - Opens project details popup
  - Extracts comprehensive project information
  - Saves data to Excel

### 3. Data Merging (Cell 5)
- Reads participant matrices
- Reads scraped project data
- Merges on project code (CÓDIGO)
- Creates consolidated `Matriz Definitiva.xlsx`

### 4. Certificate Generation (Cell 6)
- Groups projects by type (External vs Internal)
- For each participant:
  - Groups consecutive roles by project
  - Calculates participation periods
  - Formats participant names and dates
  - Generates formatted Word documents with:
    - Project details
    - Role information
    - Duration and budget
    - Official signatures

## ⚠️ Important Notes

- **Do not use the computer** during script execution to avoid interruptions
- **Close all Chrome windows** before running the scraper
- **Execution time varies** based on the number of projects (typically 5-15 minutes)
- **Chrome window will open automatically** - this is normal behavior
- **Delete generated files** before re-running to avoid conflicts
- **Network connectivity** is required for web scraping
- The script depends on the **EPN portal structure** - updates to the portal may require code adjustments

## 🐛 Troubleshooting

### Chrome/ChromeDriver Issues
- Ensure Google Chrome is installed
- The script auto-downloads compatible ChromeDriver
- If errors persist, update Chrome to the latest version

### Scraping Failures
- Check your credentials are correct
- Verify the EPN portal is accessible
- Ensure stable internet connection
- Portal structure may have changed - check DOM selectors

### Missing Data in Output
- Verify all required columns exist in input Excel
- Check that project codes match portal entries
- Review `proyectos_filtrados.xlsx` for completeness

## 🤝 Contributing

This is an internal tool for EPN research administration. For issues or improvements, please contact the development team.

## 📄 License

Internal use only - Escuela Politécnica Nacional (EPN)

## 👨‍💻 Author

Developed for the Research Directorate at Escuela Politécnica Nacional

---

**Note**: This tool automates administrative tasks but generated certificates should always be reviewed for accuracy before official use.
