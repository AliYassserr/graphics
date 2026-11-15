# Member 4 study guide: UI, Cutscene, Audio and Menus

All line numbers refer to the current `main.cpp` (and `sound.h`). Read the parts in order.
Part 0 explains the machinery that EVERY Member 4 function relies on. If you understand Part 0,
the rest is just "which rectangle goes where".

Names in the code are Egyptian slang. Cheat sheet:

| Name | Meaning |
|---|---|
| `kalmita` | vertex shader source |
| `shabash` | fragment shader source |
| `dodo` / `mainProgram` | the linked shader program |
| `hamada` | the GLFW window |
| `koko` | delta time (seconds since last frame) |
| `soso` (class `Koshary`) | the lane grid |
| `tababa` | vector of lanes |
| `basal` (struct `Hawawshy`) | vector of player units |
| `tamtam` | which lanes are selected (3 bools) |
| `ziz` | which lane the mouse hovers (-1 none) |
| `tot` | true while the cursor is inside the window |
| `dos_zrar` | key callback |
| `el_mouse_dos` | mouse button callback |
| `el_mouse_beteeth` | cursor move callback |
| `el_mouse_dakhal` | cursor enter/leave callback |
| `el_shasha_betrg3` | framebuffer-resize callback |
| `ard_3ard`, `tol_3ard` | window width, height |
| `gizmo` | uniform location of `uProjection` |
| `wizzo` | uniform location of `uOffset` |
| `fizzo` | uniform location of `uTint` |
| `hilo` | uniform location of `u_Highlight` |
| `locModel`, `locTint`, `locOffset`, `locHighlight`, `locGray` | same uniform locations, nicer names (`locTint = fizzo` and so on) |

---------------------------------------------------------------------------------------------------

## PART 0: The machinery every Member 4 function uses

### 0.1 The world is 16 x 10 units
`beginFrame` (line 496) builds an orthographic projection by hand:

```
left=0, right=16, bottom=0, top=10
matrix (column-major, 16 floats):
  2/(r-l)   0        0   0
  0         2/(t-b)  0   0
  0         0       -1   0
 -(r+l)/(r-l)  -(t+b)/(t-b)  0  1
```
It maps x in [0,16] and y in [0,10] to OpenGL's [-1,1]. So everything in the game is positioned in
"world units" where the screen is 16 wide and 10 tall. (0,0) is the BOTTOM-LEFT corner.
It is uploaded with `glUniformMatrix4fv(gizmo, 1, GL_FALSE, dolly)` (GL_FALSE = do not transpose,
because we already wrote it column-major).

### 0.2 The shaders (lines 173 to 197)
**Vertex shader** (`kalmita`):
```
layout (location = 0) in vec3 aPos;      // attribute 0 = position (x,y,z)
layout (location = 1) in vec3 aColor;    // attribute 1 = colour (r,g,b)
out vec3 vertexColor;                    // handed to the fragment shader
uniform mat4 uProjection;                // the 16x10 ortho matrix
uniform mat4 model;                      // per-shape translate*scale
uniform vec2 uOffset;                    // extra x,y shift (used for coins)
gl_Position = uProjection * (model * vec4(aPos,1.0) + vec4(uOffset,0.0,0.0));
vertexColor = aColor;
```
Order of operations: first `model` moves and scales the shape, then `uOffset` is added, then the
projection converts world units to screen.

**Fragment shader** (`shabash`):
```
vec3 baseColor = vertexColor * uTint;                          // tint multiplies the vertex colour
float grayValue = dot(baseColor, vec3(0.299,0.587,0.114));     // luminance (how bright the eye sees it)
baseColor = mix(baseColor, vec3(grayValue), u_Gray);           // u_Gray: 0 = normal, 1 = fully grayscale
vec3 finalColor = mix(baseColor, vec3(1,1,0), u_Highlight);    // u_Highlight: 0 = normal, 1 = pure yellow
FragColor = vec4(finalColor, 1.0);
```
`mix(a,b,t) = a*(1-t) + b*t`. These three uniforms (`uTint`, `u_Gray`, `u_Highlight`) are how
Member 4 does colour, locked (grayscale) cards, and hover (yellow) buttons.

### 0.3 The "unit shapes" in `uiVAO` (`buildUiMesh`, line 1779)
Member 4 does not store a vertex list per rectangle. There is ONE VAO (`uiVAO`) holding a few unit
shapes, and every on-screen shape is one of them, moved and scaled with the `model` matrix.

Vertex layout: 6 floats per vertex = x, y, z, r, g, b. Attribute 0 reads floats 0..2 (position),
attribute 1 reads floats 3..5 (colour); stride = `6 * sizeof(float)`; colour offset
`3 * sizeof(float)`.

Vertices in the array (all white, so the tint decides the colour):

| Index | Vertices | Shape | How it is drawn |
|---|---|---|---|
| 0, 1, 2, 3 | (0,0) (1,0) (1,1) (0,1) | unit SQUARE | EBO indices `{0,1,2, 2,3,0}` = 2 triangles. `glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0)` |
| 4, 5, 6 | (0,0) (1,0) (0.5,1) | triangle pointing UP | `glDrawArrays(GL_TRIANGLES, 4, 3)` |
| 7, 8, 9 | (0,0) (0,1) (1,0.5) | triangle pointing RIGHT | `glDrawArrays(GL_TRIANGLES, 7, 3)` |
| 10, 11, 12 | (0,1) (1,1) (0.5,0) | triangle pointing DOWN | `glDrawArrays(GL_TRIANGLES, 10, 3)` |
| 13 to 45 | 33 points on a circle of radius 1 around (0,0) | CIRCLE | `glDrawArrays(GL_TRIANGLE_FAN, 13, 34)` |

The circle loop (lines 1796 to 1804): for `i = 0..32`, `angle = i * 2*pi / 32`, push
`cos(angle), sin(angle), 0` and colour `1,1,1`. That is 32 slices; point 32 is the same as point 0
(closes the circle). A triangle fan fills a convex polygon from its first vertex.
(Tiny off-by-one: we ask for 34 vertices but only 33 exist. The extra triangle is degenerate/zero
area, so you never see a problem. Fix would be `33`.)

Note the square is drawn from an EBO (Lab 3 "indexed drawing"); the triangles and circle use
`glDrawArrays`.

### 0.4 The universal "draw one shape" block
Almost every function in Part 3 is a stack of this exact block:

