##  Map Loading
The map is loaded in the start of the game from the following repository location: source/core/assets/configs/Map.txt.
In this text file, each character represents one of the above terrain tile sprites which are found in source/core/assets/images/.
The following characters are assigned to the following sprites.

* b:   images/beach_1.png
* B: images/beach_2.png
* c: images/beach_3.png
* d: images/deepWater_1.png
* D: images/deepWater_2.png
* s: images/desert_1.png
* C: images/desert_2.png
* S: images/desert_3.png
* /: images/dirt_1.png
* r: images/dirt_2.png
* R: images/dirt_3.png
* v: images/dirtPathBottom.png
* <: images/dirtPathLeft.png
* '>': images/dirtPathRight.png
* ^: images/dirtPathTop.png
* #: images/flowingWater_1.png
* %: images/gravel_1.png
* g: images/grass_1.png
* G: images/grass_2.png
* f: images/grass_3.png
* i: images/ice_1.png
* I: images/ice_2.png
* l: images/lava_1.png
* L: images/lavaGround_1.png
* m: images/lavaGround_2.png
* M: images/lavaGround_3.png
* w: images/water_1.png
* W: images/water_2.png
* !: images/water_3.png
* p: images/snow_1.png
* P: images/snow_2.png
* @: images/snow_3.png
* &: images/stone_1.png
* +: images/stonePath_1.png

The first 2 lines of the text file represent the width and height respectively of the map and can be any integer. Please ensure that these match up with the actual dimensions of the text map below otherwise errors will occur (You have been warned). the The map orientation of the text file is preserved when the game is started and the map is loaded. Any new map can be designed and added into the game by using the above symbols and adding the text file to the config folder. To ensure that the new map is loaded in instead of the one currently used, change the `path1` and `path2` `TerrainFactory` class variables to match to include the new map text file name that you have added to the config file.

An example of how a map text file should look is shown below (this is the current map used in the game). PLEASE NOTE THAT THE BELOW DOES NOT APPEAR TO BE SQUARE SINCE DIFFERENT CHARACTERS HAVE DIFFERENT LENGTHS IN THE WIKI TEXT DISPLAY.

