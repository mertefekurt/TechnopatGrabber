# Technopat Grabber

Reads the latest news from [Technopat](https://www.technopat.net/haber/) in the terminal.

![Technopat headlines listed in a terminal](screenshots/SS1.png)

## Run

```bash
git clone https://github.com/mertefekurt/TechnopatGrabber.git
cd TechnopatGrabber
python -m pip install requests beautifulsoup4 colorama
python main.py
```

| Key | Action |
| --- | --- |
| `n` | Next article |
| `p` | Previous article |
| `o` | List all headlines |
| `q` | Quit |

The program reads the site's HTML, so it can stop working when the page layout changes. This is an unofficial project and is not connected to Technopat.
