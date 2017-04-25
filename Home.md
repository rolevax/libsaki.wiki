# Libsaki Documentation for Users and Contributors

Welcome to the Libsaki wiki!
 
These pages introduce the usage, the design philosophy, and the code details
of the Pancake Mahjong core library, *Libsaki*.

## Usage

Either [`mjpancake-client`](https://github.com/mjpancake/mjpancake-client)
or [`mjpancake-server`](https://github.com/mjpancake/mjpancake-server)
can be a sample use case of Libsaki. 



## Design Philo♂sophy

- Strictly follow the original comics
    - Implement the skills as-is and do not care about balance
    - Base on story facts and minimize assumption
    - Base on statistics and analytics and minimize "feel"
    - Base on ought-to-be and avoid overfitting
- Skill precedence handling rules:
    - Follow all the known precedence
    - Take an intersectional result whenever such a result exists
    - More restrictive and less flexible skills have higher precedence
    - For all the fuzzy cases, leave it random or undefined



## Detailed Code Documentation

*Please carefully check through the
[coding convention](https://github.com/mjpancake/libsaki/wiki/convention)
before taking any change to the code.* 

This library is written in plain C++ without any third party library. 
All the files are located in the root folder.

Detailed documentation for each module:

- [Mahjong Tiles `T34` and `T37`](https://github.com/mjpancake/libsaki/wiki/doc_tile)
- [Multiset for Tiles `TileCount`](https://github.com/mjpancake/libsaki/wiki/doc_tilecount)
- [Status of One's Hand `Hand`](https://github.com/mjpancake/libsaki/wiki/doc_hand)
- [The Mountain System `Mount`](https://github.com/mjpancake/libsaki/wiki/doc_mount)
- [Main Mahjong Logics `Table`](https://github.com/mjpancake/libsaki/wiki/doc_table)
- [Character Skills `Girl`](https://github.com/mjpancake/libsaki/wiki/doc_girl)

(TODO)