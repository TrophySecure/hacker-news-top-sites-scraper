[Hacker News Top Sites Scraper](https://apify.com/fearless_sharpener/hacker-news-top-sites-scraper?fpr=data)

## Hacker News Top Sites Scraper

Unlock even more valuable insights from the popular news website, Hacker News. Our updated Top Sites Scraper extracts not only titles, scores, and links, but also ranks, age titles, authors, and comment counts, all in one easy-to-use Apify actor. With this powerful tool, you can gather comprehensive data from Hacker News and gain a competitive edge in your industry.

## Output

The output of this actor is a JSON object containing an array of news items, where each news item has the following properties:

- `title`: The title of the news item.
- `score`: The score of the news item.
- `link`: The link to the news item.
- `rank`: The rank of the news item on the Hacker News website.
- `ageTitle`: The date of the news item in a human-readable format.
- `author`: The username of the person who submitted the news item.
- `numberOfComments`: The number of comments on the news item.

Example output:

```
{
    "items": [
        {
            "title": "Example News Article",
            "score": "999",
            "link": "https://example.com/news/article",
            "rank": "1",
            "ageTitle": "1 hour ago",
            "author": "example_user",
            "numberOfComments": "42"
        },
        {
            "title": "Another News Article",
            "score": "888",
            "link": "https://example.com/news/another-article",
            "rank": "2",
            "ageTitle": "2 hours ago",
            "author": "another_user",
            "numberOfComments": "23"
        }
    ]
}
```

## Usage

To use this actor, you will need an Apify account. Simply create a new task with this actor as the source, set any desired input options, and run the task. The output will be saved to the default dataset associated with the task.

## Notes
This actor scrapes data from a third-party website, which may be subject to changes or downtime. Please check the terms of service for Hacker News before using this actor for any commercial or production purposes.