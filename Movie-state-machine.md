# MovieState

The representation of current movie state:
* WAITING - a movie was fetched from external source and it's waiting for being scheduled for scraping
* SCHEDULED - a movie was scheduled to next scraping
* FAILED - all scrapers failed to gain any data
* PROCESSED - one of scrapers managed to gain data