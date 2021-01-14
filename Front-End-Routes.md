- All items that are `backticked` are components
    - `Root`
    - `App`
        - `Nav Bar` (contains search component)
        - `(Content)`

- /splash
    - `TileIndex` - houses the tiles for different sections
        - `TileItem` - displays content for tile, usually artwork, artist, genre, and description
    - `DiscoveryIndex`
        - `Filter` - filters content of discovery section based on selections
        - `DiscoverItem` - displays filtered content
    - `Footer`
    
- /signup
    - `SessionForm`
- /login
    - `SessionForm`
- /user
    - `AccountInfo`

- /artists/:artistId/albums/:albumId
- /artists/:artistId (these two render the same view)
    - `Banner` - holds artists banner and links to albums
    - `SideBar` - artists picture and info
    - `Detail` - displays featured album with info
        - MusicPlayer - plays music
        - Download - downloads content

- /artists/:artistId/albums
    - `Banner` - holds artists banner and links to albums
    - `SideBar` - artists picture and info
    - `Discog` - displays all album covers with titles as link to their show page