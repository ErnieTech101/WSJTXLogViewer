# CLAUDE.md - AI Assistant Guide for WSJTXLogViewer

## Repository Overview

**Project Name:** WSJTXLogViewer
**Owner:** ErnieTech101
**Type:** Binary Distribution Repository
**Platform:** Windows
**Language:** Compiled executable (PE32+ x86-64)
**Purpose:** Terminal User Interface (TUI) utility for viewing WSJT-X ADIF logs with QRZ.COM integration

This is a **binary-only distribution repository** - it contains the compiled executable and configuration files, but **no source code**. The repository serves as a distribution point for the application rather than a development repository.

## Project Purpose

WSJTXLogViewer is a command-line Terminal User Interface utility that allows amateur radio operators to:
- View WSJT-X ADIF log files (.adi format)
- Look up callsigns via QRZ.COM XML API
- Upload QSOs (radio contacts) to QRZ Logbook
- Filter and sort contacts by band, mode, and date
- Monitor log file changes in real-time

The application provides a fast, lightweight alternative to GUI-based logbook software, designed for Windows PowerShell environments.

## Repository Structure

```
WSJTXLogViewer/
├── .git/                      # Git version control directory
├── LICENSE                    # License file (35KB)
├── README.md                  # User documentation and installation guide
├── wsjtxlogviewer.exe        # Compiled Windows executable (~10MB)
└── wsjtxlogviewer.cfg        # Configuration file template
```

### File Descriptions

#### wsjtxlogviewer.exe
- **Type:** PE32+ executable (console) x86-64, for MS Windows
- **Size:** ~10MB (10,078,208 bytes)
- **Sections:** 16 sections (typical .NET/compiled Windows application)
- **Function:** Main application binary
- **Note:** GitHub may show this as "too large" in web interface - users must download the raw file

#### wsjtxlogviewer.cfg
- **Type:** Plain text configuration file
- **Format:** Simple key=value pairs (INI-style without sections)
- **Purpose:** Stores QRZ.COM credentials and station information
- **Security:** Contains sensitive data (username, password, API keys) - should not be committed with real credentials

#### README.md
- **Type:** Markdown documentation
- **Purpose:** User-facing documentation including installation, configuration, and usage instructions
- **Audience:** End users (amateur radio operators)

#### LICENSE
- **Size:** 35KB
- **Note:** Review this file to understand licensing terms for the application

## Configuration System

### Configuration File Format

The `wsjtxlogviewer.cfg` file uses a simple key=value format with the following required fields:

```ini
QRZ_XML_USERNAME=YOURCALL          # QRZ.COM account username (callsign)
QRZ_XML_PASSWORD=YOURPASSWORD      # QRZ.COM account password
QRZ_XML_AGENT=WSJTXLogViewer/1.0 (YOURCALL)  # User agent for QRZ XML API

QRZ_LOGBOOK_KEY=0000-0000-0000-0000  # QRZ Logbook API key
QRZ_LOG_AGENT=WSJTXLogViewer/1.0 (YOURCALL)  # User agent for QRZ Logbook API

STATION_CALL=YOURCALL               # Station callsign
```

### Configuration Guidelines

1. **Line Order:** The order of configuration lines must not be changed
2. **Placeholders:** Template uses placeholder values (YOURCALL, YOURPASSWORD, etc.)
3. **Security:** Never commit the configuration file with real credentials
4. **Optional:** Application works without QRZ.COM credentials, but lookup features are disabled

## Application Features

### Core Functionality
- **Pure ASCII/TUI:** No graphical interface, terminal-based only
- **QRZ.COM Integration:** XML API lookup and Logbook upload
- **Platform:** Windows PowerShell
- **File Format:** ADIF (.adi) log files from WSJT-X
- **Real-time Monitoring:** Automatically detects changes to log files

### User Interface (Function Keys)

| Key | Function | Description |
|-----|----------|-------------|
| F1  | Help     | Display key commands |
| F2  | Lookup   | QRZ.COM callsign lookup for selected entry |
| F3  | Upload   | Upload .adi file to QRZ Logbook |
| F4  | REPLACE  | Toggle INSERT/REPLACE mode for QRZ uploads |
| F5  | Reload   | Reload the .adi file |
| F6  | Band     | Filter by radio band |
| F7  | Mode     | Filter by mode (FT8, MFSK, etc.) |
| F8  | Date     | Filter by date |
| F9  | Clear    | Clear all filters |
| F10 | Quit     | Exit application |

### Command-Line Usage

