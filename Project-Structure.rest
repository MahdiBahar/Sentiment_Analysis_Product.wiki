# Sentiment_Analysis_Product/
│── config/                        # Installation and configuration  
│   │── requirements.txt           # Dependencies and libraries  
│   │── loggingconfig.py           # Configure logging to show and store logs  
│   │── .env                       # Environment configuration  
│── logs/                          # Logs for tracking system processes  
│   │── analyzesentiment.log       # Logs related to sentiment analysis  
│   │── appscrapercheck.log        # Logs app scraping status  
│   │── appscraperlogging.log      # Logs main app scraper activities  
│   │── commentscraper.log         # Logs comment scraping tasks  
│   │── dailytask.log              # Logs daily scheduled tasks  
│   │── rpcserver.log              # Logs remote procedure calls  
│── RPC/                           # Remote Procedure Call (RPC) setup  
│   │── RPC_server.py              # Server for client communication  
│   │── RPC_client.py              # Client for testing RPC server  
│── dailyappinfoupdate.py          # Script to update app scraper logging daily  
│── src/                           # Core project scripts  
│   │── comment_scraper.py         # Scraping comments from Café Bazaar  
│   │── preprocessing/             # Cleaning and preprocessing text  
│   │   │── convert_image_to_base64_func.py  # Convert images to base64  
│   │   │── convert_to_jalali_func.py        # Function for converting Georgian to Jalali date  
│   │   │── convert_to_jalali.py   # Convert all previous dates in the database to Jalali  
│   │── analyze_sentiment.py       # Running Persian sentiment analysis  
│   │── app_scraper_check.py       # Check if new app URLs exist & add to database  
│   │── app_scraper_logging.py     # Log all existing apps and get updated info  
│── db/                            # Database scripts & schema  
│   │── connect_to_database_func.py  # Function for connecting to database  
│── Dockerfile                     # Docker setup for deployment  
│── docker-compose.yml             # Docker-compose configuration  
│── README.md                      # Project documentation  
│── .ignore                        # Files to ignore in GitHub  
