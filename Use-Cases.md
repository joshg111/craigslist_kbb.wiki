# Overview
The following are some examples of typical use cases. The use cases will be calling the driver.py script. Below I show the various parameters this script takes. When the script finishes you will need to open the items.jl to see the results. I will explain the result output below. 

# Script Parameters
This is just the output of the help section for the script. 

> \>\>python driver.py --help

>usage: driver.py [-h] [-e [0-99]] [--min_price MIN_PRICE]
>                 [--max_price MAX_PRICE] [--min_year MIN_YEAR]
>                 [--max_year MAX_YEAR] [--min_miles MIN_MILES]
>                 [--max_miles MAX_MILES] [--transmission {automatic,manual}]
>                 make_model [make_model ...]

>Find deals on craigslist cars by comparing the price to kelley blue book.

>positional arguments:
>  make_model            The make model of the cars. Models are optional. Ex:
>                        Honda Nissan+Altima toyota+land+cruiser+wagon. This
>                        example will search on all Honda's, Nissan Altimas,
>                        and Toyota land cruiser wagon's

>optional arguments:
>  -h, --help            show this help message and exit
>  -e [0-99], --excess_price [0-99]
>                        The maximum percentage the craigslist price can exceed
>                        the kelley blue book price. (default: 15)
>  --min_price MIN_PRICE
>                        The minimum price of the car. (default: 0)
>  --max_price MAX_PRICE
>                        The maximum price of the car. (default: 11000)
>  --min_year MIN_YEAR   The minimum year of the car. (default: 2000)
>  --max_year MAX_YEAR   The maximum year of the car. (default: 2014)
>  --min_miles MIN_MILES
>                        The minimum number of miles on the car. (default: 0)
>  --max_miles MAX_MILES
>                        The maximum number of miles on the car. (default:
>                        140000)
>  --transmission {automatic,manual}
>                        The transmission type of the car. (default: automatic)



# Use Cases

1. To search for a Honda Civic. 
>> python driver.py Honda+Civic

2. To search for a Honda Civic, Honda Accord, Toyota Corolla, and Toyota Camry. 
Note: This will take a few minutes since these are popular cars. There will be a few hundred postings to filter. Also, this will be fairly process intensive. It is recommended that you close all other running applications. 

>> python driver.py Honda+Civic Honda+Accord Toyota+Corolla Toyota+Camry

3. It's possible to search based on only the model. This may be useful if you don't care if the vehicle is a car or truck etc. You may just want the cheapest vehicle you can find. To search for all Honda's and Toyota's. 

>> python driver.py Honda Toyota

4. I noticed that suv's often times are all around 50% or more above the kelley blue book price. When searching for cars like this you will need to increase the price variance which is set at 15% by default. To search for toyota land cruiser wagons with a 60% price variance. 

>> python driver.py -e 60 toyota+land+cruiser+wagon

5. When searching for a vehicle you may only be interested in a particular year range, price range, or millage range. Here's an example for finding a toyota camry which is between 2010-2015, $0-$12000 dollars, and has maximum 80,000 miles. 

>> python driver.py --min_year 2010 --max_year 2015 --max_price 12000 --max_miles 80000 toyota+camry

# Results
To read the results of the command open the items.jl file found in the root directory, that's the one with the driver.py script. A single result is printed on one line in json format. A single result will give you some info about the car: make, model, craigslist price, kelley blue book price, year, milllage, condition. The most important attribute is the "percent_above_kbb" attribute which tells you the price variance. If the percentage is negative that means the car is under kelley blue book price. The result gives you the craigslist and kelley blue book link for the car. You will want to double check the kelley blue book link and verify the price on the site matches the one found by the program since I have to use some OCR for this. Also, you should make sure all of the kelley blue book attributes match the ones found in craigslist. I found it was hard to incorporate vehicle styles found in craigslist since styles are not given as a core attribute in craigslist, but they do drastically change the value of the vehicle. 