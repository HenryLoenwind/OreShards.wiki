# Example Configurations

## Sharded Vanilla

This is part of the demo config that is created when you start the mod for the first time.

    shard_cobble {
        I:resultFromShards=9
        S:resultItem=minecraft:cobblestone
        I:resultItemMeta=0
        S:resultItemTexture=cobblestone
        S:resultItemTextureAlpha=oreshards:shardfg
        S:resultItemTextureBackground=oreshards:shardbg
    }

This instructs OreShards to create a shard with a name of "item.oreshards_cobble.name" (from the "shard_cobble" part). Its texture will be created from the vanilla "cobblestone" texture with OreShards' default alpha and background texture. Nine shards will craft into one "minecraft:cobblestone:0".

    shard_gold {
        I:resultFromShards=5
        S:resultItem=minecraft:gold_ore
        I:resultItemMeta=0
        S:resultItemTexture=gold_ore
        S:resultItemTextureAlpha=oreshards:shardfg
        S:resultItemTextureBackground=oreshards:shardbg
    }

This is a gold shard. It is basically the same as the cobble shard, but it has a crafting recipe of 5 shards to one gold ore. The crafting patterns for the different amounts are as follows:

     3   3   4   5   5   6   6   6   6   7   7   8   9
    ### #   ##   #  # # ### ### ##  # # # # ### ### ###
        #   ##  ###  #  ###     ##  # # ###  #  # # ###
        #        #  # #     ### ##  # # # # ### ### ###

The patterns for 3 and 4 can be moved around in the grid. For one and two shards, the recipes are shapeless.