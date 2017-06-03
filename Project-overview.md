## Graphic and Physic engine

[AndEngine](http://www.andengine.org/blog/) is used as the graphic engine. It's available only for Android OS. 
For physics [physics extension](https://github.com/nicolasgramlich/AndEnginePhysicsBox2DExtension) was used, which is the wrapper 
of [box2d](http://box2d.org/).

## Project structure
Graphic and Physics used as sub-modules. For introduction to engine please take a look on [reference](http://www.andengine.org/blog/).

Main package is split on 3 main group: *android*, *game* and *general*.

- Android: contains activities and views which are not using Graphic and Physic engines. It's the start-up screen, analytics, most of user dialogs, logger and music. If you familiar with [Android development](https://developer.android.com/index.html?hl=en) you could easily start with that.
- General: contains mostly utils, just plain old java code (few more classes there by mistake, and would be moved soon:)).
- Game:  contains the games screens, game logic, components tightly coupled with engines etc. Please take a look on section below for more info.

## Game packages structure
For me it looks that package names are self-describing, so it's approximately clear who and where is responsible.

*engine* contains specific classes which are more like extension or concrete implementation (in general way) for Graphic engine parts.

*client* package is responsible for multiplayer. Multiplayer works in general but really bad and with too many crashes so it's not used currently.

*configuration* contains is info passed to game activities with config of specific mission or other game screen.

*sandbox* contains only classes which in touch of sandbox mode. It was added in the late stage and got separate package.

## Code style
Package of [code style](https://github.com/YaroslavHavrylovych/eafall/tree/develop/IdeSettings/config) included in the project.
Usually AndEngine comments style were used, but in general 
[Android code convention](https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md) is fine.

## Resources

__Images__:

Most images placed in assets in _graphics_ folder. Those images are used in game (units, building, objects etc). 

Images which placed in _res_ are used in non-game activities.

__Music__:

_Background_ music is in _raw_ directory. Played beneath all game and non-game activities.

_Sounds_ (e.g. shouts, clicks etc.) are placed in _assets_ in _audio_.

__Game__:

_Campaign_ description (for missions) is defined in xml file. Current campaign is placed in _campaign.xml_ under _assets_.

_Game balance_ you could change building prices and units characteristics with changing values in xml. You can find
corresponding files is _raw_ directory. The (single) race which used in campaign is called _mutants_.


## P.S.
If you have other questions you can contact [me](yaroslavlancelot@gmail.com) directly.