```cpp
glm::mat4 model = glm::mat4(1.0f);                                  // 1. start with identity matrix
model = glm::translate(model, glm::vec3(X, Y, 0.0f));              // 2. move the unit shape to (X,Y)
model = glm::scale(model, glm::vec3(W, H, 1.0f));                  // 3. stretch it to W wide, H tall
glUniformMatrix4fv(locModel, 1, GL_FALSE, &model[0][0]);           // 4. send matrix to the shader
glUniform3f(locTint, R, G, B);                                     // 5. set colour (see 0.5)
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, (void*)0);        // 6. draw the unit square
```
glm applies the LAST transform first, so scale happens first (the 1x1 square becomes W x H with its
corner at the origin) and THEN translate moves its bottom-left corner to (X,Y).
Result: a rectangle whose bottom-left corner is (X,Y), width W, height H.

For a triangle replace step 6 with `glDrawArrays(GL_TRIANGLES, 4|7|10, 3)`; for a circle
`glDrawArrays(GL_TRIANGLE_FAN, 13, 34)` (here translate is the CENTRE and scale is the RADIUS,
because the unit circle is centred on the origin with radius 1).

A NEGATIVE scale value (for example `-0.12f`) mirrors the shape. It is used for enemy arrow heads
that must point left.

### 0.5 The red-flash tint formula
Colours are written like this everywhere:
```cpp
glUniform3f(locTint, 0.55f + (1.0f - 0.55f) * uiRed, 0.12f * (1.0f - uiRed), 0.12f * (1.0f - uiRed));
```
For the colour (r,g,b) that is `(r + (1-r)*uiRed, g*(1-uiRed), b*(1-uiRed))`:
* `uiRed = 0` gives the normal colour.
* `uiRed = 1` gives (1,0,0) = pure red.
* In between, it blends toward red.
`uiRed` is a global (line 22). It is set to a value before drawing a damaged unit (`drawPlayerUnit`,
`drawEnemyUnit`) and set back to 0 afterwards. UI elements are drawn with `uiRed = 0`, so the extra
terms vanish.

### 0.6 `uiBegin` and `uiEnd` (lines 225 to 238)
```cpp
void uiBegin() {
    glBindVertexArray(uiVAO);             // use the unit-shape buffers from 0.3
    glUniform2f(locOffset, 0.0f, 0.0f);   // no extra offset
    glUniform1f(locHighlight, 0.0f);      // no yellow
    glUniform1f(locGray, 0.0f);           // no grayscale
}
void uiEnd() {
    glm::mat4 model = glm::mat4(1.0f);    // reset model matrix to identity
    glUniformMatrix4fv(locModel, 1, GL_FALSE, &model[0][0]);
    glUniform3f(locTint, 1.0f, 1.0f, 1.0f);  // tint white = no change
    glUniform1f(locHighlight, 0.0f);      // clear highlight
    glUniform1f(locGray, 0.0f);           // clear grayscale
}
```
`uiBegin` = "prepare the state for UI drawing". `uiEnd` = "clean the state so later drawing is not
affected". Because uniforms stay set until changed, forgetting `uiEnd` would leave things yellow or
gray.

### 0.7 Window pixels to world units
Used in `el_mouse_beteeth` (line 743) and `el_mouse_dos` (line 766):
```cpp
float wX = (float)mash / winW * 16.0f;                // fraction across the window, times 16
float wY = (1.0f - (float)mosh / winH) * 10.0f;       // flip Y, times 10
```
GLFW reports the cursor with (0,0) at TOP-left and Y growing DOWN; our world has Y growing UP, so we
use `1 - fraction`. `glfwGetWindowSize` is used (window units, the same units as the cursor), not
the framebuffer size. Consequence: the 16x10 world is stretched over whatever window shape you have.

---------------------------------------------------------------------------------------------------

## PART 1: Game state (the bools) and the main loop

### 1.1 State variables (lines 157 to 165)
```cpp
bool isPaused = false;        // pause menu showing, simulation frozen
bool inMainMenu = true;       // game starts on the main menu
bool isWin = false;           // wave 3 cleared
bool gameOver = false;        // an enemy reached the base (lose)
bool inCutscene = false;      // intro playing
float cutsceneTime = 0.0f;    // seconds since the cutscene started
int menuHover = -1;           // which menu button the mouse is over (-1 none, 3 = speaker)
int cardHover = -1;           // which card the mouse is over (-1 none)
float animTime = 0.0f;        // global clock for swinging animations
```
We use plain bools, not an enum. (Commit 2d07105 tried a `GameState` enum; 820f113 replaced it with
`isPaused` "lab style".)

Lines 167 to 171 are forward declarations, because `el_mouse_beteeth` (line 738) calls
`menuButtonAt` and `cardAt`, which are defined later (line 1505).

### 1.2 `updateGame` (line 2333)
```cpp
animTime += dt;            // advance animation clock
startWaveIfNeeded();       // if no wave running and currentWave <= 3: spawn it
updatePlayerActions(...);  // jump/duck input (Member 2)
updateSpawner(dt);         // release enemies from the queue (Member 3)
updateCombat(dt);          // projectiles, collisions, damage (Members 2/3)
advancePlayers(dt);        // move player units right
updateEnemiesAndWaves(dt); // enemy movement, lose check, coin pickup, wave/win logic
```

