# Welcome to ESP32Boombox's wiki!

### Headsup:
- This is my first ever ESP32 project, some code can be less optimized than possible, some comments can be missing, some code can be less stable than-
one would like to.
- Most of this code is untested, some is tested on ESP32 and some in Wokwi, I recommend reading through the code and testing it before-
fully implementing it.
- Feel free to pull incase you see a problem and/or optimization change.
- Like the license says, you can use this however you want, I hope this code helps you and if it does feel free to thank me, however-
you see fit, no pressure and good luck.
- I will fix, update, optimize and add features to this code with time.
- Feel free to ask in Issues if you have any concerns or need help, no question is wrong.
- Hateful, Arrogant, Racist, Sexist or in any way harmful responses in Issues are not accepted.

### Features (Universally):
#### Style:
- Header/implementation split.
- Global singleton instances for subsystems.
- Mostly PascalCase.
- Descriptive naming over abbreviations where possible.
- Cache-friendly data structures
- Classes used as namespaces for related functionality.
- Procedural design preferred.
- No unnecessary third-party libraries.
- ESP-specific libraries instead of Arduino.
- No library style coding.
- Seperation of Concern design.

#### Safety and stability:
- Minimal STL dependency.
- Enum classes for type safety.
- Error handling.
- Three-try retry with exponential backoff for critical errors.
- FreeRTOS Mutex for shared data.
- Timeout-based Mutex acquisition with recovery.
- Pre-allocated buggers at initialization.
- Monitoring for devices.
- Panic variables recovery.
- Memory monitoring to prevent overflow (Experiemental).
- Watchdogs integration with pre-panic hooks.

#### Perfomance:
- Semi-optimized code.
- Integer arithmetic preferred over floating-point.
- Faster integer options for floating-point as a option.
- Utilizes fixed-point for math functions.
- Bitwise math instead of 
- Some of the commonly use info is cached instead of being fetched on demand.
- Header-only inlines for simple functions.
- Utilizes 32-bit registers without padding (Mostly). 

#### Expendability and Modifiability:
- Addictional functions in commonly used modules like math and I2C for future usage.
- Semi-modular framework.

#### Others:
- (Mostly)Well commented code.
- Accurate changelog with reasoning in files.




- Minimal STL dependency.
- Utilizes 32-bit registers without padding.
- RAII where applicable.
- No exceptions.
- Compile-time optimized.
- Integer math over floating-point where possible.
- (Mostly)Well coommented code.
- Changelog per module.

In this wiki I will tells you how why I chose this hardware, how the code works, how things are configures and how you can modify it easily to make it work as you wish it to.

By following the links you can check out all the necessary (And not so necessary) info.

### Links:
Why I chose this hardware.

What software did I use and why.

How to optimize the buffer and change the pins.

How does the A2DP work.

[How does the Streaming work](https://github.com/dande691/ESP32Boombox/wiki/Streaming)

### Attention:
This wiki is still WIP, so some info isn't there yet.

