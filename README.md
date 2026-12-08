# LocalGPT

### Your AI. Your computer. Your control.

LocalGPT is a locally hosted AI assistant for Windows, powered by Ollama, Python, and Flask.

Run an AI model directly on your computer and interact with it through a clean, modern web interface. Choose between light and dark themes, manage conversations, upload files, generate files, and build Windows executables.

**Private by design. Local by default.**

---

## Features

- **Local AI** — run language models through Ollama.
- **Modern interface** — clean white and grey design.
- **Light and dark mode** — switch themes with a toggle.
- **Saved appearance** — remembers your selected theme.
- **Chat management** — rename and delete conversations.
- **File uploads** — upload files to your workspace.
- **File generation** — generate and download files.
- **EXE builder** — build Windows executables from reviewed Python source files.
- **Automatic setup** — installation scripts simplify initial configuration.
- **Local hosting** — access the interface through your browser.


## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application backend |
| Flask | Local web server |
| Ollama | Local AI runtime |
| Llama 3.2 3B | Default AI model |
| HTML, CSS, JavaScript | User interface |
| PyInstaller | Windows executable generation |

## Requirements

- Windows 10 or Windows 11 (64-bit recommended)
- Python
- Ollama
- Internet connection for initial setup
- Sufficient disk space and memory for the selected AI model

The default model is:

```text
llama3.2:3b
```

Other Ollama models may require configuration changes and additional resources.

---

## Installation

### Option 1 — Automatic installation (Windows)

1. Download the latest release or clone this repository.
2. Extract the downloaded ZIP.
3. Open the project folder.
4. Run:

```text
Install-LocalGPT.bat
```

5. Follow the installation instructions.
6. Wait for Ollama, Python dependencies, and the AI model to install.

Start LocalGPT with:

```text
Start-LocalGPT.bat
```

### Option 2 — Manual installation

Install Python and Ollama first.

Clone the repository:

```powershell
git clone https://github.com/akm-jpg/LocalGPT.git
cd LocalGPT
```

Create a virtual environment:

```powershell
python -m venv venv
```

Install dependencies:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
```

Download the default model:

```powershell
ollama pull llama3.2:3b
```

Start the application:

```powershell
.\venv\Scripts\python.exe app.py
```

Open:

http://127.0.0.1:5000

---

## Appearance

LocalGPT offers two themes:

**Light Mode**
- White backgrounds
- Light grey panels
- Charcoal text
- Minimal interface

**Dark Mode**
- Dark charcoal backgrounds
- Grey panels
- Light text
- Reduced screen brightness

Switch between themes using the appearance toggle. The selected theme is saved in your browser.

## AI and Privacy

LocalGPT uses Ollama to run AI models locally.

This means that ordinary model inference can take place on your own computer instead of sending prompts to a hosted AI API.

However:
- Internet access is needed for initial downloads and online features.
- Uploaded files and generated files are stored according to the application's local configuration.
- Any optional external integrations may transmit data outside your computer.
- Local hosting does not automatically make an application secure.

Do not expose the Flask development server directly to the public internet.

---

## File Generation

Generate files through the LocalGPT interface and download the results.

Available formats depend on the implemented generation functionality and installed dependencies.

## Windows EXE Builder

LocalGPT includes a PyInstaller-based Windows executable builder.

1. Generate or upload a Python source file.
2. Review the source code.
3. Confirm that you reviewed it.
4. Start the build.
5. Download the resulting executable.

**Security warning:** Only build code you understand and trust. Build processes and dependencies can execute code. Generated executables should be tested before distribution.

---

## Troubleshooting

### LocalGPT does not open

Check that the Flask server is running and visit:

```text
http://127.0.0.1:5000/api/status
```

### Ollama is unavailable

```powershell
ollama serve
```

### The AI model is missing

```powershell
ollama pull llama3.2:3b
```

### PyInstaller is unavailable

```powershell
.\venv\Scripts\python.exe -m pip install --upgrade pyinstaller
```

---

## Project Structure

```text
LocalGPT/
│
├── app.py
├── requirements.txt
├── README.md
├── Install-LocalGPT.bat
├── Start-LocalGPT.bat
│
├── templates/
│   └── index.html
│
├── uploads/
├── generated_files/
└── builds/
```

Runtime folders may be created automatically when the application starts.

## Contributing

Contributions, suggestions, and bug reports are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your changes locally.
5. Submit a pull request describing your improvements.

Please do not include passwords, API keys, personal files, or private configuration in pull requests.

## Roadmap

Potential future improvements:

- [ ] Support for multiple Ollama models
- [ ] Improved conversation export and import
- [ ] More file-generation formats
- [ ] Custom AI settings
- [ ] Improved mobile interface
- [ ] Additional operating-system support

## License

This project is distributed under the license specified in the repository's `LICENSE` file.

If you intend to publish this project as open source, add an appropriate license before accepting external contributions.

## Acknowledgements

LocalGPT is built with:

- [Ollama](https://ollama.com/)
- [Flask](https://flask.palletsprojects.com/)
- [Python](https://www.python.org/)
- [PyInstaller](https://pyinstaller.org/)

---

<p align="center">

**LocalGPT**

*Your AI. Your computer. Your control.*

</p>
