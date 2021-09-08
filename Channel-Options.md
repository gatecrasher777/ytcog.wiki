## Channel Options

#### Required:  

    id:            (24 character string commencing with 'UC') the channel id;  

#### Optional:  

    items:         (string) items to be returned: 
                    * videos                videos from the channel
                    * playlists             playlists from the channel
                    * channels              related channels
                    * about                 extra metadata for the channel (joined date, country etc.)
                    * search                search for videos within the channel (must provide a query)

    order:         (string) the order in which YouTube delivers the results: 
                    * new                   newest to oldest (default) (videos/playlists)
                    * old                   oldest to newest (videos)
                    * views                 most to least views (videos)
                    * updated               most recently to least recently updated (playlists)  

    quantity:      (number) the desired number of videos. If available the actual number of results will  
                   match or exceed this number. (default: 60)  

    query:         search a channel using a search term. By default no query is defined.
