## Usage

Web page of Singapore and Malaysia Toto results with number statistics, published on GitHub Pages.

## Structure

```
lotto
├── .github
│   └── workflows
│       └── ci-publish.yml
├── scripts
│   ├── getdata.py
│   └── buildpage.py
├── src
│   └── analysis
├── static
│   └── data
└── requirements.txt
```

- **ci-publish.yml** - fetches new results and publishes the page every 6 hours, and on every change.
- **getdata.py** - reads the results from Lottolyzer; when the site is down the page is built from the saved data.
- **buildpage.py** - builds the page from every analysis it finds.
- **analysis** - one pair of files per section of the page: distribution, frequencies, heatmap and lookup.
- **data** - one results file per game. The newest copies are on the `data` branch, not on `main`.

## Resources

- [Lottolyzer](https://en.lottolyzer.com/history/singapore/toto)