### 1.3 `main` (line 2343), line by line
```cpp
GLFWwindow* hamada = initWindow();             // create window + GL 3.3 core context + load GLAD
if (!hamada) return -1;                        // abort if it failed
glfwSetFramebufferSizeCallback(hamada, el_shasha_betrg3);  // call when the window is resized
glfwSetCursorEnterCallback(hamada, el_mouse_dakhal);       // cursor enters/leaves window
glfwSetCursorPosCallback(hamada, el_mouse_beteeth);        // cursor moved (hover)
glfwSetKeyCallback(hamada, dos_zrar);                      // key pressed (M, ESC)
glfwSetMouseButtonCallback(hamada, el_mouse_dos);          // mouse clicked
sfxInit();             // build sounds and start the audio device
buildEnvironment();    // Member 1: base + lanes mesh
buildCoinMesh();       // collectible coin quad
buildMenuMesh();       // Member 4: menu panels, buttons, icons (VAO menuVAO)
buildUiMesh();         // Member 4: unit shapes (VAO uiVAO)
unsigned int dodo = buildShaderProgram();   // compile + link shaders, fetch uniform locations
mainProgram = dodo;
textReady = initText();        // load the font; false if no font file found
glUseProgram(dodo);            // activate the shader program
double el_wa2t_el_adeem = glfwGetTime();   // "old time" for delta time
```
Loop, every frame:
```cpp
while (!glfwWindowShouldClose(hamada)) {
    double now = glfwGetTime();
    float koko = now - old;  old = now;        // delta time in seconds
    if (koko > 0.1f) koko = 0.1f;              // cap at 0.1 s so a freeze doesn't teleport everything

    if (!gameOver && !isPaused && !inMainMenu && !isWin && !inCutscene) updateGame(hamada, koko);
```
This single `if` is the freeze-state rule: the simulation only advances when none of the blocking
states is active.
```cpp
    beginFrame(dodo);          // clear screen, set projection, reset state

    if (inMainMenu) {          // MAIN MENU FRAME
        drawMainMenu();        // panel + 3 buttons (hover colouring)
        drawMuteButton();      // speaker circle bottom-left
        drawMainMenuText();    // labels with FreeType
        glfwSwapBuffers(hamada);  glfwPollEvents();
        continue;              // skip the rest of the loop body
    }

    drawEnvironment();         // base + lanes (also drawn behind cutscene/pause/win/lose)

    if (inCutscene) {          // CUTSCENE FRAME
        cutsceneTime += koko;
        uiBegin();  drawCutscene(cutsceneTime);  uiEnd();
        drawCutsceneText(cutsceneTime);               // subtitle
        if (cutsceneTime > 16.5f) inCutscene = false; // auto end after 16.5 s
        glfwSwapBuffers(hamada);  glfwPollEvents();
        continue;
    }

    drawCoins();               // collectible coins on the ground

    uiBegin();                 // GAMEPLAY FRAME
    for (enemies)  if (alive) drawEnemyUnit(enemy);   // model + health bar
    for (basal)    drawPlayerUnit(p);                 // model + health bar
    for (projectiles) drawProjectile(pr);
    drawCoinTracker();         // coin panel top right
    drawCards();               // 3 cards top
    uiEnd();
    drawHudText();             // "COINS", "WAVE", card prices
    if (isWin || gameOver || isPaused) {   // OVERLAY
        drawEndOrPauseMenu();  // panel + buttons
        drawMuteButton();
        drawEndOrPauseText();  // labels
    }
    glfwSwapBuffers(hamada);   // show the finished frame
    glfwPollEvents();          // deliver key / mouse events to the callbacks
}
sfxShutdown();  glfwTerminate();  return 0;
```
Draw order = layering. Later draws appear on top (no depth test), so the menu panel covers the
frozen scene.

---------------------------------------------------------------------------------------------------

## PART 2: Input and menu logic (the "brains")

### 2.1 `triSign` and `pointInTriangle` (lines 712 to 725)
```cpp
float triSign(glm::vec2 p1, glm::vec2 p2, glm::vec2 p3) {
    return (p1.x - p3.x) * (p2.y - p3.y) - (p2.x - p3.x) * (p1.y - p3.y);
}
```
This is the 2D cross product of edge (p3->p1) and edge (p3->p2). Its SIGN tells which side of the line
p2-p3 the point p1 is on (positive = one side, negative = other, 0 = on the line).
```cpp
bool pointInTriangle(glm::vec2 pt, glm::vec2 a, glm::vec2 b, glm::vec2 c) {
    float d1 = triSign(pt, a, b);   // side of pt relative to edge a-b
    float d2 = triSign(pt, b, c);   // ... edge b-c
    float d3 = triSign(pt, c, a);   // ... edge c-a
    bool hasNeg = (d1 < 0) || (d2 < 0) || (d3 < 0);
    bool hasPos = (d1 > 0) || (d2 > 0) || (d3 > 0);
    return !(hasNeg && hasPos);     // inside if NOT (some negative AND some positive)
}
```
If the point is inside, it is on the same side of all three edges, so the three signs agree. If it is
outside, at least two disagree. A rectangle is split in two triangles (just like the GPU draws it),
and a hit is "inside triangle 1 OR inside triangle 2".

### 2.2 `menuButtonAt` (lines 1505 to 1516)
```cpp
glm::vec2 pt(x, y);
if (pointInTriangle(pt, (5.5,6.0), (10.5,6.0), (10.5,7.4)) ||
    pointInTriangle(pt, (10.5,7.4), (5.5,7.4), (5.5,6.0))) return 0;   // top button
```
Button 0 is the rectangle x 5.5..10.5, y 6.0..7.4, split into two triangles along the diagonal.
Button 1 = y 4.1..5.5, button 2 = y 2.2..3.6 (same x). Button 3 = x 0.4..1.4, y 0.4..1.4 (the
speaker). Returns -1 if nothing hit. These numbers MUST match the vertices in `buildMenuMesh`.

### 2.3 `cardAt` (lines 1518 to 1526)
```cpp
for (int i = 0; i < 3; i++) {
    float x0 = 3.7f + i * 1.15f, y0 = 8.35f, x1 = x0 + 1.05f, y1 = y0 + 1.55f;
```
Card i's rectangle: left x0 = 3.7 + 1.15*i (1.05 wide with a 0.10 gap), bottom y0 = 8.35, height 1.55.
Same two-triangle test; returns the card index 0, 1, 2 or -1. Same numbers as `drawCards`.

### 2.4 Cursor callbacks (lines 732 to 757)
```cpp
void el_mouse_dakhal(GLFWwindow* bobo, int dakhal) {
    tot = dakhal;                  // remember whether the cursor is in the window
    if (!dakhal) ziz = -1;         // cursor left: clear the hovered lane
}
void el_mouse_beteeth(GLFWwindow* tabl, double mash, double mosh) {
    if (!tot || tol_3ard == 0) return;            // ignore if outside window / minimised
    int winW, winH;  glfwGetWindowSize(tabl, &winW, &winH);
    if (winW == 0 || winH == 0) return;           // avoid divide by zero
    float wX = ..., wY = ...;                     // pixels -> world (0.7)
    if (inCutscene) return;                       // no hover during the cutscene
    if (inMainMenu || isPaused || gameOver || isWin) {
        menuHover = menuButtonAt(wX, wY);         // menu screens: which button?
        return;
    }
    cardHover = cardAt(wX, wY);                   // gameplay: which card?
    if (wX > soso.akhdar) ziz = soso.getLaneFromY(wY);   // right of x=3.5: which lane
    else ziz = -1;                                        // over the base: no lane
}
```
Hover only SETS variables. The draw functions read them (`menuHover`, `cardHover`, `ziz`) next frame.

