# Games

Browser games we can back up and share. Each game lives in its own folder and is one HTML file, so it runs with no install.

Joseph Woolley made these games. The license is [MIT](LICENSE).

## Play

- [Pop Pals](https://calledtoconstruct.github.io/games/pop-pals/)
- [Sugar Counter](https://calledtoconstruct.github.io/games/sugar-counter/)
- [Sun Garden](https://calledtoconstruct.github.io/games/sun-garden/)
- [Saddle Up!](https://calledtoconstruct.github.io/games/saddle-up/)
- [Sudoku](https://calledtoconstruct.github.io/games/sudoku/)
- [Math Practice](https://calledtoconstruct.github.io/games/math-practice/)
- [Word Search](https://calledtoconstruct.github.io/games/word-search/)
- [Flash Cards](https://calledtoconstruct.github.io/games/flash-cards/)
- [Maze](https://calledtoconstruct.github.io/games/maze/)
- [Coloring Book](https://calledtoconstruct.github.io/games/coloring-book/)
- [Star Pictures](https://calledtoconstruct.github.io/games/star-pictures/)
- [Four in a Row](https://calledtoconstruct.github.io/games/four-in-a-row/)
- [Memory Match](https://calledtoconstruct.github.io/games/memory-match/)
- [Story Paths](https://calledtoconstruct.github.io/games/story-paths/)
- [I Spy](https://calledtoconstruct.github.io/games/i-spy/)
- [Music Maker](https://calledtoconstruct.github.io/games/music-maker/)
- [Follow the Lights](https://calledtoconstruct.github.io/games/follow-the-lights/)
- [Fish Tank](https://calledtoconstruct.github.io/games/fish-tank/)
- [Gentle Mini Golf](https://calledtoconstruct.github.io/games/mini-golf/)
- [Feelings and Choices](https://calledtoconstruct.github.io/games/feelings-and-choices/)
- [Shy Creatures](https://calledtoconstruct.github.io/games/shy-creatures/)
- [Painter of Light](https://calledtoconstruct.github.io/games/painter-of-light/)
- [Echo Garden](https://calledtoconstruct.github.io/games/echo-garden/)
- [Sky Keeper](https://calledtoconstruct.github.io/games/sky-keeper/)
- [Two Pairs of Eyes](https://calledtoconstruct.github.io/games/two-pairs-of-eyes/)

## Pop Pals

A touchscreen whack-a-mole for ages 2 and up. Pick a place (safari, ocean, pets, or forest), tap the animals that live there, and hear their sounds. Each place has six pals, including rhino, seal, guinea pig, or hedgehog. The speeds are Burrow, Meadow, Explorer, Ranger, and Ranger Rush.

Open `pop-pals/index.html` in a browser, or play [Pop Pals](https://calledtoconstruct.github.io/games/pop-pals/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at an animal until the ring closes and it pops. Look away and the look is cancelled. Menu buttons take twice as long, so reading one does not press it. Touch still works. An https page will not open that socket. Fullscreen the page on the panel that was calibrated. Every level runs about 15% slower than the first version, and the round clock is longer by the same amount.

## Sugar Counter

A bakery and ice cream counter for ages 2 and up. Pick a level, then decorate. Sprinkle gets donuts and cupcakes, with no clock. Birthday adds cakes, cookies, and picture orders, still with no clock. Each visit shuffles the order deck, and the same card does not come back as the very next one when the deck starts over. Scooper adds scooped cones and soft serve, plus a four-minute wait that ends with "Take your time" and does not send the customer away. Lunch Rush packs a box of two or three treats. The customer stays calm, then patient, then a little worried, and leaves kindly if the box is not finished. A finished box brings the next customer. A short press leaves one icing splat, one scoop, or one swirl. A longer drag draws a stripe of splats. Sprinkles scatter in a little cloud. Drag a scoop off the cone to put it back. Hold a soft-serve press to make the swirl taller. When a customer leaves, the treat stays on the counter. Item ready sits beside the treat. Back to Menu returns to the level picker and keeps the level you picked. On Lunch Rush the customer starts happy and grows impatient as the clock runs down.

Open `sugar-counter/index.html` in a browser, or play [Sugar Counter](https://calledtoconstruct.github.io/games/sugar-counter/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at the donut until the ring fills, then move to draw. Looking away releases the icing. Tray buttons, Back to Menu, Item ready, Mute, and Fullscreen take twice as long, so a glance does not press them. Mouse and touch work in the same round. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Sun Garden

A garden for ages 2 and up. Flowers is a flower garden. Market grows food for the town. Sprout waters two big flowers while the sun moves. Sunbeam can park the sun. Later flower beds add tulips, and the bigger market adds corn. Orchard adds trees and a shade cloth that lasts half a day. Market Day uses the sun's trip across the sky as the clock. A cart comes for every ripe crop and leaves anything still growing. Food the town asked for cheers them up. Other ripe food makes them tired of that food. Banana and coconut trees stay standing: the cart takes the fruit, and only every second or third crop does it take the whole tree. On Market Day the town can ask for two foods at once, or more when every one of them is a fast grower. The town only asks for a food that is growing in the garden. A face on the market card shows how the town feels: enough of the food they want makes them happy, and the same unwanted food twice makes them tired of it. Each visit shuffles which plant is in which plot. After a harvest of any other crop, or when a tree is finally taken, that plot sprouts a different plant. The town only asks for a plant that is still in the garden.

Open `sun-garden/index.html` in a browser, or play [Sun Garden](https://calledtoconstruct.github.io/games/sun-garden/).

Mouse, touch, and gaze do the same work. Holding Water puts a can on the pointer and squirts the bed under it. The badge shows how grown that plant is and a Water bar. Each kind drinks at its own pace, faster in full sun and slower when the sun is far away. A dry plant wilts, and it stays wilted, a little less so, until the water comes back. Sun-loving plants still grow faster in direct sun. Each plot holds several plants of one kind. They sprout, lean a little toward the sun, and ripen on their own clocks. Palms grow far above the vines. Tomatoes run along the ground. Left alone they creep. Water and the right light make a plant finish in more than one day. Too much sun for that kind wilts it. Drag the sun along its arc to park the light, and let go to let the day continue. Look at a plant or the sun until the ring fills, then keep looking to hold. Looking away lets go. Menu buttons take twice as long. Fullscreen the page on the panel that was calibrated. An https page will not open the gaze socket.

## Saddle Up!

A horse farm for ages 2 and up. Pick Sunny, Patches, Cloud, Buddy, or Maple. Brush the coat, fill the trough, put the saddle on, clean the hoof, and feed an apple or a carrot. When that care is done, the banner says the horse is ready. Pony Walk then takes a short walk, with no clock. Trail Ride adds a ride and a gentle race, still with no clock. Barn Day adds jumps, a race, cattle, and a long barn day. Cross Country is faster jumps from the saddle, cattle, and a shorter barn day. Any band can call the vet.

Open `saddle-up/index.html` in a browser, or play [Saddle Up!](https://calledtoconstruct.github.io/games/saddle-up/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at Brush, Water, Saddle, Hooves, a dirt spot, Apples, or Carrots until the ring fills. The same look works on the ride, the race, the cattle, the barn day, and the vet. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same visit. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Sudoku

A picture and digit board for ages 2 and up. Look at an empty square until it holds, then look at a symbol. The first look does not fill the square, and the tray does not mark the one that fits. Nothing is timed, and nothing counts mistakes. Every new board follows the same rules: each symbol once in every row, every column, and every box, with one solution. Picture Squares plays four pictures on a 4 by 4 board that starts with 12 of the 16 squares filled, and each empty square has only one picture that fits. Open Board uses the same four pictures on a 4 by 4 board that starts with 8, 9, or 10 squares filled. Number Grid uses the digits 1 through 6 on a 6 by 6 board that starts with 24 to 28 squares filled. Big Board uses those digits on a 6 by 6 board that starts with 18 to 22 squares filled, or the digits 1 through 9 on a 9 by 9 board that starts with 40 to 48 filled, and only when the squares stay large enough. Number Grid and Big Board keep the whole board and the digits on one screen: look at an empty square, then look at a digit, without leaving the board. Another deals one more board after a finished one, and then the sitting stops.

Open `sudoku/index.html` in a browser, or play [Sudoku](https://calledtoconstruct.github.io/games/sudoku/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at an empty square, then a tray symbol, Undo, or Hint until the ring fills. That look takes 650 ms. Menu buttons take twice that, so reading one does not press it. Mouse and touch work in the same board. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Math Practice

A quiet page of one hole for ages 2 and up. The child looks at the picture or the equation, then looks at the card that fills the hole. A miss stays on the page. Nothing keeps score, and nothing is timed.

Apple Count matches apples, one or two or three, with no plus or minus on the page. Add and Take adds and takes away, and the totals stay inside 5. Bigger Sums uses plus and minus up to 20, and the hole can be the end, the middle, or the start. Times Table adds times and divide, still one hole, with the early times using 1, 2, 5, and 10.

Open `math-practice/index.html` in a browser, or play [Math Practice](https://calledtoconstruct.github.io/games/math-practice/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at an answer card for 650 ms, until the ring fills. Done and Back to Menu take twice that, so reading one does not press it. Mouse and touch work on the same cards. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Word Search

A word puzzle for ages 2 and up. Look at the first letter, then look at the last letter. The word between them locks when those two looks match. The banner shows how many words are found. You do not drag a line through the letters. First Words gets three short words, all across, and a picture for each word. Word Row gets a few more words, still across, still with pictures. Crossword adds down. Every Way adds the slanted ways, and a Backward button for the other direction. A long look at a word in the bank says that word. On the younger bands it also shows the picture. That look does not by itself find the word.

Open `word-search/index.html` in a browser, or play [Word Search](https://calledtoconstruct.github.io/games/word-search/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a letter until the ring fills, then look at the other end until the ring fills. The letter cells are the play targets. Previous and Next, when the wide grids are split, take that same shorter look. The bank, the group names, Backward, Back to Menu, Mute, and Fullscreen take twice as long, so reading one does not press it. Mouse and touch work in the same puzzle. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Flash Cards

A word and picture game for ages 2 and up. The child hears a word by looking at it, then looks at the matching picture. Older bands see more printed words. A sweep across the cards stays quiet. Speech is the browser's own voice, and it starts only after a finished look at a word. A miss shows that picture and that word together. The page does not keep a score, and it does not say the word wrong.

Peek hears a word and picks among three pictures. There is no printed choice. Say It picks among three pictures, and a few trials show the picture first and three words, only for a word already heard. Read It uses four cards. The picture comes first and the words are printed, and about one trial in three goes the other way. Flip uses four cards too, and about half the trials start from the printed word.

Open `flash-cards/index.html` in a browser, or play [Flash Cards](https://calledtoconstruct.github.io/games/flash-cards/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a card until the ring fills. Subject buttons, Stop, and Back to Menu take twice as long, so reading one does not press it. Mouse and touch work in the same sitting. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Maze

A maze for ages 2 and up. A blue meeple stands on the path. Look at the next dot and the meeple walks there. The eyes do not have to follow the corridor. The hedges fill the clearing, so a wide empty block does not sit beside the path. A wrong turn bends, and you walk back out. It is not a lost game. First Steps is a short path, and some deals add one wrong turn. Hedge Row, Twisty, and Long Trail light up to three dots. On those mazes one wrong path is longer than the way out, so the longest walk is not always the exit. There is no clock.

Open `maze/index.html` in a browser, or play [Maze](https://calledtoconstruct.github.io/games/maze/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a lit stone for 650 ms, until the ring fills, and the token walks there. Walls, the floor, and a stone that is not lit do nothing. Menu buttons take twice that, 1300 ms, so reading one does not press it. Mouse and touch work in the same maze. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Coloring Book

A coloring book for ages 2 and up. Big Dots has four large colors and a simple picture. Fat Crayons has six colors and a few pictures. Color Box and Sketchbook add more colors, smaller dots, a blank page for free drawing, and busier pictures. The lines stay on top of the color, so a picture can be colored inside them. Keep saves the picture in this browser. Your pictures opens the ones you kept, and New picture starts a blank page or another theme. Nothing keeps a score.

Open `coloring-book/index.html` in a browser, or play [Coloring Book](https://calledtoconstruct.github.io/games/coloring-book/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a color until the ring fills, then look at the page and the color follows. Looking away lifts the brush. Menu buttons take twice as long. Mouse and touch draw the same stroke. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Star Pictures

A dot-to-dot in the night sky for ages 2 and up. Look at the big star and a line joins it. When the last star joins, the picture fills in and its name shows. The banner shows how many pictures in the sitting are finished. Twinkle has a few big stars. Starry and Night Sky number the stars. Star Map uses letters and bigger pictures. Nothing is timed.

Open `star-pictures/index.html` in a browser, or play [Star Pictures](https://calledtoconstruct.github.io/games/star-pictures/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Four in a Row

A drop-the-disc game for ages 2 and up. Play a friend at the same screen, or play the computer. Three Up is a small board and three in a row. Four Fun and Classic are four in a row. Clever has a stronger computer. Star discs and ring discs show who is who.

Open `four-in-a-row/index.html` in a browser, or play [Four in a Row](https://calledtoconstruct.github.io/games/four-in-a-row/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Memory Match

A matching game for ages 2 and up. Turn over two cards to find a pair. The banner shows how many pairs are found. The decks are animals, food, shapes, weather, toys, and bugs. Peek Pairs has two pairs. Pair Party has three. Card Table has six, and Big Deck has eight. Nothing is timed, and nothing counts turns.

Open `memory-match/index.html` in a browser, or play [Memory Match](https://calledtoconstruct.github.io/games/memory-match/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Story Paths

A picture book for ages 2 and up where you choose what happens next. Look at a choice card to turn the page. Every path has a happy ending. Picture Book has one story told in pictures. Story Time adds short sentences and a picnic story. Choose a Path and Story Explorer add a boat story and some three-way choices.

Open `story-paths/index.html` in a browser, or play [Story Paths](https://calledtoconstruct.github.io/games/story-paths/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## I Spy

A finding game for ages 2 and up. The banner shows what to find in the picture, and how many are found out of the sitting. Look at it until the ring fills. Look Look has a few big things. Spy Kids, Sharp Eyes, and Eagle Eye fill the room with more. If a find takes a while, the thing glows once. Nothing is timed.

Open `i-spy/index.html` in a browser, or play [I Spy](https://calledtoconstruct.github.io/games/i-spy/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Music Maker

A music game for ages 2 and up. Look at a bell or a drum to play it. Bells has four bells. Band adds more notes and a drum. Loop lets you put sounds on eight steps that play over and over. Empty steps are rests. If the later steps are all empty, that ending is one rest and the leftover steps are skipped. Studio has two lanes, tempo, and a 16-step song with left and right arrows. There are no wrong notes.

Open `music-maker/index.html` in a browser, or play [Music Maker](https://calledtoconstruct.github.io/games/music-maker/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Follow the Lights

A memory game for ages 2 and up. Watch the pads light up, then look at them in the same order. Each time the chain gets one longer. One Light has two pads. Light Show has three. Light Chain and Long Chain have four. The scenes are Meadow, Night, Ocean, and Candy. A slip just shows the lights again. Nothing is timed while you repeat.

Open `follow-the-lights/index.html` in a browser, or play [Follow the Lights](https://calledtoconstruct.github.io/games/follow-the-lights/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Fish Tank

A caretaking game for ages 2 and up. Feed the fish, wipe the glass, and add plants, rocks, and new fish. Little Bowl has two fish to feed and clean. Tank adds plants. Big Tank lets you add more fish. Reef adds fish that like plants or rocks. Fish get hungry slowly and never get sick.

Open `fish-tank/index.html` in a browser, or play [Fish Tank](https://calledtoconstruct.github.io/games/fish-tank/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Gentle Mini Golf

A putting game for ages 2 and up. Look at an arrow to aim, then choose Soft, Medium, or Strong. Putt Putt putts as soon as you aim. The cup grows after a few shots, and a later shot rolls into the cup. Nothing is timed, and nothing keeps a score.

Open `mini-golf/index.html` in a browser, or play [Gentle Mini Golf](https://calledtoconstruct.github.io/games/mini-golf/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Feelings and Choices

A gentle talking game for ages 2 and up. Bo asks how you feel or what you would like, and you look at a face or picture to answer. Bo always answers kindly. Faces has two big faces. Talk with Bo has three choices. Bo's Day has four. Bo's Friend adds a question about what would help. Nothing you pick is saved.

Open `feelings-and-choices/index.html` in a browser, or play [Feelings and Choices](https://calledtoconstruct.github.io/games/feelings-and-choices/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Shy Creatures

A patience game for ages 2 and up. Meadow animals hide in a burrow, a log, and a bush. They come out when you look somewhere else. Once one is all the way out, a gentle look lets it stay. Peekaboo has two friends. Quiet Meadow, Still Meadow, and Patient Meadow add more, and they duck back if you look too soon. Nothing is timed as a score, and nothing is saved.

Open `shy-creatures/index.html` in a browser, or play [Shy Creatures](https://calledtoconstruct.github.io/games/shy-creatures/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Painter of Light

A looking game for ages 2 and up. A dark room lights up where you look. Things stay hidden until the light finds them. The banner shows how many things in the room are awake. Each sitting shuffles the rooms, the things, and where they sit. Little Light wakes three things in two rooms. Lamp Light wakes four things in three rooms. Morning Light wakes five things in four rooms, and some wait until the thing they follow is awake. Starlight wakes six things in darker rooms with a smaller glow. Nothing can go wrong, and nothing is saved.

Open `painter-of-light/index.html` in a browser, or play [Painter of Light](https://calledtoconstruct.github.io/games/painter-of-light/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Echo Garden

A music garden for ages 2 and up. Each flower sings one note when you look at it. Look at a few flowers and the garden sings that tune back. Hum grows a new flower from that echo. Sing, Chorus, and Choir ask you to sing the tune back, and a match grows the flower. Each song flower shows the notes that made it. Hum uses three flowers and two-note songs. Sing, Chorus, and Choir add more flowers and longer songs. The garden keeps those songs in this browser.

Open `echo-garden/index.html` in a browser, or play [Echo Garden](https://calledtoconstruct.github.io/games/echo-garden/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Sky Keeper

A sky game for ages 2 and up. You look at a cloud and it rains on the field under it. When you leave the clouds alone, the sun comes out and the crops grow. Little Sky has two fields. Village Sky, Farm Sky, and Weather Keeper add more, and Weather Keeper does not want too much rain. Nothing is lost, and nothing is saved.

Open `sky-keeper/index.html` in a browser, or play [Sky Keeper](https://calledtoconstruct.github.io/games/sky-keeper/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Two Pairs of Eyes

A cave game for two. The player walks a dark cave and sees only a fading light around the explorer. After the cave is made, the player screen shows a code and how many gems are found. A helper opens the same game, taps Helper, and enters that code to see the open cave and give directions. The helper can mark a found gem, and the helper screen shows the same count. Six caves step up by age: Little Cave for ages 2 to 3, Cozy Cave for 4 to 5, Deep Cave for 6 to 7, Giant Cave for 8 to 9, Dark Cave for 10 to 11, and Endless Cave for 12 and up. Older caves are larger, hold more gems, and keep a smaller light. Solo lets one person see the map and walk, with the same gem count. Nothing is timed.

Open `two-pairs-of-eyes/index.html` in a browser, or play [Two Pairs of Eyes](https://calledtoconstruct.github.io/games/two-pairs-of-eyes/).

If a gaze daemon is listening at `ws://127.0.0.1:7081` (start it with `--ws 127.0.0.1:7081`), an Eyes mark appears. On connect the daemon sends the screen correction from `~/.config/tobii/screen_warp.json`, and the game applies it before placing the look. Look at a play target for 650 ms, until the ring fills. Menu buttons take twice as long, so reading one does not press it. Mouse and touch work in the same game. Fullscreen the page on the panel that was calibrated. An https page will not open that socket.

## Add a game

Make a new folder, put an `index.html` in it, and push. The home page lists every game folder on its own. To give it a nicer name and a one-line description, add it to `_data/games.yml`.
