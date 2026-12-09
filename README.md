# character-pages

## API 
The Rick and Morty API
## How paging works
- The ?page= in the URL says which page to send.
-The page variable adds 1 to page when someone clicks it.
- The code knows there are 42 pages by let totalPages = Math.ceil(data.info.count / 20);Buttons stop at the end because we disabled the buttons when the page reaches a certain number.
## Live site
https://tristyn-ctrl.github.io/character-pages/