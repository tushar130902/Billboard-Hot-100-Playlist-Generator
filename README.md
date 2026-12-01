# Billboard Hot 100 Playlist Generator


 Billboard Hot 100 Playlist Generator

A Python automation project that fetches Billboard Hot 100 chart songs for a selected date and automatically creates a private playlist on YouTube Music.

## Features

- Fetches Billboard Hot 100 chart data for a selected date.
- Extracts song names using BeautifulSoup.
- Searches songs on YouTube Music.
- Automatically creates a private playlist.
- Checks whether the playlist already exists.
- Adds matching songs to the playlist.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- ytmusicapi

## Project Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Create browser.json

You need to authenticate with YouTube Music using ytmusicapi.

1. Open YouTube Music in your browser.
2. Log in to your YouTube Music account.
3. Open browser Developer Tools.
4. Go to the Network tab.
5. Find a request to YouTube Music's `browse` endpoint.
6. Copy the required request headers.
7. Follow the ytmusicapi authentication documentation to generate `browser.json`.

Documentation: https://ytmusicapi.readthedocs.io/

Save `browser.json` in the same folder as `main.py`.

**Important:** Never upload your `browser.json` file to GitHub because it contains authentication information.

### 4. Run the Project

```bash
python main.py
```

Enter a date in the following format:

```text
YYYY-MM-DD
```

The program will fetch the Billboard Hot 100 songs for that date and create a private playlist on YouTube Music.

## Requirements

See `requirements.txt` for the required Python libraries.

## Security

The following files should not be uploaded to GitHub:

- browser.json
- .env
- Other files containing private credentials.

## Author

Tushar Kumar