### 2.5 `el_mouse_dos` (lines 759 to 789): the click
```cpp
if (b != GLFW_MOUSE_BUTTON_LEFT || a != GLFW_PRESS || tol_3ard == 0) return;   // only left-click press
glfwGetCursorPos(...); glfwGetWindowSize(...); convert to wX, wY;
if (handleMenuClick(tabl, wX, wY)) return;     // menus/cutscene consume the click first
int card = cardAt(wX, wY);
if (card != -1) {                              // a card was clicked
    bool placed = false;
    for (size_t i = 0; i < tamtam.size(); ++i) {
        if (tamtam[i] && playerCoins >= cardCost[card]) {      // lane selected AND affordable
            basal.push_back({ (int)i, soso.akhdar,             // laneId, xPos = 3.5 (base edge)
                              card == 2 ? 0.0f : playerSpeed,  // speed: wall (card 2) = 0
                              0.0f, false, false, 0.0f,        // yOffset, isJumping, isDucking, jumpTimer
                              card == 2 ? 7 : 5,               // health: wall 7, others 5
                              0.0f, card, 0.0f });             // damageTint, kind = card index, attackTimer
            playerCoins -= cardCost[card];                     // pay for each lane
            placed = true;
        }
    }
    if (placed) playSound(SND_PLACE);
    return;
}
if (!(wX >= soso.asfar && wX <= soso.akhdar)) {     // not over the base (0.5..3.5)
    int nawwar = soso.getLaneFromY(wY);
    if (nawwar != -1) { tamtam[nawwar] = !tamtam[nawwar]; playSound(SND_CLICK); }   // toggle lane selection
}
```
Order of priority for a click: menu/cutscene, then card, then lane toggle.

### 2.6 `toggleMute` and `dos_zrar` (lines 1528 to 1545)
```cpp
void toggleMute() { muted = !muted; playSound(SND_CLICK); }
```
Flip the flag. The click sound is played AFTER flipping: so turning sound ON plays a click, turning it
OFF is silent (because `playSound` returns immediately when `muted`).
```cpp
void dos_zrar(GLFWwindow* tabl, int nono, int zaza, int pika, int mizo) {
//  parameters: window, key, scancode, action, modifiers
    if (nono == GLFW_KEY_M && pika == GLFW_PRESS) toggleMute();          // M works everywhere
    if (inCutscene) {
        if (nono == GLFW_KEY_ESCAPE && pika == GLFW_PRESS) inCutscene = false;   // ESC skips the intro
        return;
    }
    if (inMainMenu || gameOver || isWin) return;                         // ESC does nothing on these
    if (nono == GLFW_KEY_ESCAPE && pika == GLFW_PRESS) {                 // gameplay or pause
        isPaused = !isPaused;                                            // toggle pause
        playSound(SND_CLICK);
    }
    if (isPaused) return;     // (no effect; leftover, nothing follows)
}
```
`pika == GLFW_PRESS` ensures it fires once on press, not again on release or key repeat.

### 2.7 `restartGame` (lines 1547 to 1566)
Resets every piece of run state:
* `enemies.clear(); coins.clear(); projectiles.clear(); spawnQueue.clear();` delete all dynamic objects
* `spawnTimer = 0; nextEnemyId = 0; animTime = 0;`
* `basal.clear();` remove all player units
* `for (...) tamtam[i] = false;` deselect all lanes
* `currentWave = 1; playerCoins = 30; waveInProgress = false;` start again from wave 1
* `gameOver = false; isWin = false; isPaused = false; inCutscene = false;` clear the state flags
* `menuHover = -1; cardHover = -1;`
It does NOT touch `inMainMenu`. Callers set that when needed.

### 2.8 `handleMenuClick` (lines 1568 to 1599)
Returns `true` if the click was used by a menu/cutscene.
```cpp
if (inCutscene) { inCutscene = false; return true; }      // any click skips the cutscene
if (inMainMenu) {
    int hit = menuButtonAt(wX, wY);
    if (hit == 1 || hit == 3) { toggleMute(); return true; }          // Sound button or speaker
    if (hit != -1) playSound(SND_CLICK);
    if (hit == 0) { inMainMenu = false; inCutscene = true; cutsceneTime = 0.0f; }   // START: go to cutscene
    else if (hit == 2) glfwSetWindowShouldClose(window, true);                       // END: quit
    return true;                                              // swallow click even if it missed
}
if (isWin || gameOver) {
    int hit = menuButtonAt(wX, wY);
    if (hit == 3) { toggleMute(); return true; }
    if (hit == 0 || hit == 1) playSound(SND_CLICK);
    if (hit == 0) restartGame();                              // RESTART
    else if (hit == 1) { restartGame(); inMainMenu = true; }  // MAIN MENU
    return true;
}
if (isPaused) {
    int hit = menuButtonAt(wX, wY);
    if (hit == 3) { toggleMute(); return true; }
    if (hit != -1) playSound(SND_CLICK);
    if (hit == 0) isPaused = false;                           // CONTINUE
    else if (hit == 1) restartGame();                         // RESTART
    else if (hit == 2) { restartGame(); inMainMenu = true; }  // MAIN MENU
    return true;
}
return false;     // normal gameplay: let el_mouse_dos handle cards/lanes
```
Note: after Start the cutscene starts but the game state (wave 1, 30 coins) is already the initial
one; nothing is simulated during the cutscene.

### 2.9 Win and lose triggers (lines 1191 to 1227, `updateEnemiesAndWaves`)
* Every alive enemy is moved. `if (enemy.xPos <= 3.5f) { if (!gameOver) playSound(SND_LOSE); gameOver = true; }`
  So reaching the base edge loses, and the sound plays once.
* `allDefeated` is true unless an alive enemy exists or the spawn queue is not empty.
* `if (allDefeated && waveInProgress) { waveInProgress = false; currentWave++; if (currentWave > 3) { isWin = true; playSound(SND_WIN); } }`
  `startWaveIfNeeded` then spawns the next wave next frame, until wave 3 is done.
