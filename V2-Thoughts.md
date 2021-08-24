So basically what I want to do is to create a library which can be used by developers to build algos. The library would consist of various stock brokers so the algo devleoper can easily switch from one data provider/broker to other. My framework is not going to be a "plug-and-play" thing for reddit investors. Its for the serious traders, who have a trading strategy and would like to automate it. So instead of going thru multiple brokers and data vendors, they can simply use my framework to build the strategy and then run it to make/lose money

What i want to do is something like this:

01. Data (Will have a base data class and different data providers -- TD, IB etc derived from base data class). The data will get saved to a postgress database (I guess end users can choose where they want to host their database)

02. Brokers (Again a base broker class and different brokers -- TD, IB etc derived from base broker class). Each one will have functions to execute orders, get positions etc.

03. Strategies -- WIll have a base strategy class from which other devs can implement their own strategies. Each strategy can choose their data and brokers (steps 1 and 2). 

And orders/positions also gets stored into db too..


Some examples of exisitng similar projects
https://github.com/ccxt/ccxt - ccxt did it for crypto. They allow u to develop algo for any crypto broker

https://github.com/Lumiwealth/lumibot/tree/master/lumibot/brokers - This one is mostly for backtesting. 

https://github.com/pattertj/LoopTrader - So far it has only TD, but the concept is the same.

https://docs.jesse.trade/ - Nice framework with features like "events", "filers" and "notifications" etc.