# Sprint-review 04-04-2025
## Positive feedback
 - Loved the design of the main-character
 - The style-guide was up to industry standards
 - The general style and look of the game
 - The idea/game-loop of the game

## Correction points/feedback
| Feedback | Applying of feedback |
|----------|----------------------|
| Unclear of the usage of the word "combo" in presentation -- client thought a "combo" was made from combining baits. | We will be more clear in the future of our word usage and explanations surrounding "combo". |
| The client gave a tip for adding a lose condition. | We created user-stories for this: [US 23.](https://trello.com/c/rDwHFFUU/117-us-23-als-speler-wil-ik-dat-wanneer-ik-te-veel-afval-opvis-mijn-karakter-hongerig-wordt-zodat-ik-een-reden-heb-om-afval-te-vermi) and [US 24.](https://trello.com/c/jyJhgoDH/118-us-24-als-speler-wil-ik-dat-wanneer-mijn-karakter-uitgehongerd-is-ik-het-spel-verlies-40). We decided to split it up in two user-stories so it would be easier for us to incorporate it into our game's internal workings. |
| The client also gave us the idea of creating a so called "cookbook". | We incorporated the cookbook in to our `Catalogue`. When you open up the info of a not yet caught fish; it'll show you with which bait that fish can be caught: [US 8.](https://trello.com/c/TGXjRwnb/41-us-8-als-speler-wil-ik-een-vis-encyclopedie-zodat-ik-mijn-visvoortgang-kan-bijhouden-50). |

## Feedback we had for ourselves
 - Spelling mistakes in the presentation: we will be checking ourselves more rigorous on them.

***

# Sprint-review 25-04-2025
The client's feedback on what we did during the second sprint:
| Feedback | Applying of feedback |
|----------|----------------------|
| Enthusiastic about the hunger-bar, this was an idea of the client for a lose condition. As an example they gave the idea of a hunger mechanic, once run out the player loses. | - |
| When the player catches a fish, a pop-up with the caught fish immediately shows up in screen during the catching animation still playing. This is too quick | The client gave an example of what happens in games like `Legend of Zelda` or `Animal Crossing`, so we made the pop-up show at the end of the catching animation: [`US 34.`](https://trello.com/c/fLxl8PF7/180-us-34-als-speler-wil-ik-dat-pas-wanneer-de-vang-animatie-af-is-ik-de-pop-up-krijg-10) |
| It wasn't very clear that the goal of the player is to complete the catalogue | We created [`US 33.`](https://trello.com/c/GIZjTgOy/178-us-33-als-speler-wil-ik-dat-het-duidelijker-is-waar-ik-naar-toe-moet-werken-en-waarom-ik-gewonnen-heb-20) for this purpose. We're going to make this more explicit in the initial tutorial, and explain in the win-screen that the player won by completing the catalogue |
| How things in the game come together, doesn't feel perfect yet | The client stated that in the UI, things don't feel as connected as they like. This is covered by [`US 31.`](https://trello.com/c/Z4ersFUl/176-us-31-als-speler-wil-ik-dat-er-een-betere-connectie-is-tussen-het-maken-van-matches-in-het-speelveld-en-de-ui-voor-het-weergeven) and should make it so that creating a match feels connected to the UI part showing the progress of the current combo |
| Instead of the `cookbook` idea now being covered by the catalogue, have something in screen that's like a shopping list: something that shows which matches to further make to catch a certain fish | This `cookbook` idea is taken up with [`US 32.`](https://trello.com/c/pf6QvT4q/177-us-32-als-speler-wil-ik-een-cookbook-om-direct-te-kunnen-zien-wat-ik-allemaal-kan-vangen-na-het-maken-van-de-eerste-match-40) and should show with which match to catch which fish |
| It's not very clear that bait can be moved to one's desire and that it's not blocked by the usual need for it to create a match upon moving | The client gave an idea on solving this issue through a hint/tutorial on screen, but we currently don't exactly know how to clearly convey that to the player |

The client told us to focus on UX, and specifically translating the player's interaction with the game to reactive - connected - UI. And as such, this will mostly be the theme of this - the 3<sup>rd</sup> and last - sprint.

***

# Sprint-review 23-05-2025
## Positive feedback
 - Art feels like it's all made by one and the same artist, this implies that everyone kept religiously.
 - Most stylish game. It feels like a game that could be found on the AppStore. There's only these small things - but overal very positive about the game.

## Feedback on things to be changed
| Feedback | Applying of feedback |
|----------|----------------------|
| It feels like there's no real consequences to moving bait around, so the hunger should start with moving bait around | Creating a User-story describing that the hunger mechanic should be bound to moving bait around instead of having to do with catching trash |
| Catching a lot of trash should eventually result in some kind of easter egg | Creating a user-story bound to some chance of catching a special item - the easter egg |
| It feels like the cookbook gives too much information away to the player | Creating a user-story that's about hiding the resulting fish through the use of question marks in the same way that's done in the catalogue |
| Perhaps a dismiss option to discard your current combo progress | Creating a user-story about adding a way for the player to discard their current combo progress as sometimes you're unable to make the combo you want to |