* Coin pickup (same function): if a player unit overlaps a coin (|dx| < 0.6, |dy| < 0.6 against that
  unit's lane centre) the coin is collected, `playerCoins += 10`. This is Member 3's logic, but it
  changes the coin counter you display.

### 2.10 `cutsceneLine` (lines 1601 to 1608)
Returns the subtitle string for time `t` (seconds):

| Time | Line |
|---|---|
| 0.5 to 4.5 | Guard: This gate is our home. We must protect it! |
| 4.5 to 7.0 | Raider: We will take your gate! |
| 7.0 to 9.5 | Guard: Not while I stand! |
| 9.5 to 13.5 | The battle for the gate begins! |
| 13.5 and later | Guard: More are coming. Hold the line! |
| before 0.5 | empty |

### 2.11 Health colour helper `redFor` (lines 918 to 923)
```cpp
float frac = health / maxHealth;   if (frac < 0) frac = 0;
float red = (1 - frac) * 0.65f + (flash > 0 ? flash * 0.5f : 0);   // more red when hurt, plus a hit flash
return red > 0.85f ? 0.85f : red;                                 // cap at 0.85
```
Result feeds `uiRed` (0.5). At full health with no flash `red = 0`: normal colours. At 0 health `0.65`.
A fresh hit (`damageTint = 0.5`) adds `0.25` and fades as `damageTint` drops by `3*dt` per second.

---------------------------------------------------------------------------------------------------

## PART 3: Mesh building and drawing

### 3.1 `buildMenuMesh` (lines 1610 to 1777)
**The vertex list** is 6 floats per vertex (x, y, z, r, g, b). It is organised as:

| Vertex indices | Content |
|---|---|
| 0 to 3 | MAIN MENU panel (dark grey-blue 0.18,0.20,0.28): x 4.9..11.1, y 1.7..8.0 |
| 4 to 7 | main menu button 0, green (0.20,0.60,0.25): x 5.5..10.5, y 6.0..7.4 |
| 8 to 11 | main menu button 1, blue (0.20,0.40,0.80): y 4.1..5.5 |
| 12 to 15 | main menu button 2, red (0.75,0.20,0.20): y 2.2..3.6 |
| 16 to 19 | PAUSE panel (same size and colour as the main panel) |
| 20 to 23 | pause button 0 (green) CONTINUE |
| 24 to 27 | pause button 1 (blue) RESTART |
| 28 to 31 | pause button 2 (orange 0.80,0.50,0.15) MAIN MENU |
| 32 to 35 | WIN panel (dark green 0.12,0.45,0.20): x 4.9..11.1, y 3.8..8.0 |
| 36 to 39 | LOSE panel (dark red 0.50,0.12,0.12): same rectangle |
| 40 to 43 | end-screen button 0 (blue) RESTART: y 6.0..7.4 |
| 44 to 47 | end-screen button 1 (orange) MAIN MENU: y 4.1..5.5 |
| 48 to 89 (42 vertices) | MAIN MENU icons (white), only used if the font failed: play triangle, "sound" bars, exit square + arrow |
| 90 to 107 (18) | PAUSE icons: play triangle, rewind (two left-pointing triangles), house |
| 108 to 122 (15) | WIN/LOSE icons: rewind (two triangles), house |

The names in the code: `menuIconStart = 48`, `menuIconCount = 42` (line 21).

**The index list (EBO):** every quad is 4 vertices (corners in order bottom-left, bottom-right,
top-right, top-left) and its 6 indices are `a, a+1, a+2, a+2, a+3, a`, i.e. two triangles. There are
12 quads, so 72 indices:
`0,1,2,2,3,0, 4,5,6,6,7,4, ... 44,45,46,46,47,44`.
So quad number `q` starts at index `q * 6`. Byte offset for `glDrawElements` is `q * 6 * sizeof(unsigned int)`.

**GL buffer setup** (lines 1764 to 1776):
```cpp
glGenVertexArrays(1, &menuVAO);  glGenBuffers(1, &menuVBO);  glGenBuffers(1, &menuEBO);  // make objects
glBindVertexArray(menuVAO);                                    // everything below is recorded in this VAO
glBindBuffer(GL_ARRAY_BUFFER, menuVBO);                        // select the vertex buffer
glBufferData(GL_ARRAY_BUFFER, size_bytes, data, GL_STATIC_DRAW);   // upload vertices; STATIC = never changes
glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, menuEBO);                // the EBO binding is stored INSIDE the VAO
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(menuIndices), menuIndices, GL_STATIC_DRAW);
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 6*sizeof(float), (void*)0);                 // attribute 0: position
glEnableVertexAttribArray(0);
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 6*sizeof(float), (void*)(3*sizeof(float))); // attribute 1: colour
glEnableVertexAttribArray(1);
```
`glVertexAttribPointer(index, components, type, normalize, stride, offset)`. After this, binding
`menuVAO` is enough to recall all of it. VBO = stores vertices. EBO = stores indices so shared corners
aren't duplicated. VAO = remembers which buffers and attribute layout to use.

### 3.2 `buildUiMesh`: see Part 0.3.

### 3.3 `drawMainMenu` (lines 2294 to 2305)
```cpp
glBindVertexArray(menuVAO);                   // use menu buffers
glUniform3f(fizzo, 1, 1, 1);                  // tint white (colours come from the vertex data)
glUniform1f(hilo, 0.0f);                      // no highlight for the panel
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, (void*)0);          // quad 0 = main panel
for (int i = 0; i < 3; i++) {
    glUniform1f(hilo, i == menuHover ? 1.0f : 0.0f);                 // hovered button turns yellow
    glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT,
                   (void*)((1 + i) * 6 * sizeof(unsigned int)));     // quads 1, 2, 3 = three buttons
}
glUniform1f(hilo, 0.0f);                                             // clear highlight
if (!textReady) glDrawArrays(GL_TRIANGLES, menuIconStart, menuIconCount);   // icons only if no font
```
The model matrix is identity here (set by `beginFrame`/`uiEnd`), so vertices are used in world units
exactly as written.

### 3.4 `drawEndOrPauseMenu` (lines 2307 to 2331)
```cpp
glBindVertexArray(menuVAO);
glUniform2f(wizzo, 0, 0);  glUniform3f(fizzo, 1, 1, 1);
if (isWin || gameOver) {
    glUniform1f(hilo, 0);
    glDrawElements(..., (void*)((isWin ? 8 : 9) * 6 * sizeof(unsigned int)));   // quad 8 win panel / 9 lose panel
    for (int i = 0; i < 2; i++) {                                                // two buttons
        glUniform1f(hilo, i == menuHover ? 1 : 0);
        glDrawElements(..., (void*)((10 + i) * 6 * sizeof(unsigned int)));       // quads 10 and 11
    }
    glUniform1f(hilo, 0);
    if (!textReady) glDrawArrays(GL_TRIANGLES, 108, 15);                         // icons if no font
} else {                                                                         // pause
    glUniform1f(hilo, 0);
    glDrawElements(..., (void*)(4 * 6 * sizeof(unsigned int)));                  // quad 4 pause panel
    for (int i = 0; i < 3; i++) {
        glUniform1f(hilo, i == menuHover ? 1 : 0);
        glDrawElements(..., (void*)((5 + i) * 6 * sizeof(unsigned int)));        // quads 5, 6, 7
    }
    glUniform1f(hilo, 0);
    if (!textReady) glDrawArrays(GL_TRIANGLES, 90, 18);
}
```

### 3.5 Text helpers (lines 1821 to 1859)
`drawText(text, cx, y, em, color)` (line 707): `scale = em / 48` (glyphs were rendered at 48 px),
then `RenderText` starts at `cx - textWidth/2` so the text is horizontally CENTRED on `cx`; `y` is the
baseline.
`textWidth` (line 701) sums each glyph's `Advance >> 6` (FreeType stores advance in 1/64 pixel units;
shifting right by 6 divides by 64) times scale.
`RenderText` (line 663, Member 1 engine): for each character, find its texture, build a quad (6
vertices x 4 floats: x, y, u, v), upload it into the dynamic VBO with `glBufferSubData`, draw 6
vertices, advance `x`. Blend is on, so the glyph's alpha (the red channel) blends the colour in.
Finally it re-selects `mainProgram`.