```bash
# Default usage (searches current directory for wsjtx_log.adi and wsjtxlogviewer.cfg)
wsjtxlogviewer

# With explicit paths
wsjtxlogviewer -adif C:\Users\username\AppData\Local\WSJT-X\wsjtx_log.adi -cfg C:\path\to\wsjtxlogviewer.cfg

# Verbose debug mode
wsjtxlogviewer -adif <path> -cfg <path> -v
```

### Default File Locations

The application expects files in this location by default:
- **Windows Path:** `C:\Users\<username>\AppData\Local\WSJT-X\`
- **Log File:** `wsjtx_log.adi`
- **Config File:** `wsjtxlogviewer.cfg` (in same directory as executable)

## Development Workflow

Since this is a **binary distribution repository**, development workflows are limited to:

### Documentation Updates
- Most commits are README.md updates
- Focus on improving user instructions, clarifying setup steps, and adding examples
- Changes should be clear, concise, and focused on end-user experience

### Binary Updates
- New versions are uploaded as complete executable replacements
- Use `git add wsjtxlogviewer.exe` to stage binary updates
- Git handles binary files, but diffs are not meaningful

### Configuration Template Updates
- Changes to `wsjtxlogviewer.cfg` should maintain backward compatibility
- Always use placeholder values (YOURCALL, YOURPASSWORD, etc.)
- Document any new configuration options in README.md

## Git Conventions

### Current Branch
- **Development Branch:** `claude/claude-md-mi3nz75pu5qmntkr-01VUovtMLe4CxiGkSADVUMoj`
- **Remote:** `origin` → ErnieTech101/WSJTXLogViewer

### Commit Messages
Based on git history, commits follow this pattern:
- Simple, descriptive messages (e.g., "Update README.md")
- Binary uploads: "Add files via upload"

### Best Practices for AI Assistants

1. **Documentation Changes:**
   ```bash
   git add README.md
   git commit -m "Update installation instructions for clarity"
   git push -u origin <branch-name>
   ```

2. **Binary Updates:**
   ```bash
   git add wsjtxlogviewer.exe
   git commit -m "Update wsjtxlogviewer.exe to version X.X"
   git push -u origin <branch-name>
   ```

3. **Configuration Template Updates:**
   ```bash
   git add wsjtxlogviewer.cfg
   git commit -m "Add new configuration option for <feature>"
   git push -u origin <branch-name>
   ```

## AI Assistant Guidelines

### What You CAN Do

1. **Documentation Improvements:**
   - Enhance README.md with clearer instructions
   - Fix typos, grammar, and formatting issues
   - Add troubleshooting sections
   - Improve markdown formatting and structure
   - Add examples and use cases

2. **Configuration Template Management:**
   - Update `wsjtxlogviewer.cfg` template
   - Ensure placeholder values are used
   - Document configuration changes in README

3. **Repository Maintenance:**
   - Create/update CLAUDE.md (this file)
   - Add .gitignore if needed (to exclude logs, user configs, etc.)
   - Improve repository organization

4. **User Support:**
   - Answer questions about installation and usage
   - Explain QRZ.COM integration and API requirements
   - Help troubleshoot configuration issues
   - Clarify ADIF file format requirements

### What You CANNOT Do

1. **Source Code Modifications:**
   - No source code exists in this repository
   - Cannot modify, recompile, or rebuild the executable
   - Cannot fix bugs in the application logic
   - Cannot add new features to the executable

2. **Reverse Engineering:**
   - Do not attempt to decompile or reverse engineer the .exe
   - Do not analyze the binary internals beyond basic file type identification

3. **Security Credentials:**
   - Never commit actual QRZ.COM credentials
   - Never ask users to share real passwords or API keys
   - Always use placeholder values in configuration examples

### When Asked to Modify Functionality

If a user requests changes to the application's behavior or new features:
1. Explain that this is a binary distribution repository
2. Suggest they contact the repository owner (ErnieTech101)
3. Recommend filing a GitHub issue for feature requests
4. If appropriate, help draft a clear feature request or bug report

## Common Tasks for AI Assistants

### Improving Documentation

```markdown
**Task:** Update README.md with better installation instructions

**Steps:**
1. Read current README.md
2. Identify unclear sections
3. Edit with clearer language, better formatting, or additional examples
4. Commit changes with descriptive message
5. Push to development branch
```

### Adding .gitignore

```markdown
**Task:** Create .gitignore to exclude user-specific files

