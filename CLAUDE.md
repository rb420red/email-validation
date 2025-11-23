# CLAUDE.md - Email Validation Tool

This file provides guidance for AI assistants (like Claude) working on this codebase.

## Project Overview

**Email Validation Tool** is a Streamlit web application that validates email addresses through multiple verification methods. It supports both single email verification and bulk processing of email lists.

### Key Capabilities
- **Single Email Verification**: Validates individual email addresses with detailed metrics
- **Bulk Email Processing**: Processes CSV, XLSX, or TXT files containing multiple emails
- **Domain Suggestions**: Suggests correct domains for typos using string similarity algorithms
- **WHOIS Lookup**: Retrieves domain registration information for valid emails
- **Disposable Email Detection**: Identifies temporary/disposable email domains

### Accuracy
The tool claims ~90% accuracy. Results are categorized as: Valid, Invalid, Risky (disposable), or Unknown (SMTP verification failed).

## Codebase Structure

```
email-validation/
├── main.py                  # Main Streamlit application entry point
├── source_code.py           # Core validation logic (syntax, MX, SMTP, disposable checks)
├── suggestion.py            # Domain suggestion system using Trie and string similarity
├── popular_domains.py       # Array of 150+ popular email domain names
├── style.css                # Custom CSS styling for the Streamlit UI
├── requirements.txt         # Python dependencies
├── .devcontainer/
│   └── devcontainer.json   # GitHub Codespaces/VS Code dev container config
└── __pycache__/            # Python bytecode cache (ignored in git)
```

## File Responsibilities

### `main.py` (205 lines)
**Purpose**: Streamlit application entry point and UI logic

**Key Functions**:
- `label_email(email)` - Determines email label (Valid/Invalid/Risky/Unknown)
- `label_emails(input_file)` - Routes bulk file processing based on file type
- `process_csv(input_file)` - Processes CSV files
- `process_xlsx(input_file)` - Processes Excel files
- `process_txt(input_file)` - Processes text files
- `main()` - Application entry point with two tabs (Single/Bulk)

**UI Structure**:
- Tab 1: Single email verification with metrics display (Syntax, MX Record, Is Temporary)
- Tab 2: Bulk email processing with file upload and results table

**Styling**: Loads custom CSS from `style.css`, uses `streamlit-extras` for metric cards

### `source_code.py` (138 lines)
**Purpose**: Core email validation algorithms

**Key Functions**:
- `is_valid_email(email)` - Validates email syntax using regex patterns
  - Checks for @ symbol, consecutive special characters, valid format
  - Pattern: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`

- `has_valid_mx_record(domain)` - Validates domain has MX or A records
  - Uses multi-threading to query MX and A records simultaneously
  - Implements DNS caching with 600s TTL for performance
  - Uses Google DNS (8.8.8.8) as resolver

- `verify_email(email)` - SMTP verification by connecting to mail server
  - Performs EHLO, MAIL, RCPT commands
  - Returns True if SMTP code 250 (OK) received
  - May timeout or be blocked by some servers

- `is_disposable(domain)` - Checks against disposable email blacklists
  - Fetches from two GitHub-hosted blacklists
  - Returns True if domain found in either list

**Performance Optimizations**:
- DNS caching with `dns.resolver.Cache()`
- Multi-threaded DNS queries using `threading` and `queue`
- 2-second timeout on DNS queries

### `suggestion.py` (65 lines)
**Purpose**: Email domain suggestion system for typo correction

**Key Components**:
- `TrieNode` class - Node in Trie data structure
- `Trie` class - Prefix tree for efficient domain lookup
  - `add(word)` - Adds domain to trie
  - `search(word)` - Checks if domain exists

- `suggest_email_domain(domain, valid_domains)` - Returns similar domain suggestions
  - Uses Damerau-Levenshtein distance (max distance: 2)
  - Parallel distance calculation with ThreadPoolExecutor (up to 16 workers)
  - Falls back to Soundex phonetic similarity for secondary matches
  - Returns sorted results alphabetically

**Algorithms**:
- **Damerau-Levenshtein**: Measures edit distance (insertions, deletions, substitutions, transpositions)
- **Soundex**: Phonetic algorithm for similar-sounding domains
- **Trie**: Fast prefix-based domain validation

### `popular_domains.py` (26 lines)
**Purpose**: Reference list of legitimate email domains

**Contents**: NumPy array with 150+ popular email providers including:
- Major providers: gmail.com, yahoo.com, hotmail.com, outlook.com
- Regional providers: qq.com (China), naver.com (Korea), mail.ru (Russia)
- Country-specific: .co.uk, .fr, .de, .it, .br, .mx, .ca, .ar

### `style.css` (318 bytes)
**Purpose**: Custom styling for Streamlit application

Contains CSS rules for the Streamlit UI components.

## Dependencies

```
python-whois      # WHOIS domain information lookup
dnspython         # DNS query functionality
requests          # HTTP requests for blacklist fetching
streamlit         # Web application framework
streamlit-extras  # Enhanced Streamlit components (metric cards)
jellyfish         # String similarity algorithms (Damerau-Levenshtein, Soundex)
numpy             # Numerical operations and array handling
```

### Python Version
Python 3.11 (configured in devcontainer)

## Development Workflow

### Running Locally
```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
streamlit run main.py

