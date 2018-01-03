This is a class-based component that renders elements for the entire app, including a search bar, video player, video details and a list of videos. The content is populated from data returned by an API call to YouTube. App's constructor sets the search result to 'surfboards' to populate some content before the user types any input into the search bar.

![Components rendered by App](https://github.com/mollieswenson/react-video-search-app/blob/master/img/app.png)

## Properties

Name            | Type   | Description                      | Initial state State changes at
--------------- | ------ | -------------------------------- | --------------------------------------------------
`videos`        | array  | List of videos.                  | empty videoSearch()
`selectedVideo` | string | The id of a selected video.      | null onVideoSelect()
`term`          | string | Search term entered by the user. | empty string onInputChange(), onSearchTermChange()

## Renders

Returns the `SearchBar`, `VideoDetail` and `VideoList` elements with a 300 millisecond delay after state change