# Frontend Routes
Our components are organized as follows:
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes, defined in App, will render components between `NavBar` and `Footer`.
* `/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `feed`
  * PinIndex
    *PinIndexItem
* `/users/:username`
  * Profile
* `/pin/new`
  * PinForm
* `/pin/:pinId`
  * PinShow
* `/pin/:pinId/edit`
  * PinForm
* `/board/new`
  * BoardForm
* `/board/:boardId`
  * BoardShow
    * PinIndexItem
* `/board/:boardId/edit`
  * BoardForm