100
100
dddddddddddddDdddddddddddddddddDdddddddddddDddddddDddddddDddddddddddddddddddddddDddddddddddDdddddddd
dddddddddddddddddddddddddddDDddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
dddddddddddddddddddDddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddDd
dddBbbbbb&&ddddddddddddDdddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
dddbbbbg&gg&&&ddddddddddddddddddd&&&&&&&&&&&&ddddddddddddddddddddddddddddddbbbbbBbbbbbBddddddddddddd
Ddddbbbg&gggg&&&dddddddddddddd&&&&ggggggggg&&&bBbbbdddddddddbbbbbbbbbBbbbbbbbbbbbbbbbbbbbddddddddddd
ddddbbbg&ggggg&&&&&ddddddd&&&&&ggggggggGfgggg&bbbbbbbbbbbBbbbbbbbbcbbbbbbbbbbbbcbbbbbbbbbbbddddddddd
ddddbbbg&&gggggggg&&&&&&&&&&gggggGGgggggggggg&bbbbbbcbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbcbdddddddd
ddddbcbgg&ggggfgggggggggggggggggggggggfgggggg&bbbbbbbbbbbbbbbbbbbbbbbppppppbbbbbbbbbbbbbbbbbdddddddd
ddddbbbgg&gggGgggggggggggggggggggggggggggGggg&gbbbbbbbbbbbbbbbbbbbbbpppppppppbbbbbbbbbbbbbbbbddddddd
ddddbbbgg&gggggggggggggggGggfggggggffggggfggg&ggggggggggggggggggggggppppppppppgbbbbbbbcbbbbbbddddddd
ddddbbbgG&&gggggggfgggggggggGggggggffgggggggg&gggggfggggfggggfgggfgpppppppppppppggfgbbbbbbcbBddddddd
ddddbbbggg&ggfggggggggGgggggggggggggggggGggg&&gggGggggggggfgggfgpppppPpppppppppppggggbbbbbbbbddddddd
ddddbbbggg&ggggggggggggggfgggwwwwwggggfggggg&ggggggggggggGgfggppppppppppppppppppppgGgbbbbbbbbdddddDd
ddddbbbggg&&ggggggfggggggggfgwwwwwwggggggggg&ggggggggggggggggpppppPpppp@pppppppppggggbbbbbbbbddddddd
ddddbbggggg&ggggGgfggggggfgggwwwwwwgggggg<>g&ggfGggggfgggfggppppppppppppPpppppppppgfgbbbbbbbdddddddd
ddddbbggggg&gggggggggGgggggggwwwwwggggggg<>gggggggggggggggggppPppppppppppppppppppppgggbbbbbbdddddddd
ddddbbggGgg&&gggggfgggggggGgggwwwwggfggg&<>gggfgggggggGggfgppppppppppppppppPppppppppggbbbbbbdddddddd
ddddbbbggggg&ggggggggggggggggggwwgggggg&&<>ggggggggfggggggpppppppppiiippppppp@pppppppfgbbbbbdddddddd
ddddbbbggfgg&&ggggggggggggggggg##gggggg&g<>gGgggffgggfggggppppppppiiIIpppppppppppppppggbbbbbdddddddd
ddddBbbgggGgg&&&&&&&&&&&&&&&&&&##&&&&&&&g<>gfgggfgggggggGgppppppppiiii@pPppppppPPpppppgbbbbBdddddddd
ddddbbbgggggggggggggggggggggggg##ggggggg</>ggggggggggggggppppppppppiiippppppPPppppPpppgbbbbbbddddddd
Ddddbbbbgggggggggggggggggggggggwwggggfgg<>gggggggggggGgggpppppPppppiPipppppppPpppppppppbbbbbbddddddd
ddddbbbbgfgggggggfgggGGggggggggwwggGggg</>gggGgggggggggggppppppppppppppPppppPppppppppppbbbbbbddddddd
ddddbbbbgfGggggGggggggGggfgGgggwwggggg<r>ggggggggfGgggggppppppppppppppppppppPppppppppppbbbcbbdddddDd
ddddbbbbggfggggfgggggffggggggggwwgggfg</>gggfgggggggggggppppppppppppppppppppppppppPPpppbbbbbbddddddd
ddddbbbbgggggggggggggggggggwwwwwwwwwgg<>ggggggggGgggfgGgpppppppppPpppPppppp@ppppppppppppbbbbbddddddd
ddddbbcbgggggggggfggggggfgwwwwwwwwwwwg<>ggggggggggggggggppppPpppppppppppppppppppppppppppbbbbBddddddd
ddddbbbbggggfggggggGgggggwwwwww!ww!www//^^^^^^^^^^ggggggpppppppppPpppiiiiiiipppppppppppppbbbbbdddddd
ddddbbbbbgggfggfgggggggggwww!wWwwwwwwwwvvvvvvvvvv/^^^^fgpPpppppp@ppppiiiiiiiippppppppPpppbbbbbdddddd
ddddbbbbbggggGgffggffgggwwwwwwwwwwwwwwwggggggggggvvvv/^^ppppppppppppiiIiiiiiIipppPpppppppbbbbbdddddd
ddddbbbbbgggggggfgggggggwwwWwwww!wwwwwwwggGgggggggggg</vppppppppppppiiiiiiiiiipPppppppppgbbbcbdddddd
ddddbbbbbgggggggggggGgggwwwwwwwwwwWwwwwwgggfGgfggggGg<>gppppppPPppiIiiiiiiiiiippppppppppggbbbbbddddd
dddddbbbbgggggggggggggggw!wwwww!wwwwwwwwgggggggggGggg<>ggpppppppppiiiiiiiIiiiipppppp@Pppgfbbbbbddddd
dddddbbbbbggggggggggggggwWww!wwwww!w!wwwgggggfggfggfg<>fgppppppppiiiiIiiiiiiippppPPpppppggbbbbbddddD
dddddbBbbbggggGggggggfggwwwwwwwwwwwwwwwwwgggggggggggg<>ggfppppppiiiiiiiiiiiiiPppppppppppggbbbbbddddd
ddddddbbbbgggggggggggfggwwwwwwww!wwwwwwwwwgggGggggggg<>gGgppppiiiipppiiiiiiipPppPpppppppggbbcbbddddd
dddddddbbbggggfggggggggggwwwWwwwwwwWwwwwgwwggggfgGggg<>ggggpiiiiIpppppppppppPppppppppppgggbbbbbddddd
dddddddbbbggggggggggGfgggww!ww!ww!wwwwwwggwgggggggggf<>fggwwiiipppppp@ppPppppppppppppppfggbbbbBddddd
dddddddbbbggggggggggggggggwwwwwwwwwwwwwgggwwggggggggg</gwwwwwppppppppppppppppppppppppppgggbbbbbddddd
dDddddddbbbggggggggggggggggwwwwwwwwwwggggggwwgggggggww+wWwggpppppppppppppppppppPpPppppggggbbbbbddddd
ddddddddbbbgggggggggffggggggwwwwwggggfggggggwwwwwWwwww+wwgggppppppppppppppppppppppppppggggbbbbcddddd
ddddddddbbbgggggggggfggggggggg//gggggfgggggggwwwww!ww<>ggggfgppppppppppppppppppppppppggGgggbbbbbdddd
ddddddddbbbgggGggfggfggggggggg<>ggggggggggggggwwggggg<>gggggggpppppppppppppp@pppppppgggggggbbbbbdddd
dddDddddbbbggggggfgggggggfgggg<>ggggggggfggggggwwwggf<R^^gGggg</pppppppPppppppppppppgggggggbbbbbbddd
ddddddddbbbggggggggggGgggggggg<>ggggggGffggfgggwwwggggv/>gggg</>gpPpppppppppPppppppggggggggbbbbbbddd
dddddddbbcbggfgggggggggfggGgfg<>gggGggggggggggggwwwgggg</^^^^//vgpppppppppppppppppggfgfgfggbbbbbbbdd
Dddddddbbbbggfggggggfggggggggg<>ggggggggggggggGggwwggfg<R/r//Rvggggpppppppppppppggggggggggggbbbbbbdd
ddddddbbbbbgggggggggggggggfggg<>gfgggggggggggggggwwwggg<R///R>ggfggggppppppppppgggggggggggggggbbbBdd
ddddddbbbbbgggGgggggggggggfggg<>gggfggggGgfgggggggwwgg^///v///^gggGgfgggggggggggffggfggggggfgggbbbdd
dddddbbbbbbgggggffggggfggggggg<>gggggggggggggggfgg+++//vvvgvvv/^^gggggggfgggggfgggGgggggfgGggggcbbdd
dddddbbbbbbgggggggggggggggGggg<>gggggggggggfgggggggwwvvgggfgggvv/^gggggGggfggggggggggggggggggggbbbdd
ddddbbbbbbbgggggggfGgggggggggg<>gggggggggggggggggggwwgfgggggggggv/^ggggggggggGgggwwwwwwggggggfgbbbdd
dddbbbcbbbgggggggggggggggggggg<>ggggGfggggggGgggfggwwwgggggggggggv/^ggggggfggggggw!wwWwwggGgggfbbbdd
dddbbbbbbbgggggggggggggggggggg<>ggggggggggggggggggggw!gggGggfgggggv/^ggfggggggggwwwwww!wgggggggbbbdd
dddBbbbbbbggggggggggggggfggggg<>ggggggggggGggggGggggwwggggggggGggfgv/^ggggggwwwWw!wW!wwgggggggbbbbdd
dddbbbbbbbggfGgfggggggggfggfgg<>gggggGgggfggggggggggwWwggfgggggggggg<>gwwwwwwwwwwwwwwwggfgfgggbbbbdd
dddbbbbbbbgggggggggggggggggfgg<>gggggggggggggggggfgggwwggggggggggwwww+www!wwwggggggggggggggggbbbbBdd
dddbbbbbbbbggggggggggggggggggg<>gggggggggggggfgggggggwwwgggGgggwwwwww+wwggggggggggfgggggGggggbbbbbdd
Dddbbbbbbbbggggfggggg^^^^^^^^^//^^^^^^^^^gggggggggggggwwwggggwwwwwgg<>gggggggGffggggfgggfgggbbbbbbdd
dddbbbbbbbbgggggggggg//rRR//RrR//RR/////>ggggggggggggggwwwggwwwwgggg</>ggfggggggggggggggggggbbbbbddd
dddbbbbbbbb/^^^^^^^^^r////r///r/rrRRr////^^^gggGgffgggggwwwwwwwgggggg</>ggfgfgggggggggfggggbbbbbbddd
ddbbbbbbbbb////%%%%%%%%%%%%%%%%%%%%%%%%rR///^>ggffggGggggwwwwggggGfggg</>gggggssssssssgggggbbbcbbddd
ddbbbbbbbb//%%%%L%LLLLLLL%LLLLLLLLLLLL%%%/RRrr^>ggggggggggwwggggggggggg</>gggssSssssSssggggsbbbbbddd
ddbbbcbbbb/r%LLLLLLLLLLLLLLmLLLLLLLLLLLLL%/RRr//>ggggfggggwwgggffggggggg<>ggssssssssssssggssbbbBbddd
ddbbbbbbb//R%LLLLLLLmLLLLLLLLLLLLLLLLLLLLL%///rr/>ggggggggwwggggggggggfg<>gsssSsssssssssssssbbbbdddd
ddbbbbbbb///%LLLLLLLLLLLLLLLLLMLLLMLLLLLLLL%/r/r/>ggggggggwwgggfggffGggg<>sssssCssssSsssCsssbbbbdddd
ddbbbbbb///%%LLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL%r///r>ggggfgg!wgggGgggggggg<ssssssssSsssssssssssbbbdddd
dddBbbbbR//%LLLLLLLLLLLLmLLLLLLLLLLLLMLLLLLLL%r/Rr>ggggfggwwgggggGggggggsssssssssssssssssssssbbbdddd
dddbbbbb/r/%LLLLLLLLLLLLLLMLMLMLLLLLLLLLLLLLLL%///>gfggGggwwgggggggggfggsSssssSsssssCsssssSssbbbdddd
dddbbbbbrr/%LLLLLLLLLLLMLLllllLLLLLLLLLLLLLLLL%/Rr>gggggggwwggggggggggggssssssssssssSssssssssbbddddD
dddbbbb/rR/%LLLLLLLLLLLLllllllLLmLLLLLLLLLLLLLL%/r>gggggggwwgfgggggggggsssCsssggggGgsssssssssbbddddd
ddddbbb/r//%LLLLLLLLLLLLlllllllLLLLLLLLLLLLLLLL%///>ggggfgwwggggggggfggsssssssfwwwwfssSssCsssbBddddd
ddddbbrrrr/%LLLLLLmLLMLLlllllllLmLLLLLLLLLLmLLL%r//>ggfgggWwgggfggfggggssSssssgwWwwgsssssssssbbddddd
ddddbbbb/r/%LLLLLLLLLLLllllllllLLLLLLLLLLLLLLLL%rR/>ggggggwwggggggGggggsssssssgwww!gsSsssssssbbddddd
ddddbbbbrrr%LLLLLLLLLLLLlllllllMLmLLLMLLLLLLLLL%rR/>gggfggwwgggggggggggssssSssgwwwwgssssssssbbbddddd
ddddbbbb///%LLLLLLLLLLMLllllllllLLLLLLLlLLLLLLL%//R>ggggggwwgfggggggggfsssssssfgGgfgssssssssbbbddddd
dddbbbbbrr/%LmLLLLLLLLmLlllllllllLLLLLllLLLLLLL%//r>ggggggwwgggggggggggssssCssssssssCsssssSsbbbddddd
dddbbbbbbr/%LLLLLLLLLLLLLllllllllLLLLlllmLLLLLL%//R/^^^^^gwwwggg^^^^^^^sssSsssssSssSsSssssssbbbbdddd
dddbbbbbb/%%LLLLLLLLLLLLLLlllllllLmLLLLLLLLLLLL%/Rr/vvvv/^^++^^^/vvvvvvsssssssSsssssssssssssbbbbdddd
dddbbbbbRr%LLLLLLLLLLLLLLmLllllllLLLLLmLLLMLLLL%R/r>ggggvv>www<vvggggggsssSsssssssssssssssssbbbbdddd
DddbbbbbRr%LLLLLLLLMLLLLLLLlllllllLLLLLLLLLLLL%%R//>ggggggggwwggggfggfgssssssssssssSssssSsssbbbBdddd
dddbbbbb//%LLLLLLLLLLLLLLMLLllllllLMLLLLLLLmLL%/R/r>gGggggggwwwgggfgggsssssssssssCsssssssssbbbbbdddd
dddbcbbbr//%LLLLLLLLLLLLLLLLLlllllLLLLLLLLLLLL%/R/r>gggfgfgggwWwgggGggssssssssssSsSssssssssbbbbbdddd
dddbbbbbrR/%LLLLmLLLLLLLLLMLmLllllLmLLLLLLLLL%////>gggggggggggwwgfgggssssSsssssssssssssssssbbbcbdddd
dddbbbbb/r//%LLLLLLLLLLLLLLLLLllllLLLLLLmLLL%///R>ggfggggfggggwwggfggsssssssssSsssssssssssbbbbbbdddD
ddddbbbb/rrrrLLLLLLLLLLLLLLLLLlllllMLLLLLLLL%///R>gggggGggggfgwwggggsssssssssssssssssssCssbbbbbbdddd
ddddbbbb//R/r%LLLLLLLLLMLLLLLLLllllLLLLLLLL%/rrr>gggggggggggggwwgggsssssssssCsssssssSsssssbbbbcbdddd
ddddbbbbb///rR%%LLLLLLLLLLLLmLLllllLLLLLL%%rRRRR>gfgggggggGgggwwggssssssssssssssssssssssssbbbbbbdddd
ddddbbbbb///r/RR%%%%%LLLLLLLLLLlllllLLmL%Rr/////>gggggggggggggwwssssssssssssssssSssssssssbbcbbbddddd
dddddBbbb///r//RR//rr%%%%%%%%%LLllllLLL%////////>ggggggfggggbg!wsssbbsssssssssssssssssssbbbbbbbddddd
dddddbbbbb/////rr/rrr/r////rr%LLllllLML%////bbbbbbbbbgggggbbbbwwwbbbbbbbbbbbssssssssssssbbbbbbdddddd
ddddddbbbbbb//R//RR///rrbb//r%LLllllLL&r///bbbbbbbbbbbbbbbbbbbwwwbbbbbbcbbbbbbssssssssbbbbbbbbdddddd
ddddddbbbbbbb///////bbbbbb//R&LMlllLLL%//bbbbbbbbbbbbbbbbbbcbbbwwbbbbbbbbbbbbbbbbbbbbbbbbbBbdddddddd
dddddddbbbbbbb/////bbbbbbbbb/&LLLllLLL&/bbbbbbbcbbbbBbbbbbbbbbbbwwbbcbbbbbbbbbbbbbbbbbcbbbbddddddddd
dddddddbbbcbbbbbbbbbbcbbbbdddd&LLllML&dddddddddddddddddbbbbbbbbb##bbbbbbbbbbbbcbbbbbbbbbbddddddddddd
dddddddbbbbbbbbbbbbbbbbdddddd&&LmlLLL&dddddddddddddddddddddddddd##dddbbbBbbbbbbbbbbBbbbbdddddddddddD
dDdddddddbbbbbbBbbbbddddddddd&LLLLLLL&ddddddddddddddddddddddddddddddddddddddddddddddddddddddddddDddd
ddddddDdddddddddddddddddddddd&&&&&&&&&ddddddddDddddddddDddddddddddddddddddddddddddddddddDddddddddddd
dddddddddddddddddddddddDddddddddddddddddDdddddddddddddddddddddddddddddDddddddddddddddddddddddddddddd

This example gives the below map.

![image](https://github.com/UQcsse3200/2023-studio-1/blob/main/assets/wiki/Map_System/map.png)