# Access at http://localhost:8501
```

### Development Container
The project includes a `.devcontainer/devcontainer.json` for GitHub Codespaces and VS Code Dev Containers:
- Base image: `mcr.microsoft.com/devcontainers/python:1-3.11-bullseye`
- Auto-installs requirements on container creation
- Auto-starts Streamlit server on port 8501
- Opens `README.md` and `main.py` by default
- Includes Python and Pylance extensions

### Testing Email Validation
No automated tests are currently present. Manual testing approach:
1. Test valid emails: `user@gmail.com`, `test@example.com`
2. Test invalid syntax: `invalid.email`, `no@domain`, `bad..email@test.com`
3. Test disposable emails: `temp@mailinator.com`, `throwaway@10minutemail.com`
4. Test domain suggestions: `user@gmial.com` → suggests `gmail.com`

## Code Conventions

### Style Guidelines
- **Indentation**: 4 spaces
- **Line length**: No strict limit, but reasonable (most lines < 120 chars)
- **Naming**:
  - Functions: `snake_case` (e.g., `is_valid_email`, `has_valid_mx_record`)
  - Variables: `snake_case` (e.g., `domain_part`, `mx_records`)
  - Classes: `PascalCase` (e.g., `TrieNode`, `Trie`)
  - Constants: `UPPER_SNAKE_CASE` (e.g., `CACHE_TTL`)

### Error Handling
- Broad `except` blocks are used in several places (should be improved)
- DNS errors are caught specifically: `dns.resolver.NXDOMAIN`, `dns.resolver.NoAnswer`, `dns.resolver.Timeout`
- SMTP verification failures are silently caught (returns False)
- WHOIS lookup failures display error message in UI

### Performance Considerations
- DNS queries use caching to avoid repeated lookups
- Multi-threading for parallel DNS queries (MX and A records)
- ThreadPoolExecutor for parallel string distance calculations
- Consider connection pooling for SMTP if scaling bulk operations

## AI Assistant Guidelines

### When Making Changes

1. **Understand Context First**
   - Read relevant files before proposing changes
   - The validation logic is split across multiple files - consider dependencies
   - `main.py` orchestrates, `source_code.py` contains core logic

2. **Testing Requirements**
   - Always test email validation changes with multiple test cases
   - Consider edge cases: empty strings, special characters, internationalized domains
   - SMTP verification may fail due to network/server issues - this is expected behavior

3. **Performance Impact**
   - Be cautious with changes to DNS resolution or SMTP verification
   - These operations are network-bound and can be slow
   - Maintain caching mechanisms when modifying DNS queries
   - Consider timeout implications for bulk processing

4. **Dependencies**
   - Adding new dependencies requires updating `requirements.txt`
   - Consider package size and installation time for Streamlit deployment
   - Avoid adding heavy ML libraries unless absolutely necessary

5. **UI/UX Changes**
   - Maintain the two-tab structure (Single/Bulk) unless explicitly requested
   - Keep metric cards for key validation results
   - Preserve the color-coded status messages (success/warning/error)
   - Test that custom CSS in `style.css` still applies correctly

### Common Tasks

#### Adding a New Validation Check
1. Add validation function to `source_code.py`
2. Integrate into `label_email()` in `main.py`
3. Update UI to display new metric if relevant
4. Update README.md documentation

#### Modifying Domain Suggestions
1. Edit `suggestion.py` for algorithm changes
2. Update `popular_domains.py` to add/remove domains
3. Consider performance impact of algorithm changes (uses parallel processing)

#### Adding New File Format Support
1. Add processing function in `main.py` (e.g., `process_json()`)
2. Update `label_emails()` to route to new function
3. Add file type to `st.file_uploader()` type parameter
4. Ensure consistent output format (DataFrame with Email, Label columns)

#### Improving Error Handling
1. Replace broad `except` blocks with specific exception types
2. Add logging for debugging (currently prints to console)
3. Provide user-friendly error messages in Streamlit UI
4. Consider retry logic for transient network failures

### Security Considerations

1. **Email Injection**: Input validation prevents most injection attacks
2. **SMTP Abuse**: No rate limiting on SMTP connections - could be abused for bulk verification
3. **External Requests**: Fetches disposable domain lists from GitHub - could fail or be compromised
4. **WHOIS Queries**: May expose IP address to WHOIS servers
5. **File Upload**: No size limits on uploaded files - could cause memory issues

### Known Limitations

1. **SMTP Verification**: Often unreliable due to:
   - Server rate limiting
   - Anti-spam measures blocking verification attempts
   - Greylisting and temporary deferrals
   - Some servers don't implement RCPT verification correctly

2. **Disposable Email Detection**: Only as current as the blacklists
   - New disposable domains may not be detected
   - Blacklist fetching requires internet connection
   - No caching of blacklists (fetched on every check)

3. **Domain Suggestions**: Limited to popular domains list
   - Won't suggest organization-specific domains
   - May not cover all regional providers

4. **Bulk Processing**: No progress indicator for large files
   - Processes sequentially (could be parallelized)
   - No ability to pause/resume processing

5. **No Database**: All validation is stateless
   - No history or caching of previous validations
   - Repeated validations perform full checks each time

### Future Enhancement Ideas

- Add caching layer for validated emails (Redis/SQLite)
- Implement rate limiting for SMTP verification
- Add progress bars for bulk processing
- Support for internationalized domain names (IDN)
- API endpoint for programmatic access
- Export results in multiple formats (JSON, Excel)
- Email validation history and analytics
- Custom domain whitelist/blacklist management
- Async processing for better Streamlit performance
- Unit tests and integration tests
- Docker container for easy deployment

## Git Workflow

### Branches
- `main` - Production-ready code
- Feature branches: Use descriptive names (e.g., `feature/add-api-endpoint`)
- Use `claude/` prefix for AI-assisted development branches

### Commit Messages
- Use clear, descriptive commit messages
- Start with verb: "Add", "Fix", "Update", "Refactor", "Remove"
- Reference issue numbers if applicable
- Examples:
  - "Add support for JSON file upload"
  - "Fix SMTP timeout handling in verify_email"
  - "Update popular_domains list with new providers"

### Before Committing
1. Test changes manually with the Streamlit app
2. Ensure no syntax errors (`python -m py_compile *.py`)
3. Verify requirements.txt is up to date
4. Check for exposed secrets or credentials
5. Update documentation if behavior changed

## Deployment Notes

### Streamlit Cloud
- Primary deployment target
- Automatically installs from `requirements.txt`
- Exposes port 8501
- Set secrets via Streamlit Cloud dashboard if needed

### Environment Variables
Currently none required, but consider adding:
- `DNS_RESOLVER` - Custom DNS server (default: 8.8.8.8)
- `SMTP_TIMEOUT` - SMTP connection timeout (default: system)
- `CACHE_TTL` - DNS cache TTL in seconds (default: 600)

## Troubleshooting

### Common Issues

1. **DNS Resolution Failures**
   - Check network connectivity
   - Verify DNS resolver is accessible (8.8.8.8)
   - Increase timeout values if on slow network

2. **SMTP Verification Always Fails**
   - Normal for many providers (anti-spam measures)
   - Consider making SMTP verification optional
   - Result labeled as "Unknown" rather than "Invalid"

3. **Disposable Email Check Fails**
   - GitHub blacklist URLs may be down
   - Add error handling and fallback behavior
   - Consider caching blacklists locally

4. **Slow Bulk Processing**
   - Large files process sequentially
   - SMTP verification adds significant time
   - Consider adding option to skip SMTP for bulk

5. **Streamlit App Won't Start**
   - Check all dependencies installed: `pip install -r requirements.txt`
   - Verify Python version (3.11 recommended)
   - Check for port 8501 conflicts

## Additional Resources

- [Streamlit Documentation](https://docs.streamlit.io/)
- [dnspython Documentation](https://dnspython.readthedocs.io/)
- [RFC 5321 - SMTP](https://tools.ietf.org/html/rfc5321)
- [RFC 5322 - Email Format](https://tools.ietf.org/html/rfc5322)
- [Jellyfish String Similarity](https://github.com/jamesturk/jellyfish)

---

**Last Updated**: 2025-11-23
**Maintainer**: Repository owner
**AI Assistant**: Feel free to update this document as the codebase evolves
