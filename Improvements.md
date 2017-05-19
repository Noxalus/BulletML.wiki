# Improvements

BulletML is a powerfull language that allow us to write complex bullet pattern in only few lines.

But a lot of things can't be done or are not done the proper way. 

This document presents a list of changes that will improve BulletML and the parser for me, even if most of these suggestions would break the retro compatibility with former BulletML scripts.

## What we can't do with BulletML

It's possible that one or more of these following things are actually possible with BulletML, if it's the case, please tell me how.

- Draw specific patterns with bullets like an object or write text
- Fire ellipsis or perform some 3D like effect
- Fire sequence bullets simultaneously (if we want to fire left and right spirals at the same time)

## FPS independent
 
Make it FPS independent: BulletML assumes that the game runs at 60 FPS, it doesn't use time but frame as reference. It's a big mistake because it implies that the bullet patterns will not be executed at the same speed on every devices. [A fork](https://github.com/pixelnest/BulletMLLib) already did some changes to fix this depency to the framerate, but I would like to go further replacing all references of frame by time in the BulletML language. It means that `<wait>` and `<term>` tags will take time in milliseconds instead of frame.

## New tags

### Graphic specific tags

A BulletML script doesn't have anything related to the graphic part of bullets.

#### `<color>`

RGBA -> between 0 and 1.

#### `<scale>`

#### `<sprite>`

This implies to give a list of specific assets to the instance of BulletML manager. Should we specify the sprite dependencies in the BulletML pattern file?

#### `<changePosition>`

To teleport a bullet to another location.

#### `<changeColor>`

With a `<color>` and a `<term>` nodes. It will be possible to hide a bullet updating its alpha value.

#### `<changeScale>`

### `<changeSprite>`

#### `<trail>`?

```
<bullet>
    <trail>10</trail> <!-- Size of the trail -->
</bullet>
```

#### `<createAnimation>`?

#### `<vanishAnimation>`?

#### `<sound>`

Into `<fire>` tag to play sound: 

```
<fire>
    <sound>10</sound> <!-- Sound index -->
    <bullet />
</fire>
```

#### `<life>`

In ms exactly like for a particle engine. => Or use the existing `<vanish>` tag passing a additional attribute (`none`, `outofbound`, `time`).


#### `<bounce>`

Or `<collide>`, to change the bullet's behaviour when it touches the game area border.

```
<bullet>
    <collide>
        <action>
            <changeDirection>
                ...
            </changeDirection>
        </action>
    </collide>
</bullet>
```

#### `<offset>`

#### `<main>`

Or `<start>` or `<mainAction>` to remove the specific case of the `<action label="top">`

## Infinite loop

Instead of writing `<times>9999</times>`, we should have a specific value (0 or -1) that means the loop is infinite:

```
<repeat>
    <times>0</times>
    <action>
        <fire>
            <bullet />
        </fire>
    </action>
</repeat>
```

## New variables

### Loop index variables

```
<repeat>
    <times>10</times>
    <action>
        <fire>
            <bullet>
                <direction>$index * (360 / $maxIndex)</direction>
            </bullet>
        </fire>
    </action>
</repeat>
```

### Game area width and height

`$width` and `$height`.

Keeping the `sequence` attribute, adding these variable will allow us to do more things.

## Default direction

It makes a lot more sense if the default direction is `absolute` instead of `aim`.

## Lasers

## To remove

- Useless attribute `horizontal` or `vertical` in the `bulletml` tag.
- No root bullet anymore, the only ones bullets that we shoud see is the ones fired by a `<fire>` tag.
- Replace `<changeDirection>`, `<changeSpeed>` and `<accel>` tags by a global modifier like an `<update>` or a `<change>` tags that can change direction, speed and acceleration at the same time.
- Remove `<bulletRef>`, `<fireRef>` and `<actionRef>` tags and use already existing `<bullet>`, `<fire>`, `<action>` tags with a `ref` attribute => we can use a kind of inheritance still keeping the useful `<param>` tag.
- Remove `<times>` tag and make it an attribute of the `<repeat>` tag instead.
- Replace all `<term>` tags by `<time>` (in ms)


## BulletMLX

Another person also thought of some improvements of the BulletML language and called it [BulletMLX](https://github.com/ejmr/BulletMLX).

