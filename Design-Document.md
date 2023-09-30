# **Design Document**

## 1. **Introduction**

###     1.1. Purpose

My orderbook was created with the intention of learning more about market microstructure, and how engineering and data model decisions can affect the usability and profitability of short-term strategies on the market.
I also wanted to learn more about the use of the standard template library, and their underlying data structures and how they can be combined to meet performance requirements.

### 1.2. Scope

The system is only designed to have a single limit-based order book mimicking a market for futures contracts. The system supports both 
limit and market orders. It will ensure accurate order book representation is always kept and implement a price-time matching algorithm.

The system will also support visualisations of the current market state, namely price time graphs, limit heatmap/depth graphs, and a 
volume time graph.

Whilst a username is attached to orders so it can be kept track of which market participant made them, authentication is outside the scope 
of this project.


## 2. **System Overview**

### 2.1. Performance

#### 2.1.1. Requirements
- Constant time lookup of an order from its id
- Constant time lookup of the best bid and best ask
- Constant time cancellation/modification of an order.
- At worst order of log\_n time complexity to add a limit order to the book, where n is the number of price levels.

#### 2.1.2. Implementation

Each price level is stored as an object with a pointer to a doubly linked list of orders (allowing for time priority to be kept). This object keeps track of the level price, size and order, so they can be retrieved in `O(1)` time (i.e. without to traverse the whole linked list of orders). The price level keeps pointers to the head and tail of this list so that the best the best order can be found, and new orders can be added in constant time.

The orderbook object keeps a `std::unordered_map` of order records, and 2 `std::map`'s (for the ask and bid limits respectively).

Through the use of the unordered map for the orders we can find an order from its id in an `O(1)` average lookup time complexity (`O(n)` in the worst case). This also means orders can be removed in average `O(1)` time by finding them in the orders map, then updating the next and previous orders in the limit linked list, this allows us to not have to search for the limit or traverse the its linked list.

The `std::map`'s (red-black tree) storing all the limits give `O(1)` lookup time for the best limit (useful for matching market orders), and gives `O(log_n)` lookup time when retrieving an order (useful when adding limit orders).

#### 2.1.3. Benchmarking

To benchmark performance, I used the [google benchmark library](https://github.com/google/benchmark). Using this I performed microbenchmarks on specific functions on the order book to test common operations such as placing a limit order, placing a market order, matching bids and asks and more.

For each of these I considered a different scenario such as adding an order to an existing price limit or adding to a new price limit. Whilst this does make the results more rounded it still cannot truly represent performance in a real-life system, as there will likely be many more orders, the book may be more or less sparse than my tests, and the ratio of limit and market orders may be very different. However, I do think these results give a reasonable insight into the effectiveness of the design I have chosen.

#### 2.1.4. Results

In a [simulation of market trading](https://github.com/jxm35/LimitOrderBook-MatchingEngine/wiki/Design-Document#23-market-simulation) the application was able to place and match orders at an average rate of <strong>2.4 Million orders per second</strong>.

Here are microbenchmarks on commonly used functionality of the orderbook.

| Function | Time (ns) | Implied rate per second |
| --- | --- | --- |
| Get Order | 21.2 | 47,139,000 |
| Get Best Bid Price | 20.4 | N/A |
| Place Limit Order | 343 | 2,915,000 |
| Place Limit Order (New Price Level) | 430 | 2,327,000 |
| Place Market Order | 25.7 | 38,899,000 |
| Remove Order | 88.2 | 11,340,000 |
| Match Orders (uncrossed) | 24.0 | 41,624,000 |
| Match Orders (crossed) | 140 | 7,151,000 |

#### 2.1.5. Reflections

One of the main performance issues with the system comes from the rapid allocation and de allocation of limit objects, this is particularly bad in volatile conditions, particularly when the best bid or best ask moves up and down repeatedly, when this happens 10's of thousands of times a second it causes a big bottleneck limiting the performance.

***

### 2.2. Visualising the Market State

To visualise the market state, I used Qt with the [qtCustomPlot](https://www.qcustomplot.com/) widget extension. 

In this application I had one thread controlling the display and one thread controlling the orderbook and running a market simulation on it. Every 16ms the graphics thread gets the polls the other thread for the state of the orderbook, the data is streamed using qt's signals and slots mechanism, as a single struct. It is then the graphics threads responsibility to transform and display this data. To make the graphs easier to understand performance is capped to one timestep (roughly 3 orders) every 10 milliseconds, this makes trends in the market easier to understand.

***

###  2.3. Market Simulation

In order to come up with a satisfactory simulation of the market to test my order book I looked across the internet for different ideas and ended up settling on an adapted version of that used by Yoshiharu Sato from his paper "Analyzing HFT's Impact on Market Quality".

In my model new limit orders are submitted normally distributed around the best bid and best ask orders respectively, with a constraint on how much of the spread they can cross. This constraint is changed randomly in each time step and prevents the spread closing instantly which would stop the stochastic motion of the price up and down over time.

At each timestep 0 or more market orders are placed. For all these orders the quantity is selected randomly from a normal distribution.

At each timestep 0 or more of the limit orders are cancelled. The probability of an order being cancelled at a given timestep is a function of the balance of bid and ask orders, the total number of orders, and the distance of the bid/ask from the respective bid/ask.

## 3. Data Model
## 4. Testing