After you have properly installed scrapy and scrapy-splash, you can follow the steps below to get this code to work:

1. Start up docker with terminal command: docker run -p 8050:8050 scrapinghub/splash
2. Test scrapy splash is working via visiting webite localhost:8050
3. Ensure the file with URLs to crawl is in the root of botcheck folder (assuming you forked or copied this folder into your local drive)
4. Run crawljs spider with command scrapy crawl crawljs > <output file name.csv>