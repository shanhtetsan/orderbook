# Order Book (C++20)

A limit order book with price-time priority matching, written to learn how an exchange matches buyers and sellers.

I built it while following Coding Jesus's order book series on YouTube, then debugged and fixed it on my own setup (CMake + clang, checked with AddressSanitizer).

## What it does

- **Add orders** on the buy or sell side, as Good-Till-Cancel or Fill-And-Kill
- **Match** when the best bid meets the best ask: best price first, then oldest order first
- **Partial fills:** the rest of an order stays in the book
- **Cancel and modify** orders by ID
- **Level view:** total quantity at each price level

## Data structures

| Need | Structure | Cost |
|---|---|---|
| Best bid / best ask | `std::map<Price, ...>` sorted high-to-low for bids, low-to-high for asks | O(log n) insert, O(1) to read the best level |
| Time priority within a price | `std::list` of orders at each price | O(1) add and remove |
| Cancel by ID | `std::unordered_map<OrderId, {order, list iterator}>` | O(1) lookup and removal |

## Build and run

```bash
cmake -S . -B build
cmake --build build
./build/orderbook
```

## What I fixed and learned

- **Dangling references:** keeping a reference to a map entry after erasing it is undefined behavior. AddressSanitizer caught it, and copying the value first fixed it.
- **Matching loop safety:** saving the best bid and ask before erasing empty price levels.
- **Missing headers and C++20 features** (`std::format`, `contains`), which needed CMake set to C++20.

## Next steps

- Unit tests for matching edge cases
- A latency benchmark for add, cancel and match
