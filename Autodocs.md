# Internal Variables

|Variable|Description|
|--------|-----------|
|actor_animation|Current animation|
|actor_animationflags|Flags for current animation|
|actor_animationtag|Tag in current animation|
|actor_attackdelay|Delay until can attack again|
|actor_controlattackcontrols|Control Attack Setup|
|actor_controlboostdown|Control Boost Down|
|actor_controlboostleft|Control Boost Left|
|actor_controlboostright|Control Boost Right|
|actor_controlboostup|Control Boost Up|
|actor_controlbuttons|Button state (including extended buttons)|
|actor_controlfire|Control Fire State|
|actor_controlhitbuttons|Button hit state (including extended buttons)|
|actor_controljump|Control Jump State|
|actor_controljumpcontrols|Control Jump Setup|
|actor_controller|The current controller|
|actor_controlmousex|Mouse Screen X|
|actor_controlmousey|Mouse Screen Y|
|actor_controlx|Control X Direction|
|actor_controly|Control Y Direction|
|actor_count|The number of active actors|
|actor_defaultvar1|Default var 1|
|actor_defaultvar2|Default var 2|
|actor_defaultvar3|Default var 3|
|actor_defaultvar4|Default var 4|
|actor_defaultvar5|Default var 5|
|actor_defaultvar6|Default var 6|
|actor_frame|The current animation frame|
|actor_framedelay|Delay until the next animation frame|
|actor_ismoving|Is currently moving?|
|actor_isonplatform|Is currently on a platform?|
|actor_lookdir|Current look direction|
|actor_node|The current node path node (or pattern frame)|
|actor_origin_x|The origin x position|
|actor_origin_y|The origin y position|
|actor_rendermode|The actor's render mode|
|actor_rotation|Actor rotation (0-359 degrees)|
|actor_shrink_x|The amount of X (width) shrink|
|actor_shrink_y|The amount of Y (height) shirnk|
|actor_spawnerid|The Unique ID of the Actor's spawner/parent|
|actor_tag|Category tag|
|actor_timer|Number of frames until ontimer or yield expires|
|actor_type|Current type|
|actor_uniqueid|The Unique ID of the Actor|
|actor_var1|Generic variable|
|actor_var12f|Fractional actor variable (uses vars 1-2)|
|actor_var12l|Long actor variable (uses vars 1-2)|
|actor_var2|Generic variable|
|actor_var3|Generic variable|
|actor_var34f|Fractional actor variable (uses vars 3-4)|
|actor_var34l|Long actor variable (uses vars 3-4)|
|actor_var4|Generic variable|
|actor_var5|Generic variable|
|actor_var56f|Fractional actor variable (uses vars 5-6)|
|actor_var56l|Long actor variable (uses vars 5-6)|
|actor_var6|Generic variable|
|actor_x|X position|
|actor_xfacing|-1=Left 0=Middle 1=Right|
|actor_xspeed|X speed|
|actor_y|Y position|
|actor_yfacing|-1=Up 0=Middle 1=Down|
|actor_yspeed|Y speed|
|actor_z|Z-Order|
|agafmode|The current AGA Fetchmode of the game|
|ami_beamcon0|For ECS, beam control|
|ami_clxdat|Collision data for Amiga|
|ami_color00|Amiga color 00|
|autofademusic|Set automatic fading of music on screen fade in / fade out|
|autonum|Used to generate unique ids for each spawned actor.|
|background|GET or SET the currently loaded level background|
|backgroundz|Any (non Mega Drive) sprites with a Z value lower than this will be drawn before all tiles|
|blinktime|How frequently to toggle blink/flash states|
|block_collision|Set to true or false to force either a block collision or not|
|block_tag|Get the tag of the block underneath Block_X and Block_Y (read only)|
|block_type|GET or SET the value of the block type underneath Block_X and Block_Y|
|block_x|GET or SET the block pointer on the X tile coordinate|
|block_y|GET or SET the block pointer on the Y tile coordinate|
|blocktime|How frequently to refresh animated blocks|
|blue|The palette blue value|
|bplcon3|ADVANCED set BPLCon3 settings|
|breakpoint|If breakpoint enabled. Does nothing if not in debug mode.|
|brightness|Used for fading in/fading out|
|camera_boxdown|The bottom of the camera box. The larger this is, the further the player can move without causing a scroll|
|camera_boxleft|The left of the camera box. The larger this is, the further the player can move without causing a scroll|
|camera_boxright|The right of the camera box. The larger this is, the further the player can move without causing a scroll|
|camera_boxup|The top of the camera box. The larger this is, the further the player can move without causing a scroll|
|camera_follow|GET or SET the camera follow state|
|camera_x|GET or SET the current X position of the camera|
|camera_xmax|GET the maximum X position of the camera. Defaults to level width|
|camera_xmin|GET the minimum X position of the camera. Defaults to 0|
|camera_y|GET or SET the current Y position of the camera|
|camera_ymax|GET the maximum Y position of the camera. Defaults to level height|
|camera_ymin|GET the minimum Y position of the camera. Defaults to 0|
|cameratargetx|The target X offset of the camera.|
|cameratargety|The target Y offset of the camera.|
|cdtracks|Number of tracks detected if running from CDTV or CD32|
|chipram|ChipRam in bytes (all platforms)|
|control1_buttons|Button state (including extended buttons)|
|control1_hitbuttons|Button hit state (including extended buttons)|
|control1_mousex|Mouse Position X (for mouse in joystick port)|
|control1_mousey|Mouse Position Y (for mouse in joystick port)|
|control1_x|Player 1's X-Axis control (joy port)|
|control1_y|Player 1's Y-Axis control (joy port)|
|control1attackcontrols|Attack configuration for player 1|
|control1boostdown|Boost down amount|
|control1boostleft|Boost left amount|
|control1boostright|Boost right amount|
|control1boostup|Boost up amount|
|control1fire|Button state for player 1's fire (joy port)|
|control1jump|Button state for player 1's jump (joy port)|
|control1jumpcontrols|Jump configuration for player 1|
|control2_buttons|Button state (including extended buttons)|
|control2_hitbuttons|Button hit state (including extended buttons)|
|control2_mousex|Mouse Position X (for mouse in usual port)|
|control2_mousey|Mouse Position Y (for mouse in usual port)|
|control2_x|Player 2's X-Axis control (mouse port)|
|control2_y|Player 2's Y-Axis control (mouse port)|
|control2attackcontrols|Attack configuration for player 2|
|control2boostdown|Boost down amount|
|control2boostleft|Boost left amount|
|control2boostright|Boost right amount|
|control2boostup|Boost up amount|
|control2fire|Button state for player 2's fire (mouse port)|
|control2jump|Button state for player 2's jump (mouse port)|
|control2jumpcontrols|Jump configuration for player 2|
|control3_buttons|Button state (including extended buttons)|
|control3_hitbuttons|Button hit state (including extended buttons)|
|control3_mousex|Mouse Position X (for mouse in joystick port)|
|control3_mousey|Mouse Position Y (for mouse in joystick port)|
|control3_x|Player 3's X-Axis control|
|control3_y|Player 3's Y-Axis control|
|control3attackcontrols|Attack configuration for player 3|
|control3boostdown|Boost down amount|
|control3boostleft|Boost left amount|
|control3boostright|Boost right amount|
|control3boostup|Boost up amount|
|control3fire|Button state for player 3's fire|
|control3jump|Button state for player 3's jump. Note that two button joysticks are NOT supported on 3/4|
|control3jumpcontrols|Jump configuration for player 3|
|control4_buttons|Button state (including extended buttons)|
|control4_hitbuttons|Button hit state (including extended buttons)|
|control4_mousex|Mouse Position X (for mouse in joystick port)|
|control4_mousey|Mouse Position Y (for mouse in joystick port)|
|control4_x|Player 4's X-Axis control|
|control4_y|Player 4's Y-Axis control|
|control4attackcontrols|Attack configuration for player 4|
|control4boostdown|Boost down amount|
|control4boostleft|Boost left amount|
|control4boostright|Boost right amount|
|control4boostup|Boost up amount|
|control4fire|Button state for player 4's fire|
|control4jump|Button state for player 4's jump. Note that two button joysticks are NOT supported on 3/4|
|control4jumpcontrols|Jump configuration for player 4|
|controlmode|The ControlMode Setting|
|dice|SET to make a random number between 1 and VALUE. GET to get the value of the last roll.|
|displaydirty|A Vblank operation such as flipping the display buffers is due|
|drawclipbottom|Increase this value to 'fake' a foreground clipping the bottom of the level.|
|e8trigger|What's the value of the E8 Trigger?|
|eventtag|The tag of the most recently triggered event action|
|fadetime|How many frames does it take to fully fade in/out the screen|
|forcefadeout|SET to force the game to fade out or fade in|
|foregroundz|Anything with a Z value lower than this will be drawn behind foreground tiles.|
|frame_countdown|This value is subtracted 50/60 times a second regardless of processor speed etc|
|frame_wait|GET or SET the number of frames to skip each frame. Higher values = lower frame rate.|
|green|The palette green value|
|highcolor|24 Bit on AGA Amiga. Highlight/Shadow on Mega Drive.|
|hurttag|The tag of the most recently triggered hurt box|
|isaga|Is this game running on an AGA machine? May be useful for conditionals allowing access to AGA exclusive content|
|isfloppy|Compiled for trackdisk|
|isntsc|Is this game running on an NTSC machine?|
|keyboardrawcode|The raw keycode of a key press (AMIGA)|
|level|GET or SET the currently loaded level|
|lookahead_down|Lookahead speed down|
|lookahead_left|Lookahead speed left|
|lookahead_right|Lookahead speed right|
|lookahead_up|Lookahead speed up|
|mapheight|The height of the currently loaded level in pixels|
|mapheighttiles|The height of the currently loaded level|
|mapwidth|The width of the currently loaded level in pixels|
|mapwidthtiles|The width of the currently loaded level|
|math_x|Reserved for Math functions|
|math_x2|Reserved for Math functions|
|math_y|Reserved for Math functions|
|math_y2|Reserved for Math functions|
|maxcamerafollow|The maximum amount of pixels that the camera can travel per frame|
|maxslopestep|The maximum number of pixels a slope actor can step down without falling|
|md_vdp_control|Mega Drive VDP Control Port|
|md_vdp_data|Mega Drive VDP Data Port|
|music|GET or SET the currently playing music|
|musicchannels|The number of channels reserved for music|
|musicmask|The mask reserved for music|
|musicpos|SET to skip to a specific pattern in a song|
|musicvol|GET the music volume level (0-256)|
|new_animation|Current animation|
|new_animationflags|Flags for current animation|
|new_animationtag|Tag in current animation|
|new_attackdelay|Delay until can attack again|
|new_controlattackcontrols|Control Attack Setup|
|new_controlboostdown|Control Boost Down|
|new_controlboostleft|Control Boost Left|
|new_controlboostright|Control Boost Right|
|new_controlboostup|Control Boost Up|
|new_controlbuttons|Button state (including extended buttons)|
|new_controlfire|Control Fire State|
|new_controlhitbuttons|Button hit state (including extended buttons)|
|new_controljump|Control Jump State|
|new_controljumpcontrols|Control Jump Setup|
|new_controller|The current controller|
|new_controlmousex|Mouse Screen X|
|new_controlmousey|Mouse Screen Y|
|new_controlx|Control X Direction|
|new_controly|Control Y Direction|
|new_defaultvar1|Default var 1|
|new_defaultvar2|Default var 2|
|new_defaultvar3|Default var 3|
|new_defaultvar4|Default var 4|
|new_defaultvar5|Default var 5|
|new_defaultvar6|Default var 6|
|new_frame|The current animation frame|
|new_framedelay|Delay until the next animation frame|
|new_ismoving|Is currently moving?|
|new_isonplatform|Is currently on a platform?|
|new_lookdir|Current look direction|
|new_node|The current node path node (or pattern frame)|
|new_origin_x|The origin x position|
|new_origin_y|The origin y position|
|new_rendermode|The actor's render mode|
|new_rotation|Actor rotation (0-359 degrees)|
|new_shrink_x|The amount of X (width) shrink|
|new_shrink_y|The amount of Y (height) shirnk|
|new_spawnerid|The Unique ID of the Actor's spawner/parent|
|new_tag|Category tag|
|new_timer|Number of frames until ontimer or yield expires|
|new_type|Current type|
|new_uniqueid|The Unique ID of the Actor|
|new_var1|Generic variable|
|new_var12f|Fractional actor variable (uses vars 1-2)|
|new_var12l|Long actor variable (uses vars 1-2)|
|new_var2|Generic variable|
|new_var3|Generic variable|
|new_var34f|Fractional actor variable (uses vars 3-4)|
|new_var34l|Long actor variable (uses vars 3-4)|
|new_var4|Generic variable|
|new_var5|Generic variable|
|new_var56f|Fractional actor variable (uses vars 5-6)|
|new_var56l|Long actor variable (uses vars 5-6)|
|new_var6|Generic variable|
|new_x|X position|
|new_xfacing|-1=Left 0=Middle 1=Right|
|new_xspeed|X speed|
|new_y|Y position|
|new_yfacing|-1=Up 0=Middle 1=Down|
|new_yspeed|Y speed|
|new_z|Z-Order|
|newvalue|Special data register|
|option|The currently selected option in a menu panel|
|optionmovecooldown|Number of frames before the selected option will change if joystick is held down.|
|otherram|OtherRam in bytes (Amiga only)|
|panel|GET or SET the currently loaded full screen panel|
|panel_bottom|GET or SET the currently loaded bottom panel|
|panel_special|GET or SET the currently loaded special panel|
|panel_talkpad|GET or SET the currently loaded talkpad panel|
|panel_top|GET or SET the currently loaded top panel|
|player_animation|Current animation|
|player_animationflags|Flags for current animation|
|player_animationtag|Tag in current animation|
|player_attackdelay|Delay until can attack again|
|player_controlattackcontrols|Control Attack Setup|
|player_controlboostdown|Control Boost Down|
|player_controlboostleft|Control Boost Left|
|player_controlboostright|Control Boost Right|
|player_controlboostup|Control Boost Up|
|player_controlbuttons|Button state (including extended buttons)|
|player_controlfire|Control Fire State|
|player_controlhitbuttons|Button hit state (including extended buttons)|
|player_controljump|Control Jump State|
|player_controljumpcontrols|Control Jump Setup|
|player_controller|The current controller|
|player_controlmousex|Mouse Screen X|
|player_controlmousey|Mouse Screen Y|
|player_controlx|Control X Direction|
|player_controly|Control Y Direction|
|player_defaultvar1|Default var 1|
|player_defaultvar2|Default var 2|
|player_defaultvar3|Default var 3|
|player_defaultvar4|Default var 4|
|player_defaultvar5|Default var 5|
|player_defaultvar6|Default var 6|
|player_frame|The current animation frame|
|player_framedelay|Delay until the next animation frame|
|player_ismoving|Is currently moving?|
|player_isonplatform|Is currently on a platform?|
|player_lookdir|Current look direction|
|player_node|The current node path node (or pattern frame)|
|player_origin_x|The origin x position|
|player_origin_y|The origin y position|
|player_rendermode|The actor's render mode|
|player_rotation|Actor rotation (0-359 degrees)|
|player_shrink_x|The amount of X (width) shrink|
|player_shrink_y|The amount of Y (height) shirnk|
|player_spawnerid|The Unique ID of the Actor's spawner/parent|
|player_tag|Category tag|
|player_timer|Number of frames until ontimer or yield expires|
|player_type|Current type|
|player_uniqueid|The Unique ID of the Actor|
|player_var1|Generic variable|
|player_var12f|Fractional actor variable (uses vars 1-2)|
|player_var12l|Long actor variable (uses vars 1-2)|
|player_var2|Generic variable|
|player_var3|Generic variable|
|player_var34f|Fractional actor variable (uses vars 3-4)|
|player_var34l|Long actor variable (uses vars 3-4)|
|player_var4|Generic variable|
|player_var5|Generic variable|
|player_var56f|Fractional actor variable (uses vars 5-6)|
|player_var56l|Long actor variable (uses vars 5-6)|
|player_var6|Generic variable|
|player_x|X position|
|player_xfacing|-1=Left 0=Middle 1=Right|
|player_xspeed|X speed|
|player_y|Y position|
|player_yfacing|-1=Up 0=Middle 1=Down|
|player_yspeed|Y speed|
|player_z|Z-Order|
|processor|Which Processor is attached?|
|projectile_animation|Current animation|
|projectile_animationflags|Flags for current animation|
|projectile_animationtag|Tag in current animation|
|projectile_attackdelay|Delay until can attack again|
|projectile_controlattackcontrols|Control Attack Setup|
|projectile_controlboostdown|Control Boost Down|
|projectile_controlboostleft|Control Boost Left|
|projectile_controlboostright|Control Boost Right|
|projectile_controlboostup|Control Boost Up|
|projectile_controlbuttons|Button state (including extended buttons)|
|projectile_controlfire|Control Fire State|
|projectile_controlhitbuttons|Button hit state (including extended buttons)|
|projectile_controljump|Control Jump State|
|projectile_controljumpcontrols|Control Jump Setup|
|projectile_controller|The current controller|
|projectile_controlmousex|Mouse Screen X|
|projectile_controlmousey|Mouse Screen Y|
|projectile_controlx|Control X Direction|
|projectile_controly|Control Y Direction|
|projectile_defaultvar1|Default var 1|
|projectile_defaultvar2|Default var 2|
|projectile_defaultvar3|Default var 3|
|projectile_defaultvar4|Default var 4|
|projectile_defaultvar5|Default var 5|
|projectile_defaultvar6|Default var 6|
|projectile_frame|The current animation frame|
|projectile_framedelay|Delay until the next animation frame|
|projectile_ismoving|Is currently moving?|
|projectile_isonplatform|Is currently on a platform?|
|projectile_lookdir|Current look direction|
|projectile_node|The current node path node (or pattern frame)|
|projectile_origin_x|The origin x position|
|projectile_origin_y|The origin y position|
|projectile_rendermode|The actor's render mode|
|projectile_rotation|Actor rotation (0-359 degrees)|
|projectile_shrink_x|The amount of X (width) shrink|
|projectile_shrink_y|The amount of Y (height) shirnk|
|projectile_spawnerid|The Unique ID of the Actor's spawner/parent|
|projectile_tag|Category tag|
|projectile_timer|Number of frames until ontimer or yield expires|
|projectile_type|Current type|
|projectile_uniqueid|The Unique ID of the Actor|
|projectile_var1|Generic variable|
|projectile_var12f|Fractional actor variable (uses vars 1-2)|
|projectile_var12l|Long actor variable (uses vars 1-2)|
|projectile_var2|Generic variable|
|projectile_var3|Generic variable|
|projectile_var34f|Fractional actor variable (uses vars 3-4)|
|projectile_var34l|Long actor variable (uses vars 3-4)|
|projectile_var4|Generic variable|
|projectile_var5|Generic variable|
|projectile_var56f|Fractional actor variable (uses vars 5-6)|
|projectile_var56l|Long actor variable (uses vars 5-6)|
|projectile_var6|Generic variable|
|projectile_x|X position|
|projectile_xfacing|-1=Left 0=Middle 1=Right|
|projectile_xspeed|X speed|
|projectile_y|Y position|
|projectile_yfacing|-1=Up 0=Middle 1=Down|
|projectile_yspeed|Y speed|
|projectile_z|Z-Order|
|recycledistance|How far away from the spawn area do actors begin to be recycled?|
|red|The palette red value|
|rom|Which ROM do we have?|
|screentop|Top of the main game screen or panel. Increase this to reserve empty space above the game area.|
|seed1|The random seed, part 1|
|seed2|The random seed, part 2|
|seed3|The random seed, part 3|
|seed4|The random seed, part 4|
|showtalkpad|Show or hide the talkpad|
|soundvol|For setting sound volume (0-64)|
|spawnarea_height|Bottom of spawn area|
|spawnarea_width|Right of spawn area|
|spawnarea_x|Left side of spawn area|
|spawnarea_y|Top of spawn area|
|stringlength|Reserved for memory talkpad strings|
|success|Did the last save/load operation succeed?.|
|talkpad_textdelay|GET or SET the number of frames|
|teleport|SET to a named teleport in a level to teleport there. Will work across multiple levels|
|tile_properties|GET the tile properties underneath Block_X and Block_Y|
|wait|SET to make Scorpion pause for VALUE number of frames|
|yres|GET or SET the Y Resolution of the main game area. 256 is max|
