This is a class-based component that renders a search bar, which accepts users input. The component then makes a call to Youtube API based on what the user enters.

![Rendered by Search Bar component](https://github.com/mollieswenson/react-video-search-app/blob/master/img/search-bar.png)

## Properties

Name   | Type   | Description                      | Initial state State changes at
------ | ------ | -------------------------------- | --------------------------------------------------
`term` | string | Search term entered by the user. | empty string `onInputChange()`, `onSearchTermChange()`

## Renders

Returns search bar element with value of `term`. Re-renders element when user updates input.
