1. To get started, go to the [developer portal](https://developer.spotify.com/dashboard/login) and login, accepting any developer terms as needed
2. From there, you can click `Create an App`, giving it a name and description and checking the box for agreeing to the terms
3. Click on the newly created application, as we'll need to set up a few things.
4. Copy the client id and paste it in the `.secrets.toml` file
```toml
    [Spotify_Widget]
        client_id = "<Your id Here>"
```
5. Click show client secret, copy it, and paste it in the `.secrets.toml` file as well
```toml
    [Spotify_Widget]
        client_id = "<Your id Here>"
        client_secret = "<Your secret here>"
```
6. Open the settings menu for the app with the `Edit Settings` button
7. Add a new redirect URI of `http://localhost:8888/redirect`
8. Make sure to scroll all the way to the bottom and click save before navigating away from the settings screen!

For more information, you can check out [Spotify's article](https://developer.spotify.com/documentation/web-api/quick-start/).