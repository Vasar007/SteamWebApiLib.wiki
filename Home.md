Welcome to the SteamWebApiLib wiki!

This wiki has the background and the measurements. The [guides in the repository](https://github.com/Vasar007/SteamWebApiLib#guides) explain how to use and build the library.

## Steam

[[Working-with-Steam]] explains the Steam services: which ones are documented, how to get and keep a key, and which limits apply.

## Performance Optimization and Bug Hunting

The original client read one cent as ten. A separate change cut the memory that the client allocates to read each app.

Version 2.1.0 reads lists such as reviews and featured items in about half the time of 2.0.0, without the network.
The first load of the catalog needs more memory for a short time.

- [[Performance-Responses-and-Catalog-Pages]] compares 2.0.0 with 2.1.0.
- [[Performance-Optimization-and-Bug-Hunting]] groups the studies by date.
- [[Performance-Optimization-and-Bug-Hunting-Run-Report]] lists the changes, tests and remaining questions.
