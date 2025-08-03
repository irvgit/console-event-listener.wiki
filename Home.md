Welcome to the console-event-listener wiki!

# Usage
Usage is as simple as:
1. Inherit from `cel::console_event_listener`
```cpp
struct my_engine : cel::console_event_listener {

};
```
2. Define any of the desired callbacks
```cpp
struct my_engine : cel::console_event_listener {
    auto on_regular_key(auto key, auto flags) {
        //...
    }
    auto on_special_key(auto key, auto flags) {
        //...
    }
};
```
3. Call `listen`
```cpp
auto engine = my_engine{};
engine.listen();
```
Done.

Callbacks defined are automatically detected, and are invoked when the events are received.

# Callbacks
```cpp
auto on_notification(std::uint8_t value);
auto on_regular_key(char key, std::uint8_t flags);
auto on_special_key(cel::special_key key, std::uint8_t flags);
```

# Notes
All callbacks are optional, you need not define them, for example only one is being defined below
```cpp
struct my_engine : cel::console_event_listener {
    auto on_regular_key(auto key, auto flags) {
        //...
    }
};
```
Specifying the flag parameter is optional, you need not do so, for example
```cpp
struct my_engine : cel::console_event_listener {
    auto on_regular_key(auto key) {
        //...
    }
    auto on_special_key(auto key {
        //...
    }
};
```

Callbacks must be accessible by the base class `cel::console_event_listener`, therefore if callbacks are defined under the `private` access specifier, one should declare their type as a friend for `cel::console_event_listener`
```cpp
friend cel::console_event_listener;
```

Defined callbacks may be any suitable signature, including being templates, as they do not override virtual functions.

# API
- `cel::listen`

Listen to events until notified to stop via `stop_listening`, or `notify(0)`.

- `cel::listen_while`

Identical to `listen`, except from that listening will stop after an event occurs and the given predicate returns true.

- `stop_listening`

Unblocks a listening thread.

- `notify`

Sends a custom notification/signal to (*if declared*) `on_notification`.

Sending a notification with a value of 0 is reserved for unblocking the listening thread.

# Example
```cpp
struct my_engine : cel::console_event_listener {
    friend cel::console_event_listener;
private:
    auto on_notification(auto value) {
        //received custom notification
    }
    auto on_regular_key(auto key, auto flags) {
        std::println("pressed key '{}'", key);
    }
    auto on_special_key(auto key, auto flags) {
        if (key == cel::special_key::escape)
            if (!stop_listening()) {
                //error
            }
    }
    auto after_any_event_handled() {
        std::println("event handled");
    }
public:
    auto run() {
        if (listen() != cel::result_code::success) {
            //error
            throw 0;
        }
    }
};
```