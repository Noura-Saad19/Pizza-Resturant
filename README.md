# Pizza Restaurant (C++)

A console pizza-ordering exercise from 2021. It lists five pizzas with small, medium and large
prices, takes a quantity, a size and an optional topping, keeps adding to a running total
while the answer to "do you want to select another item?" is `yes`, and prints the final
price at the end.

## Requirements
g++ or any C++11 compiler. No dependencies.

## Build and run
    g++ -std=c++11 -o pizza main.cpp
    ./pizza

`main.cpp` holds `main()`. The flow is: item number 1-5, quantity, size letter S/M/L in
either case, `yes` or `no` for a topping, the topping name (mushroom 10, onion 5, anything
else is charged 10), then `yes` or `no` to order again.

## What it demonstrates
- A do/while loop driving repeated orders and a running total
- Nested conditionals for item, size and topping pricing
- Reading numbers, single characters and strings from one input stream
- Price arithmetic on floats

## Notes
Toppings are charged per pizza, not per order. An item number outside 1-5 is accepted
silently and adds nothing to the total.

## Files
main.cpp, Pizza Resturant.cbp, .depend and .layout (Code::Blocks project), bin/Debug and
obj/Debug (old build output, not needed).
