# Roboflow Universe Search Agent

🔍 A Python web scraper that searches [Roboflow Universe](https://universe.roboflow.com) and extracts detailed information about machine learning models, including API endpoints, metrics, and metadata.

## Features

- **Search Models**: Search Roboflow Universe by keywords (e.g., "basketball detection", "soccer ball model instance segmentation")
- **Extract Model Details**: Automatically extracts:
  - Project title, URL, author, and update time
  - Project type (Object Detection, Instance Segmentation, Keypoint Detection, Image Classification)
  - Performance metrics (mAP@50, Precision, Recall)
  - Training data information (image count, classes)
  - **API Endpoints**: Multiple extraction strategies to find model API endpoints
  - Tags and model architecture information
- **Robust Extraction**: Multiple fallback strategies for finding API endpoints
- **Retry Logic**: Automatic retries for failed requests
- **JSON Output**: Optional JSON output for programmatic use

## Installation

1. **Clone the repository**:
```bash
git clone https://github.com/yourusername/roboflow.git
cd roboflow
```

2. **Install Python dependencies**:
```bash
pip install -r requirements.txt
```

3. **Install Playwright browsers**:
```bash
playwright install chromium
```

## Usage

### Basic Usage

```bash
python roboflow_search_agent.py
```

This will use default settings:
- Keywords: "basketball detection"
- Max projects: 6
- Headless mode: enabled

### Environment Variables

Configure the script using environment variables:

```bash
# Set search keywords
export SEARCH_KEYWORDS="soccer ball model instance segmentation"

# Set maximum number of projects to extract
export MAX_PROJECTS=10

# Run in visible browser (for debugging)
export HEADLESS=false

# Output as JSON (for programmatic use)
export OUTPUT_JSON=true

# Run the script
python roboflow_search_agent.py
```

### Example: Search for Basketball Models

```bash
SEARCH_KEYWORDS="basketball model object detection" MAX_PROJECTS=5 python roboflow_search_agent.py
```

### Example: JSON Output

```bash
SEARCH_KEYWORDS="keypoint detection" MAX_PROJECTS=3 OUTPUT_JSON=true python roboflow_search_agent.py
```

## Output Format

### Console Output (Default)

The script prints a formatted summary with:
- Project titles
- Project types
- Performance metrics (mAP, Precision, Recall)
- API endpoint status
- Summary statistics

### JSON Output

When `OUTPUT_JSON=true`, the script outputs a JSON array of model objects:

```json
[
  {
    "project_title": "Basketball Detection",
    "url": "https://universe.roboflow.com/workspace/project",
    "author": "John Doe",
    "project_type": "Object Detection",
    "has_model": true,
    "updated": "2 months ago",
    "mAP": "85.2%",
    "precision": "87.1%",
    "recall": "83.5%",
    "training_images": "5000",
    "tags": ["Object Detection", "yolov8"],
    "classes": ["basketball", "player"],
    "class_count": "2",
    "api_endpoint": "https://serverless.roboflow.com/project/1",
    "model_identifier": "workspace/project"
  }
]
```

## API Endpoint Extraction

The script uses multiple strategies to find API endpoints:

1. **JavaScript Code Blocks**: Searches for endpoints in code snippets
2. **Model ID Patterns**: Extracts from `model_id` or `MODEL_ENDPOINT` variables
3. **Input Fields**: Checks input fields and textareas
4. **Page Text**: Searches visible page text
5. **Legacy Endpoints**: Supports older endpoint formats (detect.roboflow.com, etc.)
6. **URL Construction**: Builds endpoint from page URL structure

## Configuration

You can modify constants in the script:

```python
BASE_URL = "https://universe.roboflow.com"
MODEL_SCROLLS = 15          # Scrolls on model pages
RESULT_SCROLLS = 30         # Scrolls on search results
RETRY_COUNT = 3             # Retry attempts
RETRY_WAIT = 3              # Seconds between retries
```

## Requirements

- Python 3.7+
- Playwright
- Chromium browser (installed via Playwright)

## Limitations

- Web scraping may break if Roboflow changes their website structure
- Rate limiting: Be respectful and don't overload their servers
- Terms of Service: Ensure compliance with Roboflow's ToS

## Troubleshooting

### Browser Installation Issues

If Playwright browsers aren't installed:
```bash
playwright install chromium
```

### Timeout Errors

If you encounter timeout errors, try:
- Running with `HEADLESS=false` to see what's happening
- Increasing timeout values in the code
- Checking your internet connection

### No Results Found

- Verify your search keywords are relevant
- Try broader search terms
- Check if Roboflow Universe is accessible

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see [LICENSE](LICENSE) file for details

## Disclaimer

This tool is for educational and research purposes. Please respect Roboflow's Terms of Service and use responsibly.

