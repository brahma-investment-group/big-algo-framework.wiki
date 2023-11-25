**Goal of the project:**
The algo framework attempts to connect to different data providers/brokers via a unified mechanism. The framework will allow the end user to receive data and send/manage trades to the broker of their choice. No strategy will be provided, and will be the responsibility of the end user to code their own strategy.

**Architecture**
1. The algo framework would be separated into different repositories, to help manage the dependencies and add/remove brokers as required. Breakdown:
    1. Repo 1: This would be the main framework which would consist all the abstract classes and common functions. No specific broker would be in here. This is the repo that any broker repo would inherit.
    1. Repo 2: This would be a specific broker repo (for ex: Interactive Brokers). This repo would inherit Repo 1 and implement all the functions for the data/trades. There can be any other functions which are not in the abstract one. There can be as many repo 2 (for different brokers) as needed.
    1. Repo 3: A front end web app which can display trades, metrics etc. This again can connect to any broker via Repo 2. This repo will ideally have a database to store information. The end user is free to choose the database of choice.
    1. Repo 4: The same as repo 3, but a GUI.