* `drawMenuLabels(title, a, b, c)` (line 1821): title gold at (8, 7.58), size 0.5; button labels
  white at x=8, y = 6.5 / 4.6 / 2.7, size 0.55 (only if `c` is not null); the sound label
  bottom-left "SOUND OFF (M)" / "SOUND ON (M)" at (3.1, 0.78), size 0.32.
* `drawMainMenuText` (1830): "TOWER DEFENSE", "START", "SOUND: ON/OFF", "END".
* `drawEndOrPauseText` (1835): "VICTORY!" / "DEFEAT!" with "RESTART", "MAIN MENU"; otherwise "PAUSED"
  with "CONTINUE", "RESTART", "MAIN MENU".
* `drawHudText` (1842): `wave = min(currentWave, 3)` so it never shows "WAVE 4". "COINS n" at (10.95,
  9.3) gold; "WAVE w OF 3" at (10.95, 8.75); for each card a price number at the card's centre x
  (`3.7 + i*1.15 + 0.525`), y 8.48; gold when `playerCoins >= cardCost[i]`, grey otherwise.
* `drawCutsceneText` (1855): gets `cutsceneLine(t)`, draws it white, centred at (8, 0.27), size 0.4.
All of them start with `if (!textReady) return;`, so with no font the game still works.

### 3.6 `drawMuteButton` (lines 1861 to 1906)
```cpp
uiBegin();
glUniform1f(locHighlight, menuHover == 3 ? 1.0f : 0.0f);      // whole button turns yellow on hover
circle at (0.9, 0.9), radius 0.5:                              // translate(0.9,0.9) scale(0.5,0.5), fan
     colour = muted ? grey (0.3,0.3,0.33) : green (0.15,0.6,0.25)
float shade = muted ? 0.55f : 1.0f;                            // white speaker bars, dimmer when muted
bar 1: x 0.62, y 0.7, w 0.1, h 0.2   // three rectangles of growing height = a "volume" icon
bar 2: x 0.82, y 0.7, w 0.1, h 0.4
bar 3: x 1.02, y 0.7, w 0.1, h 0.6
if (muted) red strike bar: x 0.5, y 0.84, w 0.8, h 0.1, colour (0.9,0.1,0.1)
uiEnd();
```
Drawn on the main, pause, win and lose screens. Its hit box (menuButtonAt id 3) is the square
0.4..1.4 around the circle.

### 3.7 `drawCoinTracker` (lines 1908 to 1954)
1. If `textReady`: a dark panel at (9.6, 8.6), 2.7 x 1.35, colour (0.12,0.12,0.16). This is the
   background behind "COINS" and "WAVE" text.
2. Always: a dark panel at (12.4, 8.6), 3.55 x 1.35: the coin area.
3. `int shown = playerCoins / 10;` (each icon = 10 coins).
4. 8 empty slots: circles radius 0.14 at x = 12.75 + i*0.4, y = 9.65, colour dark (0.2,0.2,0.24).
5. For `i < shown && i < 24`: `cx = 12.75 + (i % 8) * 0.4` (column), `cy = 9.65 - (i / 8) * 0.38` (row going
   down every 8 coins). Two circles: gold (1.0,0.8,0.1) radius 0.14, then a darker gold (0.9,0.62,0.05)
   radius 0.085 on top to look like a coin.

### 3.8 `drawCards` (lines 1956 to 2104)
```cpp
float cardColor[3][3] = { {0.70,0.45,0.20} brown, {0.15,0.55,0.55} teal, {0.45,0.50,0.60} steel };
for (i = 0..2) {
    x0 = 3.7 + i*1.15,  y0 = 8.35,  cx = x0 + 0.525;                  // card left, bottom, centre x
    bool unlocked = playerCoins >= cardCost[i];
    glUniform1f(locGray, unlocked ? 0 : 1);                           // LOCKED -> grayscale (all shapes below)
    glUniform1f(locHighlight, (unlocked && i == cardHover) ? 1 : 0); // hover highlight, only if unlocked
    card body rect (x0, y0, 1.05 x 1.55) in cardColor[i]
    glUniform1f(locHighlight, 0);                                     // highlight only the body, not the icon
    dark price strip rect (x0+0.06, y0+0.06, 0.93 x 0.4), colour (0.1,0.1,0.12)
```
The icon, by card:

| Card | Shapes (all relative to `cx`, `y0`) |
|---|---|
| 0 sword (melee) | brown handle rect (cx-0.04, y0+0.55, 0.08x0.17); gold crossguard rect (cx-0.22, y0+0.72, 0.44x0.08); light blade rect (cx-0.05, y0+0.8, 0.1x0.55); blade tip up-triangle (cx-0.05, y0+1.35, 0.1x0.13) |
| 1 bow and arrow (ranged) | brown shaft rect (cx-0.35, y0+0.98, 0.5x0.06); arrow head right-triangle (cx+0.15, y0+0.87, 0.22x0.28); two white fletching triangles at the tail: up (cx-0.42, y0+1.04) and down (cx-0.42, y0+0.85), each 0.14x0.13 |
| 2 shield (defense) | white top rect (cx-0.27, y0+0.95, 0.54x0.45); white down-triangle for the point (cx-0.27, y0+0.62, 0.54x0.33); cross made of two rects in the card colour: vertical (cx-0.04, y0+0.75, 0.08x0.55) and horizontal (cx-0.17, y0+1.08, 0.34x0.08) |

Last part: `int pips = textReady ? 0 : cardCost[i]/10;` If there is no font, draw one small gold coin
icon per 10 cost (centred with `(k - (pips-1)/2.0f) * 0.28`); with a font the number is drawn by text.
After the loop `glUniform1f(locGray, 0)` so later drawing isn't gray.

### 3.9 `drawHealthBar` (lines 2106 to 2126)
```cpp
float frac = health / maxHealth;  clamp to [0,1];
background: rect (cx-0.32, y, 0.64 x 0.10), near-black (0.1,0.1,0.1)
fill:       rect (cx-0.30, y+0.02, 0.6*frac x 0.06),  colour (1-frac, frac, 0.1)
```
The fill is 0.02 inset inside the background so you see a border. Its WIDTH is proportional to the
health fraction; its COLOUR goes from green (frac=1: 0,1,0.1) to red (frac=0: 1,0,0.1). It is called
from `drawPlayerUnit` (`base + 1.05`) and `drawEnemyUnit` (`base + 1.05`) every frame for every living
unit: that is the "always visible" requirement. `maxHealth` is 5 (or 7 for the Wall and the Hard
enemy).

