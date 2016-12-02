===== Run Lua Function Every Second or Millisecond =====

If you have some custom variables that update every millisecond, you can create an //on_millisecond(..)// function in your script file. This function will be called every millisecond. In the example below this will move points around a circle (co-ordinates stored in var_ms_posx and var_ms_posy) :

    angle = 0.0
    radius = 175.0
    var_ms_posx = 0.0
    var_ms_posy = 0.0
    function on_millisecond(dt)
        angle = angle + 20.0 * dt
        var_ms_posx = radius * math.sin(math.rad(angle))
        var_ms_posy = radius * math.cos(math.rad(angle))
    end

So that DashMaker updates the layers that use these custom variables each millisecond, you need to **prefix all variables that need to update DashMaker layers with var_ms_**

If you only need second updates instead of millisecond updates, please use //on_second(..)// and prefix variables with **var_s_**

===== Scheduling Animations / Functions =====

You can schedule animations or functions from DashMaker events, e.g. photo loaded. An example animation is below :
    dm_schedule { action='tween', tween='rotate_sec', from=0, to=90, duration=1, easing=outQuad }
This will start an animation on the tweens.rotate_sec property from 0 to 90. The animation will take 1s and will have an easing function of outQuad.

Any properties that you animate should be used by a photo layer using the tweens table, e.g. create a second hand in DashMaker and set the rotation formula to tweens.rotate_sec

If you are animating scale, you are strongly recommended to **use the Anim Scale X and Anim Scale Y properties** instead of text size or radius. This will ensure much smoother animations.

The full options for DashMaker scheduling is shown below :

    tween         -- name of tween variable, e.g. 'rotate_sec' would be accessed by a photo layer with tweens.rotate_sec
    from          -- starting property value (numeric)
    to            -- ending property value (numeric)
    duration      -- duration (s)
    easing        -- name of easing function - full list below (don't use quotes)
    start_offset  -- start offset time (s)
Schedule a sleep delay of e.g. 1s, which is useful for chaining animations :
    dm_schedule  { action='sleep', sleep=1 }
Schedule a Lua function to run (don't use quotes on your function name) :
    dm_schedule   { action='run_function', run_function=myfunc }
Chain animations together like this :
    dm_schedule
    {
        { action='tween', tween='rotate_sec', from=0, to=90, duration=1, easing=outQuad },
        { action='sleep', sleep=1 },
        { action='run_function', run_function=myfunc },
        { action='tween', tween='rotate_sec', from=90, to=0, duration=1, easing=outQuad },
    }
===== DashMaker Lua API =====

DashMaker extends the Lua commandset. Just use the dm_action() or other functions anywhere in your script or tap actions :

    dm_schedule('...')     -- schedule an animation or event (see Scheduling Animations / Functions)
    dm_unschedule_all()    -- unschedule all animations or events
    dm_vibrate(d, r)       -- vibrate for duration d (milliseconds) and repeat r times 


===== Tweening Functions =====

Bring your animations to life using one of 45 tweening functions or even write your own function if needed. Remember not to use quotes in the {... easing=outQuad }
{{:tween.png|}}

The full list is as follows :
  linear
  inQuad, outQuad, inOutQuad, outInQuad,
  inCubic, outCubic, inOutCubic, outInCubic,
  inQuart, outQuart, inOutQuart, outInQuart,
  inQuint, outQuint, inOutQuint, outInQuint,
  inSine, outSine, inOutSine, outInSine,
  inExpo, outExpo, inOutExpo, outInExpo,
  inCirc, outCirc, inOutCirc, outInCirc,
  inElastic, outElastic, inOutElastic, outInElastic,
  inBack, outBack, inOutBack, outInBack,
  inBounce, outBounce, inOutBounce, outInBounce

You can write your own tweening function like this :

    function linear_myversion(d, b, c, t)
        return c * t / d + b
    end
    
    function inQuad_myversion(d, b, c, t)
        t = t / d
        return c * math.pow(t, 2) + b
    end
    
    -- t = time == running time. How much time has passed *right now*
    -- b = begin == starting property value
    -- c = change == ending - beginning
    -- d = duration == how much time has to pass for the tweening to complete