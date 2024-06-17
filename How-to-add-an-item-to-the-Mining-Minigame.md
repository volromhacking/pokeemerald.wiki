# Before starting

In this tutorial, I am adding an item called `DUMMY ITEM`. If you are following along, make sure to replace the name `DUMMY ITEM` with the actual name of the item you want to add. 
 
# Step 1: Add gfx

Add the item sprite and item palette to the graphics directory (`/graphics/excavation/items`).

**Example:**

```
dummy_item.png
dummy_item.pal
```

# Step 2: 

# Step 3: Adding gfx to the code

Make these changes in `src/excavation.c`: 

```diff
...
#define TAG_ITEM_IRON_BALL  10
#define TAG_ITEM_REVIVE_MAX 11
#define TAG_ITEM_EVER_STONE 12
+ #define TAG_ITEM_DUMMY_ITEM 13
```
_(make sure that the tag value is unique!)_


```diff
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

```diff

```