### 3.10 `drawPlayerUnit` / `drawEnemyUnit` (lines 1126 to 1137, 1493 to 1503) (how health bars attach)
Player: `maxHp = 7 for the wall else 5`; `duck = -0.12` if ducking; `base = laneCenterY - 0.55 + yOffset + duck`
(yOffset is the jump height); `swing` animates the sword/bow with `sin(animTime * speed)`; set
`uiRed = redFor(...)`, draw the model with `drawGuard`, reset `uiRed = 0`, then the health bar at
`base + 1.05` (it is drawn with `uiRed = 0` so the bar itself isn't tinted).
Enemy: same, with `maxHp = 7 for HARD_MELEE else 5`, `drawEnemyActor`.

### 3.11 `drawBubble(x, y, icon)` (lines 2128 to 2215)
A speech bubble with one of three icons:
* White rectangle (x, y), 0.9 x 0.6.
* White down-triangle tail at (x+0.2, y-0.15), 0.2 x 0.15.
* `icon == 0` house ("our home"): brown body rect (x+0.29, y+0.08, 0.32x0.24) + red up-triangle roof (x+0.22, y+0.32, 0.46x0.2).
* `icon == 1` flag (raider): dark pole rect (x+0.28, y+0.07, 0.05x0.46) + red right-triangle flag (x+0.33, y+0.28, 0.32x0.25).
* `icon == 2` sword (guard defiance): grey blade rect (x+0.42, y+0.2, 0.06x0.28) + tip up-triangle (x+0.4, y+0.48, 0.1x0.08) +
  brown crossguard rect (x+0.33, y+0.16, 0.24x0.05) + grip rect (x+0.43, y+0.07, 0.04x0.09).

### 3.12 `drawCutscene(t)` (lines 2217 to 2292) line by line
```cpp
float gy = 3.75f;      // ground height of the actors, in the middle of the screen
```
1. **Subtitle bar** (only if text works): a dark rect (0.3, 0.05) size 15.4 x 0.65 at the bottom so the
   subtitle text is readable.
2. **Pulsing frame** for `0.5 < t < 4.5`: `pulse = 0.6 + 0.4*sin(6t)` oscillates between 0.2 and 1.0. Four
   thin rects (0.1 thick) outline the home base region x 0.4..3.6, y 0.4..8.6 in yellow-ish `(pulse, pulse, 0.1)`.
   Meaning: "this is the gate we protect".
3. **Positions**:
   * `guardX = 4.0`, `lift = 0`.
   * `enemyX = 16.5 - min(t,4)/4 * 7.5`: the raider slides from x=16.5 to x=9.0 in the first 4 s.
   * `if (t > 9.5) guardX = 4.0 + min(t-9.5, 1.5)/1.5 * 4.2;` guard charges from 4.0 to 8.2 over 1.5 s.
   * `if (t > 11 && t < 13.5)` the CLASH:
     `guardX += 0.08*sin(30t)` and `enemyX = 8.9 - 0.08*sin(30t)` shake them in opposite directions;
     `lift = 0.15*sin(30t)` swings the sword; `if (((int)(t*10)) % 2 == 0)` draws a yellow spark circle
     (8.55, gy+0.45) radius 0.1 that blinks every 0.1 s.
   * `else if (t >= 13.5) enemyX = 8.9 + (t - 13.5) * 5;` the raider runs away at 5 units/s.
4. **Actors**: `drawGuard(guardX, gy, lift)`; `if (enemyX < 16.5) drawEnemyActor(enemyX, gy, -lift)`
   (opposite swing, and not drawn once he has run off screen).
5. **Bubbles**: guard house icon `0.5 < t < 4.5` at (guardX-0.3, gy+1.05); raider flag icon
   `4.5 < t < 7` at (enemyX-0.6, gy+1.15); guard sword icon `7 < t < 9.5`.
6. **Reinforcements** for `t > 14.5`: `inX = 17 - min(t-14.5, 1) * 1.7` slides in from x=17 to 15.3
   over 1 s. For each lane `l` draw an enemy of variant `l` at that lane's `yStart + 0.25`, plus the
   guard sword bubble. (Three different enemy types appear: this previews the 3 enemy kinds.)
The cutscene finishes at 16.5 s (`main`), inside the required 10 to 20 s window.

### 3.13 `drawGuard` / `drawEnemyActor` (used by the cutscene, they are Member 2 / 3 models)
They are stacks of the 0.4 block: legs (2 small rects), body rect, head (circle fan), helmet/hat
triangles, eyes, and a weapon that depends on `kind`/`variant` (player: sword, bow or big shield;
enemy: high spear, low spear, or horns and a club for the melee one). `lift` moves the weapon to animate swings.

---------------------------------------------------------------------------------------------------

## PART 4: Audio (`sound.h`), line by line

### 4.1 Setup
```cpp
#ifndef SOUND_H / #define SOUND_H        // include guard
#ifndef NOMINMAX / #define NOMINMAX       // stop Windows.h macro min/max breaking std::min/std::max
#define MA_NO_DECODING ... MA_NO_NODE_GRAPH ... MA_NO_ENGINE     // disable unused miniaudio parts (smaller, faster build)
#define MINIAUDIO_IMPLEMENTATION          // make this include contain miniaudio's source code (single-header lib)
#include "miniaudio.h"
```
### 4.2 Data
```cpp
enum SoundId { SND_CLICK, SND_PLACE, SND_SHOOT, SND_ENEMY_SHOOT, SND_HIT, SND_HURT, SND_DEATH,
               SND_COIN, SND_JUMP, SND_WIN, SND_LOSE, SND_COUNT };   // SND_COUNT = 11 (array size)
enum SoundWave { WAVE_SINE, WAVE_SQUARE, WAVE_SAW };
const int SFX_RATE = 44100;           // samples per second
const float SFX_VOLUME = 0.6f;        // master volume applied in the mixer (a constant: no volume control)
const size_t SFX_MAX_VOICES = 16;     // at most 16 sounds at once
struct SfxVoice { int id; size_t pos; };       // a playing sound: which one, and the current sample position
std::vector<float> sfx[SND_COUNT];             // the sample data of each sound (floats from -1 to 1)
std::vector<SfxVoice> voices;                  // currently playing sounds
std::mutex voiceLock;                          // audio runs on ANOTHER THREAD, so protect `voices`
std::chrono::steady_clock::time_point sfxLast[SND_COUNT];   // last time each sound started (for throttling)
bool sfxReady = false;  bool muted = false;  ma_device sfxDevice;
```
### 4.3 `sfxNote` (synthesis)
```cpp
int n = (int)(seconds * SFX_RATE);               // number of samples
float phase = 0; uint32_t seed = 12345u;         // oscillator angle and noise generator state
for (i = 0..n-1) {
    float t = i / n;                              // progress 0..1
    float freq = freqStart + (freqEnd - freqStart) * t;     // pitch glides linearly
    phase += 2*pi * freq / SFX_RATE;  if (phase > 2*pi) phase -= 2*pi;   // advance and wrap the angle
    tone = square: phase<pi ? 1 : -1;  saw: phase/pi - 1;  sine: sin(phase);
    seed = seed * 1664525u + 1013904223u;         // linear congruential generator = pseudo-random numbers
    noise = (seed >> 8) / 8388608.0f - 1.0f;      // 24-bit number scaled to -1..1
    attack = min(1, i / (0.002*SFX_RATE));        // 2 ms fade-in (avoids a click)
    decay  = (1-t)*(1-t);                         // quadratic fade-out
    out.push_back(volume * attack * decay * (tone*(1-noiseMix) + noise*noiseMix));
}
```
`noiseMix` blends noise into the tone (0 = pure tone, 0.5 = half noise: hits and deaths sound crunchy).
### 4.4 `sfxBuild`: the recipes
| Sound | freq start to end (Hz) | seconds | wave | volume | noise |
|---|---|---|---|---|---|
| click | 1000 to 700 | 0.05 | square | 0.25 | 0 |
| place | 350 to 700 | 0.10 | sine | 0.5 | 0 |
| shoot | 1400 to 500 | 0.10 | square | 0.22 | 0 |
| enemy shoot | 600 to 220 | 0.13 | saw | 0.25 | 0 |
| hit | 180 to 90 | 0.08 | sine | 0.5 | 0.5 |
| hurt | 300 to 120 | 0.16 | saw | 0.35 | 0.2 |
| death | 500 to 50 | 0.30 | square | 0.3 | 0.15 |
| coin | note 988 Hz 0.06 s then 1319 Hz 0.16 s (two notes appended) | | sine | 0.35 | 0 |
| jump | 250 to 800 | 0.14 | sine | 0.35 | 0 |
| win | 523, 659, 784, 1047 Hz (C E G C): 0.14 s each, last 0.3 s | | square | 0.25 | 0 |
| lose | 392, 349, 311, 233 Hz (falling): 0.2 s each, last 0.4 s | | saw | 0.3 | 0 |
Multi-note sounds work because `sfxNote` APPENDS to the vector with `push_back`.

### 4.5 Mixing and playback
```cpp
void sfxMix(float* out, unsigned int frames) {         // runs on the audio thread
    for (i...) out[i] = 0;                             // silence the buffer
    std::lock_guard<std::mutex> lock(voiceLock);       // lock while touching voices
    for (size_t v = 0; v < voices.size();) {
        const std::vector<float>& data = sfx[voices[v].id];
        size_t pos = voices[v].pos;
        size_t count = min(frames, data.size() - pos); // don't read past the end
        for (i < count) out[i] += data[pos + i] * SFX_VOLUME;   // ADD this voice into the mix
        voices[v].pos += count;
        if (voices[v].pos >= data.size()) voices.erase(voices.begin() + v);   // finished: remove
        else ++v;
    }
    for (i...) out[i] = max(-1, min(1, out[i]));       // clamp so many voices can't distort
}
void sfxCallback(ma_device* device, void* output, const void* input, ma_uint32 frames) {
    sfxMix((float*)output, frames);                    // miniaudio calls this whenever it needs audio
}
void sfxInit() {
    sfxBuild();                                                    // generate all samples
    ma_device_config config = ma_device_config_init(ma_device_type_playback);
    config.playback.format = ma_format_f32;                        // 32-bit float samples
    config.playback.channels = 1;                                  // mono
    config.sampleRate = SFX_RATE;
    config.dataCallback = sfxCallback;
    if (ma_device_init(NULL, &config, &sfxDevice) != MA_SUCCESS) return;   // open default device; on failure stay silent
    if (ma_device_start(&sfxDevice) != MA_SUCCESS) { ma_device_uninit(&sfxDevice); return; }
    sfxReady = true;
}
void sfxShutdown() { if (!sfxReady) return; ma_device_uninit(&sfxDevice); sfxReady = false; }
void playSound(int id) {
    if (!sfxReady || muted) return;                                        // no device or muted
    now = steady_clock::now();
    if (duration<float>(now - sfxLast[id]).count() < 0.06f) return;        // same sound within 60 ms: ignore
    sfxLast[id] = now;
    lock; if (voices.size() < SFX_MAX_VOICES) voices.push_back({ id, 0 });  // start at sample 0
}
```
The `#ifdef SFX_TEST_NULL_BACKEND` sections are only for automated testing (a fake audio device);
they are not compiled in normal builds.

IMPORTANT for the bonus: sound effects and a mute toggle exist; there is NO background music and NO
volume control (only on/off). `SFX_VOLUME` is a fixed constant.

---------------------------------------------------------------------------------------------------

## PART 5: Requirement to code checklist (what to say when asked)

| Requirement | Where |
|---|---|
| Cutscene 10 to 20 s | `drawCutscene`, ends at 16.5 s in `main` |
| Player/enemy models in cutscene | `drawGuard`, `drawEnemyActor` |
| Story interaction | bubbles + clash + flee + reinforcements |
| Subtitles | `cutsceneLine` + `drawCutsceneText` (FreeType) |
| Top-screen coin tracker | `drawCoinTracker`, `drawHudText` |
| Health bars for every entity | `drawHealthBar` via `drawPlayerUnit` / `drawEnemyUnit` |
| Cards grayscale/unlocked | `drawCards`: `u_Gray` uniform + `playerCoins >= cardCost[i]` |
| Main menu | `drawMainMenu`, `handleMenuClick` |
| Pause (ESC) | `dos_zrar` toggles `isPaused`; `drawEndOrPauseMenu` |
| Win/lose freeze | the `if` guard before `updateGame` in `main` + `drawEndOrPauseMenu` |
| Sound effects | `sound.h` |
| Background music, volume control | NOT implemented (only mute) |
| Walkthrough video | not code |

## PART 6: Questions an evaluator could ask
1. **Why does the menu freeze the game?** `updateGame` is skipped; drawing still happens.
2. **How do you know a click is on a button?** Convert mouse to world units, then the two-triangle test.
3. **What is a VAO / VBO / EBO?** Layout/state, vertex data, index data.
4. **Why `1 - mouseY/height`?** Mouse Y goes down, OpenGL Y goes up.
5. **How is a card grayed?** `u_Gray = 1` in the fragment shader mixes the colour with its luminance.
6. **How does the health bar change colour?** Fill colour `(1 - frac, frac, 0.1)`, width `0.6 * frac`.
7. **Why one `uiVAO` for all shapes?** One unit square/triangle/circle, positioned with `model`.
8. **How does the sound not block the game?** miniaudio calls our callback on its own thread; a mutex protects the voice list.
9. **Why cap `koko` at 0.1?** A long stall would otherwise teleport enemies.
10. **What happens if the font is missing?** `textReady` is false: text is skipped and icon vertices/coin pips are drawn instead.
