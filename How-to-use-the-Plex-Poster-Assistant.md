# Usage
Clicking the Chrome Extension button will display a window that will allow a user to enter an image URL. The user can then search through their Plex library to find the corresponding item, and then set the poster art.
![Plex Poster Assistant screenshot](https://github.com/jamiebclark/plex-poster-assistant/blob/main/screenshots/screen01.png?raw=true)

## Compatible Sites
The Poster Assistant should be able to detect posters from the following sites:
- [The Movie DB](https://www.themoviedb.org/)
- [IMDB](https://imdb.com)
- [The Poster DB](https://theposterdb.com)
- [Fanart.tv](https://fanart.tv)

# Setup
![Plex Poster Assistant setup screenshot](https://github.com/jamiebclark/plex-poster-assistant/blob/main/screenshots/screen02.png?raw=true)
## Local Plex URL
You'll need to provide the local URL of your Plex server. This will include the protocol and the ports. Something like `http://192.168.0.1:32400`. You can find this value in the [Remote Access](https://support.plex.tv/articles/200289506-remote-access/) portion of Plex's support material. You can use the Private URL if you're on the same network as Plex, or the Public URL if you're not. Just be sure to include a protocol (`http://` or `https://`).

## Plex Token
You'll also need the Plex Token. Plex provides an article on [how to retrieve your Plex Token](https://support.plex.tv/articles/204059436-finding-an-authentication-token-x-plex-token/)