**Recommended Exclusions:**
- Personal wsjtxlogviewer.cfg files (with real credentials)
- User log files (*.adi)
- Temporary files
- OS-specific files (.DS_Store, Thumbs.db)
```

### Answering User Questions

**Q: How do I get a QRZ.COM API key?**
A: Direct users to QRZ.COM's XML Logbook Data Specification page and account settings.

**Q: Can this run on Linux/Mac?**
A: No, it's a Windows PE32+ executable designed for Windows PowerShell. Explain Wine or VM options if appropriate.

**Q: The executable won't download from GitHub**
A: Explain that GitHub has size display limits; users should click "Download raw file" or use git clone.

**Q: Can you add feature X?**
A: Explain this is a binary distribution repo; suggest filing a GitHub issue or contacting the maintainer.

## Technical Details

### Executable Information
- **Format:** Portable Executable (PE32+)
- **Architecture:** x86-64 (64-bit)
- **Type:** Console application (terminal-based)
- **Platform:** Microsoft Windows
- **Sections:** 16 (suggests .NET or similar framework compilation)

### Dependencies
- **Windows PowerShell:** Required for execution
- **Internet Connection:** Required for QRZ.COM features
- **QRZ.COM Account:** Optional, but needed for lookup/upload features

### File Format Support
- **ADIF:** Amateur Data Interchange Format (.adi files)
- **WSJT-X Compatibility:** Designed specifically for WSJT-X generated logs

## Testing and Validation

Since no source code or test suite exists, validation is limited to:

1. **Documentation Testing:**
   - Verify all links work
   - Ensure markdown renders correctly
   - Check that installation steps are accurate

2. **Configuration Validation:**
   - Ensure `wsjtxlogviewer.cfg` template has all required fields
   - Verify placeholder values are clearly marked

3. **Binary Integrity:**
   - Verify executable file size hasn't been corrupted
   - Check file type remains PE32+ executable

## Version History

Based on git log, development history consists primarily of:
- README.md iterative improvements
- Binary upload (wsjtxlogviewer.exe)
- Configuration template

Most recent commits (as of this analysis):
```
90e89d1 Update README.md
0087aff Update README.md
6fc09af Update README.md
c174021 Update README.md
b93b512 Update README.md
```

## Resources and References

### WSJT-X Information
- **WSJT-X:** Weak Signal communication software for amateur radio
- **Default Log Location:** `C:\Users\<username>\AppData\Local\WSJT-X\`
- **Log Format:** ADIF (Amateur Data Interchange Format)

### QRZ.COM Integration
- **QRZ XML API:** Used for callsign lookups
- **QRZ Logbook API:** Used for uploading QSO records
- **User Agent:** WSJTXLogViewer/1.0 (configurable with callsign)

### Amateur Radio Context
- **QSO:** Radio contact between amateur radio stations
- **Callsign:** Unique identifier for amateur radio operators (e.g., N7DNF, W0RLD)
- **Grid Square:** Maidenhead locator system coordinates (e.g., EM79, DN55)
- **Bands:** Radio frequency ranges (40m, 20m, etc.)
- **Modes:** Communication modes (FT8, MFSK, etc.)

## Maintenance Checklist

When maintaining this repository, AI assistants should:

- [ ] Keep README.md clear and user-friendly
- [ ] Ensure configuration template uses placeholder values
- [ ] Verify all documentation is accurate
- [ ] Check that file paths and examples work on Windows
- [ ] Maintain consistent markdown formatting
- [ ] Update CLAUDE.md when repository structure changes
- [ ] Use clear, descriptive commit messages
- [ ] Push to correct development branch
- [ ] Avoid committing sensitive credentials

## Security Considerations

1. **Configuration File Security:**
   - `wsjtxlogviewer.cfg` contains sensitive credentials
   - Template should only contain placeholder values
   - Consider adding to .gitignore for user safety

2. **Binary Trust:**
   - Users must trust the executable source
   - Encourage users to verify checksums if provided
   - No source code available for security audit

3. **API Key Protection:**
   - QRZ Logbook keys provide write access to user logbooks
   - Emphasize keeping credentials private
   - Never log or display credentials in verbose mode

## Contributing Guidelines for AI Assistants

When making changes to this repository:

1. **Understand the Scope:** This is a binary distribution, not a development repository
2. **Focus on Documentation:** Most improvements will be to README.md
3. **Maintain User Perspective:** Documentation should help amateur radio operators
4. **Test Carefully:** Verify markdown formatting and link validity
5. **Commit Atomically:** One logical change per commit
6. **Push to Branch:** Always use the designated claude/ branch
7. **Clear Communication:** Explain limitations when source code changes are requested

## Contact and Support

**Repository Owner:** ErnieTech101
**Platform:** GitHub
**Repository:** ErnieTech101/WSJTXLogViewer

For feature requests, bug reports, or questions beyond documentation:
- File a GitHub issue in the repository
- Contact the repository maintainer

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained By:** AI Assistants working with ErnieTech101/WSJTXLogViewer
