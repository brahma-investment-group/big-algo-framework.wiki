Welcome to the big-algo-framework docs! Please note that BIG ALGO FRAMEWORK is still under work-in-progress status and any contributions/ideas/discussions are always welcome.

The framework is a trading algorithm framework written entirely in Python. It connects to any one of the provided brokers and has the ability to create, place and manages orders/positions automatically.

# Key Features
The goal for the framework is to provide a flexible engine which allow developers to create trading bots using one of the provided brokers. The Key Features include:
* An abstract broker and strategy
* Unified functions for each supported broker.
* Extensibility for various brokers.
* Local storage (Postgres) for storing orders and positions data.
* Support for sending trading alerts to social media platforms such as Discord and Twitter.

# Brokers
This section attempts to describe all the broker functionalities included in the framework.

## Interactive Brokers (IB)
URL: https://interactivebrokers.github.io/tws-api/introduction.html

The framework uses the official IB API (Python) library to allow developers to build trading algos that can interact with IB. 


TO WRITE:
1. IB TWS INSTALLATION
1. IB GATEWAY INSTALLATION
1. POSTGRES INSTALLATION