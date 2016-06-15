# Documentation

### class `BaseCrawler`
Main classes inherited by all crawler classes.
#### Methods
##### `BaseCrawler(self, name, start_url)`  
Constructor for the class.  
**Arguments -**  
* `name` : Name of crawler.
* `start_url` : Base URL of the website.  


### class `CrawlerType0`
Base class : `BaseCrawler`
Crawler for websites Hindi Lyrics, Smriti and Lyrics Masti.
#### Methods
##### `CrawlerType0(self, name, start_url, list_of_url, number_of_threads)`  
Constructor for the class.  
**Arguments -**  
* `name` : Name of crawler.
* `start_url` : Base URL of the website.
* `list_of_url` : List of URL(s) to start with.
* `number_of_threads` : Number of threads to use to crawl.  


##### `threader(self, thread_id)`  
Worker methods. Gets task from `task_queue` and does corresponding job.  
**Arguments -**  
* `thread_id` : Assigned ID of thread.  


##### `run(self)`  
Method called from derived classes to start the crawling process.  


##### `download_movie(self, thread_id, url, movie)`
Method called from threader if task type is to get songs from movie. Gets all songs from a movie and saves all song from it in the database.  
**Arguments -**
* `thread_id` : Assigned ID of thread.
* `url` : URL for the movie.
* `movie` : Name of movie.  


##### `get_movies(self, thread_id, url)`  
Method called from threader if task type is to get movies from a page. Get movies from a webpage.  
**Arguments -**  
* `thread_id` : Assigned ID of thread.
* `url` : URL of page.  


##### `get_movies_with_url(self, raw_html)`  
User overrides this method to get list of movies with URL in following format -
```python
[
    ('link1', 'movie1'),
    ('link2', 'movie2'),
]
```
**Arguments -**  
* `raw_html` : Raw HTML code of the page.  


##### `get_songs_with_url(self, raw_html)`  
User overrides this method to get list of songs with URL from a movie page in following format -  
```python
[
    ('link1', 'song1'),
    ('link2', 'song2'),
]
```  
**Arguments -**  
* `raw_html` : Raw HTML of the page.  


##### `get_song_details(self, raw_html)`  
User overrides this method to get details for a song from raw html in followinf format - 
```python
(
    'lyrics',
    [
        'singer1',
        'singer2',
    ],
    [
        'director1',
        'director2',
    ],
    [
        'lyricist1',
        'lyricist2',
    ]
)
```
**Arguments -** 
* `raw_html` : Raw HTML of song page.


