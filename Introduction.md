# Google-PlaySpider Tool
## Project 
  * This tool is under __RGC project__ with Hong Kong Government;
  * The tool will download the App information from Google Play. 
  
## HowTo
  To run this tool, please use following command:
  ```
  scrapy crawl GooglePlaySpider
  ```
  under any folder of this project.
  
## Environment
  The project is developed under following environment:
  
  * Python 3.4
  * sqlite
  * [Scrapy framework](https://scrapy.org)
  * OS: Windows, MacOS, Linux.
   
The tool should be compatiable with other platform, but not fully tested.
  
## Project Host Page
  For more information, please visit our project host page at:[RGC-project-Android](http://www.chrisyttang.org/android-instant-app/index.html)
  
## The Data Structure for Data Extracted:
Following data are explored and extracted from Google Play,

1. Link;
2. Name;
3. Late Update;
4. Author;
5. Size;
6. Total Downloads
7. Version;
8. Operation System Supported (Android level);
9. Content Rating(e.g. 7 years old or above);
10. Author Link;
11. Privacy Policy Link (if any);
12. Genre(Categories);
13. Price;
14. App Rating Value;
15. Number of Reviews;
16. Description;
17. IAP(In-app purchase);
18. Developer Badge;
19. Physical Address
20. Video URL;
21. Developer ID;

## Output
The output will be redirect to the sqlite DB named ```googleplay.db```, which could be found under the root of this diretory.
  
## TODO List and ChangeLog

- TODO list for new features：[ToDo](./TODO.md)
- Change log：[changelog](./changelog.md)

## Contribution & New Features
If you need any new features or you want to cooperate with us, please rise a new issue for feature requirest and send an email for cooperation or pull a Request;
  
## Developer
For help, please contact __Yutian Tang__  via e-mail chris.yttang(AT)hotmail.com or create a new issue with the issue tracker.