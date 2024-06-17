# Before starting

In this tutorial, I am adding an item called `DUMMY ITEM`. If you are following along, make sure to replace the name `DUMMY ITEM` with the actual name of the item you want to add. This is the _goofy ass_ sprite I am using. Make sure it's 64x64 and the sprite is sitting correctly in the 16x16 grid. Do not add the greens parts to your sprite, I added them to represent the tiles that don't need to be dug up. \
![dummy_item](https://github.com/Voluptua/pokeemerald/assets/80710668/ec213f8b-c388-4f6f-bb31-1dcc2a1f9d31)

 
# Step 1: Add gfx

Add the item sprite and item palette to the graphics directory (`/graphics/excavation/items`).

**Example:**

```
dummy_item.png
dummy_item.pal
```

# Step 2: Adding define constants
Our next step is really important! See, we have some 16x16 tiles in our sprite, that we want the game to ignore, if they are dug up. So we have to specify the vertical and horizontal length of the item + the real amount of tiles you need to dig up. \
So in `include/constants/excavation.h`, add the following: \
(_the `ITEMID` is used to refer to the item in late code_)

```diff
...
#define ITEMID_REVIVE_MAX               8
#define REVIVE_MAX_TOTAL_TILES          9
#define REVIVE_MAX_TILE_AMOUNT_RIGHT    2
#define REVIVE_MAX_TILE_AMOUNT_BOTTOM   2

#define ITEMID_EVER_STONE               9
#define EVER_STONE_TOTAL_TILES          8
#define EVER_STONE_TILE_AMOUNT_RIGHT    3
#define EVER_STONE_TILE_AMOUNT_BOTTOM   1

+ #define ITEMID_DUMMY_ITEM             10
+ #define DUMMY_ITEM_TOTAL_TILES        7
+ #define DUMMY_ITEM_TILE_AMOUNT_RIGHT  2
+ #define DUMMY_ITEM_TILE_AMOUNT_BOTTOM 2
```
Make sure that you update `EXCAVATION_ITEM_COUNT` to the `ITEMID` with the biggest value: 

```diff
- #define EXCAVATION_ITEM_COUNT ITEMID_REVIVE_MAX
+ #define EXCAVATION_ITEM_COUNT ITEMID_DUMMY_ITEM
```

`DUMMY_ITEM_TILE_AMOUNT_RIGHT` and `DUMMY_ITEM_TILE_AMOUNT_BOTTOM` are counted like this: \
![dummy_item](https://github.com/Voluptua/pokeemerald/assets/80710668/6c2e86b7-2d9e-4f90-9b52-a89d032294db)
 
And `DUMMY_ITEM_TOTAL_TILES` is counted like this: \
![dummy_item](https://github.com/Voluptua/pokeemerald/assets/80710668/253cdc09-9a69-475a-b752-4b8ace924037)

# Step 3: Adding gfx to the code

Make these changes in `src/excavation.c`: 
_(make sure that the tag value is unique!)_

```diff
...
#define TAG_ITEM_IRON_BALL  10
#define TAG_ITEM_REVIVE_MAX 11
#define TAG_ITEM_EVER_STONE 12
+ #define TAG_ITEM_DUMMY_ITEM 13
```

```diff
...
const u32 gItemEverStoneGfx[] = INCBIN_U32("graphics/excavation/items/ever_stone.4bpp.lz");
const u16 gItemEverStonePal[] = INCBIN_U16("graphics/excavation/items/ever_stone.gbapal");

+ const u32 gItemDummyItemGfx[] = INCBIN_U32("graphics/excavation/items/dummy_item.4bpp.lz");
+ const u16 gItemDummyItemPal[] = INCBIN_U16("graphics/excavation/items/dummy_item.gbapal");
```

```diff
static const struct CompressedSpriteSheet sSpriteSheet_ItemEverStone[] = {
  {gItemEverStoneGfx, 64*64/2, TAG_ITEM_EVER_STONE},
  {NULL},
};
+ 
+ static const struct CompressedSpriteSheet sSpriteSheet_ItemDummyItem[] = {
+   {gItemDummyItemGfx, 64*64/2, TAG_ITEM_DUMMY_ITEM},
+   {NULL},
+ };
```

In `ExcavationUtil_GetTotalTileAmount(u8 itemId)`, add this:
```diff
...
case ITEMID_EVER_STONE:
      return EVER_STONE_TOTAL_TILES;
      break;
+ case ITEMID_DUMMY_ITEM:
+      return DUMMY_ITEM_TOTAL_TILES;
+      break;
    default: 
      return 0;
      break;
...
```

In `GetCorrectPalette(u32 TileTag)`, add this:
```diff
case TAG_ITEM_STAR_PIECE:
      return gItemStarPiecePal;
      break;
+ case TAG_ITEM_DUMMY_ITEM:
+      return gItemDummyItemPal;
+      break;
```

# Step 4: Adding item to rarity table

My mining minigame has 3 rarities.
* `RARITY_COMMON`
* `RARITY_UNCOMMON`
* `RARITY_RARE`

I am gonna add my item to the uncommon rarity. (These structs are located in `src/excavation.c`)

```diff
static const struct ItemRarity ItemRarityTable_Common[] = {
  {ITEMID_HEART_SCALE, RARITY_COMMON},
  {ITEMID_RED_SHARD, RARITY_COMMON},
  {ITEMID_BLUE_SHARD, RARITY_COMMON},
};

static const struct ItemRarity ItemRarityTable_Uncommon[] = {
  {ITEMID_IRON_BALL, RARITY_RARE},
  {ITEMID_HARD_STONE, RARITY_RARE},
  {ITEMID_REVIVE, RARITY_RARE},
  {ITEMID_EVER_STONE, RARITY_RARE},
+  {ITEMID_DUMMY_ITEM, RARITY_RARE},
};

static const struct ItemRarity ItemRarityTable_Rare[] = {
  {ITEMID_STAR_PIECE, RARITY_RARE},
  {ITEMID_DAMP_ROCK, RARITY_RARE},
  {ITEMID_REVIVE_MAX, RARITY_RARE},
};
```

# Step 4: Todo(Complicated stuff, starting at line 1718 or basically at function `DrawItemSprite`)




